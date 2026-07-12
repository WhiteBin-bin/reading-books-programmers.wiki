<img width="720" height="369" alt="image" src="https://github.com/user-attachments/assets/ce188330-9937-47ec-b7ba-b37be2d4ef2e" />

## 핵심 개념 정리

### 오류 처리

7장의 핵심은 오류 처리를 프로그램 로직과 분리해서 코드의 흐름을 깔끔하게 유지해야 한다는 것이다.  

오류는 반드시 처리해야 하지만, 오류 처리 코드가 핵심 비즈니스 로직을 방해하면 코드가 복잡해지고 읽기 어려워진다.

- 오류 처리는 중요하다.
- 하지만 오류 처리 때문에 정상 로직이 흐려지면 안 된다.
- 예외를 적절히 활용해 코드의 의도를 명확하게 해야 한다.

### 오류 코드보다 예외를 사용하라

#### 오류 코드는 흐름을 복잡하게 만든다

예전 방식처럼 오류 코드를 반환하면 호출하는 쪽에서 매번 결과를 확인해야 한다.

```java
public int withdraw(int amount) {
    if (amount <= 0) {
        return -1;
    }

    if (balance < amount) {
        return -2;
    }

    balance -= amount;
    return 0;
}
```

이런 방식은 정상 로직과 오류 처리 로직이 섞이게 된다.

- 반환값의 의미를 따로 알아야 한다.
- 호출하는 곳마다 오류 코드를 검사해야 한다.
- 코드의 흐름이 지저분해진다.

#### 예외를 사용하면 정상 흐름이 명확해진다

```java
public void withdraw(int amount) {
    if (amount <= 0) {
        throw new IllegalArgumentException("출금 금액은 0보다 커야 합니다.");
    }

    if (balance < amount) {
        throw new IllegalStateException("잔액이 부족합니다.");
    }

    balance -= amount;
}
```

예외를 사용하면 정상 로직은 정상 로직대로 읽히고, 오류 상황은 예외로 분리할 수 있다.

- 정상 흐름이 깔끔해진다.
- 오류 상황을 명확하게 표현할 수 있다.
- 호출하는 쪽에서도 예외 처리 위치를 정리하기 쉽다.

### Try-Catch-Finally 문부터 작성하라

#### 예외가 발생할 수 있는 코드는 범위를 먼저 정하라

`try-catch-finally` 문은 코드의 실행 범위를 정의하는 역할을 한다.  
따라서 예외가 발생할 수 있는 코드를 작성할 때는 먼저 오류 처리 구조를 잡아두는 것이 좋다.

```java
try {
    FileInputStream file = new FileInputStream("data.txt");
    // 파일 처리 로직
} catch (FileNotFoundException e) {
    throw new RuntimeException("파일을 찾을 수 없습니다.", e);
}
```

이렇게 하면 어떤 부분에서 예외가 발생할 수 있고, 어떻게 처리할지 흐름을 명확히 할 수 있다.

- 예외 발생 범위를 제한할 수 있다.
- 오류 처리 방식을 먼저 설계할 수 있다.
- 테스트하기 쉬운 구조가 된다.

### 미확인 예외를 사용하라

#### Checked Exception은 호출부를 복잡하게 만들 수 있다

Java의 `Checked Exception`은 반드시 처리하거나 다시 던져야 한다.  
처음에는 안전해 보이지만, 계층이 많아질수록 모든 메서드에 예외 선언이 퍼질 수 있다.

```java
public void process() throws IOException {
    readFile();
}
```

이런 코드가 여러 계층으로 이어지면 상위 메서드까지 계속 `throws`를 붙여야 한다.

- 하위 계층의 예외가 상위 계층까지 전파된다.
- 메서드 시그니처가 지저분해진다.
- 코드 변경 범위가 커진다.

#### 필요한 경우 RuntimeException으로 감싸라

```java
try {
    readFile();
} catch (IOException e) {
    throw new FileReadException("파일 읽기에 실패했습니다.", e);
}
```

미확인 예외를 사용하면 꼭 필요한 위치에서만 예외를 처리할 수 있고, 코드의 의존성을 줄일 수 있다.

### 예외에 의미를 제공하라

#### 예외 메시지는 구체적이어야 한다

단순히 예외를 던지는 것보다, 왜 예외가 발생했는지 알 수 있도록 충분한 정보를 제공해야 한다.

```java
throw new IllegalArgumentException("사용자 ID는 비어 있을 수 없습니다.");
```

좋은 예외 메시지는 디버깅 시간을 줄여준다.

- 어떤 값이 문제인지
- 어떤 상황에서 발생했는지
- 왜 실패했는지

이런 정보가 포함되어야 한다.

#### 나쁜 예

```java
throw new RuntimeException("Error");
```

이런 메시지는 문제 원인을 파악하기 어렵다.

#### 좋은 예

```java
throw new RuntimeException("회원 조회 실패: userId=" + userId);
```

오류 메시지는 개발자가 문제를 빠르게 찾을 수 있도록 도와야 한다.

### 호출자를 고려해 예외 클래스를 정의하라

#### 예외도 사용하는 쪽 기준으로 설계해야 한다

예외를 너무 세부적으로 많이 나누면 호출하는 쪽의 코드가 복잡해진다.

```java
catch (DeviceNotFoundException e) {
    // 처리
} catch (DeviceResponseException e) {
    // 처리
} catch (DeviceConnectionException e) {
    // 처리
}
```

호출하는 쪽에서 모든 예외를 같은 방식으로 처리한다면 굳이 여러 예외로 나눌 필요가 없다.

#### 하나의 예외로 감싸기

```java
catch (Exception e) {
    throw new DeviceException("외부 장치 처리 중 오류가 발생했습니다.", e);
}
```

호출자 입장에서 의미 있는 예외 단위로 묶으면 코드가 훨씬 단순해진다.

- 호출자가 어떻게 처리할지 기준으로 예외를 설계한다.
- 불필요하게 많은 예외 타입을 만들지 않는다.
- 외부 라이브러리의 예외를 내부 코드에 그대로 노출하지 않는다.

### 정상 흐름을 정의하라

#### 예외 처리 때문에 코드가 복잡해질 수 있다

모든 예외 상황을 호출부에서 직접 처리하면 정상 흐름이 흐려질 수 있다.

```java
try {
    MealExpenses expenses = expenseReportDAO.getMeals(employee.getId());
    total += expenses.getTotal();
} catch (MealExpensesNotFound e) {
    total += getDefaultMealAmount();
}
```

이 코드는 예외 상황 때문에 정상 계산 로직이 복잡해진다.

#### 특수 사례 객체를 사용하라

예외 대신 기본값을 가진 객체를 반환하면 정상 흐름을 유지할 수 있다.

```java
MealExpenses expenses = expenseReportDAO.getMeals(employee.getId());
total += expenses.getTotal();
```

조회 결과가 없을 경우 `getMeals()` 내부에서 기본 식비 객체를 반환하도록 만들면 호출부는 훨씬 깔끔해진다.

- 호출부의 예외 처리를 줄일 수 있다.
- 정상 흐름이 단순해진다.
- 코드의 가독성이 좋아진다.

### null을 반환하지 마라

#### null 반환은 오류를 유발하기 쉽다

`null`을 반환하면 호출하는 쪽에서 항상 `null` 체크를 해야 한다.

```java
User user = userRepository.findUser(id);

if (user != null) {
    user.updateName("Kim");
}
```

이런 코드가 많아지면 전체 코드가 방어 로직으로 가득 차게 된다.

- `NullPointerException`이 발생하기 쉽다.
- 호출부가 복잡해진다.
- 정상 로직보다 null 체크가 많아진다.

#### 빈 객체나 Optional을 사용하라

```java
Optional<User> user = userRepository.findUser(id);
```

또는 컬렉션의 경우 `null` 대신 빈 리스트를 반환하는 것이 좋다.

```java
public List<User> findUsers() {
    return Collections.emptyList();
}
```

이렇게 하면 호출부에서 불필요한 null 체크를 줄일 수 있다.

### null을 전달하지 마라

#### 메서드 인자로 null을 넘기지 마라

메서드에 `null`을 전달하면 내부에서 방어 코드가 필요해진다.

```java
public void register(User user) {
    if (user == null) {
        throw new IllegalArgumentException("user는 null일 수 없습니다.");
    }

    userRepository.save(user);
}
```

가능하면 `null`을 넘기지 않는 구조로 설계하는 것이 좋다.

- null 허용 여부를 명확히 해야 한다.
- 필요하다면 초기에 예외를 던진다.
- null이 들어올 수 없도록 호출 구조를 설계한다.

### 오류 처리와 비즈니스 로직 분리

#### 핵심 로직이 오류 처리에 묻히면 안 된다

좋은 오류 처리는 단순히 예외를 잡는 것이 아니라, 정상 로직을 읽기 쉽게 만드는 것이다.

```java
public void createOrder(OrderRequest request) {
    validate(request);
    Order order = orderFactory.create(request);
    orderRepository.save(order);
}
```

검증 로직과 예외 처리를 별도 메서드로 분리하면 핵심 흐름이 명확해진다.

```java
private void validate(OrderRequest request) {
    if (request == null) {
        throw new IllegalArgumentException("주문 요청은 null일 수 없습니다.");
    }

    if (request.getProductId() == null) {
        throw new IllegalArgumentException("상품 ID는 필수입니다.");
    }
}
```

- 정상 흐름은 간단하게 유지한다.
- 오류 처리는 별도 책임으로 분리한다.
- 예외 메시지는 구체적으로 작성한다.

### 오류 처리 기준 정리

| 상황 | 좋은 방식 |
|------|----------|
| 오류 상황 표현 | 오류 코드보다 예외 사용 |
| 예외 메시지 | 원인을 알 수 있게 구체적으로 작성 |
| 외부 라이브러리 예외 | 내부 예외로 감싸서 사용 |
| 값이 없을 때 | null보다 Optional 또는 빈 객체 사용 |
| 컬렉션 반환 | null보다 빈 리스트 반환 |
| 비즈니스 로직 | 오류 처리와 분리 |

핵심은 오류를 무시하지 않되, 오류 처리 때문에 코드의 흐름이 망가지지 않도록 설계하는 것이다.

## 개인적인 해석 및 인사이트

이 장을 읽으면서 가장 크게 느낀 점은 오류 처리는 단순히 예외를 잡는 작업이 아니라, 코드의 흐름을 깔끔하게 유지하기 위한 설계의 일부라는 것이었는데 이전에는 오류가 발생할 수 있는 부분마다 `if`문으로 확인하거나, `null`을 반환한 뒤 호출하는 쪽에서 처리하면 된다고 생각했지만, 이런 방식은 코드 전체에 방어 로직을 퍼뜨리고 핵심 로직을 읽기 어렵게 만든다는 점이 인상 깊었다. 특히 오류 코드보다 예외를 사용하라는 내용은 정상 흐름과 예외 흐름을 분리한다는 점에서 코드의 가독성을 크게 높여준다고 느꼈다.

또한 `null`을 반환하거나 전달하지 말라는 내용도 중요하게 다가왔다. `null`은 당장은 편해 보이지만, 결국 호출하는 모든 곳에서 null 체크를 강제하고 작은 실수 하나로 `NullPointerException`을 만들 수 있기 때문에 가능하면 빈 객체, 빈 리스트, `Optional` 등을 활용해 더 안전한 구조로 설계해야겠다고 생각했다.

결국 좋은 오류 처리는 예외를 많이 사용하는 것이 아니라, 오류 상황을 명확하게 표현하고 정상 로직을 방해하지 않도록 분리하는 것이라고 느꼈다. 오류 처리를 깔끔하게 설계하면 코드의 안정성뿐만 아니라 유지보수성과 가독성도 함께 좋아진다는 점을 배운 장이었다.
