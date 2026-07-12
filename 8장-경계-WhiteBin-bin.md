<img width="730" height="602" alt="image" src="https://github.com/user-attachments/assets/09e2d971-3471-4dd1-8a9c-d53c60f8c61f" />

## 핵심 개념 정리

### 경계

8장의 핵심은 외부 코드나 라이브러리, 패키지, API를 사용할 때 우리 코드와 외부 코드 사이의 경계를 명확하게 관리해야 한다는 것이다.

실제 개발에서는 모든 코드를 직접 작성하지 않고 Java에서 제공하는 컬렉션, 외부 라이브러리, 오픈 API, 프레임워크 등을 자주 사용한다.  
하지만 외부 코드를 그대로 내부 로직 곳곳에 퍼뜨리면, 나중에 외부 코드가 변경되거나 사용 방식이 바뀌었을 때 수정 범위가 커진다.

- 외부 코드는 우리 코드가 아니다.
- 외부 코드는 언제든 변경될 수 있다.
- 외부 코드를 사용할 때는 우리 코드와의 경계를 분리해야 한다.

### 외부 코드 사용하기

#### 외부 코드는 제공자와 사용자 입장이 다르다

외부 라이브러리나 API는 많은 사용자가 다양한 방식으로 사용할 수 있도록 만들어서 기능이 많고, 사용 가능한 메서드도 다양하다.

예를 들어 `Map`은 데이터를 저장하고 조회하는 데 편리하지만, 너무 많은 기능을 외부에 그대로 노출하면 문제가 생길 수 있다.

```java
Map<String, User> users = new HashMap<>();

users.put("1", new User("Kim"));
users.clear();
```

이 코드에서 `clear()`를 호출하면 모든 사용자 정보가 삭제되는데 만약 특정 클래스에서 사용자 목록을 관리하려고 만든 `Map`인데, 외부에서 마음대로 `clear()`를 호출할 수 있다면 위험하다.

- 외부 코드의 모든 기능이 우리 코드에 필요한 것은 아니다.
- 필요 이상의 기능이 노출되면 오용될 수 있다.
- 외부 코드 사용 방식을 제한할 필요가 있다.

#### 외부 코드를 감싸서 사용하라

외부 코드를 직접 노출하기보다, 필요한 기능만 제공하는 클래스로 감싸는 것이 좋다.

```java
public class UserRepository {
    private Map<String, User> users = new HashMap<>();

    public void save(String id, User user) {
        users.put(id, user);
    }

    public User findById(String id) {
        return users.get(id);
    }
}
```

이렇게 하면 `Map`의 모든 기능을 외부에 노출하지 않고, 사용자 저장과 조회라는 필요한 기능만 제공할 수 있다.

- 외부 코드의 사용 범위를 제한할 수 있다.
- 내부 구현이 바뀌어도 외부 코드에 영향이 적다.
- 코드의 의도가 더 명확해진다.

### 경계 인터페이스를 숨겨라

#### 외부 타입을 여기저기 퍼뜨리지 마라

외부 라이브러리의 타입을 서비스나 비즈니스 로직 곳곳에서 직접 사용하면, 나중에 라이브러리를 교체하거나 사용 방식이 바뀔 때 많은 코드를 수정해야 한다.

```java
public class OrderService {
    private ExternalPaymentClient paymentClient;

    public void order(OrderRequest request) {
        paymentClient.pay(request.getAmount());
    }
}
```

이 코드에서는 `ExternalPaymentClient`라는 외부 결제 라이브러리 타입이 서비스 코드에 직접 들어와 있고 이렇게 되면 결제 라이브러리를 바꿀 때 `OrderService`도 함께 수정될 가능성이 커진다.

#### 우리 코드에 맞는 인터페이스를 만들자

외부 라이브러리를 직접 사용하는 대신, 우리 시스템에서 필요한 기능만 인터페이스로 정의할 수 있다.

```java
public interface PaymentClient {
    void pay(int amount);
}
```

그리고 외부 라이브러리는 구현체 내부에서만 사용한다.

```java
public class ExternalPaymentClientAdapter implements PaymentClient {
    private ExternalPaymentClient externalPaymentClient;

    public ExternalPaymentClientAdapter(ExternalPaymentClient externalPaymentClient) {
        this.externalPaymentClient = externalPaymentClient;
    }

    @Override
    public void pay(int amount) {
        externalPaymentClient.pay(amount);
    }
}
```

서비스 코드는 외부 라이브러리를 직접 알 필요 없이, 우리 코드에서 정의한 인터페이스에만 의존한다.

```java
public class OrderService {
    private PaymentClient paymentClient;

    public OrderService(PaymentClient paymentClient) {
        this.paymentClient = paymentClient;
    }

    public void order(OrderRequest request) {
        paymentClient.pay(request.getAmount());
    }
}
```

이렇게 하면 외부 라이브러리가 변경되어도 수정 범위를 어댑터 클래스로 제한할 수 있다.

- 비즈니스 로직이 외부 라이브러리에 직접 의존하지 않는다.
- 외부 코드 변경의 영향을 줄일 수 있다.
- 테스트하기 쉬운 구조가 된다.

### 경계 살피고 익히기

#### 외부 라이브러리는 바로 운영 코드에 넣지 마라

처음 사용하는 외부 라이브러리나 API는 사용법을 정확히 알기 어려운데 문서만 보고 바로 비즈니스 로직에 넣으면 예상과 다르게 동작하거나, 나중에 사용 방식이 틀렸다는 것을 알게 될 수 있다.

따라서 먼저 작은 테스트 코드를 작성해서 라이브러리의 동작을 확인하는 것이 좋다.

```java
@Test
void mapTest() {
    Map<String, String> map = new HashMap<>();

    map.put("name", "Kim");

    assertEquals("Kim", map.get("name"));
}
```

이런 식으로 작은 테스트를 작성하면 라이브러리가 어떻게 동작하는지 직접 확인할 수 있다.

- 외부 코드의 사용법을 빠르게 익힐 수 있다.
- 예상과 실제 동작이 같은지 확인할 수 있다.
- 운영 코드에 넣기 전에 위험을 줄일 수 있다.

### 학습 테스트

#### 학습 테스트는 라이브러리를 배우기 위한 테스트다

학습 테스트는 우리가 만든 기능을 검증하기 위한 테스트가 아니라, 외부 라이브러리나 API의 사용법을 익히기 위해 작성하는 테스트다.

예를 들어 JSON 라이브러리를 처음 사용한다면, 바로 서비스 코드에 넣기 전에 간단한 변환 테스트를 작성할 수 있다.

```java
@Test
void jsonConvertTest() throws Exception {
    ObjectMapper objectMapper = new ObjectMapper();

    User user = new User("Kim", 20);

    String json = objectMapper.writeValueAsString(user);

    assertTrue(json.contains("Kim"));
}
```

이 테스트를 통해 `ObjectMapper`가 객체를 JSON 문자열로 어떻게 변환하는지 확인할 수 있다.

#### 학습 테스트의 장점

학습 테스트는 단순히 공부용 코드로 끝나지 않고 나중에 라이브러리 버전을 올릴 때도 기존 동작이 유지되는지 확인하는 역할을 할 수 있다.

- 외부 라이브러리 사용법을 익힐 수 있다.
- 라이브러리 변경 시 기존 동작을 검증할 수 있다.
- 문서보다 실제 코드 기반으로 이해할 수 있다.
- 팀원들과 사용 방식을 공유하기 쉽다.

### 아직 존재하지 않는 코드를 사용하기

#### 구현되지 않은 기능도 경계를 기준으로 설계할 수 있다

개발을 하다 보면 아직 구현되지 않은 API나 모듈을 먼저 사용해야 하는 경우가 있고 예를 들어 결제 API가 아직 완성되지 않았지만, 주문 기능 개발은 먼저 진행해야 할 수 있다.

이때 외부 API가 완성될 때까지 기다리는 것이 아니라, 우리 코드에서 필요한 인터페이스를 먼저 정의할 수 있다.

```java
public interface PaymentGateway {
    void requestPayment(int amount);
}
```

주문 서비스는 이 인터페이스에만 의존한다.

```java
public class OrderService {
    private PaymentGateway paymentGateway;

    public OrderService(PaymentGateway paymentGateway) {
        this.paymentGateway = paymentGateway;
    }

    public void order(OrderRequest request) {
        paymentGateway.requestPayment(request.getAmount());
    }
}
```

이렇게 하면 실제 결제 API가 아직 없어도 주문 로직을 먼저 구현하고 테스트할 수 있다.

#### 가짜 구현체로 테스트하기

```java
public class FakePaymentGateway implements PaymentGateway {
    @Override
    public void requestPayment(int amount) {
        System.out.println("가짜 결제 요청: " + amount);
    }
}
```

아직 실제 외부 시스템이 없어도 가짜 구현체를 사용하면 내부 로직을 검증할 수 있다.

- 외부 시스템 완성을 기다리지 않아도 된다.
- 우리 코드의 흐름을 먼저 설계할 수 있다.
- 테스트 가능한 구조를 만들 수 있다.
- 실제 API가 완성되면 구현체만 교체하면 된다.

### 깨끗한 경계

#### 경계가 깨끗해야 변경에 강하다

외부 코드는 우리 통제 밖에 있어서 라이브러리 버전이 바뀔 수도 있고, API 응답 형식이 바뀔 수도 있으며, 사용하던 기능이 deprecated 될 수도 있다.

만약 외부 코드가 내부 로직 곳곳에 퍼져 있다면 변경이 발생했을 때 수정해야 할 부분이 많아진다.

```java
public class UserService {
    private ExternalApiClient externalApiClient;

    public UserInfo getUserInfo(String userId) {
        ExternalUserResponse response = externalApiClient.getUser(userId);
        return new UserInfo(response.getName(), response.getAge());
    }
}
```

이 코드에서는 외부 API 응답 객체인 `ExternalUserResponse`가 서비스 코드에 직접 사용되고 있고 외부 API 응답 구조가 바뀌면 서비스 코드도 영향을 받는다.

#### 변환 계층을 두자

외부 응답을 내부 DTO나 도메인 객체로 변환하는 계층을 두면 외부 변경의 영향을 줄일 수 있다.

```java
public class UserApiAdapter {
    private ExternalApiClient externalApiClient;

    public UserInfo getUserInfo(String userId) {
        ExternalUserResponse response = externalApiClient.getUser(userId);

        return new UserInfo(
            response.getName(),
            response.getAge()
        );
    }
}
```

서비스는 외부 응답 객체를 직접 알 필요 없이 내부 객체만 사용한다.

```java
public class UserService {
    private UserApiAdapter userApiAdapter;

    public UserInfo getUserInfo(String userId) {
        return userApiAdapter.getUserInfo(userId);
    }
}
```

이렇게 하면 외부 API 변경이 발생해도 주로 `UserApiAdapter`만 수정하면 된다.

- 외부 코드와 내부 코드를 분리한다.
- 외부 변경의 영향 범위를 줄인다.
- 내부 로직은 우리 도메인에 집중할 수 있다.
- 유지보수성이 좋아진다.

### 경계 관리 기준 정리

| 상황 | 좋은 방식 |
|------|----------|
| 외부 라이브러리 사용 | 직접 퍼뜨리지 않고 감싸서 사용 |
| 외부 타입 노출 | 내부 코드에 외부 타입이 퍼지지 않게 제한 |
| 처음 쓰는 라이브러리 | 학습 테스트로 동작 확인 |
| 아직 없는 API | 인터페이스를 먼저 정의하고 가짜 구현체 사용 |
| 외부 API 응답 | 내부 DTO나 도메인 객체로 변환 |
| 변경 가능성 높은 코드 | 어댑터나 래퍼 클래스로 격리 |

핵심은 외부 코드를 사용하지 말라는 것이 아니라, 외부 코드가 우리 코드 전체를 흔들지 못하도록 경계를 명확하게 만드는 것이다.

## 개인적인 해석 및 인사이트

이 장을 읽으면서 가장 크게 느낀 점은 외부 라이브러리나 API를 사용하는 것도 단순히 가져다 쓰는 문제가 아니라, 변경 가능성을 고려한 설계의 문제라는 것이었는데 이전에는 외부 라이브러리가 제공하는 객체나 메서드를 서비스 코드에서 바로 사용해도 된다고 생각했지만, 이렇게 하면 나중에 라이브러리 사용 방식이 바뀌거나 API 응답 구조가 바뀌었을 때 수정 범위가 너무 커질 수 있다는 점이 인상 깊었다.

특히 외부 코드를 감싸서 사용하라는 내용이 중요하게 느껴졌다.
특히 `Map`이나 외부 API 클라이언트처럼 편리한 도구라도 그대로 노출하면 필요 이상의 기능이 열리고, 내부 코드가 외부 구현에 강하게 묶일 수 있고 반대로 우리 코드에 필요한 기능만 인터페이스나 어댑터로 분리하면, 비즈니스 로직은 외부 기술보다 핵심 흐름에 집중할 수 있다고 느꼈다.

또한 테스트는 내가 만든 코드만 검증하는 용도라고만 생각했는데, 외부 라이브러리의 사용법을 익히고 버전 변경 시 기존 동작을 확인하는 용도로도 사용할 수 있다는 점이 새로웠다. 실제 프로젝트에서도 새로운 라이브러리나 API를 바로 서비스 코드에 붙이기보다, 작은 테스트를 통해 동작을 먼저 확인하면 훨씬 안정적으로 개발할 수 있을 것 같다.
