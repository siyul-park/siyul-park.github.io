---
title: "컴파일을 통한 인코딩 최적화"
date: 2024-04-05 12:00:00 +0900
categories: "system"
tags: ["system", "golang"]
---

인코딩 라이브러리는 런타임에 객체를 유연하게 다루려고 리플렉션을 자주 씁니다. 성능만 따지면 코드 자동 생성이나 전용 인터페이스가 더 낫지만, 그만큼 관리할 코드가 늘어납니다. 그래서 간편한 리플렉션을 선호하는 경우도 많습니다.

[uniflow](https://github.com/siyul-park/uniflow)는 연산 단위인 노드끼리 데이터를 자유롭게 주고받기 위해 JSON과 비슷한 타입을 따로 정의해 씁니다. 여러 노드가 동시에 써도 문제가 없도록 불변으로 설계했습니다.

```go
type Value interface {
	Kind() Kind
	Compare(v Value) int
	Interface() any
}
```

외부 라이브러리와 주고받으려면 이 타입을 다른 구조체나 표준 객체로 바꿔야 할 때가 많습니다. 어떤 타입이 와도 대응할 수 있도록, 변환할 때는 리플렉션으로 타입 정보를 동적으로 처리합니다.

```go
var httpPayload *HTTPPayload
err := primitive.Unmarshal(rawPayload, &httpPayload)
```

문제는 이 리플렉션이 자원을 많이 먹는다는 점입니다. `GET /ping` 요청에 `pong`을 돌려주는 서버를 띄워 보니, 객체 변환에만 전체 CPU 자원의 27%가 쓰였습니다.

```yaml
- kind: http
  name: server
  address: :8000
  links:
    out:
      - name: route
        port: in

- kind: route
  name: route
  routes:
    - method: GET
      path: /ping
      port: out[0]
  links:
    out[0]:
      - name: pong
        port: io

- kind: snippet
  name: pong
  code: pong
```

```shell
  flat  flat%   sum%        cum   cum%
 0.03s  0.22% 87.61%      3.76s 27.73%  github.com/siyul-park/uniflow/pkg/encoding.(*EncoderGroup[go.shape.interface {},go.shape.interface { Compare(github.com/siyul-park/uniflow/pkg/primitive.Value) int; Interface() interface {}; Kind() github.com/siyul-park/uniflow/pkg/primitive.Kind }]).Encode
```

리플렉션을 대신할 방법을 찾다가 [go-json](https://github.com/goccy/go-json)을 발견했습니다. `encoding/json`과 호환되면서도 성능이 뛰어난 라이브러리입니다. 버퍼 재사용, 컴파일 단계를 둔 리플렉션 최적화, 커스텀 리플렉션 라이브러리로 이스케이프 피하기 같은 여러 기법으로 속도를 끌어올립니다.

그중 컴파일 단계를 둔 리플렉션 최적화가 눈에 들어왔습니다. 적용하기 쉽고, Go 내부 런타임을 깊이 건드리지 않아서 안정적일 것 같았습니다. 그래서 이 방법부터 적용해 보기로 했습니다.

아이디어는 변환 과정을 미리 컴파일해 두는 것입니다. 한 번만 하면 되는 비싼 연산을 따로 떼어 내고, 런타임에는 리플렉션을 최소한으로만 씁니다. 대신 각 필드의 주소에 직접 접근하거나 값을 복사하는 식으로 변환을 처리합니다. 컴파일은 타입마다 딱 한 번만 일어나고, 그렇게 만들어진 변환 함수는 리플렉션을 거의 쓰지 않으니 빠를 수밖에 없습니다.

```go
if typ.Elem().Kind() == reflect.Struct {
    var decoders []encoding.Encoder[*Map, unsafe.Pointer]
    for i := 0; i < typ.Elem().NumField(); i++ {
        field := typ.Elem().Field(i)
        tag := getMapTag(field)

        if !field.IsExported() || tag.ignore {
            continue
        }

        child, err := decoder.Compile(field.Type)
        if err != nil {
            return nil, err
        }

        offset := field.Offset
        alias := NewString(tag.alias)

        var dec encoding.Encoder[*Map, unsafe.Pointer]
        if tag.inline {
            dec = encoding.EncodeFunc[*Map, unsafe.Pointer](func(source *Map, target unsafe.Pointer) error {
                return child.Encode(source, unsafe.Pointer(uintptr(target)+offset))
            })
        } else {
            dec = encoding.EncodeFunc[*Map, unsafe.Pointer](func(source *Map, target unsafe.Pointer) error {
                value, ok := source.Get(alias)
                if !ok {
                    if !tag.omitempty {
                        return errors.WithMessage(encoding.ErrInvalidValue, fmt.Sprintf("key(%v) is zero value", field.Name))
                    }
                    return nil
                }
                return child.Encode(value, unsafe.Pointer(uintptr(target)+offset))
            })
        }

        decoders = append(decoders, dec)
    }

    return encoding.EncodeFunc[Value, unsafe.Pointer](func(source Value, target unsafe.Pointer) error {
        if s, ok := source.(*Map); ok {
            for _, dec := range decoders {
                if err := dec.Encode(s, target); err != nil {
                    return err
                }
            }
            return nil
        }
        return errors.WithStack(encoding.ErrUnsupportedValue)
    }), nil
}
```

최적화 결과, 성능이 최대 3.25배까지 좋아졌습니다. 다만 `map`처럼 타입을 미리 알기 어려운 경우에는 컴파일 단계의 오버헤드 때문에 오히려 조금 느려졌습니다.

```shell
--Prev--
BenchmarkMap_Encode/map-16         	 1892743	       629.1 ns/op
BenchmarkMap_Encode/struct-16      	 1004965	      1176 ns/op
BenchmarkMap_Decode/map-16         	 1824111	       665.8 ns/op
BenchmarkMap_Decode/struct-16      	  990968	      1044 ns/op

--Curr--
BenchmarkMap_Encode/map-16         	 1585542	       748.2 ns/op
BenchmarkMap_Encode/struct-16      	 1810263	       656.2 ns/op
BenchmarkMap_Decode/map-16         	 2069302	       553.2 ns/op
BenchmarkMap_Decode/struct-16      	 3717460	       321.8 ns/op
```

[AB(Apache HTTP server benchmarking tool)](https://httpd.apache.org/docs/)로 ping 예제를 다시 돌려 봤습니다. 0.128ms 걸리던 요청이 0.090ms로, 1.42배 빨라졌습니다.

```shell
--Prev--
This is ApacheBench, Version 2.3 <$Revision: 1903618 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking localhost (be patient)
Completed 204 requests
Completed 408 requests
Completed 612 requests
Completed 816 requests
Completed 1020 requests
Completed 1224 requests
Completed 1428 requests
Completed 1632 requests
Completed 1836 requests
Completed 2040 requests
Finished 2048 requests


Server Software:        
Server Hostname:        localhost
Server Port:            8000

Document Path:          /ping
Document Length:        4 bytes

Concurrency Level:      64
Time taken for tests:   0.262 seconds
Complete requests:      2048
Failed requests:        0
Total transferred:      268288 bytes
HTML transferred:       8192 bytes
Requests per second:    7817.00 [#/sec] (mean)
Time per request:       8.187 [ms] (mean)
Time per request:       0.128 [ms] (mean, across all concurrent requests)
Transfer rate:          1000.03 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    1   0.4      1       2
Processing:     1    7   2.4      8      14
Waiting:        1    7   2.3      8      14
Total:          2    8   2.4      8      15

Percentage of the requests served within a certain time (ms)
  50%      8
  66%      9
  75%     10
  80%     10
  90%     11
  95%     12
  98%     13
  99%     14
 100%     15 (longest request)

--Curr--
This is ApacheBench, Version 2.3 <$Revision: 1903618 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking localhost (be patient)
Completed 204 requests
Completed 408 requests
Completed 612 requests
Completed 816 requests
Completed 1020 requests
Completed 1224 requests
Completed 1428 requests
Completed 1632 requests
Completed 1836 requests
Completed 2040 requests
Finished 2048 requests


Server Software:        
Server Hostname:        localhost
Server Port:            8000

Document Path:          /ping
Document Length:        4 bytes

Concurrency Level:      64
Time taken for tests:   0.185 seconds
Complete requests:      2048
Failed requests:        0
Total transferred:      268288 bytes
HTML transferred:       8192 bytes
Requests per second:    11095.52 [#/sec] (mean)
Time per request:       5.768 [ms] (mean)
Time per request:       0.090 [ms] (mean, across all concurrent requests)
Transfer rate:          1419.45 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    2   0.8      2       6
Processing:     0    3   1.2      3       8
Waiting:        0    3   1.1      3       8
Total:          1    6   1.4      5      11

Percentage of the requests served within a certain time (ms)
  50%      5
  66%      6
  75%      6
  80%      7
  90%      8
  95%      8
  98%      9
  99%      9
 100%     11 (longest request)
```

CPU 프로파일에서도 인코딩이 차지하는 비중이 5.08%로 줄었습니다.

```shell
  flat  flat%   sum%        cum   cum%
     0     0%   100%      0.06s  5.08%  github.com/siyul-park/uniflow/pkg/encoding.(*Assembler[go.shape.*uint8,go.shape.interface {}]).Encode
```

이 정도면 만족할 만한 결과입니다. 더 빠르게 만들고 싶다면 바이트 코드를 써서 익명 함수의 오버헤드를 줄이고 캐시 히트를 높이는 방법도 있습니다. 하지만 그만큼 코드가 복잡해집니다.

컴파일 단계를 추가한 것만으로 인코딩은 더 이상 병목이 아니게 되었습니다. 지금은 코드의 단순함과 가독성을 우선해 여기서 멈추려 합니다. 나중에 성능을 더 끌어올려야 할 때가 오면 다른 방법도 적용해 볼 생각입니다.
