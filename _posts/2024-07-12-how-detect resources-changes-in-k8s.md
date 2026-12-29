---
title: "쿠버네티스는 리소스의 변경을 어떻게 감지할까?"
date: 2024-07-12 12:00:00 +0900
categories: "infrastructure"
tags: ["infrastructure", "kubernetes"]
---

쿠버네티스의 컨트롤러는 쉬지 않고 리소스를 지켜봅니다. 리소스가 바뀌면 이를 알아채고, 현재 상태를 미리 정의해 둔 원하는 상태에 맞춰 조정합니다. 이 과정에서 컨트롤러는 쿠버네티스 API 서버를 거쳐 관련된 하위 리소스를 바꾸거나 외부 자원을 제어합니다.

리소스가 수정되면 그 변경 사항은 쿠버네티스 API 서버를 거쳐 `etcd`에 저장됩니다. `etcd`는 쿠버네티스 클러스터 전체의 상태를 담는 분산 키-값 저장소입니다. 바뀐 상태는 각 노드로 전달되고, `kubelet`은 이 정보를 바탕으로 컨테이너를 알맞게 관리하고 실행합니다.

그렇다면 컨트롤러는 변경을 어떻게 알아챌까요? 답은 쿠버네티스 API 서버와 연결을 계속 유지하는 데 있습니다.

컨트롤러는 특정 리소스에 대해 API 서버에 `Watch` 요청을 보내 그 리소스의 변경을 실시간으로 감시합니다. API 서버는 해당 리소스에 변경 이벤트가 생길 때마다 이를 컨트롤러에게 스트리밍으로 보내 줍니다.

```plaintext
GET /api/v1/namespaces/test/pods?watch=1&resourceVersion=10245
---
200 OK
Transfer-Encoding: chunked
Content-Type: application/json

{
  "type": "ADDED",
  "object": {"kind": "Pod", "apiVersion": "v1", "metadata": {"resourceVersion": "10596", ...}, ...}
}
{
  "type": "MODIFIED",
  "object": {"kind": "Pod", "apiVersion": "v1", "metadata": {"resourceVersion": "11020", ...}, ...}
}
```

```sh
kubectl get pods --watch
```

API 서버는 일정 기간의 변경 사항만 보관합니다. 그래서 요청한 리소스 버전이 더 이상 유효하지 않으면 `410 Gone`을 응답합니다. 이때 클라이언트는 로컬 캐시를 비우고, `get`이나 `list`로 새 리소스 버전을 받아 옵니다. 그다음부터는 새 리소스 버전을 기준으로 변경을 감시합니다.

컨트롤러와 API 서버는 HTTP로 연결됩니다. 변경 사항을 실시간으로 보내기 위해 연결을 끊지 않고 `Transfer-Encoding: chunked` 방식을 써서, 데이터를 여러 청크로 나눠 보냅니다. 이 방식에서는 헤더를 보내는 시점에 바디의 길이를 알 수 없으므로 `Content-Length` 헤더를 생략합니다. 대신 각 청크의 앞부분에 그 청크의 길이를 16진수로 붙입니다.

`chunked` 전송은 HTTP/1.1에서만 쓰입니다. HTTP/2에는 효율적인 데이터 스트리밍 방식이 따로 있기 때문입니다. HTTP/2에서는 API 서버가 바디를 데이터 프레임으로 보냅니다. 그리고 [RFC7230](https://www.rfc-editor.org/rfc/rfc7230#section-4.1.1)은 수신자가 알아보지 못하는 청크 확장을 무시하도록 정하고 있어서, 이때는 `Transfer-Encoding` 헤더도 무시됩니다.

이런 REST 기반 이벤트 알림은 생산자 하나가 발행한 이벤트를 여러 소비자가 받아 쓸 때 잘 맞습니다. 하지만 여러 생산자가 여러 소비자에게 이벤트를 보내야 한다면 이벤트 순서를 보장하기 어려워 알맞지 않습니다.

쿠버네티스에서는 여러 컨트롤러가 API 서버에 요청을 보내고, 모든 리소스 변경이 API 서버를 거쳐 반영됩니다. 즉 API 서버가 이벤트를 관리하고 발행하는 유일한 주체입니다. 그래서 리소스 변경의 순서를 API 서버가 통제할 수 있고, 여러 컨트롤러에게 알맞은 이벤트를 보낼 수 있습니다.

### 참고 문서

- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [Transfer-Encoding - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Transfer-Encoding)
- [도메인 주도 설계 구현, 반 버논](https://product.kyobobook.co.kr/detail/S000000935852)
