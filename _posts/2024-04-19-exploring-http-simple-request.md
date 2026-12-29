---
title: "HTTP Simple Request 탐험하기"
date: 2024-04-19 12:00:00 +0900
categories: "network"
tags: ["network", "http", "oauth2"]
---

CSRF는 공격자가 사용자 몰래, 사용자가 원치 않는 요청을 특정 웹사이트에 보내 정보를 빼내는 공격입니다. 웹은 이를 막기 위해 기본적으로 같은 출처끼리만 리소스를 공유하도록 하는 동일 출처 정책을 따릅니다.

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

그런데 어떤 요청은 Preflight 없이도 다른 출처의 리소스에 바로 접근할 수 있습니다. 이런 요청을 단순 요청(Simple Request)이라고 합니다. 단순 요청이 되려면 `GET`, `HEAD`, `POST` 메소드만 써야 하고, 유저 에이전트가 자동으로 붙이는 헤더 말고는 `Accept`, `Accept-Language`, `Content-Language`, `Content-Type` 헤더만 쓸 수 있습니다. `Content-Type`의 값도 `application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain` 중 하나여야 합니다.

다른 출처와 리소스를 공유해야 하는데 요청이 어디서 올지 미리 알 수 없다면, 단순 요청을 쓰도록 API를 설계하면 됩니다.

제3자 인증 표준 프로토콜인 [OAuth 2.0](https://datatracker.ietf.org/doc/html/rfc6749)이 좋은 예입니다. OAuth 2.0은 여러 출처에서 오는 요청을 받아야 하기 때문에 단순 요청을 적극적으로 활용합니다. 토큰을 받는 과정을 보면, 응답 본문의 `Content-Type`은 `application/json`이지만 요청 본문은 `application/x-www-form-urlencoded`를 쓰기 때문에 단순 요청의 조건을 만족합니다.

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
- [사이트 간 요청 위조](https://ko.m.wikipedia.org/wiki/%25EC%2582%25AC%25EC%259D%25B4%25ED%258A%25B8_%25EA%25B0%2584_%25EC%259A%2594%25EC%25B2%25AD_%25EC%259C%2584%25EC%25A1%25B0)
