<img width="750" height="507" alt="image" src="https://github.com/user-attachments/assets/59bec59a-1353-4f11-a119-20acb7fcaf3a" />

## 핵심 개념 정리

### 클래스

클래스는 객체지향 프로그램을 구성하는 중요한 단위이고, 관련 있는 데이터와 동작을 하나로 묶어서 표현하는 구조이다.

좋은 클래스는 단순히 필드와 메서드를 모아둔 코드가 아니라, 하나의 책임을 중심으로 명확하게 구성되어야 한다. 클래스가 너무 많은 일을 하게 되면 코드를 읽기 어렵고 수정하기도 어려워지는데 특히 클래스는 시간이 지날수록 기능이 계속 추가되기 쉽기 때문에 처음부터 책임을 작게 나누고, 변경 이유가 명확하도록 설계하는 것이 중요하다.

- 클래스는 관련 있는 데이터와 동작을 묶는 단위다.
- 좋은 클래스는 하나의 명확한 책임을 가진다.
- 클래스가 커질수록 변경하기 어려워진다.
- 클래스 이름만 봐도 역할을 어느 정도 알 수 있어야 한다.

### 클래스 체계

#### 클래스 내부는 읽기 좋은 순서로 배치하라

클래스를 작성할 때는 단순히 생각나는 순서대로 필드와 메서드를 배치하는 것이 아니라, 읽는 사람이 자연스럽게 이해할 수 있는 흐름으로 정리해야 하고 일반적으로 클래스는 상수, 정적 변수, 인스턴스 변수, 생성자, 공개 메서드, 비공개 메서드 순서로 작성하면 구조를 파악하기 쉽다.

```java
public class User {
    private static final int MIN_AGE = 0;

    private final String name;
    private final int age;

    public User(String name, int age) {
        validateAge(age);
        this.name = name;
        this.age = age;
    }

    public boolean isAdult() {
        return age >= 19;
    }

    private void validateAge(int age) {
        if (age < MIN_AGE) {
            throw new IllegalArgumentException("나이는 0보다 작을 수 없습니다.");
        }
    }
}
```

이 코드는 위에서부터 사용자의 상태, 생성 방법, 외부에서 사용할 수 있는 기능, 내부 검증 로직 순서로 읽을 수 있다.

- 필드와 메서드는 읽기 쉬운 순서로 배치한다.
- 공개 메서드는 클래스의 사용 방법을 보여준다.
- 비공개 메서드는 공개 메서드 아래에서 세부 구현을 보조한다.
- 코드를 읽는 사람이 흐름을 따라갈 수 있어야 한다.

#### 캡슐화를 지켜라

클래스는 내부 구현을 외부에 너무 많이 노출하지 않아야 하는데 필드를 public으로 열어두거나 getter와 setter를 무분별하게 만들면 외부 코드가 클래스 내부 상태를 직접 다루게 되고, 결국 클래스가 자기 책임을 잃게 된다.

```java
public class Order {
    public int price;
    public int discountPrice;
}
```

이런 코드는 외부에서 가격과 할인 금액을 마음대로 바꿀 수 있기 때문에 주문 객체가 스스로 상태를 보호하지 못한다.

더 좋은 방식은 필요한 동작을 클래스 안에 넣고, 외부에서는 그 동작을 통해 객체를 사용하도록 만드는 것이다.

```java
public class Order {
    private final int price;
    private int discountPrice;

    public Order(int price) {
        this.price = price;
    }

    public void applyDiscount(int discountPrice) {
        if (discountPrice < 0) {
            throw new IllegalArgumentException("할인 금액은 음수일 수 없습니다.");
        }

        this.discountPrice = discountPrice;
    }

    public int getPaymentPrice() {
        return price - discountPrice;
    }
}
```

이렇게 하면 주문 객체가 자신의 규칙을 직접 관리할 수 있다.

- 필드는 가능하면 private으로 숨긴다.
- 외부에서 상태를 직접 변경하지 못하게 한다.
- 객체의 상태 변경은 의미 있는 메서드로 표현한다.
- 캡슐화는 객체가 자기 책임을 지키게 해준다.

### 클래스는 작아야 한다

#### 클래스의 크기는 줄 수가 아니라 책임으로 판단한다

함수와 마찬가지로 클래스도 작아야 하지만 클래스의 크기는 단순히 코드 줄 수로만 판단하는 것이 아니라, 클래스가 맡은 책임의 개수로 판단해야 한다. 코드가 짧더라도 여러 책임을 동시에 가지고 있다면 큰 클래스라고 볼 수 있다.

```java
public class UserService {
    public void register(User user) {
        // 회원 가입 처리
    }

    public void sendWelcomeEmail(User user) {
        // 환영 이메일 발송
    }

    public void writeRegisterLog(User user) {
        // 가입 로그 저장
    }

    public void calculateUserGrade(User user) {
        // 회원 등급 계산
    }
}
```

이 클래스는 회원 가입, 이메일 발송, 로그 기록, 등급 계산을 모두 처리하고 있다. 이름은 `UserService` 하나지만 실제로는 여러 책임이 섞여 있다.

여기서 책임을 나누면 각 클래스의 역할이 더 명확해진다.

```java
public class UserService {
    private final EmailService emailService;
    private final UserGradeCalculator userGradeCalculator;

    public void register(User user) {
        userGradeCalculator.calculate(user);
        emailService.sendWelcomeEmail(user);
    }
}
```

```java
public class EmailService {
    public void sendWelcomeEmail(User user) {
        // 환영 이메일 발송
    }
}
```

```java
public class UserGradeCalculator {
    public void calculate(User user) {
        // 회원 등급 계산
    }
}
```

이렇게 나누면 각 클래스가 담당하는 일이 명확해지고 변경이 필요한 위치도 찾기 쉬워진다.

- 클래스는 가능한 한 작아야 한다.
- 클래스의 크기는 책임의 개수로 판단한다.
- 여러 책임이 섞이면 변경 범위가 커진다.
- 클래스 이름이 모호하면 책임이 많다는 신호일 수 있다.

### 단일 책임 원칙

#### 클래스는 변경 이유가 하나여야 한다

단일 책임 원칙은 하나의 클래스는 하나의 책임만 가져야 한다는 원칙이다.

여기서 책임은 단순히 기능 하나라는 뜻이 아니라, 변경되어야 하는 이유를 의미한다. 즉, 어떤 클래스가 여러 이유로 변경된다면 그 클래스는 여러 책임을 가지고 있는 것이다.

```java
public class Report {
    private String title;
    private String content;

    public void generate() {
        // 보고서 내용 생성
    }

    public void print() {
        // 보고서 출력
    }

    public void saveToFile() {
        // 파일 저장
    }
}
```

이 클래스는 보고서 내용 변경, 출력 방식 변경, 저장 방식 변경이라는 여러 이유로 수정될 수 있다.

이를 분리하면 각 변경 이유가 서로 영향을 덜 주게 된다.

```java
public class Report {
    private String title;
    private String content;

    public void generate() {
        // 보고서 내용 생성
    }
}
```

```java
public class ReportPrinter {
    public void print(Report report) {
        // 보고서 출력
    }
}
```

```java
public class ReportFileSaver {
    public void save(Report report) {
        // 파일 저장
    }
}
```

이렇게 하면 출력 방식이 바뀌어도 보고서 생성 로직은 영향을 받지 않는다.

- 단일 책임 원칙은 변경 이유를 기준으로 판단한다.
- 하나의 클래스는 하나의 변경 이유를 가지는 것이 좋다.
- 책임이 섞이면 작은 수정도 여러 코드에 영향을 줄 수 있다.
- 책임을 나누면 테스트와 유지보수가 쉬워진다.

### 응집도

#### 클래스 안의 변수와 메서드는 서로 밀접해야 한다

응집도는 클래스 내부 요소들이 얼마나 관련되어 있는지를 의미하고 응집도가 높은 클래스는 대부분의 메서드가 클래스의 인스턴스 변수를 사용하고, 메서드들이 하나의 목적을 위해 함께 동작한다.

```java
public class Rectangle {
    private final int width;
    private final int height;

    public Rectangle(int width, int height) {
        this.width = width;
        this.height = height;
    }

    public int getArea() {
        return width * height;
    }

    public int getPerimeter() {
        return (width + height) * 2;
    }
}
```

이 클래스의 메서드들은 모두 `width`, `height`를 사용해서 사각형과 관련된 계산을 수행한다. 그래서 응집도가 높다.

반대로 한 클래스 안에 서로 관련 없는 필드와 메서드가 섞이면 응집도가 낮아진다.

```java
public class UserManager {
    private User user;
    private Email email;
    private Payment payment;

    public void updateUserName(String name) {
        user.changeName(name);
    }

    public void sendEmail() {
        // 이메일 발송
    }

    public void pay() {
        // 결제 처리
    }
}
```

이 클래스는 사용자 정보 변경, 이메일 발송, 결제 처리가 섞여 있어서 내부 요소들이 하나의 목적에 집중하지 못한다.

- 응집도가 높을수록 클래스의 의도가 명확하다.
- 대부분의 메서드가 대부분의 필드를 사용하면 응집도가 높다.
- 관련 없는 기능이 섞이면 응집도가 낮아진다.
- 응집도가 낮아지면 클래스를 분리해야 할 가능성이 높다.

### 응집도를 유지하면 작은 클래스가 여럿 나온다

#### 큰 함수를 작은 함수로 쪼개면 클래스도 나뉠 수 있다

큰 함수를 여러 작은 함수로 나누다 보면 일부 함수가 특정 변수들만 사용한다는 사실이 보일 수 있고 이때 그 변수들과 함수들을 따로 묶으면 새로운 클래스를 만들 수 있다. 즉, 함수 분리는 클래스 분리로 이어질 수 있다.

```java
public class OrderProcessor {
    private Order order;
    private int deliveryFee;
    private int discountPrice;

    public int calculatePaymentPrice() {
        int totalPrice = order.getTotalPrice();
        int discountedPrice = totalPrice - discountPrice;
        return discountedPrice + deliveryFee;
    }

    public void sendDeliveryRequest() {
        // 배송 요청
    }
}
```

이 클래스에서 결제 금액 계산은 `deliveryFee`, `discountPrice`, `order`를 사용하고, 배송 요청은 별도의 관심사이다.

계산 책임을 따로 분리하면 더 명확해진다.

```java
public class PaymentCalculator {
    private final int deliveryFee;
    private final int discountPrice;

    public PaymentCalculator(int deliveryFee, int discountPrice) {
        this.deliveryFee = deliveryFee;
        this.discountPrice = discountPrice;
    }

    public int calculate(Order order) {
        return order.getTotalPrice() - discountPrice + deliveryFee;
    }
}
```

이렇게 분리하면 결제 계산 로직만 따로 테스트하기도 쉬워진다.

- 작은 함수로 나누면 클래스의 숨은 책임이 드러난다.
- 특정 변수와 메서드가 강하게 연결되어 있다면 새 클래스로 뽑을 수 있다.
- 클래스가 많아지는 것은 나쁜 것이 아니라 책임이 명확해지는 과정일 수 있다.
- 중요한 것은 클래스 수가 아니라 각 클래스의 역할이 분명한지이다.

### 변경하기 쉬운 클래스

#### 변경은 한 곳에만 영향을 주어야 한다

소프트웨어는 계속 변경되기 때문에 좋은 클래스는 변경하기 쉬워야 한다.

변경하기 쉬운 클래스는 특정 요구사항이 바뀌었을 때 수정해야 하는 코드가 명확하고, 다른 기능에 영향을 적게 준다.

```java
public class Sql {
    public String create(String table, String values) {
        return "INSERT INTO " + table + " VALUES " + values;
    }

    public String select(String table) {
        return "SELECT * FROM " + table;
    }

    public String update(String table, String values) {
        return "UPDATE " + table + " SET " + values;
    }

    public String delete(String table) {
        return "DELETE FROM " + table;
    }
}
```

이 클래스는 SQL 생성이라는 공통점은 있지만, insert, select, update, delete가 각각 다른 방식으로 변경될 수 있다.

각 SQL 유형을 클래스로 분리하면 변경 범위를 줄일 수 있다.

```java
public interface Sql {
    String generate();
}
```

```java
public class SelectSql implements Sql {
    private final String table;

    public SelectSql(String table) {
        this.table = table;
    }

    @Override
    public String generate() {
        return "SELECT * FROM " + table;
    }
}
```

```java
public class InsertSql implements Sql {
    private final String table;
    private final String values;

    public InsertSql(String table, String values) {
        this.table = table;
        this.values = values;
    }

    @Override
    public String generate() {
        return "INSERT INTO " + table + " VALUES " + values;
    }
}
```

이렇게 하면 SELECT 쿼리 생성 방식이 바뀌어도 INSERT 클래스는 영향을 받지 않는다.

- 좋은 클래스는 변경 범위가 작다.
- 변경 이유가 다르면 클래스를 나누는 것이 좋다.
- 하나의 클래스에 여러 변경 축이 있으면 유지보수가 어려워진다.
- 변경이 예상되는 부분은 분리해서 관리하는 것이 좋다.

### 개방-폐쇄 원칙

#### 확장에는 열려 있고 수정에는 닫혀 있어야 한다

개방-폐쇄 원칙은 기존 코드를 직접 수정하지 않고도 새로운 기능을 추가할 수 있어야 한다는 원칙이다.

예를 들어 결제 방식이 카드 결제만 있을 때는 단순하게 작성할 수 있다.

```java
public class PaymentService {
    public void pay(String paymentType, int amount) {
        if (paymentType.equals("CARD")) {
            // 카드 결제
        } else if (paymentType.equals("KAKAO_PAY")) {
            // 카카오페이 결제
        } else if (paymentType.equals("NAVER_PAY")) {
            // 네이버페이 결제
        }
    }
}
```

이 코드는 결제 수단이 추가될 때마다 `PaymentService`를 계속 수정해야 한다.

인터페이스를 사용하면 결제 수단을 추가할 때 기존 서비스 코드를 덜 수정할 수 있다.

```java
public interface Payment {
    void pay(int amount);
}
```

```java
public class CardPayment implements Payment {
    @Override
    public void pay(int amount) {
        // 카드 결제
    }
}
```

```java
public class KakaoPayPayment implements Payment {
    @Override
    public void pay(int amount) {
        // 카카오페이 결제
    }
}
```

```java
public class PaymentService {
    private final Payment payment;

    public PaymentService(Payment payment) {
        this.payment = payment;
    }

    public void pay(int amount) {
        payment.pay(amount);
    }
}
```

이 구조에서는 새로운 결제 방식이 필요하면 `Payment` 구현체를 추가하면 된다.

- 기존 코드를 수정하는 대신 새 클래스를 추가해 확장한다.
- 조건문이 계속 늘어나면 다형성을 고려할 수 있다.
- 변경 가능성이 큰 부분은 인터페이스 뒤로 숨긴다.
- 기존 코드 수정이 줄어들면 버그 발생 가능성도 줄어든다.

### 변경으로부터 격리

#### 구체적인 구현에 직접 의존하지 마라

클래스가 구체적인 구현에 직접 의존하면 변경에 취약해진다.

예를 들어 외부 API에서 환율을 가져오는 기능이 있다고 할 때, 서비스가 외부 API 클래스에 직접 의존하면 테스트도 어렵고 API가 바뀔 때 서비스도 함께 수정해야 한다.

```java
public class ExchangeService {
    private final ExchangeApi exchangeApi = new ExchangeApi();

    public int exchangeToWon(int dollar) {
        int rate = exchangeApi.getDollarRate();
        return dollar * rate;
    }
}
```

이 코드는 실제 외부 API가 있어야 테스트할 수 있고, 환율을 고정해서 테스트하기도 어렵다.

인터페이스를 사용하면 변경 가능성이 있는 부분을 격리할 수 있다.

```java
public interface ExchangeRateProvider {
    int getDollarRate();
}
```

```java
public class ExchangeService {
    private final ExchangeRateProvider exchangeRateProvider;

    public ExchangeService(ExchangeRateProvider exchangeRateProvider) {
        this.exchangeRateProvider = exchangeRateProvider;
    }

    public int exchangeToWon(int dollar) {
        int rate = exchangeRateProvider.getDollarRate();
        return dollar * rate;
    }
}
```

테스트에서는 가짜 구현체를 넣을 수 있다.

```java
class FakeExchangeRateProvider implements ExchangeRateProvider {
    @Override
    public int getDollarRate() {
        return 1300;
    }
}
```

```java
@Test
void 달러를_원화로_환전한다() {
    ExchangeRateProvider provider = new FakeExchangeRateProvider();
    ExchangeService exchangeService = new ExchangeService(provider);

    int won = exchangeService.exchangeToWon(10);

    assertEquals(13000, won);
}
```

이렇게 하면 외부 API 없이도 핵심 로직을 테스트할 수 있다.

- 구체 클래스보다 인터페이스에 의존하는 것이 좋다.
- 외부 시스템, DB, 네트워크 같은 변경 요소는 격리한다.
- 의존성을 주입하면 테스트하기 쉬워진다.
- 변경 가능성이 큰 부분과 핵심 로직을 분리해야 한다.

### 결합도를 낮춰야 한다

#### 한 클래스가 다른 클래스의 세부사항을 너무 많이 알면 안 된다

결합도는 클래스들이 서로 얼마나 강하게 연결되어 있는지를 의미한다.

결합도가 높으면 한 클래스의 변경이 다른 클래스에 쉽게 영향을 준다. 반대로 결합도가 낮으면 각 클래스를 독립적으로 이해하고 수정하기 쉬워진다.

```java
public class OrderService {
    public int calculatePaymentPrice(Order order) {
        int productPrice = order.getProduct().getPrice();
        int couponPrice = order.getUser().getCoupon().getDiscountPrice();

        return productPrice - couponPrice;
    }
}
```

이 코드는 `OrderService`가 `Order`, `Product`, `User`, `Coupon`의 내부 구조를 너무 많이 알고 있다. 이런 구조는 중간 객체 구조가 바뀌면 서비스 코드도 함께 바뀐다.

더 좋은 방식은 필요한 계산을 객체에게 맡기는 것이다.

```java
public class Order {
    private Product product;
    private Coupon coupon;

    public int calculatePaymentPrice() {
        return product.getPrice() - coupon.getDiscountPrice();
    }
}
```

```java
public class OrderService {
    public int calculatePaymentPrice(Order order) {
        return order.calculatePaymentPrice();
    }
}
```

이렇게 하면 `OrderService`는 주문이 결제 금액을 계산할 수 있다는 사실만 알면 된다.

- 다른 객체의 내부 구조를 깊게 파고들지 않는다.
- 필요한 일은 해당 객체에게 맡긴다.
- 결합도가 낮으면 변경의 영향 범위가 줄어든다.
- 객체 간 협력은 단순한 메시지로 표현하는 것이 좋다.

### 클래스 설계 기준 정리

| 기준 | 좋은 방식 |
|------|----------|
| 클래스 크기 | 책임의 개수를 기준으로 작게 유지 |
| 클래스 이름 | 역할이 분명하게 드러나도록 작성 |
| 캡슐화 | 필드와 내부 구현을 숨기고 의미 있는 동작만 공개 |
| 단일 책임 원칙 | 클래스가 변경되는 이유를 하나로 유지 |
| 응집도 | 관련 있는 변수와 메서드를 하나로 묶기 |
| 클래스 분리 | 특정 변수와 메서드가 강하게 연결되면 새 클래스로 추출 |
| 변경 용이성 | 변경 범위가 작고 명확하도록 설계 |
| 확장성 | 기존 코드 수정 없이 새 기능을 추가할 수 있게 구성 |
| 의존성 | 구체 구현보다 추상화에 의존 |
| 결합도 | 다른 클래스의 세부 구현을 너무 많이 알지 않기 |

핵심은 클래스를 단순히 코드를 담는 공간으로 보는 것이 아니라, 하나의 책임을 가진 작은 단위로 설계하는 것이다.

좋은 클래스는 읽기 쉽고, 테스트하기 쉽고, 변경하기 쉽다. 반대로 책임이 많은 클래스는 처음에는 편해 보여도 기능이 늘어날수록 수정하기 어려운 구조가 된다.

## 개인적인 해석 및 인사이트

이전에는 클래스가 너무 많아지면 오히려 복잡해진다고 생각할 수 있었는데, 책임이 섞인 큰 클래스 하나가 있는 것보다 역할이 명확한 작은 클래스 여러 개가 있는 편이 유지보수에 더 유리하다는 것을 이해할 수 있었고 특히 클래스 이름에 `Manager`, `Processor`, `Service`처럼 넓은 의미의 단어가 붙고 내부에 여러 기능이 계속 추가된다면, 그 클래스가 너무 많은 책임을 가지고 있는지 의심해봐야 한다고 느꼈다.

또한 단일 책임 원칙은 단순히 기능을 하나만 넣으라는 뜻이 아니라 변경 이유를 하나로 맞추라는 의미로 이해했다. 예를 들어 보고서 생성, 출력, 저장은 모두 보고서와 관련 있어 보이지만 각각 변경되는 이유가 다르기 때문에 분리하는 것이 좋다. 이렇게 책임을 나누면 특정 기능을 수정할 때 다른 기능이 같이 깨질 가능성이 줄어든다.

응집도와 결합도도 기억에 남았는데 좋은 클래스는 내부 요소들이 하나의 목적을 향해 모여 있고, 다른 클래스의 세부 구현에는 덜 의존해야 한다.

결국 깨끗한 클래스는 지금 당장 동작하는 코드보다 나중에 요구사항이 바뀌었을 때 안전하게 수정할 수 있는 코드를 만드는 데 초점이 있다고 생각했다.
