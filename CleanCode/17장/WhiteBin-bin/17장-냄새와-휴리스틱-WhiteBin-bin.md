<img width="700" height="546" alt="image" src="https://github.com/user-attachments/assets/b4db0ebe-d637-459e-a77e-0adef885f346" />

## 핵심 개념 정리

### 냄새와 휴리스틱

핵심은 코드를 읽을 때 단순히 문법적으로 맞는지만 보는 것이 아니라, 코드 안에서 나쁜 냄새가 나는 지점을 발견하고 개선할 수 있어야 한다는 점이다.

- 나쁜 코드는 보통 작은 냄새들이 쌓여서 만들어진다.
- 냄새를 발견하는 능력은 좋은 코드를 읽고 고치는 데 중요하다.
- 휴리스틱은 절대적인 법칙이라기보다 판단 기준에 가깝다.
- 코드를 작성할 때뿐 아니라 리뷰하고 리팩터링할 때도 이런 기준이 필요하다.

### 주석은 코드의 부족함을 숨기면 안 된다

#### 잘못된 주석은 오히려 코드를 더 위험하게 만든다

주석은 코드를 이해하는 데 도움을 줄 수 있지만, 코드와 맞지 않거나 불필요한 정보를 담고 있으면 오히려 방해가 된다.

```java
// 사용자의 나이를 계산한다
public int getUserAge(User user) {
    return user.getBirthYear();
}
```

이 주석은 메서드가 실제로 하는 일과 맞지 않는다. 메서드 이름은 나이를 가져오는 것처럼 보이고, 주석은 나이를 계산한다고 말하지만, 실제 코드는 출생 연도만 반환한다.

이런 주석은 코드를 이해시키는 것이 아니라 잘못 이해하게 만든다.

```java
public int getBirthYear(User user) {
    return user.getBirthYear();
}
```

코드 자체의 이름을 정확하게 바꾸면 주석 없이도 의도를 더 분명하게 전달할 수 있다.

- 주석은 코드와 항상 일치해야 한다.
- 오래된 주석은 없는 것보다 위험할 수 있다.
- 코드가 설명하지 못하는 부분을 주석으로 덮으려 하면 안 된다.
- 가능하면 주석보다 이름과 구조를 먼저 개선해야 한다.

### 불필요한 주석은 제거하라

#### 당연한 내용을 반복하는 주석은 소음이다

주석이 코드와 같은 말을 반복하면 읽는 사람의 집중을 방해한다.

```java
// userId를 가져온다
String userId = user.getUserId();

// userName을 가져온다
String userName = user.getUserName();
```

이런 주석은 코드가 이미 말하고 있는 내용을 다시 적은 것뿐이다.

```java
String userId = user.getUserId();
String userName = user.getUserName();
```

불필요한 주석을 제거하면 코드가 더 간결해지고, 읽는 사람은 중요한 부분에 집중할 수 있다.

주석은 코드가 표현하기 어려운 의도, 주의할 점, 외부 제약 같은 내용을 설명할 때 가치가 있다. 단순히 코드의 동작을 한 줄씩 해석하는 주석은 대부분 필요하지 않다.

- 코드가 이미 설명하는 내용을 주석으로 반복하지 않는다.
- 불필요한 주석은 코드의 가독성을 낮춘다.
- 주석은 정말 필요한 의도나 제약을 설명할 때 사용해야 한다.
- 주석이 많아졌다면 코드 구조가 나쁜 것은 아닌지 의심해야 한다.

### 주석 처리된 코드는 남기지 마라

#### 사용하지 않는 코드는 삭제하는 편이 낫다

개발하다 보면 이전 코드를 남겨두고 싶어서 주석 처리하는 경우가 있다.

```java
public void saveUser(User user) {
    userRepository.save(user);

    // emailService.sendWelcomeMail(user);
    // log.info("welcome mail sent");
}
```

이 코드를 보는 사람은 왜 메일 발송 코드가 주석 처리되었는지 알기 어렵기 때문에 나중에 다시 사용할 코드인지, 버그 때문에 막은 것인지, 더 이상 필요 없는 코드인지 판단할 수 없다.

버전 관리는 Git이 담당하고 더 이상 사용하지 않는 코드는 주석으로 남기지 말고 삭제하는 것이 낫다.

```java
public void saveUser(User user) {
    userRepository.save(user);
}
```

필요하면 Git 기록에서 이전 코드를 확인할 수 있다.

- 주석 처리된 코드는 의도를 알기 어렵다.
- 남겨진 죽은 코드는 코드를 지저분하게 만든다.
- 필요 없는 코드는 삭제해야 한다.
- 과거 코드는 버전 관리 도구를 통해 확인하면 된다.

### 빌드와 테스트는 한 단계로 실행되어야 한다

#### 실행 절차가 복잡하면 품질이 쉽게 무너진다

좋은 프로젝트는 빌드와 테스트를 쉽게 실행할 수 있어야 한다.

```text
1. 특정 폴더로 이동한다
2. 환경 변수를 직접 설정한다
3. DB를 수동으로 실행한다
4. 여러 명령어를 순서대로 입력한다
5. 마지막에 테스트를 실행한다
```

이런 구조는 실수하기 쉽고, 새로 합류한 사람이 프로젝트를 실행하기 어렵게 만든다.

가능하면 하나의 명령으로 빌드와 테스트가 실행되어야 한다.

```bash
./gradlew clean build
```

테스트도 마찬가지다.

```bash
./gradlew test
```

실행 절차가 단순할수록 개발자는 더 자주 테스트를 돌릴 수 있고, 문제를 빨리 발견할 수 있다.

- 빌드는 한 단계로 실행되는 것이 좋다.
- 테스트 실행이 복잡하면 테스트를 잘 안 돌리게 된다.
- 자동화된 빌드와 테스트는 프로젝트 안정성을 높인다.
- 새 팀원이 쉽게 실행할 수 있는 구조가 좋은 구조다.

### 함수 인자는 적을수록 좋다

#### 인자가 많으면 함수의 의도를 파악하기 어렵다

함수에 인자가 너무 많으면 호출하는 쪽에서 각 값이 무엇을 의미하는지 알기 어렵다.

```java
public void createOrder(Long userId, Long productId, int count, int price, boolean usePoint, boolean sendAlarm) {
    // 주문 생성
}
```

이 함수는 너무 많은 정보를 한 번에 받는다. 특히 `boolean` 값은 호출 코드에서 의미가 잘 드러나지 않는다.

```java
createOrder(1L, 10L, 2, 30000, true, false);
```

`true`와 `false`가 무엇을 의미하는지 함수를 직접 확인하지 않으면 알기 어렵다.

관련 있는 값들은 객체로 묶을 수 있다.

```java
public class OrderCreateRequest {
    private Long userId;
    private Long productId;
    private int count;
    private int price;
    private boolean usePoint;
    private boolean sendAlarm;
}
```

```java
public void createOrder(OrderCreateRequest request) {
    // 주문 생성
}
```

인자가 줄어들면 함수의 목적이 더 분명해지고, 호출 코드도 읽기 쉬워진다.

- 함수 인자는 적을수록 이해하기 쉽다.
- 여러 인자가 함께 움직이면 객체로 묶을 수 있다.
- boolean 인자는 호출 코드의 의도를 숨기기 쉽다.
- 인자가 많다는 것은 함수가 너무 많은 일을 한다는 신호일 수 있다.

### 플래그 인자는 함수를 둘로 나눌 신호다

#### boolean 값으로 동작을 바꾸면 함수가 두 가지 일을 하게 된다

플래그 인자는 함수 내부의 흐름을 갈라놓는다.

```java
public void sendNotification(User user, boolean isEmail) {
    if (isEmail) {
        sendEmail(user);
        return;
    }

    sendPush(user);
}
```

이 함수는 이메일 알림과 푸시 알림이라는 두 가지 일을 한다.

호출하는 쪽도 의미가 명확하지 않다.

```java
sendNotification(user, true);
sendNotification(user, false);
```

함수를 나누면 호출 코드가 더 자연스럽게 읽힌다.

```java
public void sendEmailNotification(User user) {
    sendEmail(user);
}

public void sendPushNotification(User user) {
    sendPush(user);
}
```

```java
sendEmailNotification(user);
sendPushNotification(user);
```

함수가 하나의 일만 하도록 만들면 조건문도 줄고, 테스트도 쉬워진다.

- 플래그 인자는 함수가 여러 일을 한다는 신호다.
- boolean 값보다 명확한 함수 이름이 더 읽기 쉽다.
- 동작이 갈라진다면 함수를 분리하는 편이 좋다.
- 함수는 가능한 한 하나의 책임만 가져야 한다.

### 죽은 코드는 제거하라

#### 실행되지 않는 코드는 읽는 사람을 혼란스럽게 한다

죽은 코드는 더 이상 호출되지 않거나 실행될 가능성이 없는 코드다.

```java
public void processPayment(Order order) {
    if (order == null) {
        return;
    }

    paymentService.pay(order);
}

private void oldPaymentProcess(Order order) {
    // 예전 결제 로직
}
```

`oldPaymentProcess`가 어디에서도 사용되지 않는다면 이 코드는 남겨둘 이유가 없는데 이런 코드는 프로젝트를 읽는 사람이 “언젠가 쓰이나?”라고 고민하게 만든다.

```java
public void processPayment(Order order) {
    if (order == null) {
        return;
    }

    paymentService.pay(order);
}
```

죽은 코드는 과감히 삭제해야 하고 필요하다면 버전 관리 기록에서 복구할 수 있다.

- 죽은 코드는 유지보수 비용을 높인다.
- 사용하지 않는 함수나 변수는 삭제해야 한다.
- 죽은 코드는 잘못된 이해를 만들 수 있다.
- 코드베이스에는 현재 필요한 코드만 남기는 것이 좋다.

### 중복은 가장 강한 나쁜 냄새다

#### 같은 지식이 여러 곳에 흩어지면 변경에 약해진다

중복 코드는 단순히 코드 길이가 길어진다는 문제가 아니고 같은 규칙이 여러 곳에 흩어지면 하나를 바꿀 때 나머지를 놓치기 쉽다.

```java
public int calculateUserDiscount(User user, int price) {
    if (user.getGrade().equals("VIP")) {
        return price * 20 / 100;
    }

    return price * 5 / 100;
}
```

```java
public int calculateCouponDiscount(User user, int price) {
    if (user.getGrade().equals("VIP")) {
        return price * 20 / 100;
    }

    return price * 5 / 100;
}
```

할인 정책이 바뀌면 두 곳을 모두 수정해야 한다.

```java
public class DiscountPolicy {
    public int calculateDiscount(User user, int price) {
        if (user.isVip()) {
            return price * 20 / 100;
        }

        return price * 5 / 100;
    }
}
```

중복을 제거하면 정책이 한 곳에 모이고, 변경도 한 곳에서 처리할 수 있다.

- 중복은 변경을 어렵게 만든다.
- 같은 규칙은 한 곳에 모아야 한다.
- 중복이 있으면 하나를 고칠 때 다른 곳을 놓칠 수 있다.
- 중복 제거는 코드 품질 개선의 핵심이다.

### 추상화 수준을 섞지 마라

#### 고수준 흐름과 저수준 구현이 한 함수에 섞이면 읽기 어렵다

하나의 함수 안에 비즈니스 흐름과 세부 구현이 섞이면 코드가 복잡해진다.

```java
public void registerUser(UserRequest request) {
    if (request.getEmail() == null || !request.getEmail().contains("@")) {
        throw new IllegalArgumentException("잘못된 이메일입니다.");
    }

    String password = request.getPassword();
    String encryptedPassword = passwordEncoder.encode(password);

    User user = new User(request.getEmail(), encryptedPassword);
    userRepository.save(user);

    emailClient.send(request.getEmail(), "가입을 환영합니다.");
}
```

이 함수는 회원가입 흐름을 보여주면서 동시에 이메일 검증, 비밀번호 암호화, 이메일 발송 구현까지 모두 담고 있다.

```java
public void registerUser(UserRequest request) {
    validateRequest(request);
    User user = createUser(request);
    userRepository.save(user);
    sendWelcomeEmail(user);
}
```

이렇게 나누면 상위 함수는 전체 흐름을 보여주고, 세부 구현은 하위 메서드가 담당한다.

- 한 함수 안에서는 비슷한 추상화 수준을 유지해야 한다.
- 고수준 정책과 저수준 구현이 섞이면 읽기 어렵다.
- 상위 함수는 전체 흐름을 보여주는 것이 좋다.
- 세부 처리는 이름 있는 작은 함수로 분리할 수 있다.

### 조건문은 의도를 드러내게 감싸라

#### 복잡한 조건식은 이름 있는 메서드로 바꿔야 한다

조건식이 길어지면 코드를 읽는 사람이 조건의 의미를 직접 해석해야 한다.

```java
if (user.getAge() >= 19 && user.isVerified() && !user.isBlocked()) {
    service.useAdultContent(user);
}
```

이 조건은 성인 콘텐츠를 사용할 수 있는 사용자라는 의미를 가진다.

```java
if (canUseAdultContent(user)) {
    service.useAdultContent(user);
}
```

```java
private boolean canUseAdultContent(User user) {
    return user.getAge() >= 19
            && user.isVerified()
            && !user.isBlocked();
}
```

조건식에 이름을 붙이면 코드가 더 자연스럽게 읽히고, 조건의 의미도 분명해진다.

- 복잡한 조건식은 이름 있는 메서드로 분리한다.
- 조건의 구현보다 의미가 먼저 드러나야 한다.
- 부정 조건은 가능하면 긍정 조건으로 바꾸는 것이 읽기 쉽다.
- 조건문도 코드의 의도를 표현해야 한다.

### 경계 조건은 한 곳에서 다뤄라

#### 경계값 처리가 흩어지면 버그가 생기기 쉽다

배열이나 리스트를 다룰 때 경계 조건은 자주 실수하는 부분이다.

```java
public String getLastItem(List<String> items) {
    return items.get(items.size() - 1);
}
```

리스트가 비어 있으면 이 코드는 예외가 발생한다.

경계 조건을 명확하게 처리해야 한다.

```java
public String getLastItem(List<String> items) {
    if (items == null || items.isEmpty()) {
        throw new IllegalArgumentException("목록이 비어 있습니다.");
    }

    return items.get(lastIndexOf(items));
}

private int lastIndexOf(List<String> items) {
    return items.size() - 1;
}
```

경계 조건에 이름을 붙이면 `size() - 1` 같은 계산이 여러 곳에 흩어지는 것을 막을 수 있다.

- 경계 조건은 버그가 자주 생기는 지점이다.
- `size() - 1` 같은 계산은 의미 있는 이름으로 감쌀 수 있다.
- null, 빈 값, 첫 번째, 마지막 값은 명확히 테스트해야 한다.
- 경계 처리가 여러 곳에 흩어지지 않게 해야 한다.

### 시간적 결합을 숨기지 마라

#### 반드시 지켜야 하는 호출 순서는 코드에 드러나야 한다

어떤 객체는 메서드를 특정 순서로 호출해야 정상 동작한다.

```java
ReportGenerator generator = new ReportGenerator();
generator.loadData();
generator.calculate();
generator.print();
```

이 순서가 반드시 필요하다면 사용하는 쪽에서 실수할 가능성이 있다.

```java
public class ReportGenerator {
    public void generate() {
        loadData();
        calculate();
        print();
    }
}
```

```java
ReportGenerator generator = new ReportGenerator();
generator.generate();
```

필수 순서를 객체 내부로 숨기면 호출자는 올바른 순서를 몰라도 안전하게 사용할 수 있다.

- 특정 호출 순서가 필요하면 코드에 명확히 드러나야 한다.
- 사용자가 순서를 기억해야 하는 API는 위험하다.
- 가능한 경우 순서를 하나의 메서드 안에 캡슐화한다.
- 시간적 결합은 테스트로도 확인해야 한다.

### 이름은 부작용까지 설명해야 한다

#### 함수 이름이 실제 동작을 숨기면 안 된다

함수 이름은 함수가 하는 일을 정확히 설명해야 하고 특히 값을 조회하는 것처럼 보이지만 내부에서 생성, 저장, 변경이 일어난다면 위험하다.

```java
public User getUser(String email) {
    User user = userRepository.findByEmail(email);

    if (user == null) {
        user = userRepository.save(new User(email));
    }

    return user;
}
```

`getUser`라는 이름은 단순 조회처럼 보이지만, 실제로는 사용자가 없으면 새로 생성한다.

```java
public User findOrCreateUser(String email) {
    User user = userRepository.findByEmail(email);

    if (user == null) {
        return userRepository.save(new User(email));
    }

    return user;
}
```

이름에 부작용을 드러내면 호출하는 사람이 안전하게 사용할 수 있다.

- 함수 이름은 실제 동작을 정확히 말해야 한다.
- 조회처럼 보이는 함수가 저장까지 하면 위험하다.
- 부작용이 있다면 이름에 드러내야 한다.
- 좋은 이름은 호출자가 잘못된 가정을 하지 않게 막는다.

### 매직 넘버는 의미 있는 상수로 바꿔라

#### 숫자보다 의미가 먼저 보여야 한다

코드에 숫자가 직접 들어가면 그 숫자가 어떤 정책을 의미하는지 알기 어렵다.

```java
if (user.getPoint() >= 1000) {
    user.upgradeLevel();
}
```

`1000`이 어떤 의미인지 코드만 봐서는 명확하지 않다.

```java
private static final int LEVEL_UP_REQUIRED_POINT = 1000;

if (user.getPoint() >= LEVEL_UP_REQUIRED_POINT) {
    user.upgradeLevel();
}
```

상수 이름을 붙이면 숫자의 의미가 코드에 드러난다.

- 매직 넘버는 정책의 의미를 숨긴다.
- 의미 있는 숫자는 상수로 분리해야 한다.
- 상수는 변경 지점을 한 곳으로 모아준다.
- 숫자를 읽는 것이 아니라 정책을 읽게 만들어야 한다.

### 이름은 범위가 길수록 더 구체적이어야 한다

#### 오래 살아남는 이름일수록 자세해야 한다

짧은 변수 이름은 짧은 범위에서는 괜찮을 수 있다.

```java
for (int i = 0; i < users.size(); i++) {
    System.out.println(users.get(i).getName());
}
```

하지만 클래스 필드나 여러 줄에 걸쳐 사용되는 변수는 더 구체적인 이름이 필요하다.

```java
private int count;
```

이 이름은 무엇의 개수인지 알기 어렵다.

```java
private int failedLoginCount;
```

변수의 범위가 넓을수록 이름은 더 많은 정보를 담아야 한다.

- 짧은 범위에서는 짧은 이름도 가능하다.
- 긴 범위에서 사용되는 이름은 더 구체적이어야 한다.
- 이름은 읽는 사람이 다시 추적하지 않게 도와야 한다.
- 모호한 이름은 코드 이해 비용을 높인다.

### 테스트는 충분해야 한다

#### 테스트가 부족하면 리팩터링도 위험해진다

테스트는 코드가 의도대로 동작하는지 확인하는 안전망이다.

```java
@Test
void 회원가입에_성공한다() {
    UserRequest request = new UserRequest("test@test.com", "1234");

    userService.register(request);

    assertNotNull(userRepository.findByEmail("test@test.com"));
}
```

이 테스트는 정상 케이스만 확인하지만 실제로는 잘못된 이메일, 중복 이메일, 비밀번호 누락 같은 경우도 확인해야 한다.

```java
@Test
void 중복된_이메일이면_회원가입에_실패한다() {
    userRepository.save(new User("test@test.com", "1234"));
    UserRequest request = new UserRequest("test@test.com", "5678");

    assertThrows(DuplicateEmailException.class, () -> userService.register(request));
}
```

```java
@Test
void 이메일_형식이_잘못되면_회원가입에_실패한다() {
    UserRequest request = new UserRequest("wrong-email", "1234");

    assertThrows(IllegalArgumentException.class, () -> userService.register(request));
}
```

테스트는 성공하는 경우뿐 아니라 실패하는 경우, 경계값, 예외 상황까지 확인해야 한다.

- 테스트가 부족하면 코드를 고치기 어렵다.
- 정상 케이스만으로는 충분하지 않다.
- 실패 케이스와 경계값도 테스트해야 한다.
- 리팩터링 전에는 테스트로 현재 동작을 보호해야 한다.

### 테스트는 빠르고 명확해야 한다

#### 느리고 불안정한 테스트는 결국 실행되지 않는다

테스트가 너무 느리거나 실행할 때마다 결과가 달라지면 개발자는 테스트를 신뢰하지 않게 된다.

```java
@Test
void 외부_API를_호출해서_사용자_정보를_가져온다() {
    UserInfo info = externalApiClient.getUserInfo("user1");

    assertNotNull(info);
}
```

이 테스트는 외부 API 상태에 따라 실패할 수 있고 네트워크 문제나 외부 서버 장애 때문에 테스트가 깨질 수도 있다.

핵심 로직은 가짜 객체나 목 객체를 사용해 안정적으로 테스트할 수 있다.

```java
@Test
void 사용자_정보를_가져온다() {
    ExternalApiClient fakeClient = new FakeExternalApiClient();
    UserService userService = new UserService(fakeClient);

    UserInfo info = userService.getUserInfo("user1");

    assertEquals("user1", info.getUserId());
}
```

좋은 테스트는 빠르게 실행되고, 실패했을 때 원인을 쉽게 알 수 있어야 한다.

- 테스트는 빠르게 실행되어야 한다.
- 외부 환경에 따라 흔들리는 테스트는 피해야 한다.
- 실패 원인이 명확해야 좋은 테스트다.
- 느린 테스트는 자주 실행되지 않기 때문에 가치가 떨어진다.

### 17장 흐름 정리

| 단계 | 설명 |
|------|------|
| 코드 냄새 발견 | 코드에서 반복적으로 나타나는 문제 신호를 찾는다 |
| 주석 점검 | 오래된 주석, 중복 주석, 주석 처리된 코드를 제거한다 |
| 실행 환경 단순화 | 빌드와 테스트가 한 단계로 실행되도록 만든다 |
| 함수 점검 | 인자 수, 플래그 인자, 죽은 함수를 확인한다 |
| 중복 제거 | 같은 지식이 여러 곳에 흩어져 있지 않게 한다 |
| 추상화 수준 정리 | 한 함수 안에서 고수준 흐름과 저수준 구현을 섞지 않는다 |
| 조건문 개선 | 복잡한 조건식을 이름 있는 메서드로 감싼다 |
| 경계 조건 처리 | 첫 값, 마지막 값, null, 빈 값 같은 경계를 명확히 다룬다 |
| 시간적 결합 제거 | 반드시 지켜야 하는 호출 순서를 API에 드러낸다 |
| 이름 개선 | 함수와 변수 이름이 의도와 부작용을 정확히 설명하게 한다 |
| 테스트 보강 | 성공, 실패, 경계값, 예외 상황을 충분히 테스트한다 |

좋은 코드는 한 번에 완성되는 것이 아니라, 코드에서 나는 작은 냄새를 계속 발견하고 고치면서 만들어진다. 17장은 주석, 함수, 이름, 테스트, 설계 전반에서 어떤 부분을 의심해야 하는지 알려주는 점검표에 가깝다.

## 개인적인 해석 및 인사이트

특히 17장에서 중요하게 느껴진 부분은 나쁜 코드가 항상 큰 문제 하나 때문에 생기는 것이 아니라, 부정확한 이름, 불필요한 주석, 많은 인자, 중복, 부족한 테스트 같은 작은 문제들이 계속 쌓이면서 만들어진다는 점이다.

결국 클린 코드 17장에서 말하는 냄새와 휴리스틱은 코드를 작성한 뒤에 끝내는 것이 아니라, 읽는 사람의 입장에서 계속 의심하고 점검하면서 더 명확하고 안전한 코드로 다듬어 가는 기준이라고 느꼈다.
