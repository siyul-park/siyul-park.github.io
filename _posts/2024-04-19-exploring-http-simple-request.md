---
title: "HTTP Simple Request 탐험하기"
date: 2024-04-19 12:00:00 +0900
categories: "network"
tags: ["network", "http", "oauth2"]
---

CSRF는 공격자가 사용자 몰래, 사용자가 원치 않는 요청을 특정 웹사이트에 보내 사용자의 권한으로 상태를 바꾸는 공격입니다. 이와 별개로 웹은 다른 출처의 정보를 함부로 읽지 못하도록, 기본적으로 같은 출처끼리만 리소스를 공유하는 동일 출처 정책을 따릅니다. 이 정책은 스크립트가 다른 출처의 응답을 읽지 못하게 막을 뿐 요청이 나가는 것까지 모두 막지는 않으므로, CSRF는 CSRF 토큰 같은 방법으로 따로 막아야 합니다.

그래도 다른 출처의 리소스가 필요할 때가 있습니다. 이럴 때는 추가 HTTP 헤더로 권한을 주어, 한 출처에서 실행 중인 웹 애플리케이션이 다른 출처의 특정 리소스에 접근할 수 있게 합니다. 이 방식을 CORS(Cross-Origin Resource Sharing)라고 합니다.

웹 브라우저는 다른 출처의 리소스에 접근하기 전에 `OPTIONS` 메소드로 Preflight 요청을 보내, 실제 요청을 보내도 안전한지 먼저 확인합니다. 이때 `Origin` 헤더에는 요청을 보내는 출처를 담고, `Access-Control-Request-Method`와 `Access-Control-Request-Headers`에는 허용받아야 할 메소드와 헤더를 담습니다.

```http
OPTIONS https://siyul-park.github.io

Origin: http://localhost:3000
Access-Control-Request-Method: GET
Access-Control-Request-Headers: Content-type
```

서버는 허용하는 출처, 메소드, 헤더를 응답으로 알려 줍니다.

```http
OPTIONS https://siyul-park.github.io/ 200 OK

Access-Control-Allow-Origin: http://localhost:3000
Access-Control-Allow-Methods: GET
Access-Control-Allow-Headers: Content-type
```

그런데 어떤 요청은 Preflight 없이도 다른 출처에 바로 보낼 수 있습니다. 이런 요청을 단순 요청(Simple Request)이라고 합니다. 단순 요청이 되려면 `GET`, `HEAD`, `POST` 메소드만 써야 하고, 유저 에이전트가 자동으로 붙이는 헤더 말고는 `Accept`, `Accept-Language`, `Content-Language`, `Content-Type` 헤더와, 시작 위치가 있는 범위를 하나만 지정한 `Range` 헤더만 쓸 수 있습니다. `Content-Type`의 값도 `application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain` 중 하나여야 합니다. 다만 단순 요청이라도 스크립트가 응답을 읽으려면 서버가 `Access-Control-Allow-Origin` 헤더로 출처를 허용해야 합니다.

다른 출처와 리소스를 공유해야 하는데 요청이 어디서 올지 미리 알 수 없고 Preflight도 거치지 않게 하고 싶다면, 단순 요청을 쓰도록 API를 설계할 수 있습니다. 다만 단순 요청은 다른 사이트에서도 바로 보낼 수 있으므로, 쿠키로 인증하면서 상태를 바꾸는 API라면 CSRF를 함께 막아야 합니다.

단순 요청으로 부를 수 있는 API의 좋은 예는 제3자에게 접근 권한을 위임하는 표준 프로토콜인 [OAuth 2.0](https://datatracker.ietf.org/doc/html/rfc6749)입니다. 토큰을 받는 과정을 보면, 응답 본문의 `Content-Type`은 `application/json`이지만 요청 본문은 `application/x-www-form-urlencoded`를 쓰기 때문에 단순 요청의 조건을 만족합니다. 표준에 단순 요청을 염두에 두었다고 적혀 있지는 않지만, 덕분에 브라우저에서 실행되는 클라이언트도 `Authorization` 같은 헤더를 따로 붙이지 않는다면 Preflight 없이 토큰을 요청할 수 있습니다. 다만 이런 클라이언트는 비밀 값을 안전하게 보관할 수 없으므로, 아래 예시의 `client_secret`은 넣지 않아야 합니다.

```http
POST /token HTTP/1.1
Host: server.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token=tGzv3JOkF0XG5Qx2TlKWIA&client_id=s6BhdRkqt3&client_secret=7Fjfp0ZBr1KtDRbnfVdmIw
```

표준을 들여다보고 그 의도를 이해하면, 수많은 전문가가 어떤 문제를 고민하고 어떤 결론을 내렸는지 배울 수 있습니다. 새로운 명세를 설계할 때도 관련된 기존 표준을 참고하면, 문제의 해법과 이미 검증된 방법을 함께 얻게 되죠. 거인의 어깨 위에 올라서서 더 넓은 세상을 바라보세요. 바퀴를 다시 발명할 필요는 없습니다.

## 참고 문서
- [교차 출처 리소스 공유 (CORS)](https://developer.mozilla.org/ko/docs/Web/HTTP/CORS)
- [CORS는 왜 이렇게 우리를 힘들게 하는걸까?](https://evan-moon.github.io/2020/05/21/about-cors/#sopsame-origin-policy)
- [사이트 간 요청 위조](https://ko.m.wikipedia.org/wiki/%EC%82%AC%EC%9D%B4%ED%8A%B8_%EA%B0%84_%EC%9A%94%EC%B2%AD_%EC%9C%84%EC%A1%B0)
