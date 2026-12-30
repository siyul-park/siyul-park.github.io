---
title: "DDD와 함께하는 서비스 가이드"
date: 2023-12-27 12:00:00 +0900
categories: "pattern"
tags: ["pattern", "ddd", "spring", "java"]
---

Spring Boot로 개발하다 보면 도메인마다 `Controller`, `Service`, `Repository`, `Entity`를 하나씩 두는 정형화된 패턴을 흔히 보게 됩니다. 그런데 도메인이 복잡해질수록 `Service`는 그 도메인의 모든 연산을 떠안은 거대한 클래스가 되고, `Entity`는 그 연산에 필요한 데이터를 전부 모아 둔 덩어리가 되기 쉽습니다.

```kotlin
@Controller
class AccountController {
    // ...
}

@Service
class AccountService {
    // 매우 방대한 크기
}

@Repository
class AccountRepository {
    // ...
}

@Entity
class Account {
    // 속성만 가짐
}
```

처음에는 손쉽게 적용할 수 있어 이 방식이 편합니다. 하지만 이렇게 클래스가 커지고 복잡도가 함께 올라가면, 도메인 로직을 늘어놓기만 할 뿐 그 본질을 파고들지는 못하게 됩니다.

그렇다면 서비스는 어떻게 구성해야 할까요? 힌트는 `@Service` 어노테이션의 정의에 있습니다.

> 이 어노테이션은 도메인 주도 설계(DDD)에서 정의한 "서비스"를 나타내며, 이는 모델 내에서 독립적으로 존재하면서도 상태를 캡슐화하지 않은 인터페이스로써의 연산을 의미합니다.  
> 뿐만 아니라, 이 어노테이션은 종종 "비즈니스 서비스 퍼사드" 또는 유사한 역할을 하는 클래스일 수 있다는 표시로 사용됩니다.  
> 이 어노테이션은 일종의 표준 스테레오타입이지만, 각 팀은 그 의미를 자체적으로 조정하고 필요에 맞게 활용할 수 있습니다.  
> [Service.java](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/stereotype/Service.java)


이 정의대로라면 서비스는 두 가지 역할을 할 수 있습니다. 하나는 도메인 주도 설계에서 말하는 `Service`이고, 다른 하나는 비즈니스 서비스 파사드입니다.

### 도메인 주도 설계와 서비스

도메인 연산 가운데에는 `Entity`나 `Value Object` 어디에도 어울리지 않는 연산이 있습니다. 이런 연산은 유비쿼터스 언어, 즉 개발자와 도메인 전문가를 비롯해 팀 전체가 함께 쓰는 공통 언어에서 주로 활동이나 행위로 표현됩니다. 이것을 억지로 `Entity`나 `Value Object`에 맡기면 모델의 정의가 왜곡되거나 의미 없는 객체가 늘어날 수 있습니다.

`Entity`나 `Value Object`에는 명사로 이름을 붙이지만, `Service`에는 동사로 표현되는 활동으로 이름을 붙일 수 있습니다. 이런 `Service`는 도메인 모델의 일부로서 추상적이면서도 분명한 정의를 가지고, 정해진 책임을 맡습니다.

잘 만든 `Service`의 연산은 `Entity`나 `Value Object`의 일부가 아닌, 독립적인 도메인 개념과 관련이 있습니다. 인터페이스는 도메인 모델의 언어로 정의해야 하고, `Service`는 상태를 가지지 않아야 합니다.

`Service`는 유비쿼터스 언어에 `Entity`나 `Value Object`로 표현되지 않는 분명한 행위가 있을 때만 만들어야 합니다. 그 연산을 처리하는 행위자는 단일한 책임을 가지고, 그 책임을 자연스럽고 분명하게 드러내는 이름을 가져야 합니다. `Service`나 `Manager` 같은 일반적인 이름은 피하고, 유비쿼터스 언어에 맞는 이름을 고르는 것이 좋습니다.

문제는 `Entity`나 `Value Object` 안의 연산으로 충분히 표현할 수 있는데도, 연산을 다듬는 일을 일찍 포기하고 절차적 프로그래밍으로 빠지는 경우가 많다는 점입니다. 특히 한 객체에 너무 많은 행위를 정의하면 결합도와 복잡도가 높아질 수 있습니다.

연산의 정의에 도메인 모델이 하나만 등장한다면, 그 도메인 모델의 연산으로 추가하는 것이 알맞습니다. 유비쿼터스 언어에서 그 행위가 도메인 모델과 따로 표현되는지 분명하지 않다면, 일단 해당 객체에 연산을 추가해 둡니다. 나중에 유비쿼터스 언어와 구현 사이에 어색한 부분이 있는지 살펴 언어를 고치고 `Service`로 추출하면 됩니다.

반면 여러 도메인 모델이 상호 작용하는 곳에서는 `Service`로 표현할 행위가 자주 발견됩니다. 대표적인 예가 `헥사고날 아키텍처`의 `Use Case`입니다. 상호 작용이 여러 서브 도메인이나 바운디드 컨텍스트에 걸쳐 있다면 응용 계층에, 같은 서브 도메인이나 바운디드 컨텍스트 안에 있다면 도메인 계층에 나타날 수 있습니다. 응용 계층에서는 `Controller`가 행위를 표현할 수도 있지만, 이때 `Controller`도 책임이 지나치게 커지지 않도록 주의해야 합니다.

다음 코드에서는 `Authenticator`가 인증이라는 행위를 맡고, 비밀번호가 맞는지 확인하는 연산은 `Account`가 가집니다.

```kotlin
@Service
class Authenticator(private val accountRepository: AccountRepository) {
    fun authenticate(username: String, password: String): Account {
        val account = accountRepository.findOneOrFail(where(Account::username).`is`(username))
        if (!account.isPasswordCorrect(password)) {
            throw AuthenticationException(username)
        }
        return account
    }
}

@Entity
class Account(/* ... */) {
    fun isPasswordCorrect(password: String): Boolean {
        // ... 비밀번호 일치 여부 확인 로직
    }

    // ...
}
```

### 비즈니스 서비스 파사드

비즈니스 서비스 파사드는 애플리케이션의 클라이언트와 내부 시스템 사이에서 인터페이스 역할을 하는 서비스입니다. 각 서비스 호출을 캡슐화하기 때문에, 클라이언트는 내부 시스템의 복잡한 사정을 몰라도 하나의 파사드만 거쳐 서비스를 쓸 수 있습니다.

파사드는 시스템 사이의 경계에서 쓰입니다. 다른 시스템의 복잡한 인터페이스를, 지금 개발하고 있는 하위 시스템이 다루기 편한 대안 인터페이스로 바꿔 줍니다. 여기서 말하는 다른 시스템은 제어하기 어려운 외부 시스템이거나 레거시 시스템일 가능성이 높습니다. 비즈니스 서비스 파사드는 인프라스트럭처 계층에서 자주 볼 수 있습니다.

다음 코드의 `Authenticator`는 `IdentityCenter`에서 토큰과 외부 계정을 받아 오는 과정을 감추고, 클라이언트에는 `Account`만 돌려줍니다.

```kotlin
@Service
class Authenticator(
    private val identityCenter: IdentityCenter,
    private val accountRepository: AccountRepository
) {
    fun authenticate(username: String, password: String): Account {
        val token = identityCenter.getToken(username, password)
        val externalAccount = identityCenter.getAccount(token)

        return accountRepository.findOneOrFail(where(Account::externalId).`is`(externalAccount.id))
    }
}
```

처음에 본 것처럼 도메인이 복잡해질수록 `Service`와 `Entity`가 거대해지는 문제를 풀려면, `Service`가 도메인 주도 설계의 원칙을 따라 유비쿼터스 언어를 바탕으로 도메인의 중요한 행위를 분명하게 표현해야 합니다. 여기에 비즈니스 서비스 파사드를 더해 애플리케이션의 복잡한 부분은 감추고 클라이언트가 쓰기 편한 인터페이스를 만들면, 시스템 사이의 상호 작용도 한결 수월해집니다.

이렇게 코드를 구성하면 가독성과 유지보수성이 높아지고, 도메인 전문가와도 원활하게 협업할 수 있습니다.

## 참고 자료

- [도메인 주도 설계, 에릭 에반스](https://product.kyobobook.co.kr/detail/S000001514402)

## 도움

- [ewlkkf](https://github.com/ewlkkf)
- [Seungwoo-Yu](https://github.com/Seungwoo-Yu)
- [5d-jh](https://github.com/5d-jh)
