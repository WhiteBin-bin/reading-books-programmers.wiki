<img width="600" height="516" alt="image" src="https://github.com/user-attachments/assets/548926a6-f65e-473c-9fd9-9e78034866aa" />

## 핵심 개념 정리

### 단위 테스트

단위 테스트는 단순히 코드가 잘 동작하는지 확인하는 보조 수단이 아니라, 코드를 안전하게 변경할 수 있게 해주는 중요한 기반이고 테스트가 잘 작성되어 있으면 기능을 수정하거나 리팩터링할 때 기존 기능이 깨졌는지 빠르게 확인할 수 있다.

하지만 테스트 코드가 지저분하면 오히려 문제가 되는데 테스트를 이해하기 어렵고 유지보수하기 힘들면 개발자는 테스트를 신뢰하지 않게 되고, 결국 테스트를 방치하거나 삭제하게 된다.

- 테스트 코드는 실제 코드만큼 중요하다.
- 깨끗한 테스트는 변경에 대한 자신감을 준다.
- 지저분한 테스트는 유지보수를 어렵게 만든다.
- 테스트도 읽기 쉽고 명확해야 한다.

### TDD 법칙 세 가지

#### 실패하는 테스트를 먼저 작성하라

TDD는 테스트 주도 개발을 의미하고, 기능 코드를 먼저 작성하는 것이 아니라 테스트를 먼저 작성하는 방식이다.

첫 번째 법칙은 실패하는 단위 테스트를 작성하기 전에는 실제 코드를 작성하지 않는 것이다.

예를 들어 사용자를 저장하는 기능을 만든다고 하면, 먼저 저장 기능이 동작해야 한다는 테스트를 작성한다.

```java
@Test
void saveUser() {
    UserRepository userRepository = new UserRepository();

    User user = new User("Kim");

    userRepository.save(user);

    User findUser = userRepository.findByName("Kim");

    assertEquals("Kim", findUser.getName());
}
```

처음에는 `save()`나 `findByName()`이 없을 수 있기 때문에 테스트는 실패하고 이 실패를 확인한 뒤에 테스트를 통과시키기 위한 실제 코드를 작성한다.

- 기능 구현 전에 기대 동작을 먼저 정한다.
- 테스트가 요구사항 역할을 한다.
- 실패하는 테스트를 통해 구현 방향이 명확해진다.

#### 컴파일은 되지만 실패하는 정도까지만 작성하라

두 번째 법칙은 테스트를 한 번에 많이 작성하지 않고, 실패할 만큼만 작성하는 것인데 즉, 테스트 코드가 컴파일은 되지만 아직 실제 코드가 없어서 실패하는 정도까지만 작성한다.

```java
@Test
void calculateTotalPrice() {
    Order order = new Order();

    order.addProduct(new Product("Book", 10000));
    order.addProduct(new Product("Pen", 2000));

    assertEquals(12000, order.getTotalPrice());
}
```

이 테스트는 주문의 총 금액을 계산해야 한다는 요구사항을 보여주고 이후 실제 코드는 이 테스트를 통과할 만큼만 작성한다.

- 테스트를 너무 크게 작성하지 않는다.
- 작은 단위로 실패를 확인한다.
- 구현해야 할 범위를 좁게 유지한다.

#### 현재 실패하는 테스트를 통과할 만큼만 실제 코드를 작성하라

세 번째 법칙은 테스트를 통과할 정도의 실제 코드만 작성하는 것이다.

처음부터 모든 기능을 완벽하게 만들려고 하면 코드가 복잡해질 수 있는데 작은 테스트를 만들고, 그 테스트를 통과시키고, 다시 리팩터링하는 과정을 반복하는 것이 중요하다.

```java
public int getTotalPrice() {
    int totalPrice = 0;

    for (Product product : products) {
        totalPrice += product.getPrice();
    }

    return totalPrice;
}
```

이 코드는 현재 테스트가 요구하는 총 금액 계산 기능만 수행한다.

- 필요한 만큼만 구현한다.
- 테스트와 실제 코드를 짧은 주기로 반복한다.
- 불필요한 기능을 미리 만들지 않는다.

### 테스트를 깨끗하게 유지하기

#### 테스트 코드도 유지보수 대상이다

테스트 코드를 임시 코드처럼 작성하면 시간이 지날수록 문제가 커진다.

기능이 많아질수록 테스트도 함께 늘어나는데, 테스트 코드가 중복되고 복잡하면 작은 변경에도 많은 테스트를 고쳐야 하며 결국 테스트를 수정하는 비용이 커지고, 개발자는 테스트 실행을 부담스러워하게 된다.

```java
@Test
void userTest() {
    User user = new User();
    user.setName("Kim");
    user.setAge(20);
    user.setEmail("kim@test.com");

    assertEquals("Kim", user.getName());
    assertEquals(20, user.getAge());
    assertEquals("kim@test.com", user.getEmail());
}
```

이 테스트는 동작은 확인할 수 있지만, 무엇을 검증하려는 테스트인지 한눈에 들어오지 않아서 여러 개념을 한 테스트에 넣으면 실패했을 때 원인을 파악하기 어렵다.

- 테스트도 읽기 쉬워야 한다.
- 테스트가 복잡하면 실패 원인을 찾기 어렵다.
- 테스트 코드의 중복도 줄여야 한다.
- 테스트는 계속 관리해야 하는 코드다.

#### 지저분한 테스트는 없는 것보다 나쁠 수 있다

테스트가 많다고 항상 좋은 것은 아니다.

테스트가 실제 코드 구조에 과하게 의존하거나, 중복이 많거나, 의도가 불분명하면 변경할 때마다 테스트가 깨지고 이런 테스트는 개발 속도를 높이기보다 오히려 발목을 잡는다.

```java
@Test
void orderTest() {
    Order order = new Order();
    order.setStatus("READY");
    order.setPrice(10000);
    order.setDiscountPrice(1000);
    order.setDeliveryFee(3000);

    assertEquals(12000, order.calculatePaymentPrice());
}
```

이 테스트는 계산 결과를 확인하기는 하지만, 어떤 조건에서 어떤 값을 검증하는지 명확하지 않아서 나중에 할인 정책이나 배송비 정책이 바뀌면 테스트 의미를 다시 해석해야 한다.

좋은 테스트는 실패했을 때 무엇이 문제인지 바로 알 수 있어야 한다.

### 깨끗한 테스트

#### 깨끗한 테스트의 핵심은 가독성이다

깨끗한 테스트에서 가장 중요한 것은 가독성이다.

테스트 코드는 실제 코드보다 더 직접적으로 의도를 드러내야 한다.

```java
@Test
void 주문_금액은_상품_가격의_합으로_계산된다() {
    Order order = new Order();
    order.addProduct(new Product("Book", 10000));
    order.addProduct(new Product("Pen", 2000));

    int totalPrice = order.getTotalPrice();

    assertEquals(12000, totalPrice);
}
```

이 테스트는 이름만 봐도 무엇을 검증하는지 알 수 있고 또한 준비, 실행, 검증 흐름이 분리되어 있어서 읽기 쉽다.

- 테스트 이름은 의도를 드러내야 한다.
- 준비, 실행, 검증 흐름이 보여야 한다.
- 불필요한 구현 세부사항은 숨기는 것이 좋다.
- 테스트는 설명 문서처럼 읽혀야 한다.

#### BUILD-OPERATE-CHECK 패턴

테스트는 보통 세 단계로 나눌 수 있다.

| 단계 | 의미 |
|------|------|
| BUILD | 테스트에 필요한 객체와 데이터를 준비 |
| OPERATE | 실제로 검증할 동작을 실행 |
| CHECK | 실행 결과가 기대와 같은지 확인 |

예를 들어 주문 총액 계산 테스트는 다음처럼 나눌 수 있다.

```java
@Test
void 주문_총액을_계산한다() {
    // BUILD
    Order order = new Order();
    order.addProduct(new Product("Book", 10000));
    order.addProduct(new Product("Pen", 2000));

    // OPERATE
    int totalPrice = order.getTotalPrice();

    // CHECK
    assertEquals(12000, totalPrice);
}
```

이렇게 작성하면 테스트의 흐름이 명확해진다.

- 어떤 데이터를 준비했는지 알 수 있다.
- 어떤 동작을 실행했는지 알 수 있다.
- 어떤 결과를 기대하는지 알 수 있다.

### 도메인에 특화된 테스트 언어

#### 테스트도 읽기 쉬운 표현을 가져야 한다

테스트 코드에서 반복되는 준비 코드가 많으면 테스트의 핵심이 묻힐 수 있다.

이럴 때는 테스트에 필요한 객체를 쉽게 만들 수 있는 도우미 메서드나 빌더를 만들어서 테스트를 더 읽기 쉽게 만들 수 있다.

```java
private Order orderWithProducts(Product... products) {
    Order order = new Order();

    for (Product product : products) {
        order.addProduct(product);
    }

    return order;
}
```

이 메서드를 사용하면 테스트가 더 간결해진다.

```java
@Test
void 주문_총액을_계산한다() {
    Order order = orderWithProducts(
        new Product("Book", 10000),
        new Product("Pen", 2000)
    );

    int totalPrice = order.getTotalPrice();

    assertEquals(12000, totalPrice);
}
```

이렇게 하면 테스트에서 중요한 것은 상품을 가진 주문을 만들고 총액을 검증하는 것이라는 점이 더 잘 드러난다.

- 반복되는 준비 코드를 줄일 수 있다.
- 테스트의 핵심 의도가 잘 보인다.
- 테스트 코드가 도메인 문장처럼 읽힌다.

### 이중 표준

#### 테스트 코드는 실제 코드와 목적이 다르다

테스트 코드도 깨끗해야 하지만, 실제 운영 코드와 완전히 같은 기준을 적용해야 한다는 뜻은 아니다.

운영 코드는 성능, 보안, 확장성, 장애 상황까지 고려해야 하는 반면 테스트 코드는 읽기 쉬움과 검증 의도가 더 중요하다.

예를 들어 테스트에서는 객체 생성을 조금 더 단순하게 표현할 수 있다.

```java
@Test
void 사용자는_이름을_가진다() {
    User user = new User("Kim", 20, "kim@test.com");

    assertEquals("Kim", user.getName());
}
```

운영 코드에서는 생성 규칙이나 검증 로직을 더 엄격하게 다룰 수 있지만, 테스트에서는 검증하려는 핵심이 잘 드러나는 것이 중요하다.

- 테스트 코드는 가독성을 우선할 수 있다.
- 운영 코드와 테스트 코드의 목적은 다르다.
- 테스트에서는 표현력을 높이기 위한 도우미 코드를 사용할 수 있다.
- 다만 테스트도 지저분하게 방치하면 안 된다.

### 테스트당 assert 하나

#### 하나의 테스트는 하나의 개념을 검증하는 것이 좋다

한 테스트에 여러 개의 검증이 들어가면 실패했을 때 어떤 개념이 깨졌는지 파악하기 어려울 수 있다.

```java
@Test
void userTest() {
    User user = new User("Kim", 20);

    assertEquals("Kim", user.getName());
    assertEquals(20, user.getAge());
}
```

이 테스트는 이름과 나이를 함께 검증하고 둘 다 사용자 생성과 관련된 값이지만, 테스트의 의도를 더 명확히 하려면 분리할 수도 있다.

```java
@Test
void 사용자는_이름을_가진다() {
    User user = new User("Kim", 20);

    assertEquals("Kim", user.getName());
}

@Test
void 사용자는_나이를_가진다() {
    User user = new User("Kim", 20);

    assertEquals(20, user.getAge());
}
```

하지만 무조건 assert를 하나만 써야 한다는 의미는 아니며 중요한 것은 하나의 테스트가 하나의 개념만 검증하도록 만드는 것이다.

- 테스트 하나는 하나의 이유로 실패하는 것이 좋다.
- assert 개수보다 테스트의 개념 분리가 더 중요하다.
- 여러 assert가 있어도 같은 개념을 검증한다면 괜찮을 수 있다.

### 테스트당 개념 하나

#### 여러 개념을 한 테스트에 섞지 마라

테스트에서 가장 중요한 기준은 하나의 테스트가 하나의 개념을 검증하는 것이다.

```java
@Test
void orderTest() {
    Order order = new Order();

    order.addProduct(new Product("Book", 10000));
    assertEquals(10000, order.getTotalPrice());

    order.applyCoupon(new Coupon(1000));
    assertEquals(9000, order.getPaymentPrice());

    order.cancel();
    assertTrue(order.isCanceled());
}
```

이 테스트는 상품 추가, 쿠폰 적용, 주문 취소를 모두 검증하는데 이렇게 되면 테스트가 실패했을 때 어떤 기능이 문제인지 바로 알기 어렵다.

다음처럼 개념별로 나누는 것이 더 좋다.

```java
@Test
void 상품을_추가하면_주문_총액에_반영된다() {
    Order order = new Order();

    order.addProduct(new Product("Book", 10000));

    assertEquals(10000, order.getTotalPrice());
}

@Test
void 쿠폰을_적용하면_결제_금액이_할인된다() {
    Order order = orderWithProducts(new Product("Book", 10000));

    order.applyCoupon(new Coupon(1000));

    assertEquals(9000, order.getPaymentPrice());
}

@Test
void 주문을_취소할_수_있다() {
    Order order = orderWithProducts(new Product("Book", 10000));

    order.cancel();

    assertTrue(order.isCanceled());
}
```

이렇게 나누면 각 테스트의 목적이 명확해지고 실패 원인도 쉽게 찾을 수 있다.

### F.I.R.S.T 원칙

#### Fast: 테스트는 빨라야 한다

테스트는 자주 실행해야 의미가 있는데 이유는 테스트가 느리면 개발자는 테스트 실행을 미루게 되고, 결국 피드백이 늦어진다.

단위 테스트는 빠르게 실행되어야 한다.

- 외부 네트워크 호출을 피한다.
- 데이터베이스 의존을 줄인다.
- 무거운 환경 설정을 최소화한다.

```java
@Test
void 할인_금액을_계산한다() {
    DiscountPolicy discountPolicy = new DiscountPolicy();

    int discountPrice = discountPolicy.discount(10000);

    assertEquals(1000, discountPrice);
}
```

이런 테스트는 외부 환경 없이 빠르게 실행된다.

#### Independent: 테스트는 서로 독립적이어야 한다

테스트는 실행 순서에 의존하면 안 된다.

어떤 테스트가 먼저 실행되어야 다른 테스트가 통과하는 구조라면, 테스트 결과를 믿기 어렵다.

```java
@Test
void 사용자_저장() {
    userRepository.save(new User("Kim"));
}

@Test
void 사용자_조회() {
    User user = userRepository.findByName("Kim");

    assertEquals("Kim", user.getName());
}
```

이 테스트는 저장 테스트가 먼저 실행된다는 가정이 들어가면 위험하기 때문에 조회 테스트는 스스로 필요한 데이터를 준비해야 한다.

```java
@Test
void 사용자_조회() {
    userRepository.save(new User("Kim"));

    User user = userRepository.findByName("Kim");

    assertEquals("Kim", user.getName());
}
```

- 테스트는 단독으로 실행되어도 통과해야 한다.
- 테스트 순서에 의존하지 않아야 한다.
- 공유 상태를 최소화해야 한다.

#### Repeatable: 테스트는 반복 가능해야 한다

테스트는 어떤 환경에서도 같은 결과가 나와야 한다.

내 컴퓨터에서는 통과하지만 다른 사람 컴퓨터나 CI 서버에서는 실패한다면 좋은 테스트가 아니다.

```java
@Test
void 오늘_가입한_사용자를_확인한다() {
    User user = new User("Kim", LocalDate.now());

    assertTrue(user.isJoinedToday());
}
```

이 테스트는 현재 날짜에 의존해서 날짜나 시간에 의존하는 테스트는 실행 시점에 따라 결과가 달라질 수 있다.

더 좋은 방식은 시간을 외부에서 주입하는 것이다.

```java
@Test
void 오늘_가입한_사용자를_확인한다() {
    LocalDate today = LocalDate.of(2026, 5, 19);
    User user = new User("Kim", today);

    assertTrue(user.isJoinedAt(today));
}
```

- 시간, 랜덤값, 외부 환경에 의존하지 않는 것이 좋다.
- 같은 테스트는 언제 실행해도 같은 결과가 나와야 한다.
- 테스트 환경을 명확하게 통제해야 한다.

#### Self-Validating: 테스트는 스스로 결과를 판단해야 한다

테스트는 사람이 로그를 보고 성공 여부를 판단하는 방식이면 안 된다.

```java
@Test
void totalPriceTest() {
    Order order = orderWithProducts(new Product("Book", 10000));

    System.out.println(order.getTotalPrice());
}
```

이 테스트는 출력된 값을 사람이 직접 확인해야 한다.  
좋은 테스트는 `assert`를 통해 성공과 실패를 자동으로 판단해야 한다.

```java
@Test
void 주문_총액을_계산한다() {
    Order order = orderWithProducts(new Product("Book", 10000));

    int totalPrice = order.getTotalPrice();

    assertEquals(10000, totalPrice);
}
```

- 테스트 결과는 성공 또는 실패로 명확해야 한다.
- 사람이 직접 확인하지 않아도 되어야 한다.
- 자동화된 검증이 가능해야 한다.

#### Timely: 테스트는 적시에 작성해야 한다

테스트는 실제 코드를 다 작성한 뒤에 억지로 붙이는 것이 아니라, 필요한 시점에 작성해야 한다.

기능 구현 이후에 테스트를 작성하면 이미 테스트하기 어려운 구조가 되어 있을 수 있지만 반대로 테스트를 먼저 작성하거나 구현 중에 함께 작성하면, 자연스럽게 테스트 가능한 구조를 만들 수 있다.

- 테스트는 너무 늦게 작성하면 효과가 줄어든다.
- 테스트 가능한 코드는 보통 설계도 더 깔끔하다.
- 기능 구현과 테스트 작성을 함께 생각해야 한다.

### 단위 테스트 작성 기준 정리

| 상황 | 좋은 방식 |
|------|----------|
| 기능 구현 전 | 실패하는 테스트를 먼저 작성 |
| 테스트 코드 관리 | 실제 코드처럼 깨끗하게 유지 |
| 테스트 가독성 | 준비, 실행, 검증 흐름이 보이게 작성 |
| 반복되는 준비 코드 | 도우미 메서드나 테스트 빌더로 정리 |
| 한 테스트의 범위 | 하나의 개념만 검증 |
| 테스트 속도 | 빠르게 실행되도록 외부 의존 최소화 |
| 테스트 독립성 | 테스트 간 실행 순서나 공유 상태에 의존하지 않기 |
| 테스트 결과 | assert로 자동 검증 |
| 테스트 작성 시점 | 기능 구현과 함께 적시에 작성 |

핵심은 테스트를 단순한 확인용 코드로 보는 것이 아니라, 변경에 강한 코드를 만들기 위한 설계 도구로 보는 것이다.

## 개인적인 해석 및 인사이트

이전에는 테스트를 기능이 잘 되는지 확인하는 부가적인 코드 정도로 생각했는데, 9장에서는 테스트가 리팩터링과 유지보수의 안전장치라는 점을 강조하고 있어서 인상 깊었다.

특히 테스트 코드가 지저분하면 오히려 없는 것보다 나쁠 수 있다는 부분이 중요하게 느껴졌다. 테스트가 많아도 의도가 불분명하고 중복이 많으면 기능을 수정할 때마다 테스트를 고치는 비용이 커지고, 결국 개발자가 테스트를 신뢰하지 않게 될 수 있기 때문이다. 그래서 테스트도 실제 코드처럼 이름, 구조, 중복 제거, 가독성을 신경 써야 한다고 느꼈다.

또한 하나의 테스트에서 하나의 개념만 검증해야 한다는 점이 기억에 남았는데, 이는 `assert` 개수의 문제가 아니라 테스트 실패 시 어떤 기능이 깨졌는지 바로 알 수 있어야 한다는 의미로 이해했고, `F.I.R.S.T` 원칙을 통해 좋은 테스트는 빠르고 독립적이며 반복 가능해야 한다는 기준도 정리할 수 있었으며, 결국 깨끗한 테스트는 테스트 커버리지를 높이는 것을 넘어 코드를 계속 개선할 수 있게 해주는 기반이라고 생각했다.
