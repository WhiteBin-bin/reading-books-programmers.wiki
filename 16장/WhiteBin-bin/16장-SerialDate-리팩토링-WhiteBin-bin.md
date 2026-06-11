<img width="700" height="458" alt="image" src="https://github.com/user-attachments/assets/a13bfa42-451c-4700-a944-33a1edf254fa" />

## 핵심 개념 정리

### SerialDate 리팩터링

핵심은 남이 작성한 코드라 하더라도 그대로 받아들이는 것이 아니라, 이름이 적절한지, 책임이 너무 많지는 않은지, 불필요한 상속이나 중복은 없는지, 테스트하기 쉬운 구조인지 계속 살펴봐야 한다는 점이다.

특히 날짜를 다루는 코드는 예외 상황이 많고 규칙도 복잡하기 때문에, 이름과 책임이 조금만 흐려져도 코드를 이해하기 어려워진다.

- 기존 코드도 비판적으로 읽어야 한다.
- 이름이 잘못되면 클래스의 책임도 흐려진다.
- 날짜 같은 도메인은 규칙이 많아서 테스트가 중요하다.
- 리팩터링은 코드를 비난하는 일이 아니라 더 안전하게 만드는 일이다.

### 이름이 클래스의 책임을 결정한다

#### 잘못된 이름은 잘못된 이해를 만든다

클래스 이름은 그 클래스가 어떤 책임을 가지는지 알려주는 가장 중요한 단서다.

예를 들어 날짜를 표현하는 클래스가 있다고 하자.

```java
public abstract class SerialDate {
    public abstract int getDayOfMonth();

    public abstract int getMonth();

    public abstract int getYear();
}
```

`SerialDate`라는 이름은 날짜를 일련번호로 표현한다는 느낌을 주지만, 실제로 이 클래스가 날짜 자체를 표현하는 역할이라면 이름이 모호할 수 있다.

사용하는 입장에서는 이 클래스가 날짜인지, 날짜 번호인지, 날짜 계산 도구인지 바로 알기 어렵다.

```java
public class DateValue {
    private final int year;
    private final int month;
    private final int day;

    public DateValue(int year, int month, int day) {
        validate(year, month, day);

        this.year = year;
        this.month = month;
        this.day = day;
    }
}
```

이처럼 이름을 날짜 값 자체를 표현하는 방향으로 바꾸면 클래스의 책임이 더 분명해진다.

좋은 이름은 단순히 예쁜 이름이 아니라, 코드를 읽는 사람이 잘못된 가정을 하지 않도록 막아주는 장치다.

- 클래스 이름은 책임을 설명해야 한다.
- 이름이 모호하면 사용하는 사람도 역할을 오해할 수 있다.
- 이름이 잘못되면 설계 전체가 흐려질 수 있다.
- 리팩터링에서 이름 변경은 매우 중요한 작업이다.

### 추상 클래스가 항상 좋은 것은 아니다

#### 상속이 필요하지 않다면 단순한 클래스가 낫다

코드를 설계할 때 공통 기능을 추상 클래스로 만들고 싶을 때가 있다.

하지만 실제로 구현체가 하나뿐이거나, 상속을 통해 얻는 이점이 없다면 추상 클래스는 오히려 구조를 복잡하게 만들 수 있다.

```java
public abstract class DateBase {
    public abstract int getYear();

    public abstract int getMonth();

    public abstract int getDay();
}
```

```java
public class DefaultDate extends DateBase {
    private final int year;
    private final int month;
    private final int day;

    public DefaultDate(int year, int month, int day) {
        this.year = year;
        this.month = month;
        this.day = day;
    }

    @Override
    public int getYear() {
        return year;
    }

    @Override
    public int getMonth() {
        return month;
    }

    @Override
    public int getDay() {
        return day;
    }
}
```

이 구조는 확장 가능해 보이지만, 실제로 다양한 구현체가 필요하지 않다면 불필요한 계층이 된다.

단순한 값 객체로 충분한 경우에는 상속보다 조합이나 단일 클래스를 사용하는 편이 더 읽기 쉽다.

```java
public class DateValue {
    private final int year;
    private final int month;
    private final int day;

    public DateValue(int year, int month, int day) {
        validate(year, month, day);

        this.year = year;
        this.month = month;
        this.day = day;
    }
}
```

상속은 강력하지만 비용도 있다. 불필요한 추상화는 코드를 더 유연하게 만드는 것이 아니라, 읽는 사람에게 더 많은 구조를 이해하도록 요구한다.

- 추상 클래스는 필요할 때만 사용해야 한다.
- 구현체가 하나뿐이면 상속 구조가 과할 수 있다.
- 불필요한 계층은 코드 이해 비용을 높인다.
- 단순한 값 표현에는 단순한 클래스가 더 적절할 수 있다.

### 책임을 한 클래스에 몰아넣지 마라

#### 날짜 값과 날짜 계산은 다른 책임이다

날짜 클래스가 날짜 값을 저장하는 일과 날짜 계산 규칙을 모두 담당하면 클래스가 쉽게 비대해진다.

```java
public class DateValue {
    private final int year;
    private final int month;
    private final int day;

    public boolean isLeapYear() {
        return year % 4 == 0 && year % 100 != 0 || year % 400 == 0;
    }

    public int getLastDayOfMonth() {
        if (month == 2 && isLeapYear()) {
            return 29;
        }

        if (month == 2) {
            return 28;
        }

        if (month == 4 || month == 6 || month == 9 || month == 11) {
            return 30;
        }

        return 31;
    }

    public DateValue nextDay() {
        if (day < getLastDayOfMonth()) {
            return new DateValue(year, month, day + 1);
        }

        if (month < 12) {
            return new DateValue(year, month + 1, 1);
        }

        return new DateValue(year + 1, 1, 1);
    }
}
```

이 코드는 동작할 수 있지만, 날짜 값 표현, 윤년 판단, 월별 마지막 날짜 계산, 다음 날짜 계산이 모두 한 클래스에 들어 있다.

처음에는 편하지만 시간이 지나면 클래스가 날짜와 관련된 모든 정책을 떠안게 된다.

일부 계산은 별도 유틸리티나 정책 객체로 분리할 수 있다.

```java
public class DateRules {
    public boolean isLeapYear(int year) {
        return year % 4 == 0 && year % 100 != 0 || year % 400 == 0;
    }

    public int lastDayOfMonth(int year, int month) {
        if (month == 2) {
            return isLeapYear(year) ? 29 : 28;
        }

        if (month == 4 || month == 6 || month == 9 || month == 11) {
            return 30;
        }

        return 31;
    }
}
```

```java
public class DateValue {
    private final int year;
    private final int month;
    private final int day;
    private final DateRules dateRules;

    public DateValue(int year, int month, int day, DateRules dateRules) {
        this.dateRules = dateRules;
        validate(year, month, day);

        this.year = year;
        this.month = month;
        this.day = day;
    }
}
```

책임을 분리하면 각 클래스가 왜 변경되는지 더 분명해지고, 테스트할 대상도 작아진다.

- 날짜 값 표현과 날짜 계산 규칙은 분리할 수 있다.
- 하나의 클래스가 너무 많은 일을 하면 변경에 취약해진다.
- 책임을 나누면 테스트 대상이 작아진다.
- 클래스는 가능한 한 하나의 이유로 변경되어야 한다.

### 매직 넘버를 의미 있는 이름으로 바꿔라

#### 숫자 자체보다 숫자의 의미가 중요하다

날짜 코드는 숫자가 많이 등장한다.

```java
if (month == 2) {
    return 28;
}

if (month == 4 || month == 6 || month == 9 || month == 11) {
    return 30;
}
```

이 코드를 보면 2, 4, 6, 9, 11이 각각 어떤 의미인지 알고 있어야 한다.

날짜에 익숙하면 이해할 수 있지만, 코드 자체가 의미를 설명하지는 않는다.

상수를 사용하면 숫자의 의미를 더 분명하게 만들 수 있다.

```java
private static final int FEBRUARY = 2;
private static final int APRIL = 4;
private static final int JUNE = 6;
private static final int SEPTEMBER = 9;
private static final int NOVEMBER = 11;

private static final int DAYS_IN_SHORT_MONTH = 30;
private static final int DAYS_IN_FEBRUARY = 28;
private static final int DAYS_IN_LEAP_FEBRUARY = 29;
```

```java
public int lastDayOfMonth(int year, int month) {
    if (month == FEBRUARY) {
        return isLeapYear(year) ? DAYS_IN_LEAP_FEBRUARY : DAYS_IN_FEBRUARY;
    }

    if (month == APRIL || month == JUNE || month == SEPTEMBER || month == NOVEMBER) {
        return DAYS_IN_SHORT_MONTH;
    }

    return 31;
}
```

상수는 코드의 의미를 드러내고, 같은 값이 여러 곳에서 반복되는 것도 줄여준다.

- 매직 넘버는 의미를 숨긴다.
- 숫자의 의미가 중요하면 상수로 이름을 붙여야 한다.
- 상수는 중복을 줄이고 변경 지점을 모아준다.
- 날짜처럼 규칙이 많은 도메인에서는 의미 있는 이름이 더 중요하다.

### 경계값을 반드시 테스트하라

#### 날짜 코드는 경계에서 자주 깨진다

날짜 관련 코드는 대부분 평범한 날짜에서는 잘 동작하지만, 월말, 연말, 윤년 같은 경계에서 문제가 생기기 쉽다.

```java
public DateValue nextDay() {
    if (day < 31) {
        return new DateValue(year, month, day + 1);
    }

    return new DateValue(year, month + 1, 1);
}
```

이 코드는 1월 15일 같은 날짜에서는 잘 동작하지만, 2월이나 4월 같은 달에서는 문제가 생길 수 있다.

테스트는 이런 경계값을 확인해야 한다.

```java
class DateValueTest {
    @Test
    void 일반적인_날짜의_다음날을_구한다() {
        DateValue date = new DateValue(2026, 6, 10);

        assertEquals(new DateValue(2026, 6, 11), date.nextDay());
    }

    @Test
    void 월말의_다음날은_다음달_1일이다() {
        DateValue date = new DateValue(2026, 6, 30);

        assertEquals(new DateValue(2026, 7, 1), date.nextDay());
    }

    @Test
    void 연말의_다음날은_다음해_1월_1일이다() {
        DateValue date = new DateValue(2026, 12, 31);

        assertEquals(new DateValue(2027, 1, 1), date.nextDay());
    }

    @Test
    void 윤년의_2월_28일_다음날은_2월_29일이다() {
        DateValue date = new DateValue(2024, 2, 28);

        assertEquals(new DateValue(2024, 2, 29), date.nextDay());
    }
}
```

테스트는 정상적인 예제뿐 아니라 코드가 깨지기 쉬운 지점을 확인해야 한다.

- 날짜 코드는 경계값에서 버그가 자주 발생한다.
- 월말, 연말, 윤년은 반드시 테스트해야 한다.
- 일반적인 입력만 테스트하면 중요한 버그를 놓칠 수 있다.
- 리팩터링 전에는 기존 동작을 테스트로 고정해야 한다.

### 검증 로직을 명확히 하라

#### 잘못된 객체가 만들어지지 않게 막아야 한다

날짜 객체는 존재할 수 없는 날짜를 허용하면 안 된다.

```java
DateValue date = new DateValue(2026, 2, 31);
```

이런 객체가 만들어지면 이후 계산은 모두 위험해진다.

생성 시점에 검증하면 잘못된 상태를 초기에 막을 수 있다.

```java
private void validate(int year, int month, int day) {
    validateMonth(month);
    validateDay(year, month, day);
}

private void validateMonth(int month) {
    if (month < 1 || month > 12) {
        throw new IllegalArgumentException("월은 1부터 12 사이여야 합니다: " + month);
    }
}
```

```java
private void validateDay(int year, int month, int day) {
    int lastDay = dateRules.lastDayOfMonth(year, month);

    if (day < 1 || day > lastDay) {
        throw new IllegalArgumentException("해당 월에 존재하지 않는 일자입니다: " + day);
    }
}
```

검증 책임을 메서드로 분리하면 생성자는 객체 생성 흐름을 보여주고, 세부 검증은 각 메서드가 맡는다.

- 잘못된 상태의 객체가 만들어지지 않게 해야 한다.
- 생성자에서 핵심 불변식을 검증할 수 있다.
- 검증 로직도 이름 있는 메서드로 분리하면 읽기 쉽다.
- 예외 메시지는 어떤 값이 문제인지 알려줘야 한다.

### API는 사용하는 쪽에서 자연스럽게 읽혀야 한다

#### 호출 코드가 어색하면 설계를 의심하라

좋은 클래스는 내부 구조뿐 아니라 사용하는 코드도 자연스럽게 읽혀야 한다.

```java
DateValue date = new DateValue(2026, 6, 10);

if (date.getMonth() == 6 && date.getDay() == 10) {
    System.out.println("오늘입니다.");
}
```

이 코드는 동작하지만, 날짜 비교를 사용하는 쪽에서 직접 처리하고 있다.

날짜 객체가 비교 책임을 제공하면 호출 코드가 더 명확해질 수 있다.

```java
public boolean isSameDay(DateValue other) {
    return year == other.year
            && month == other.month
            && day == other.day;
}
```

```java
DateValue today = new DateValue(2026, 6, 10);
DateValue target = new DateValue(2026, 6, 10);

if (today.isSameDay(target)) {
    System.out.println("같은 날짜입니다.");
}
```

API는 내부 구현을 노출하기보다, 사용자가 하고 싶은 일을 자연스럽게 표현할 수 있게 도와야 한다.

- 좋은 API는 호출 코드가 자연스럽게 읽힌다.
- 사용하는 쪽에서 내부 값을 너무 많이 꺼내면 책임이 새고 있을 수 있다.
- 객체가 스스로 표현할 수 있는 동작은 메서드로 제공할 수 있다.
- 호출 코드를 읽어보면 설계의 문제를 발견할 수 있다.

### 불필요한 주석보다 코드 자체를 개선하라

#### 주석으로 설명해야 한다면 이름을 먼저 의심하라

코드가 복잡하면 주석을 달고 싶어진다.

```java
// 윤년이면 2월은 29일이고 아니면 28일이다
if (month == 2) {
    if (year % 4 == 0 && year % 100 != 0 || year % 400 == 0) {
        return 29;
    }

    return 28;
}
```

이 주석은 코드가 하는 일을 설명하고 있지만, 코드 자체의 의도를 더 잘 드러낼 수도 있다.

```java
if (isFebruary(month)) {
    return isLeapYear(year) ? DAYS_IN_LEAP_FEBRUARY : DAYS_IN_FEBRUARY;
}
```

```java
private boolean isFebruary(int month) {
    return month == FEBRUARY;
}
```

주석이 항상 나쁜 것은 아니지만, 주석이 코드의 부족한 표현력을 보완하고 있다면 먼저 이름과 구조를 개선할 수 있는지 봐야 한다.

- 주석보다 좋은 이름이 더 강력할 때가 많다.
- 코드가 스스로 설명하도록 만드는 것이 좋다.
- 주석은 코드와 함께 유지보수되지 않으면 거짓말이 될 수 있다.
- 설명이 필요한 조건식은 메서드로 분리할 수 있다.

### 기존 코드를 존중하되 그대로 믿지는 마라

#### 리팩터링은 비난이 아니라 개선이다

기존 코드를 읽다 보면 이상한 이름, 복잡한 구조, 부족한 테스트를 발견할 수 있다.

하지만 그것이 곧 작성자가 못했다는 뜻은 아니다. 당시의 요구사항, 시간, 환경에서는 합리적인 선택이었을 수 있다.

중요한 것은 현재의 관점에서 코드를 더 안전하고 읽기 쉽게 만들 수 있는지 판단하는 것이다.

```java
// 오래된 코드
public int calc(int y, int m, int d) {
    // 날짜 계산
}
```

이 코드를 바로 갈아엎기보다 먼저 동작을 테스트로 고정하고, 이름을 바꾸고, 작은 메서드로 나누는 식으로 접근해야 한다.

```java
public int calculateSerialDayNumber(int year, int month, int day) {
    validate(year, month, day);

    return calculateDaysBeforeYear(year)
            + calculateDaysBeforeMonth(year, month)
            + day;
}
```

기존 코드를 개선할 때는 감정적으로 판단하기보다, 테스트와 작은 변경을 기반으로 안전하게 접근해야 한다.

- 기존 코드에는 당시의 맥락이 있다.
- 리팩터링은 코드를 비난하는 작업이 아니다.
- 먼저 테스트로 현재 동작을 고정해야 한다.
- 작은 변경을 반복하면서 안전하게 개선해야 한다.

### 16장 흐름 정리

| 단계 | 설명 |
|------|------|
| 기존 코드 읽기 | 현재 코드가 어떤 책임을 가지고 있는지 파악한다 |
| 이름 검토 | 클래스, 메서드, 변수 이름이 의도를 드러내는지 확인한다 |
| 구조 검토 | 불필요한 상속이나 추상화가 있는지 살펴본다 |
| 책임 분리 | 날짜 값, 날짜 규칙, 날짜 계산 책임을 구분한다 |
| 매직 넘버 제거 | 의미 없는 숫자에 이름을 붙여 코드 의도를 드러낸다 |
| 경계값 테스트 | 월말, 연말, 윤년처럼 깨지기 쉬운 지점을 테스트한다 |
| 검증 강화 | 잘못된 날짜 객체가 만들어지지 않도록 막는다 |
| API 사용성 확인 | 호출 코드가 자연스럽게 읽히는지 확인한다 |
| 주석보다 코드 개선 | 설명이 필요한 부분은 이름과 메서드로 표현한다 |
| 점진적 리팩터링 | 테스트를 기반으로 작게 바꾸며 구조를 개선한다 |

좋은 리팩터링은 기존 코드를 무작정 새로 짜는 것이 아니라, 현재 동작을 보존하면서 이름, 책임, 구조, 테스트를 조금씩 개선하는 과정이다. 16장은 실제 날짜 라이브러리 코드를 통해 기존 코드를 읽고 판단하고 개선하는 태도가 왜 중요한지 보여준다.

## 개인적인 해석 및 인사이트

특히 날짜처럼 규칙과 예외가 많은 도메인에서는 이름이 조금만 모호해도 코드의 책임을 오해하기 쉽고, 월말이나 윤년 같은 경계값을 테스트하지 않으면 겉으로는 멀쩡해 보여도 실제로는 위험한 코드가 될 수 있다는 점이 중요하게 다가왔다.

결국 클린 코드 16장에서 말하는 SerialDate 리팩터링은 기존 코드를 그대로 믿거나 한 번에 갈아엎는 것이 아니라, 테스트로 동작을 보호하면서 이름을 명확히 하고, 불필요한 구조를 줄이고, 책임을 나누는 과정을 통해 코드를 더 신뢰할 수 있는 상태로 만들어 가는 태도라고 느꼈다.
