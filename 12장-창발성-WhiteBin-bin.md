<img width="560" height="438" alt="image" src="https://github.com/user-attachments/assets/0131bafb-6e6f-402c-9157-d135260d3fee" />

## 핵심 개념 정리

### 창발성

창발성은 단순한 규칙들이 모여 전체적으로 좋은 설계가 자연스럽게 나타나는 것을 의미하고 좋은 설계는 거창한 아키텍처 문서 하나로 완성되는 것이 아니라, 테스트를 통과시키고, 중복을 제거하고, 의도를 분명하게 표현하고, 불필요한 구조를 줄이는 과정에서 만들어진다.

- 창발성은 단순한 원칙들이 모여 좋은 설계가 드러나는 것을 말한다.
- 처음부터 완벽한 구조를 만들려고 하기보다 코드를 계속 개선해야 한다.
- 테스트, 중복 제거, 표현력, 단순함이 좋은 설계를 만든다.
- 좋은 설계는 한 번에 완성되는 것이 아니라 리팩터링 과정에서 점점 나타난다.

### 단순한 설계 규칙

#### 좋은 설계는 몇 가지 기준으로 판단할 수 있다

가장 먼저 모든 테스트를 통과해야 하고, 그 다음 중복을 없애야 하며, 코드가 개발자의 의도를 잘 표현해야 한다. 마지막으로 클래스와 메서드 수는 필요 이상으로 늘리지 않아야 한다.

이 규칙들은 서로 연결되어 있는데 테스트가 있으면 코드를 안전하게 바꿀 수 있고, 안전하게 바꿀 수 있으면 중복을 제거하기 쉬워진다. 

중복을 제거하다 보면 책임이 분리되고, 책임이 분리되면 코드의 의도가 더 잘 드러난다.

- 모든 테스트를 실행하고 통과시켜야 한다.
- 중복을 제거해야 한다.
- 코드가 작성자의 의도를 표현해야 한다.
- 클래스와 메서드 수를 불필요하게 늘리지 않아야 한다.
- 이 규칙들은 순서대로 적용할수록 효과가 크다.

### 모든 테스트를 실행하라

#### 테스트 가능한 시스템이 좋은 설계의 출발점이다

좋은 설계의 첫 번째 기준은 시스템이 의도한 대로 동작한다는 것을 확인할 수 있어야 한다는 점인데 아무리 구조가 멋져 보여도 테스트할 수 없거나 실제로 동작하지 않는다면 좋은 설계라고 보기 어려우며 테스트는 단순히 버그를 잡는 도구가 아니라, 설계를 개선할 수 있게 해주는 안전장치다.

```java
public class PointService {
    private final PointRepository pointRepository;

    public PointService(PointRepository pointRepository) {
        this.pointRepository = pointRepository;
    }

    public void addPoint(Long userId, int amount) {
        Point point = pointRepository.findByUserId(userId);
        point.add(amount);
        pointRepository.save(point);
    }
}
```

이 코드는 `PointRepository`를 직접 생성하지 않고 외부에서 주입받기 때문에 테스트하기 쉽다.

```java
class FakePointRepository implements PointRepository {
    private final Map<Long, Point> store = new HashMap<>();

    @Override
    public Point findByUserId(Long userId) {
        return store.get(userId);
    }

    @Override
    public void save(Point point) {
        store.put(point.getUserId(), point);
    }
}
```

```java
@Test
void 포인트를_추가한다() {
    FakePointRepository repository = new FakePointRepository();
    repository.save(new Point(1L, 1000));

    PointService pointService = new PointService(repository);

    pointService.addPoint(1L, 500);

    assertEquals(1500, repository.findByUserId(1L).getAmount());
}
```

테스트가 가능하려면 클래스가 너무 많은 일을 하면 안 되고, 외부 환경에 강하게 묶여 있어도 안 된다. 

결국 테스트를 작성하려는 노력은 자연스럽게 낮은 결합도와 높은 응집도를 가진 구조로 이어진다.

- 테스트 가능한 코드는 좋은 설계의 기본이다.
- 테스트를 만들기 어려운 코드는 책임이 너무 많거나 결합도가 높을 가능성이 크다.
- 테스트는 리팩터링을 안전하게 해주는 장치다.
- 모든 테스트를 통과하는 상태를 유지해야 코드를 과감하게 개선할 수 있다.

### 테스트는 설계를 개선한다

#### 테스트하기 쉬운 코드는 결합도가 낮다

테스트를 작성하려고 하면 코드의 문제점이 잘 드러난다.

예를 들어 서비스 코드가 직접 DB 연결 객체를 만들거나, 외부 API를 직접 호출하거나, 현재 시간을 직접 가져오면 테스트하기 어려워진다. 이런 코드는 실제 환경이 없으면 검증하기 어렵고, 테스트 실행 속도도 느려진다.

```java
public class OrderService {
    public void order(Long userId, int price) {
        OrderRepository orderRepository = new MySqlOrderRepository();
        PaymentClient paymentClient = new KakaoPaymentClient();

        Order order = new Order(userId, price);
        orderRepository.save(order);
        paymentClient.pay(price);
    }
}
```

이 코드는 주문 생성, 저장소 선택, 결제 클라이언트 선택, 결제 실행이 모두 섞여 있었고 테스트하려면 실제 저장소나 결제 시스템이 필요해질 수 있다.

더 좋은 구조는 필요한 객체를 외부에서 주입받는 것이다.

```java
public class OrderService {
    private final OrderRepository orderRepository;
    private final PaymentClient paymentClient;

    public OrderService(OrderRepository orderRepository, PaymentClient paymentClient) {
        this.orderRepository = orderRepository;
        this.paymentClient = paymentClient;
    }

    public void order(Long userId, int price) {
        Order order = new Order(userId, price);
        orderRepository.save(order);
        paymentClient.pay(price);
    }
}
```

이렇게 바꾸면 테스트에서는 가짜 저장소와 가짜 결제 클라이언트를 넣을 수 있다.

```java
@Test
void 주문하면_주문을_저장하고_결제를_요청한다() {
    FakeOrderRepository orderRepository = new FakeOrderRepository();
    FakePaymentClient paymentClient = new FakePaymentClient();

    OrderService orderService = new OrderService(orderRepository, paymentClient);

    orderService.order(1L, 10000);

    assertEquals(1, orderRepository.count());
    assertTrue(paymentClient.isPaid());
}
```

테스트를 쉽게 만들기 위한 구조는 결국 실제 서비스 코드도 더 유연하게 만든다.

- 테스트하기 어려운 코드는 의존성이 강하게 묶여 있을 가능성이 높다.
- 외부 환경을 직접 생성하면 테스트가 어려워진다.
- 의존성 주입은 테스트 가능성과 확장성을 높인다.
- 테스트를 기준으로 코드를 바라보면 설계 문제가 더 빨리 보인다.

### 중복을 없애라

#### 같은 지식이 여러 곳에 흩어지면 변경이 어려워진다

중복은 깨끗한 설계를 방해하는 가장 대표적인 문제다.

단순히 같은 코드 줄이 반복되는 것만 중복이 아니다. 같은 정책, 같은 계산식, 같은 조건, 같은 도메인 규칙이 여러 곳에 흩어져 있는 것도 중복이다.

```java
public class OrderService {
    public int calculateFinalPrice(int price) {
        int discountPrice = price * 10 / 100;
        return price - discountPrice;
    }
}
```

```java
public class CouponService {
    public int calculateCouponPrice(int price) {
        int discountPrice = price * 10 / 100;
        return price - discountPrice;
    }
}
```

두 클래스 모두 10% 할인이라는 같은 정책을 가지고 있는데 만약 할인율이 15%로 바뀌면 여러 곳을 수정해야 하고, 한 곳을 놓치면 버그가 생긴다.

중복된 정책은 하나의 개념으로 분리하는 것이 좋다.

```java
public class DiscountPolicy {
    private static final int DISCOUNT_RATE = 10;

    public int discount(int price) {
        return price * DISCOUNT_RATE / 100;
    }

    public int calculateFinalPrice(int price) {
        return price - discount(price);
    }
}
```

```java
public class OrderService {
    private final DiscountPolicy discountPolicy;

    public OrderService(DiscountPolicy discountPolicy) {
        this.discountPolicy = discountPolicy;
    }

    public int calculateFinalPrice(int price) {
        return discountPolicy.calculateFinalPrice(price);
    }
}
```

이렇게 하면 할인 정책이 한 곳에 모이기 때문에 변경할 때도 한 곳만 수정하면 된다.

- 중복은 변경 비용을 높인다.
- 같은 코드뿐 아니라 같은 정책과 규칙이 반복되는 것도 중복이다.
- 중복을 제거하면 책임이 자연스럽게 분리된다.
- 중복 제거는 좋은 설계가 나타나게 하는 핵심 과정이다.

### 작은 중복도 무시하지 마라

#### 사소한 반복이 커지면 구조가 무너진다

처음에는 작은 중복처럼 보여도 반복이 쌓이면 코드 전체의 품질을 떨어뜨린다.

예를 들어 컨트롤러마다 응답 객체를 만드는 코드가 비슷하게 반복될 수 있다.

```java
@GetMapping("/users/{id}")
public ResponseEntity<ApiResponse<UserResponse>> findUser(@PathVariable Long id) {
    UserResponse response = userService.findUser(id);
    return ResponseEntity.ok(new ApiResponse<>(true, "성공", response));
}
```

```java
@GetMapping("/orders/{id}")
public ResponseEntity<ApiResponse<OrderResponse>> findOrder(@PathVariable Long id) {
    OrderResponse response = orderService.findOrder(id);
    return ResponseEntity.ok(new ApiResponse<>(true, "성공", response));
}
```

이 정도는 큰 문제가 없어 보일 수 있지만, 응답 형식이 바뀌면 여러 컨트롤러를 수정해야 한다.

공통 응답 생성 메서드를 만들면 반복을 줄일 수 있다.

```java
public class ApiResponse<T> {
    private final boolean success;
    private final String message;
    private final T data;

    private ApiResponse(boolean success, String message, T data) {
        this.success = success;
        this.message = message;
        this.data = data;
    }

    public static <T> ApiResponse<T> success(T data) {
        return new ApiResponse<>(true, "성공", data);
    }
}
```

```java
@GetMapping("/users/{id}")
public ResponseEntity<ApiResponse<UserResponse>> findUser(@PathVariable Long id) {
    return ResponseEntity.ok(ApiResponse.success(userService.findUser(id)));
}
```

```java
@GetMapping("/orders/{id}")
public ResponseEntity<ApiResponse<OrderResponse>> findOrder(@PathVariable Long id) {
    return ResponseEntity.ok(ApiResponse.success(orderService.findOrder(id)));
}
```

중복을 줄이면 코드가 짧아지는 것보다 더 중요한 효과가 있고 시스템의 규칙이 한 곳에 모이고, 코드의 의도가 더 명확해진다.

- 작은 중복도 반복되면 유지보수 비용이 커진다.
- 공통 형식과 공통 규칙은 한 곳에서 관리하는 것이 좋다.
- 중복 제거는 코드 길이를 줄이는 작업이 아니라 지식을 한 곳에 모으는 작업이다.
- 중복을 제거하면 변경 지점이 줄어든다.

### 표현력을 높여라

#### 코드는 작성자의 의도를 읽는 사람에게 전달해야 한다

코드는 컴퓨터만 읽는 것이 아니라 사람이 계속 읽고 수정한다.

따라서 좋은 코드는 단순히 동작하는 코드가 아니라, 왜 그렇게 동작하는지 의도가 잘 드러나는 코드여야 한다.

```java
public boolean check(User user) {
    return user.getAge() >= 19 && user.isVerified() && !user.isBlocked();
}
```

이 코드는 동작은 하지만 `check`라는 이름만 보고 무엇을 확인하는지 알기 어렵다.

의도를 드러내는 이름으로 바꾸면 코드가 훨씬 읽기 쉬워진다.

```java
public boolean canUseAdultService(User user) {
    return isAdult(user) && isVerified(user) && isNotBlocked(user);
}

private boolean isAdult(User user) {
    return user.getAge() >= 19;
}

private boolean isVerified(User user) {
    return user.isVerified();
}

private boolean isNotBlocked(User user) {
    return !user.isBlocked();
}
```

메서드가 조금 늘어났지만 조건의 의미가 명확해졌다. 

읽는 사람은 이제 이 코드가 성인 서비스 이용 가능 여부를 판단한다는 것을 바로 알 수 있다.

- 좋은 코드는 의도가 드러난다.
- 이름은 역할과 의미를 설명해야 한다.
- 복잡한 조건식은 의미 있는 메서드로 분리할 수 있다.
- 표현력이 좋은 코드는 주석 없이도 이해하기 쉽다.

### 이름과 구조로 의도를 표현하라

#### 주석보다 코드 자체가 설명하게 만들어라

의도를 표현하는 가장 좋은 방법은 이름과 구조를 명확하게 만드는 것이다.

주석으로 설명해야만 이해되는 코드는 이름이나 구조가 부족할 가능성이 있다.

```java
// 주문이 결제 가능한 상태인지 확인한다
if (order.getStatus() == OrderStatus.CREATED && order.getTotalPrice() > 0) {
    paymentService.pay(order);
}
```

이 코드는 주석이 없으면 조건의 의미가 한눈에 들어오지 않는다.

조건을 도메인 메서드로 옮기면 코드가 더 자연스러워진다.

```java
if (order.canPay()) {
    paymentService.pay(order);
}
```

```java
public class Order {
    private OrderStatus status;
    private int totalPrice;

    public boolean canPay() {
        return status == OrderStatus.CREATED && totalPrice > 0;
    }
}
```

이렇게 작성하면 `Order` 객체가 자신의 결제 가능 여부를 스스로 판단하게 되고, 사용하는 쪽의 코드는 더 읽기 쉬워진다.

- 주석으로 설명하기 전에 이름과 구조로 표현할 수 있는지 먼저 생각해야 한다.
- 조건식이 도메인 규칙을 담고 있다면 메서드로 분리하는 것이 좋다.
- 객체가 스스로 판단할 수 있는 규칙은 객체 안으로 옮길 수 있다.
- 코드 자체가 설명이 되면 유지보수가 쉬워진다.

### 클래스와 메서드 수를 최소로 줄여라

#### 불필요한 구조를 만들지 마라

좋은 설계는 무조건 클래스와 메서드가 많은 구조가 아니다.

중복을 제거하고 의도를 표현하려다 보면 클래스와 메서드가 늘어날 수 있지만, 그렇다고 해서 모든 것을 과도하게 쪼개야 한다는 뜻은 아니다. 

필요 없는 인터페이스, 의미 없는 추상 클래스, 한 번만 쓰는 과한 패턴은 오히려 코드를 복잡하게 만든다.

```java
public interface UserNameValidator {
    boolean validate(String name);
}
```

```java
public class DefaultUserNameValidator implements UserNameValidator {
    @Override
    public boolean validate(String name) {
        return name != null && name.length() >= 2;
    }
}
```

```java
public class UserNameValidationService {
    private final UserNameValidator userNameValidator;

    public UserNameValidationService(UserNameValidator userNameValidator) {
        this.userNameValidator = userNameValidator;
    }

    public boolean isValid(String name) {
        return userNameValidator.validate(name);
    }
}
```

이 구조가 항상 나쁜 것은 아니지만, 단순히 이름 길이만 검사하는 상황이라면 너무 과할 수 있다.

```java
public class User {
    private String name;

    public void changeName(String name) {
        if (name == null || name.length() < 2) {
            throw new IllegalArgumentException("이름은 2글자 이상이어야 합니다.");
        }

        this.name = name;
    }
}
```

단순한 규칙이라면 도메인 객체 안에서 처리하는 편이 더 명확할 수 있다.

- 클래스와 메서드는 필요한 만큼만 만든다.
- 패턴을 적용하기 위한 패턴 적용은 피해야 한다.
- 의미 없는 추상화는 코드 이해를 어렵게 만든다.
- 단순한 문제는 단순하게 해결하는 것이 좋다.

### 단순함은 마지막 규칙이다

#### 중복 제거와 표현력을 해치지 않는 선에서 줄여라

클래스와 메서드 수를 줄이는 규칙은 중요하지만, 앞의 규칙보다 우선하면 안 된다.

테스트를 통과시키고, 중복을 제거하고, 의도를 표현한 다음에 불필요한 구조를 줄이는 것이 좋다. 

처음부터 코드 줄 수를 줄이는 데만 집중하면 오히려 중복이 늘어나거나 의도가 흐려질 수 있다.

```java
public void process(Order order) {
    if (order.getStatus() == OrderStatus.CREATED && order.getTotalPrice() > 0) {
        order.setStatus(OrderStatus.PAID);
        pointService.add(order.getUserId(), order.getTotalPrice() / 100);
        notificationService.send(order.getUserId(), "주문 결제가 완료되었습니다.");
    }
}
```

이 코드는 짧아 보이지만 결제 가능 여부 판단, 상태 변경, 포인트 적립, 알림 발송이 한 메서드에 섞여 있다.

```java
public void pay(Order order) {
    validatePayable(order);
    completePayment(order);
    rewardPoint(order);
    notifyPaymentCompleted(order);
}

private void validatePayable(Order order) {
    if (!order.canPay()) {
        throw new IllegalStateException("결제할 수 없는 주문입니다.");
    }
}

private void completePayment(Order order) {
    order.pay();
}

private void rewardPoint(Order order) {
    pointService.add(order.getUserId(), order.calculateRewardPoint());
}

private void notifyPaymentCompleted(Order order) {
    notificationService.send(order.getUserId(), "주문 결제가 완료되었습니다.");
}
```

메서드 수는 늘었지만 흐름과 의도가 더 명확해졌는데 단순함은 단순히 개수를 줄이는 것이 아니라, 이해하기 쉬운 상태를 만드는 것이다.

- 클래스와 메서드 수를 줄이는 것은 마지막에 고려하는 것이 좋다.
- 줄이는 과정에서 중복 제거와 표현력을 해치면 안 된다.
- 짧은 코드가 항상 좋은 코드는 아니다.
- 단순한 코드는 읽는 사람이 쉽게 이해할 수 있는 코드다.

### 리팩터링

#### 테스트를 기반으로 계속 구조를 개선하라

창발적 설계에서 리팩터링은 매우 중요하다.

처음 작성한 코드는 대부분 완벽하지 않아서 먼저 동작하는 코드를 만들고 테스트를 통과시킨 뒤, 중복을 제거하고 이름을 바꾸고 책임을 나누면서 구조를 개선해야 한다.

```java
public int calculatePrice(Order order) {
    int total = 0;

    for (OrderItem item : order.getItems()) {
        total += item.getPrice() * item.getQuantity();
    }

    if (order.hasCoupon()) {
        total -= total * 10 / 100;
    }

    if (order.isVipUser()) {
        total -= 1000;
    }

    return total;
}
```

이 코드는 총액 계산, 쿠폰 할인, VIP 할인 규칙이 한 메서드에 섞여 있다.

```java
public int calculatePrice(Order order) {
    int totalPrice = calculateTotalPrice(order);
    int couponDiscountPrice = calculateCouponDiscountPrice(order, totalPrice);
    int vipDiscountPrice = calculateVipDiscountPrice(order);

    return totalPrice - couponDiscountPrice - vipDiscountPrice;
}

private int calculateTotalPrice(Order order) {
    return order.getItems().stream()
            .mapToInt(item -> item.getPrice() * item.getQuantity())
            .sum();
}

private int calculateCouponDiscountPrice(Order order, int totalPrice) {
    if (!order.hasCoupon()) {
        return 0;
    }

    return totalPrice * 10 / 100;
}

private int calculateVipDiscountPrice(Order order) {
    if (!order.isVipUser()) {
        return 0;
    }

    return 1000;
}
```

리팩터링 후에는 각 계산의 의미가 더 잘 드러나기 때문에 테스트가 있다면 이런 변경을 하면서도 기존 동작이 깨지지 않았는지 확인할 수 있다.

- 처음부터 완벽한 코드를 만들기는 어렵다.
- 테스트를 통과시킨 뒤 구조를 개선한다.
- 리팩터링은 중복 제거와 표현력 향상을 위한 과정이다.
- 테스트가 있어야 리팩터링을 안전하게 할 수 있다.

### 창발적 설계 흐름

#### 좋은 설계는 작은 개선의 반복으로 만들어진다

창발적 설계는 한 번에 대단한 설계를 완성하는 방식이 아니다.

기능을 구현하고, 테스트를 작성하고, 중복을 찾고, 이름을 다듬고, 불필요한 구조를 줄이는 과정을 반복하면서 점점 좋은 구조가 드러난다.

```java
// 1단계: 먼저 동작하게 만든다
public int discount(int price) {
    return price - price * 10 / 100;
}
```

```java
// 2단계: 의미를 분리한다
public int calculateDiscountedPrice(int price) {
    return price - calculateDiscountAmount(price);
}

private int calculateDiscountAmount(int price) {
    return price * 10 / 100;
}
```

```java
// 3단계: 정책으로 분리한다
public class RateDiscountPolicy {
    private static final int DISCOUNT_RATE = 10;

    public int calculateDiscountedPrice(int price) {
        return price - calculateDiscountAmount(price);
    }

    private int calculateDiscountAmount(int price) {
        return price * DISCOUNT_RATE / 100;
    }
}
```

처음부터 모든 구조를 예측하려고 하기보다, 현재 코드에서 냄새가 나는 부분을 발견하고 조금씩 개선하는 것이 현실적인 방법이다.

- 먼저 동작하게 만든다.
- 테스트로 동작을 고정한다.
- 중복을 제거한다.
- 이름과 구조로 의도를 표현한다.
- 불필요한 구조를 줄인다.

### 설계 기준 정리

| 기준 | 좋은 방식 |
|------|----------|
| 테스트 | 모든 테스트를 통과하는 상태를 유지 |
| 테스트 가능성 | 외부 환경과 핵심 로직을 분리 |
| 결합도 | 구체 구현에 직접 묶이지 않도록 구성 |
| 응집도 | 하나의 클래스와 메서드는 하나의 책임에 집중 |
| 중복 제거 | 같은 코드, 같은 정책, 같은 규칙을 한 곳으로 모으기 |
| 표현력 | 이름과 구조만으로 의도가 드러나게 작성 |
| 주석 의존 | 주석보다 코드 자체가 설명하게 만들기 |
| 단순함 | 불필요한 클래스, 메서드, 패턴을 줄이기 |
| 리팩터링 | 테스트를 기반으로 계속 구조 개선 |
| 창발적 설계 | 작은 규칙을 반복 적용해서 좋은 구조가 드러나게 만들기 |

핵심은 좋은 설계를 처음부터 완성하려고 하기보다, 테스트를 기반으로 계속 개선하면서 구조가 자연스럽게 좋아지도록 만드는 것이다.

테스트가 있으면 코드를 안전하게 바꿀 수 있고, 중복을 제거하면 책임이 분리되며, 이름과 구조를 다듬으면 코드의 의도가 잘 드러난다.

## 개인적인 해석 및 인사이트

이전에는 좋은 설계라고 하면 처음부터 클래스 구조, 패키지 구조, 인터페이스를 완벽하게 잡아야 한다고 생각할 수 있었는데, 12장을 보면 좋은 설계는 처음부터 한 번에 만드는 것보다 테스트를 통과시키고 중복을 제거하고 의도를 표현하는 과정을 반복하면서 점점 드러나는 것이라는 점이 중요하게 느껴졌다.

특히 테스트가 단순히 기능 확인용이 아니라 설계를 좋게 만드는 기준이 된다는 점이 인상적이었는데 테스트하기 어려운 코드는 대부분 객체가 너무 많은 책임을 가지고 있거나 외부 환경에 강하게 묶여 있는 경우가 많기 때문에, 테스트를 작성하려는 시도 자체가 의존성 분리와 책임 분리로 이어진다고 이해했다.

결국 클린 코드에서 말하는 창발적 설계는 거창한 설계 기법 하나를 말하는 것이 아니라, 테스트, 중복 제거, 표현력, 단순함이라는 기본 원칙을 계속 지키면서 코드가 스스로 좋은 구조로 발전하게 만드는 방식이라고 이해했다.
