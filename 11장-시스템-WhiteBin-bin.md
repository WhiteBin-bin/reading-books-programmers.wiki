<img width="525" height="669" alt="image" src="https://github.com/user-attachments/assets/877fdb79-71e2-419f-9745-b6b09de91fa8" />


## 핵심 개념 정리

### 시스템

시스템은 단순히 여러 클래스와 함수가 모인 결과물이 아니라, 애플리케이션이 실행되고 객체들이 서로 협력하면서 동작하는 전체 구조를 의미한다.

좋은 시스템은 처음부터 모든 것을 한 곳에 몰아넣는 방식이 아니라, 객체를 생성하는 부분과 실제 비즈니스 로직을 수행하는 부분을 분리하고, 변경 가능성이 큰 부분을 격리해서 유지보수하기 쉽게 만들어야 한다. 시스템이 커질수록 객체 생성, 의존성 연결, 트랜잭션, 보안, 로깅 같은 관심사가 비즈니스 로직 안으로 섞이기 쉬운데 이런 부분을 잘 분리하는 것이 중요하다.

- 시스템은 여러 객체와 모듈이 협력해서 동작하는 구조다.
- 좋은 시스템은 생성과 사용을 분리한다.
- 비즈니스 로직과 설정, 환경, 인프라 코드는 분리하는 것이 좋다.
- 시스템이 커질수록 관심사를 나누는 설계가 중요해진다.

### 생성과 사용을 분리하라

#### 객체를 만드는 코드와 사용하는 코드를 섞지 마라

시스템을 설계할 때 중요한 원칙 중 하나는 객체를 생성하는 책임과 객체를 사용하는 책임을 분리하는 것이다.

객체를 사용하는 클래스가 직접 `new`를 통해 필요한 객체를 만들면, 그 클래스는 실제로 어떤 구현체를 사용할지까지 알아야 하는데 이렇게 되면 비즈니스 로직이 구체적인 생성 방식에 묶이고, 나중에 구현체를 바꾸거나 테스트용 객체를 넣기 어려워진다.

```java
public class OrderService {
    private final DiscountPolicy discountPolicy = new RateDiscountPolicy();

    public int calculatePaymentPrice(Order order) {
        int discountPrice = discountPolicy.discount(order);
        return order.getTotalPrice() - discountPrice;
    }
}
```

이 코드는 `OrderService`가 주문 금액을 계산하는 일뿐 아니라, 어떤 할인 정책을 사용할지도 직접 결정하고 있는데 더 좋은 방식은 외부에서 필요한 객체를 만들어 넣어주는 것이다.

```java
public class OrderService {
    private final DiscountPolicy discountPolicy;

    public OrderService(DiscountPolicy discountPolicy) {
        this.discountPolicy = discountPolicy;
    }

    public int calculatePaymentPrice(Order order) {
        int discountPrice = discountPolicy.discount(order);
        return order.getTotalPrice() - discountPrice;
    }
}
```

```java
public class AppConfig {
    public OrderService orderService() {
        return new OrderService(new RateDiscountPolicy());
    }
}
```

이렇게 하면 `OrderService`는 할인 정책을 사용하는 데만 집중하고, 어떤 구현체를 사용할지는 설정 코드가 담당한다.

- 객체를 생성하는 코드와 사용하는 코드는 분리해야 한다.
- 비즈니스 로직 안에서 `new`가 많아지면 결합도가 높아질 수 있다.
- 객체 생성 책임을 별도 설정 클래스나 프레임워크로 옮길 수 있다.
- 사용자는 인터페이스에만 의존하고 구체 구현은 외부에서 주입받는 것이 좋다.

### Main 분리

#### 시스템 생성은 시작 지점에서 처리하라

애플리케이션에는 전체 시스템을 조립하는 시작 지점이 필요하다.

이 시작 지점에서는 필요한 객체를 생성하고 서로 연결한 뒤, 실제 실행 로직으로 넘겨주는 역할을 하는데 이렇게 하면 애플리케이션의 핵심 로직은 객체가 어떻게 생성되는지 몰라도 되고, 실행에 필요한 의존성만 받아서 동작할 수 있다.

```java
public class Main {
    public static void main(String[] args) {
        DiscountPolicy discountPolicy = new RateDiscountPolicy();
        OrderRepository orderRepository = new MemoryOrderRepository();
        OrderService orderService = new OrderService(discountPolicy, orderRepository);

        OrderController orderController = new OrderController(orderService);
        orderController.run();
    }
}
```

이 구조에서는 `Main`이 객체 생성과 연결을 담당하고, `OrderController`, `OrderService`는 자신에게 필요한 객체를 사용하기만 한다.

반대로 각 클래스가 내부에서 필요한 객체를 직접 생성하면 시스템 전체의 의존 관계가 코드 곳곳에 흩어진다.

```java
public class OrderController {
    private final OrderService orderService = new OrderService(
            new RateDiscountPolicy(),
            new MemoryOrderRepository()
    );

    public void run() {
        // 주문 요청 처리
    }
}
```

이렇게 작성하면 할인 정책이나 저장소 구현체를 바꾸고 싶을 때 컨트롤러 코드까지 수정해야 한다.

- 시스템 조립은 시작 지점에서 담당하는 것이 좋다.
- 핵심 로직은 생성 과정을 몰라도 되게 만든다.
- 의존 관계가 한 곳에 모이면 변경 지점을 찾기 쉽다.
- `Main`은 객체 생성과 연결을 담당하고, 나머지는 실제 역할에 집중한다.

### 팩토리

#### 객체 생성 과정이 복잡하면 팩토리로 분리하라

때로는 객체 생성 자체가 복잡한 규칙을 가질 수 있다.

예를 들어 주문 타입에 따라 다른 결제 객체를 만들어야 하거나, 환경에 따라 다른 구현체를 선택해야 할 수 있고 이때 사용하는 코드 안에 생성 조건문을 직접 넣으면 사용 로직이 복잡해지고 변경에 취약해진다.

```java
public class PaymentService {
    public void pay(String type, int amount) {
        Payment payment;

        if (type.equals("CARD")) {
            payment = new CardPayment();
        } else if (type.equals("KAKAO_PAY")) {
            payment = new KakaoPayPayment();
        } else {
            throw new IllegalArgumentException("지원하지 않는 결제 방식입니다.");
        }

        payment.pay(amount);
    }
}
```

이 코드는 결제 실행과 결제 객체 생성 책임이 섞여 있다.

팩토리를 사용하면 객체 생성 규칙을 따로 분리할 수 있다.

```java
public class PaymentFactory {
    public Payment create(String type) {
        if (type.equals("CARD")) {
            return new CardPayment();
        }

        if (type.equals("KAKAO_PAY")) {
            return new KakaoPayPayment();
        }

        throw new IllegalArgumentException("지원하지 않는 결제 방식입니다.");
    }
}
```

```java
public class PaymentService {
    private final PaymentFactory paymentFactory;

    public PaymentService(PaymentFactory paymentFactory) {
        this.paymentFactory = paymentFactory;
    }

    public void pay(String type, int amount) {
        Payment payment = paymentFactory.create(type);
        payment.pay(amount);
    }
}
```

이렇게 하면 `PaymentService`는 결제를 수행하는 흐름에 집중하고, 객체 생성 방식은 `PaymentFactory`가 담당한다.

- 객체 생성 규칙이 복잡하면 팩토리로 분리한다.
- 팩토리는 어떤 구현체를 만들지 결정하는 책임을 가진다.
- 서비스는 생성보다 사용에 집중해야 한다.
- 생성 조건이 바뀌어도 사용하는 코드는 덜 흔들린다.

### 의존성 주입

#### 필요한 의존성은 외부에서 넣어라

의존성 주입은 객체가 필요한 의존 객체를 직접 만들지 않고 외부에서 전달받는 방식이다.

이 방식을 사용하면 클래스는 구체적인 구현체가 아니라 추상화에 의존할 수 있고, 테스트할 때도 가짜 객체나 테스트 전용 구현체를 쉽게 넣을 수 있다.

```java
public interface UserRepository {
    User findById(Long id);
}
```

```java
public class UserService {
    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public User findUser(Long id) {
        return userRepository.findById(id);
    }
}
```

테스트에서는 실제 DB를 사용하지 않고 가짜 저장소를 넣을 수 있다.

```java
public class FakeUserRepository implements UserRepository {
    @Override
    public User findById(Long id) {
        return new User(id, "test");
    }
}
```

```java
@Test
void 회원을_조회한다() {
    UserRepository userRepository = new FakeUserRepository();
    UserService userService = new UserService(userRepository);

    User user = userService.findUser(1L);

    assertEquals("test", user.getName());
}
```

의존성 주입을 사용하면 시스템의 핵심 로직과 외부 환경을 더 쉽게 분리할 수 있다.

- 의존성 주입은 필요한 객체를 외부에서 전달받는 방식이다.
- 구체 구현보다 인터페이스에 의존할 수 있게 해준다.
- 테스트하기 쉬운 구조를 만들 수 있다.
- 객체 생성과 객체 사용의 책임을 분리하는 데 도움이 된다.

### 확장

#### 처음부터 완벽한 시스템을 만들려고 하지 마라

깨끗한 시스템은 처음부터 거대한 설계를 완성해서 만드는 것이 아니라, 작게 시작해서 점진적으로 확장할 수 있어야 한다.

처음부터 모든 가능성을 예상해서 복잡한 구조를 만들면 오히려 이해하기 어렵고 수정하기 힘든 코드가 될 수 있는데 중요한 것은 현재 필요한 기능을 단순하게 구현하되, 나중에 변경이 생겼을 때 구조를 개선할 수 있도록 관심사를 잘 분리해두는 것이다.

```java
public class NotificationService {
    public void send(String message) {
        System.out.println(message);
    }
}
```

처음에는 콘솔 출력만 필요하다면 이렇게 단순하게 시작할 수 있다.

하지만 나중에 이메일, 문자, 푸시 알림이 추가된다면 인터페이스를 도입해서 확장할 수 있다.

```java
public interface NotificationSender {
    void send(String message);
}
```

```java
public class EmailSender implements NotificationSender {
    @Override
    public void send(String message) {
        // 이메일 전송
    }
}
```

```java
public class SmsSender implements NotificationSender {
    @Override
    public void send(String message) {
        // 문자 전송
    }
}
```

```java
public class NotificationService {
    private final NotificationSender notificationSender;

    public NotificationService(NotificationSender notificationSender) {
        this.notificationSender = notificationSender;
    }

    public void send(String message) {
        notificationSender.send(message);
    }
}
```

이처럼 시스템은 작은 단위에서 시작해서 요구사항에 맞게 구조를 발전시킬 수 있어야 한다.

- 처음부터 과도하게 복잡한 구조를 만들 필요는 없다.
- 현재 필요한 기능은 단순하게 구현한다.
- 변경이 생기면 테스트를 기반으로 구조를 개선한다.
- 좋은 시스템은 점진적으로 확장할 수 있어야 한다.

### 횡단 관심사

#### 여러 곳에 반복되는 관심사는 따로 분리하라

시스템에는 핵심 비즈니스 로직과 별개로 여러 곳에서 반복되는 공통 기능이 있다.

대표적으로 로깅, 보안, 트랜잭션, 권한 검사, 예외 처리 같은 기능이 있다. 이런 기능은 특정 도메인 로직에만 속하지 않고 여러 계층을 가로질러 사용되기 때문에 횡단 관심사라고 부른다.

```java
public class OrderService {
    public void order(Order order) {
        System.out.println("주문 시작");

        try {
            // 트랜잭션 시작
            // 주문 저장
            // 결제 처리
            // 트랜잭션 커밋
        } catch (Exception e) {
            // 트랜잭션 롤백
            throw e;
        }

        System.out.println("주문 종료");
    }
}
```

이 코드는 주문 처리보다 로깅과 트랜잭션 처리 코드가 더 눈에 띈다. 이런 코드가 여러 서비스에 반복되면 중복이 많아지고 핵심 로직을 읽기 어려워진다.

스프링 같은 프레임워크에서는 트랜잭션 같은 공통 관심사를 애노테이션으로 분리할 수 있다.

```java
@Service
public class OrderService {
    @Transactional
    public void order(Order order) {
        // 주문 저장
        // 결제 처리
    }
}
```

이렇게 하면 서비스 코드는 주문 처리라는 핵심 로직에 집중하고, 트랜잭션 처리는 프레임워크가 대신 적용한다.

- 로깅, 보안, 트랜잭션은 대표적인 횡단 관심사다.
- 횡단 관심사가 비즈니스 로직에 섞이면 코드가 지저분해진다.
- 공통 관심사는 프레임워크나 별도 모듈로 분리하는 것이 좋다.
- 핵심 로직은 도메인 문제를 해결하는 데 집중해야 한다.

### 관점 지향 프로그래밍

#### 공통 관심사를 핵심 로직 밖에서 적용하라

관점 지향 프로그래밍은 여러 곳에 흩어진 공통 관심사를 하나의 관점으로 분리해서 적용하는 방식이다.

예를 들어 모든 서비스 메서드의 실행 시간을 측정하고 싶다고 할 때, 각 메서드마다 시간을 측정하는 코드를 넣으면 중복이 많아진다.

```java
public class ProductService {
    public Product findProduct(Long id) {
        long start = System.currentTimeMillis();

        Product product = // 상품 조회

        long end = System.currentTimeMillis();
        System.out.println("실행 시간: " + (end - start));

        return product;
    }
}
```

이런 코드가 여러 메서드에 반복되면 핵심 로직보다 부가 기능이 더 많아질 수 있다.

AOP를 사용하면 실행 시간 측정 로직을 별도 클래스로 분리할 수 있다.

```java
@Aspect
@Component
public class TimeTraceAspect {
    @Around("execution(* com.example.service..*(..))")
    public Object trace(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();

        try {
            return joinPoint.proceed();
        } finally {
            long end = System.currentTimeMillis();
            System.out.println(joinPoint.getSignature() + " 실행 시간: " + (end - start));
        }
    }
}
```

이렇게 하면 각 서비스 메서드는 자신의 핵심 책임만 가지게 되고, 실행 시간 측정이라는 공통 관심사는 별도 관점으로 관리된다.

- AOP는 공통 관심사를 분리하는 방식이다.
- 핵심 로직과 부가 기능을 분리할 수 있다.
- 로깅, 트랜잭션, 성능 측정 등에 자주 사용된다.
- 너무 남용하면 흐름을 추적하기 어려워질 수 있으므로 필요한 곳에만 사용해야 한다.

### 테스트 주도 시스템 아키텍처

#### 시스템 구조도 테스트 가능해야 한다

깨끗한 시스템은 테스트하기 쉬워야 한다.

테스트하기 쉬운 시스템은 구체적인 외부 환경에 덜 묶여 있고, 핵심 로직을 독립적으로 검증할 수 있으며 반대로 시스템이 DB, 네트워크, 프레임워크에 강하게 결합되어 있으면 단위 테스트가 어렵고 작은 변경도 확인하기 힘들어진다.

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

이 구조에서는 `PointRepository`를 인터페이스로 두고 테스트용 구현체를 넣을 수 있다.

```java
public class FakePointRepository implements PointRepository {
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

핵심 로직이 외부 환경과 분리되어 있으면 시스템은 더 안전하게 변경될 수 있다.

- 시스템 구조도 테스트 가능하게 설계해야 한다.
- 외부 환경에 직접 의존하면 테스트가 어려워진다.
- 인터페이스와 의존성 주입은 테스트하기 쉬운 구조를 만든다.
- 테스트 가능한 구조는 변경에 강한 구조다.

### 의사 결정 최적화

#### 중요한 결정은 가능한 한 늦게 하라

시스템을 설계할 때 모든 결정을 초기에 확정하려고 하면 오히려 위험할 수 있다.

초기에는 요구사항이 충분히 명확하지 않기 때문에 데이터베이스, 프레임워크, 구조를 너무 빨리 고정하면 나중에 바꾸기 어려워지고 좋은 시스템은 중요한 결정을 가능한 한 늦출 수 있도록 경계를 만들고 추상화에 의존한다.

```java
public interface FileStorage {
    void upload(String fileName, byte[] data);
}
```

```java
public class LocalFileStorage implements FileStorage {
    @Override
    public void upload(String fileName, byte[] data) {
        // 로컬 파일 저장
    }
}
```

```java
public class S3FileStorage implements FileStorage {
    @Override
    public void upload(String fileName, byte[] data) {
        // S3 저장
    }
}
```

```java
public class FileService {
    private final FileStorage fileStorage;

    public FileService(FileStorage fileStorage) {
        this.fileStorage = fileStorage;
    }

    public void upload(String fileName, byte[] data) {
        fileStorage.upload(fileName, data);
    }
}
```

이렇게 만들면 처음에는 로컬 저장소를 사용하다가 나중에 S3로 바꾸더라도 `FileService`의 핵심 로직은 크게 바뀌지 않는다.

- 모든 기술 결정을 처음부터 확정할 필요는 없다.
- 중요한 결정은 정보가 충분해졌을 때 하는 것이 좋다.
- 추상화를 두면 구현 선택을 늦출 수 있다.
- 결정 시점을 늦추면 변경 비용을 줄일 수 있다.

### 표준을 현명하게 사용하라

#### 표준은 목적이 아니라 도구다

프레임워크나 표준 기술은 시스템 개발에 큰 도움을 주지만, 표준을 사용한다는 이유만으로 좋은 설계가 되는 것은 아니다.

예를 들어 복잡한 프레임워크를 사용하면 반복 작업을 줄일 수 있지만, 단순한 기능에도 과도한 설정과 구조를 강요하면 오히려 코드가 무거워질 수 있다.

```java
@RestController
@RequestMapping("/orders")
public class OrderController {
    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping
    public void order(@RequestBody OrderRequest request) {
        orderService.order(request.toOrder());
    }
}
```

이 코드는 스프링의 표준적인 방식을 사용하면서도 컨트롤러가 요청 처리에만 집중하게 만든다.

하지만 컨트롤러에 비즈니스 로직을 모두 넣으면 프레임워크를 사용하더라도 좋은 구조라고 보기 어렵다.

```java
@RestController
public class OrderController {
    @PostMapping("/orders")
    public void order(@RequestBody OrderRequest request) {
        // 주문 검증
        // 재고 차감
        // 결제 처리
        // 주문 저장
        // 알림 발송
    }
}
```

표준을 사용할 때도 핵심은 역할 분리와 책임 분리다.

- 표준과 프레임워크는 개발을 돕는 도구다.
- 표준을 사용한다고 자동으로 깨끗한 코드가 되는 것은 아니다.
- 필요한 만큼만 사용하고 과도한 복잡성은 피해야 한다.
- 프레임워크 안에서도 책임 분리는 지켜야 한다.

### 도메인 특화 언어

#### 문제 영역에 가까운 표현을 사용하라

도메인 특화 언어는 특정 문제 영역을 더 자연스럽게 표현하기 위한 언어 또는 표현 방식이다.

코드가 기술적인 세부사항보다 도메인 개념을 잘 드러내면 읽는 사람이 시스템의 의도를 더 쉽게 이해할 수 있다.

```java
public class Order {
    private OrderStatus status;

    public void changeStatus(OrderStatus status) {
        this.status = status;
    }
}
```

이 코드는 단순하지만, 상태 변경 규칙이 드러나지 않는다.

도메인 규칙을 메서드 이름으로 표현하면 의도가 더 명확해진다.

```java
public class Order {
    private OrderStatus status;

    public void pay() {
        if (status != OrderStatus.CREATED) {
            throw new IllegalStateException("생성된 주문만 결제할 수 있습니다.");
        }

        this.status = OrderStatus.PAID;
    }

    public void cancel() {
        if (status == OrderStatus.DELIVERED) {
            throw new IllegalStateException("배송 완료된 주문은 취소할 수 없습니다.");
        }

        this.status = OrderStatus.CANCELED;
    }
}
```

이렇게 작성하면 외부에서는 `changeStatus(PAID)`처럼 기술적으로 상태를 바꾸는 것이 아니라, `pay()`, `cancel()`처럼 도메인 행위를 호출하게 된다.

- 코드가 도메인 용어를 드러내야 한다.
- 기술적인 구현보다 문제 영역의 의미가 보이게 작성한다.
- 메서드 이름은 시스템이 하는 일을 자연스럽게 표현해야 한다.
- 도메인에 가까운 표현은 코드 이해도를 높인다.

### 시스템 설계 기준 정리

| 기준 | 좋은 방식 |
|------|----------|
| 생성과 사용 | 객체 생성 책임과 사용 책임을 분리 |
| Main 분리 | 시스템 조립은 시작 지점이나 설정 코드에서 처리 |
| 팩토리 | 복잡한 객체 생성 규칙은 별도 팩토리로 분리 |
| 의존성 주입 | 필요한 객체는 외부에서 주입받기 |
| 확장성 | 작게 시작하고 요구사항에 맞게 점진적으로 확장 |
| 횡단 관심사 | 로깅, 보안, 트랜잭션 같은 공통 관심사는 분리 |
| AOP | 공통 관심사를 핵심 로직 밖에서 적용 |
| 테스트 가능성 | 외부 환경과 핵심 로직을 분리해 테스트하기 쉽게 구성 |
| 의사 결정 | 중요한 기술 결정은 가능한 한 늦게 확정 |
| 표준 사용 | 표준과 프레임워크는 목적에 맞게 적절히 사용 |
| 도메인 표현 | 코드가 문제 영역의 용어와 규칙을 드러내도록 작성 |

핵심은 시스템을 단순히 동작하게 만드는 것이 아니라, 생성, 설정, 인프라, 공통 관심사, 비즈니스 로직을 적절히 분리해서 변경하기 쉬운 구조로 만드는 것이다.

좋은 시스템은 처음부터 완벽한 거대한 설계를 강요하지 않는다. 작게 시작하되, 테스트와 분리를 통해 점진적으로 성장할 수 있어야 한다. 그리고 시스템이 커질수록 비즈니스 로직이 프레임워크나 외부 환경에 묶이지 않도록 경계를 분명히 해야 한다.

## 개인적인 해석 및 인사이트

이전에는 서비스 클래스 안에서 필요한 객체를 바로 `new`로 만들면 편하다고 생각할 수 있었는데, 그렇게 하면 그 클래스가 실제 비즈니스 로직뿐 아니라 어떤 구현체를 사용할지까지 책임지게 된다는 문제가 있어서 객체를 생성하는 부분과 사용하는 부분을 분리해야 테스트도 쉬워지고 나중에 구현체를 바꾸기도 쉬워진다는 점이 중요하게 느껴졌다.

특히 스프링에서 자주 사용하는 의존성 주입, `@Transactional`, AOP 같은 개념이 단순히 프레임워크 기능이 아니라 클린 코드에서 말하는 시스템 분리와도 연결된다는 점이 인상적이었고 트랜잭션이나 로깅 같은 공통 기능이 서비스 로직 안에 직접 들어가면 핵심 로직이 흐려지는데, 이런 횡단 관심사를 분리하면 코드를 훨씬 읽기 쉽게 만들 수 있다.

결국 클린 코드 11장에서 말하는 깨끗한 시스템은 객체 생성, 의존성, 공통 관심사, 프레임워크 사용을 비즈니스 로직과 잘 분리해서 나중에 변경이 생겨도 안전하게 수정할 수 있는 구조라고 이해했다.
