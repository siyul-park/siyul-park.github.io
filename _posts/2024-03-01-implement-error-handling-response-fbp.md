---
title: "흐름 기반 프로그래밍의 에러 처리와 응답 반환 구현"
date: 2024-03-01 12:00:00 +0900
categories: "low-code"
tags: ["low-code", "golang", "flow-based-programming", "ddd"]
---

[uniflow](https://github.com/siyul-park/uniflow)는 [흐름 기반 프로그래밍 (FBP, Flow-Based Programming)](https://en.m.wikipedia.org/wiki/Flow-based_programming)에 바탕을 둔 로우 코드 엔진입니다.

uniflow에서는 하나의 서비스를 여러 노드로 이루어진 네트워크로 정의합니다. 노드끼리는 포트로 연결되고, 이렇게 정의된 연결을 따라 데이터 패킷을 주고받습니다.

패킷이 오가려면 포트들이 명시적으로 연결되어 있어야 합니다. 문제는 에러 처리처럼 정상 흐름에서 갈라져 나오는 경우입니다. 에러를 처리하려면 정상 흐름과는 반대 방향으로 노드를 이어야 합니다. 그러다 보면 연결이 서로를 참조하게 되고, 명세를 고치기가 점점 어려워집니다.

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
        port: in
    error:
      - name: server
        port: in

- kind: snippet
  name: pong
  lang: text
  code: pong
  links:
    out:
      - name: server
        port: in  
```

의존 관계를 줄이고 명세를 간결하게 유지하려면, 에러가 처리 흐름을 거슬러 올라가며 전파되어야 했습니다. 패킷의 최종 처리 결과도 마찬가지로 흐름을 거슬러 올라가 전달되어야 했습니다.

그래서 두 가지를 바꿨습니다. `error` 포트에 연결된 포트가 없으면 에러를 요청한 쪽으로 전파하도록 했고, 결과가 돌아오는 지점을 나타내는 `io` 포트를 새로 만들었습니다. 덕분에 처리 흐름이 훨씬 간결해졌습니다.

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
  lang: text
  code: pong
```

## 그래프 구조 스택을 활용한 패킷 추적

이 기능을 만들려면 패킷의 움직임을 추적하고, 각 패킷이 어떤 포트를 거쳐 왔는지 관리해야 했습니다. 한 노드가 여러 노드와 연결될 수 있고, 노드가 패킷을 비동기로 처리할 수도 있습니다. 그래서 평범한 스택 대신 [그래프 구조 스택 (Graph-Structured Stack)](https://en.m.wikipedia.org/wiki/Graph-structured_stack)을 변형해서 썼습니다.

이 스택은 두 가지 구조를 합친 것입니다. 하나는 패킷의 움직임을 추적하는 그래프이고, 다른 하나는 패킷마다 어떤 노드와 어떤 포트를 거쳐 갔는지 따로 기록하는 스택입니다.

**그래프:**
```
[1] -> [2] -> [3]
   +-> [4] -> [5]
```

**스택:**
```
[1] -> (A, B)
[2] -> (C, D)
[3] -> (E, F)
[4] -> (G, H)
[5] -> (I, J)
```

패킷 [5]를 반환하는 과정을 따라가 보겠습니다. 노드는 먼저 스택에서 (J)를 확인해 자신의 출력 포트인지 판단합니다. 맞다면 (J)를 제거하고, 다음 요소인 (I)가 자신의 입력 포트인지 확인한 뒤 역시 제거합니다. 그런 다음 패킷을 (I)에 연결된 다른 포트들로 전파합니다. 전파받은 포트 가운데 스택의 다음 요소인 (H)와 같은 포트가 있으면, 그 요소도 제거하고 입력 포트를 확인한 뒤 패킷을 다시 전파합니다. 이 과정을 거치고 나면 그래프와 스택은 이렇게 바뀝니다.

**변경된 그래프:**
```
[1] -> [2] -> [3]
   +-> [4] -> [5]
```

**변경된 스택:**
```
[2] -> (C, D)
[3] -> (E, F)
```

이 상태에서 패킷 [3]을 반환하면 어떻게 될까요? [1] 패킷을 만든 노드는 이미 응답을 받아 스택에서 값이 지워졌습니다. 그래서 패킷은 [2] 패킷을 만든 노드까지만 반환되고, 스택은 비게 됩니다.

## 초기 설계의 한계

처음에는 같은 패킷을 여러 노드가 동시에 처리해도 괜찮다고 생각했습니다. 그런데 패킷을 공유하면 스택도 함께 공유됩니다. 그 결과 여러 노드의 포트 정보가 예상치 못한 순서로 스택에 쌓였고, 패킷을 어느 포트로 반환해야 할지 알아내기 어려워졌습니다. 이 문제를 풀려면 패킷을 여러 자식 패킷으로 나눠 서로 다른 노드로 보내야 했습니다.

초기 설계에는 문제가 하나 더 있었습니다. 입력 포트와 출력 포트가 뚜렷하게 나뉘지 않았던 것입니다. 포트는 그저 양방향으로 패킷을 주고받는 통로였고, 패킷을 처리하고 결과를 돌려주는 일은 포트가 아니라 노드가 맡았습니다. 그래서 패킷과 포트의 계보를 노드가 스택과 그래프로 직접 관리해야 했습니다.

```go
// In 포트에서 Out 포트로 순방향 전파
outStream := n.outPort.Open(proc)

for {
	inPck, ok := <-inStream.Receive()
	if !ok {
		return
	}

	// 패킷 처리...

	proc.Graph().Add(inPck.ID(), outPck.ID())
	if outStream.Links() > 0 {
		proc.Stack().Push(outPck.ID(), inStream.ID())
		outStream.Send(outPck)
	} else {
		proc.Stack().Clear(inPck.ID())
	}
}
```

연산이 복잡해지자 문제가 드러났습니다. 패킷을 보내는 것과 응답하는 것이 개념적으로 분명하지 않다 보니 노드 안에서 혼란이 생겼고, 패킷 처리 과정을 표현하는 데 보일러플레이트가 잔뜩 필요했습니다. 구현 곳곳에 같은 개념이 중복되었습니다. 게다가 언어에는 연산의 절차만 드러나고 그것을 가리킬 명확한 용어가 없어서, 커뮤니케이션 비용도 늘어났습니다.

과정을 더 쉽고 분명하게 표현하고 구현을 이해하기 쉽게 만들려면, 더 깊이 있는 새 모델을 찾아야 했습니다. 그러면서 전송과 응답이라는 개념이 조금씩 언어 안에 분명한 모습으로 자리 잡기 시작했습니다.

## 더 깊은 모델을 향해서

처음 눈에 들어온 것은 포트에 방향이 있다는 점이었습니다. 출력 포트는 입력 포트와 연결되고, 패킷은 출력 포트에서 입력 포트로 전달됩니다. 이것을 순방향 전달이라고 정의했습니다. 반대로 역방향 전달에서는 처리된 응답 패킷이 입력 포트에서 출력 포트로 돌아갑니다. 이 구조를 보고 포트를 입력과 출력으로 확실히 나누기로 했습니다.

```go
// Node represents an operational unit that processes packets.
type Node interface {
	In(name string) *port.InPort
	Out(name string) *port.OutPort
	Close() error
}
```

두 번째로 발견한 점은, 그래프 구조 스택에서 그래프의 노드 하나가 대부분 스택 요소를 하나씩만 가진다는 것이었습니다. 패킷을 안전하게 처리하고 추적하려면 여러 노드가 패킷을 동시에 공유해서는 안 되었고, 그래서 대부분의 경우 스택에는 포트가 하나만 저장되었습니다.

그래서 따로 다루던 그래프 구조와 스택 구조를 하나로 합쳤습니다. 스택에는 패킷의 계보만 저장하고, 포트가 자신이 응답받아야 할 패킷을 직접 저장하고 관리하도록 바꿨습니다.

**그래프 구조 스택의 데이터:**
```
[1] -> [2] -> [3]
   +-> [4] -> [5]
```

**그래프 구조 스택의 헤드:**
```
[1] -> [1]
[2] -> [2]
[3] -> [3]
[4] -> [4]
[5] -> [5]
```

**포트가 보낸 패킷:**
```
(A) -> [1]
(B) -> [2]
(C) -> [3]
(D) -> [4]
(E) -> [5]
```

패킷 [5]를 반환할 때, 포트 (E)는 자신이 보낸 패킷들이 응답 패킷 [5]와 그래프에서 연결되어 있는지 확인합니다. 그리고 보낸 패킷 가운데 거리가 가장 가까운 패킷을 고릅니다. 이 경우에는 응답 패킷과 같은 [5] 패킷이 선택됩니다. 그다음 그래프 구조 스택에서 [5] 패킷을 제거하고, 응답 패킷의 헤드를 옮기면서 자신이 보낸 패킷의 위치 직전까지 스택 요소를 제거합니다.

**그래프 구조 스택의 데이터:**
```
[1] -> [2] -> [3]
   +-> [4]
```

**그래프 구조 스택의 헤드:**
```
[1] -> [1]
[2] -> [2]
[3] -> [3]
[4] -> [4]
[5] -> [4]
```

**포트가 보낸 패킷:**
```
(A) -> [1]
(B) -> [2]
(C) -> [3]
(D) -> [4]
(E) -> []
```

같은 과정을 (D)와 (A) 포트에서 반복하면, 그래프 구조 스택과 포트에 저장된 데이터는 다음과 같이 바뀝니다.

**그래프 구조 스택의 데이터:**
```
[2] -> [3]
```

**그래프 구조 스택의 헤드:**
```
[2] -> [2]
[3] -> [3]
```

**포트가 보낸 패킷:**
```
(A) -> []
(B) -> [2]
(C) -> [3]
(D) -> []
(E) -> []
```

이렇게 바꾼 구현은 패킷을 쓰고, 읽고, 응답하는 과정을 코드에 그대로 드러냅니다. 노드마다 흩어져 있던 지식도 한곳에 모였습니다.

```go
// In 포트에서 Out 포트로 순방향 전파
inReader := n.inPort.Open(proc)
outWriter := n.outPort.Open(proc)

for {
	inPck, ok := <-inReader.Read()
	if !ok {
		return
	}

	// 패킷 처리...

	proc.Stack().Add(inPck, outPck)
	outWriter.Write(outPck)
}
```

```go
// Out 포트에서 In 포트로 역방향 전파
inReader := n.inPort.Open(proc)
outWriter := n.outPort.Open(proc)

for {
	backPck, ok := <-outWriter.Receive()
	if !ok {
		return
	}

	inReader.Receive(backPck)
}
```

[AB(Apache HTTP server benchmarking tool)](https://httpd.apache.org/docs/)로 두 버전의 성능을 비교해 보니, 성능은 거의 그대로였습니다.

```shell
This is ApacheBench, Version 2.3 <$Revision: 1879490 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking localhost (be patient)


Server Software:        
Server Hostname:        localhost
Server Port:            8000

Document Path:          /ping
Document Length:        4 bytes

Concurrency Level:      256
Time taken for tests:   0.366 seconds
Complete requests:      1024
Failed requests:        0
Total transferred:      134144 bytes
HTML transferred:       4096 bytes
Requests per second:    2796.68 [#/sec] (mean)
Time per request:       91.537 [ms] (mean)
Time per request:       0.358 [ms] (mean, across all concurrent requests)
Transfer rate:          357.78 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    2   3.8      0      13
Processing:     1   84  40.5     92     159
Waiting:        1   84  40.5     92     158
Total:          1   86  41.9     92     170

Percentage of the requests served within a certain time (ms)
  50%     92
  66%    106
  75%    112
  80%    116
  90%    140
  95%    158
  98%    161
  99%    164
 100%    170 (longest request)
```

## 그 이후에

FBP에서는 여러 머신으로 이루어진 네트워크처럼, 독립된 노드들이 비동기로 상호작용하며 연산을 처리합니다. 이런 구조에서도 에러 전파나 응답 반환 같은 기능은 필요합니다. 하지만 패킷이 그래프처럼 갈라지며 전달되기 때문에, 스택 프레임 같은 방식 대신 더 복잡한 그래프 구조 스택으로 전체 패킷을 추적해야 했습니다.

실제 네트워크처럼 패킷에 출발지와 목적지 주소를 담고, 라우팅 게이트웨이를 거쳐 패킷을 전달하는 방법도 있었습니다. 하지만 언어에 이미 있는 노드, 포트, 패킷 말고 새 모델을 들여오기에는 아직 지식이 충분히 무르익지 않았습니다. 그래서 연결을 따라 패킷이 전달된다는 개념을 직관적으로 드러내고, 요청 패킷을 만든 쪽에서 응답 패킷을 쉽게 처리할 수 있도록, 이 연산을 기존 도메인 모델 안에 녹여 넣었습니다.

앞으로 데이터 연산을 위한 흐름 말고도 노드끼리 정보를 주고받을 방법이 더 필요해진다면, 여러 계층으로 나누고 ARP, RARP 같은 여러 프로토콜을 지원하는 방향으로 바뀔 수 있을 것 같습니다.
