---
title: "안녕, uniflow"
date: 2023-11-20 18:44:43 +0900
categories: "low-code"
tags: ["low-code", "golang"]
---

시작은 [카카오 클라우드 AI 서비스](https://kakaocloud.com)의 미들웨어였습니다. 이미 있는 기술을 최대한 활용해 새로운 AI 서비스를 빠르게 내놓는 것이 목표였습니다. 백엔드 AI 모델 팀이 넘겨준 API 위에 [Spring Cloud Gateway](https://spring.io/projects/spring-cloud-gateway)로 미들웨어를 얹고, 추가 요구사항을 하나씩 구현해 나갔습니다. AI 서비스마다 어떤 미들웨어를 쓸지는 설정 파일의 프로퍼티로 동적으로 고를 수 있게 했고, 그 설정은 [Spring Cloud Config Server](https://spring.io/projects/spring-cloud-config)가 가져왔습니다.

처음에는 이미 갖춰진 미들웨어의 기능과 성능에 만족했습니다. 그런데 AI 서비스가 다양해지면서 서비스마다 따로 필요한 처리가 늘어났고, 그때마다 미들웨어를 고치는 일이 점점 번거로워졌습니다. 그래서 더 빠르게 대응할 수 있는 새로운 서비스를 만들기로 했습니다. 미들웨어 모듈을 동적으로 연결하고 그 사이에 스크립트를 끼워 넣을 수 있는 Low-Code 서비스였고, 덕분에 복잡한 데이터 처리에도 유연하게 대응할 수 있었습니다. PoC 단계였는데도 네이티브로 작성한 코드와 성능 차이가 거의 없었습니다.

이 경험이 Low-Code 세계로 들어서는 첫걸음이 되었습니다.

# 안녕, uniflow
[uniflow](https://github.com/siyul-park/uniflow)는 Low-Code FaaS 서비스입니다. 인프라를 직접 신경 쓰지 않고, 적은 코드로 여러 데이터 소스를 엮을 수 있습니다. 확장성과 성능이 뛰어나고, 여러 추상화 수준에서 흐름을 들여다볼 수 있어 시각화하기에도 좋습니다.

uniflow의 중심에는 연산 단위인 노드가 있습니다. 노드끼리는 포트로 연결되고, 포트 사이로 패킷을 주고받으며 상호작용합니다. 노드마다 독립적인 루프가 돌고 있어서 패킷을 각자 처리합니다. 그리고 하나의 연산 흐름은 프로세스로 추상화되어, 프로세스끼리도 서로 독립적으로 처리됩니다. uniflow가 데이터 처리와 흐름을 효율적으로 다루면서도 유연할 수 있는 건 이 구조 덕분입니다.

## 설치와 사용
uniflow를 쓰려면 먼저 Go 1.21 이상을 설치해야 합니다. 그다음 GitHub에서 프로젝트를 클론하고 초기화합니다.

```bash
git clone https://github.com/siyul-park/uniflow
cd uniflow
make init
```

이제 프로젝트를 빌드합니다.

```bash
make build
```

빌드 결과물은 /dist 디렉토리에 생깁니다.

```bash
ls /dist
uniflow
```

실행해 볼 [ping 예제](https://github.com/siyul-park/uniflow/blob/main/examples/ping.yaml)는 이렇게 생겼습니다.

```yaml
- kind: http
  name: http
  address: :8000
  links:
    io:
      - name: router
        port: in

- kind: router
  name: router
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
  lang: json
  code: |
    "pong"
```

`http` 노드가 :8000에서 HTTP 서버를 띄우고 들어온 패킷을 `router` 노드로 넘깁니다. `router` 노드는 패킷의 경로가 등록된 경로와 같은지 확인한 뒤 `pong` 노드로 넘기고, `pong` 노드가 "pong"으로 응답합니다.

uniflow를 시작해 봅시다.

```bash
./dist/uniflow start --filename example/ping.yaml
```

HTTP 엔드포인트가 제대로 응답하는지 확인해 봅니다.

```bash
curl localhost:8000/ping
pong#
```

## 조금 더, 안으로

이번에는 조금 더 흥미로운 [boot 예제](https://github.com/siyul-park/uniflow/blob/main/examples/boot.yaml)를 살펴보겠습니다.

```yaml
...

- kind: router
  name: router
  namespace: system
  routes:
    ...
    - method: GET
      path: /v1/nodes
      port: out[1]
   ...
  links:
    ...
    out[1]:
      - name: get_nodes
        port: in
    ...

...

- kind: snippet
  name: get_nodes
  namespace: system
  lang: json
  code: |
    null
  links:
    out:
      - name: select
        port: io

...

- kind: reflect
  name: select
  namespace: system
  op: select
  links:
    error:
      - name: not_found
        port: io

...

- kind: snippet
  name: not_found
  namespace: system
  lang: json
  code: |
    { 
      "body": "Not Found",
      "status": 404
    }
```

`boot`에는 처음 설치할 때 함께 띄우기를 권장하는 API 서버와 여러 노드 명세가 들어 있습니다.

여기서 새로 눈여겨볼 것은 네임스페이스입니다. 네임스페이스는 리소스를 묶어 서로 격리합니다. `system` 네임스페이스는 uniflow가 스스로를 운영하는 데 쓰도록 예약되어 있습니다. uniflow를 실행할 때 지정한 네임스페이스의 리소스만 실행되기 때문에, 필요한 것만 골라 돌릴 수 있습니다.

`reflect` 노드는 uniflow 런타임에 설치된 노드를 동적으로 다룹니다. 덕분에 시스템이 돌아가는 중에도 상태나 동작을 바로 조정할 수 있습니다.

`error` 포트는 노드에서 에러가 났을 때 쓰입니다. 이 포트가 연결되어 있으면 에러는 그쪽으로 전달되어 처리되고, 연결되어 있지 않으면 처리 흐름을 거슬러 올라가며 전파됩니다. 그리고 모든 처리 흐름이 끝나면 프로세스도 종료됩니다. uniflow가 안정적으로 동작할 수 있는 데에는 이 에러 처리 방식이 큰 몫을 합니다.

```yaml
- kind: snippet
  name: patch_node
  namespace: system
  lang: jsonata
  code: |
    $merge([{ "id": $.params.node_id }, $.body])
  links:
    out:
      - name: update
        port: io
```

위는 `snippet` 노드의 설정입니다. 여기서는 경량 언어인 [jsonata](https://jsonata.org)로 JSON 데이터를 변환하고 질의합니다.

[jsonata](https://jsonata.org)는 uniflow에서 가장 중요한 언어입니다. JSON을 변환하고 질의하는 용도로 `switch` 노드 같은 곳에서도 기본 언어로 쓰입니다.

```yaml
- kind: switch
  match:
    - when: '$.permission = "admin"'
      port: out[0]
  links:
    out[0]:
      - name: admin
        port: in
```

`snippet` 노드는 여러 언어를 지원하며, 지금은 javascript와 typescript도 쓸 수 있습니다. 언어는 내장 인터프리터로 실행되기 때문에 Inter-Process Communication (IPC)에 드는 시간을 최소화할 수 있습니다.

다른 프로세스를 거치지 않고 바로 데이터를 처리하니 성능상 이점이 있습니다. 그렇다고 내장 인터프리터만 써야 하는 건 아닙니다. 연산이 많이 필요하다면 외부 런타임을 고를 수도 있습니다. 런타임 성능에 맞춰 그때그때 선택하면 됩니다.

이제 `boot`를 실행하고 설치된 노드를 조회해 보겠습니다.

```bash
./dist/uniflow start --filename example/boot.yaml --namespace system
```

```bash
curl localhost:8000/v1/nodes                                                      
[{"id":"01HFVFR8AQQW80FW9C40V4NWDJ","kind":"reflect","links":{"error":[{"name":"not_found","port":"io"}]},"name":"insert","namespace":"system","op":"insert"},{"id":"01HFVFR8B05TJCKGDEP1J8Q5EC","kind":"reflect","links":{"error":[{"name":"not_found","port":"io"}]},"name":"update","namespace":"system","op":"update"},...]#
```

uniflow에는 이 밖에도 재미있는 [예제](https://github.com/siyul-park/uniflow/tree/main/examples)가 많이 들어 있습니다. 하나씩 실행해 보면서 uniflow를 직접 탐험해 보세요! 🚀🌟
