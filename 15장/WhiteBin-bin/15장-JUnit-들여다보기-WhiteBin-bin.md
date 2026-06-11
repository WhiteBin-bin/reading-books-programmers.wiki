<img width="800" height="934" alt="image" src="https://github.com/user-attachments/assets/1ce20ff3-907b-4a99-b246-6064937e8b6b" />

## 핵심 개념 정리

### JUnit 내부 살펴보기

유명한 라이브러리의 코드라고 해서 처음부터 완벽한 것이 아니라는 점인데 잘 만들어진 코드도 계속 읽고, 이름을 다듬고, 중복을 줄이고, 의도를 더 분명하게 만들면서 깨끗한 코드에 가까워진다.

특히 테스트 프레임워크는 개발자가 신뢰하고 사용하는 도구이기 때문에 내부 코드도 단순히 동작만 하는 것이 아니라, 읽기 쉽고 유지보수하기 좋아야 한다.

- 좋은 코드도 계속 개선될 수 있다.
- 오픈소스 코드도 리팩터링 대상이 될 수 있다.
- 코드의 의도는 이름과 구조를 통해 드러나야 한다.
- 테스트 프레임워크의 내부 구조도 읽기 쉬워야 한다.

### 좋은 코드도 다시 읽어봐야 한다

#### 동작하는 코드와 읽기 좋은 코드는 다르다

프로그램이 정상적으로 동작한다고 해서 그 코드가 항상 읽기 좋은 것은 아니다.

예를 들어 두 문자열을 비교해서 차이를 알려주는 코드를 작성한다고 하면 처음에는 조건문으로 빠르게 구현할 수 있다.

```java
public class ComparisonCompactor {
    private final String expected;
    private final String actual;

    public ComparisonCompactor(String expected, String actual) {
        this.expected = expected;
        this.actual = actual;
    }

    public String compact() {
        if (expected == null || actual == null) {
            return "비교할 수 없습니다.";
        }

        if (expected.equals(actual)) {
            return expected;
        }

        return "expected:<" + expected + "> but was:<" + actual + ">";
    }
}
```

이 코드는 단순한 상황에서는 동작하지만, 문자열이 길어지고 중간 일부만 다를 때는 결과가 너무 길어질 수 있어서 차이가 나는 부분을 중심으로 앞뒤 일부만 보여주는 기능이 필요해진다.

```java
public String compact() {
    if (expected == null || actual == null) {
        return "비교할 수 없습니다.";
    }

    if (expected.equals(actual)) {
        return expected;
    }

    int index = 0;
    while (index < expected.length()
            && index < actual.length()
            && expected.charAt(index) == actual.charAt(index)) {
        index++;
    }

    return "expected:<..." + expected.substring(index) + "> but was:<..." + actual.substring(index) + ">";
}
```

기능은 늘어났지만 코드의 의도는 점점 흐려진다.

이처럼 코드는 기능이 추가되면서 자연스럽게 복잡해지기 때문에, 동작하는 상태에서 멈추지 말고 다시 읽어보며 구조를 정리해야 한다.

- 동작하는 코드가 곧 깨끗한 코드는 아니다.
- 기능이 늘어나면 코드의 의도가 흐려질 수 있다.
- 읽기 어려운 부분은 이름과 메서드 추출로 개선할 수 있다.
- 좋은 코드는 한 번 작성하고 끝나는 것이 아니라 계속 다듬는 결과물이다.

### 이름은 의도를 드러내야 한다

#### 변수 이름이 흐리면 코드 흐름도 흐려진다

코드를 읽기 어렵게 만드는 가장 흔한 원인 중 하나는 모호한 이름이다.

```java
int p = 0;
int s = 0;

while (p < expected.length()
        && p < actual.length()
        && expected.charAt(p) == actual.charAt(p)) {
    p++;
}

while (s < expected.length() - p
        && s < actual.length() - p
        && expected.charAt(expected.length() - 1 - s) == actual.charAt(actual.length() - 1 - s)) {
    s++;
}
```

이 코드에서 `p`와 `s`가 무엇을 의미하는지 바로 알기 어려워서 조금만 이름을 바꿔도 코드의 목적이 훨씬 선명해진다.

```java
int prefixLength = 0;
int suffixLength = 0;

while (prefixLength < expected.length()
        && prefixLength < actual.length()
        && expected.charAt(prefixLength) == actual.charAt(prefixLength)) {
    prefixLength++;
}

while (suffixLength < expected.length() - prefixLength
        && suffixLength < actual.length() - prefixLength
        && expected.charAt(expected.length() - 1 - suffixLength)
        == actual.charAt(actual.length() - 1 - suffixLength)) {
    suffixLength++;
}
```

이름이 좋아지면 주석이 없어도 코드가 어떤 값을 계산하는지 이해하기 쉬워지는데 특히 테스트 실패 메시지처럼 개발자가 자주 보게 되는 결과를 만드는 코드는, 내부 변수 이름도 결과의 의미와 잘 맞아야 한다.

- 짧은 이름이 항상 좋은 이름은 아니다.
- 변수 이름은 값의 역할을 설명해야 한다.
- 이름을 바꾸는 것만으로도 코드 이해도가 높아진다.
- 모호한 이름은 리팩터링 과정에서 계속 개선해야 한다.

### 조건문보다 의도를 드러내는 메서드를 사용하라

#### 복잡한 판단은 이름 있는 메서드로 분리하라

조건식이 길어지면 코드를 읽는 사람이 조건의 의미를 직접 해석해야 한다.

```java
if (expected == null || actual == null || expected.equals(actual)) {
    return expected;
}
```

이 정도는 읽을 수 있지만 조건이 더 길어지면 의도가 잘 보이지 않는다.

```java
if (expected != null
        && actual != null
        && expected.length() > 0
        && actual.length() > 0
        && !expected.equals(actual)) {
    return compactDifference();
}
```

이 조건은 하나씩 읽어야 의미를 알 수 있다.

메서드로 분리하면 조건의 의도를 이름으로 표현할 수 있다.

```java
public String compact() {
    if (shouldNotCompact()) {
        return expected;
    }

    return compactDifference();
}

private boolean shouldNotCompact() {
    return expected == null || actual == null || expected.equals(actual);
}
```

```java
private String compactDifference() {
    int prefixLength = findCommonPrefixLength();
    int suffixLength = findCommonSuffixLength(prefixLength);

    return formatCompactMessage(prefixLength, suffixLength);
}
```

이렇게 하면 `compact()` 메서드는 전체 흐름을 보여주고, 세부 계산은 하위 메서드가 담당한다.

- 긴 조건문은 의도를 숨길 수 있다.
- 조건의 의미를 메서드 이름으로 표현하면 읽기 쉬워진다.
- 상위 메서드는 전체 흐름을 보여주는 것이 좋다.
- 세부 구현은 작은 메서드로 내려보낼 수 있다.

### 하나의 메서드는 하나의 추상화 수준을 유지해야 한다

#### 계산, 판단, 출력 형식을 한곳에 섞지 마라

읽기 어려운 메서드는 보통 여러 수준의 작업을 한 번에 처리한다.

```java
public String compact() {
    int prefixLength = 0;

    while (prefixLength < expected.length()
            && prefixLength < actual.length()
            && expected.charAt(prefixLength) == actual.charAt(prefixLength)) {
        prefixLength++;
    }

    int suffixLength = 0;

    while (suffixLength < expected.length() - prefixLength
            && suffixLength < actual.length() - prefixLength
            && expected.charAt(expected.length() - 1 - suffixLength)
            == actual.charAt(actual.length() - 1 - suffixLength)) {
        suffixLength++;
    }

    String expectedPart = expected.substring(prefixLength, expected.length() - suffixLength);
    String actualPart = actual.substring(prefixLength, actual.length() - suffixLength);

    return "expected:<..." + expectedPart + "...> but was:<..." + actualPart + "...>";
}
```

이 메서드는 공통 접두사 계산, 공통 접미사 계산, 차이 부분 추출, 메시지 포맷팅을 모두 처리한다.

각 작업을 분리하면 전체 흐름이 더 잘 보인다.

```java
public String compact() {
    if (shouldNotCompact()) {
        return expected;
    }

    int prefixLength = findCommonPrefixLength();
    int suffixLength = findCommonSuffixLength(prefixLength);

    return buildMessage(prefixLength, suffixLength);
}
```

```java
private int findCommonPrefixLength() {
    int prefixLength = 0;

    while (prefixLength < expected.length()
            && prefixLength < actual.length()
            && expected.charAt(prefixLength) == actual.charAt(prefixLength)) {
        prefixLength++;
    }

    return prefixLength;
}
```

```java
private String buildMessage(int prefixLength, int suffixLength) {
    String expectedDifference = expected.substring(prefixLength, expected.length() - suffixLength);
    String actualDifference = actual.substring(prefixLength, actual.length() - suffixLength);

    return "expected:<..." + expectedDifference + "...> but was:<..." + actualDifference + "...>";
}
```

분리된 메서드는 각각 하나의 일을 하기 때문에 테스트하기도 쉽고, 문제가 생겼을 때 원인을 찾기도 쉽다.

- 하나의 메서드에 여러 수준의 작업을 섞지 않는다.
- 상위 메서드는 흐름을 보여주고, 하위 메서드는 세부 계산을 맡는다.
- 메서드 추출은 코드의 의도를 드러내는 중요한 리팩터링이다.
- 작은 메서드는 읽기 쉽고 테스트하기 쉽다.

### 중복된 표현을 줄여라

#### 같은 개념은 한곳에서 관리해야 한다

비슷한 문자열 조립 코드가 여러 곳에 있으면 형식이 바뀔 때 여러 곳을 수정해야 한다.

```java
public String buildExpectedMessage(String value) {
    return "expected:<" + value + ">";
}

public String buildActualMessage(String value) {
    return "but was:<" + value + ">";
}
```

처음에는 문제가 없어 보이지만 메시지 형식이 바뀌면 두 메서드를 함께 확인해야 한다.

공통 형식을 메서드 하나로 묶으면 변경 지점이 줄어든다.

```java
private String formatValue(String label, String value) {
    return label + ":<" + value + ">";
}
```

```java
public String buildMessage(String expectedValue, String actualValue) {
    return formatValue("expected", expectedValue)
            + " but "
            + formatValue("was", actualValue);
}
```

중복 제거는 단순히 코드 줄을 줄이는 작업이 아니라, 같은 정책과 같은 표현 규칙을 한곳으로 모으는 작업이다.

- 중복은 변경 지점을 늘린다.
- 같은 형식이나 규칙은 한곳에서 관리하는 것이 좋다.
- 중복 제거는 코드의 개념을 더 분명하게 만든다.
- 작은 중복도 계속 쌓이면 유지보수를 어렵게 만든다.

### 테스트 코드는 실패를 잘 설명해야 한다

#### 테스트 실패 메시지도 개발자 경험이다

JUnit 같은 테스트 도구는 실패했을 때 개발자에게 정보를 알려주는 역할을 한다.

테스트가 실패했는데 메시지가 불친절하면, 개발자는 실패 원인을 찾기 위해 더 많은 시간을 써야 한다.

```java
assertEquals("hello world", "hello java");
```

단순히 두 값이 다르다고만 알려주면 어디가 다른지 바로 파악하기 어렵다.

그래서 실패 메시지는 기대값과 실제값의 차이를 잘 보여줘야 한다.

```java
public String compactDifference(String expected, String actual) {
    int prefixLength = findCommonPrefixLength(expected, actual);

    return "expected:<..."
            + expected.substring(prefixLength)
            + "> but was:<..."
            + actual.substring(prefixLength)
            + ">";
}
```

실패 메시지 생성 코드는 사용자에게 직접 노출되는 결과를 만들기 때문에, 내부 구현뿐 아니라 출력 결과의 가독성도 중요하다.

- 테스트 도구는 실패 원인을 쉽게 파악하게 해줘야 한다.
- 실패 메시지는 개발자가 읽는 중요한 인터페이스다.
- 출력 결과를 만드는 코드도 깨끗해야 한다.
- 테스트 실패 경험이 좋아지면 디버깅 시간이 줄어든다.

### 리팩터링은 작은 단계로 진행하라

#### 한 번에 전체 구조를 바꾸지 마라

코드를 개선할 때 한 번에 크게 바꾸면 문제가 생겼을 때 원인을 찾기 어렵다.

더 좋은 방법은 작은 단위로 바꾸고 그때마다 테스트를 확인하는 것이다.

```java
// 1단계: 모호한 변수명 변경
int p = 0;
```

```java
int prefixLength = 0;
```

```java
// 2단계: 반복되는 계산을 메서드로 추출
private int findCommonPrefixLength() {
    // 공통 접두사 길이 계산
}
```

```java
// 3단계: 메시지 생성 로직 분리
private String buildMessage(int prefixLength, int suffixLength) {
    // 실패 메시지 생성
}
```

작은 변경은 리뷰하기 쉽고, 테스트 실패 시 원인을 좁히기도 쉽다.

중요한 점은 리팩터링이 거창한 재설계가 아니라, 이름을 조금 바꾸고, 메서드를 조금 나누고, 중복을 조금 제거하는 작은 개선의 반복이라는 점이다.

- 리팩터링은 작은 단계로 진행해야 한다.
- 작은 변경은 실패 원인을 찾기 쉽다.
- 각 단계마다 테스트로 동작을 확인해야 한다.
- 깨끗한 코드는 작은 개선이 쌓인 결과다.

### 15장 흐름 정리

| 단계 | 설명 |
|------|------|
| 실제 코드 읽기 | JUnit 같은 실제 코드도 개선할 지점을 찾을 수 있다 |
| 의도 파악 | 코드가 무엇을 하려는지 먼저 이해한다 |
| 이름 개선 | 모호한 변수와 메서드 이름을 의도가 드러나게 바꾼다 |
| 메서드 추출 | 긴 계산이나 조건식을 작은 메서드로 나눈다 |
| 추상화 수준 정리 | 상위 흐름과 세부 구현을 섞지 않는다 |
| 중복 제거 | 같은 형식과 규칙을 한곳으로 모은다 |
| 출력 결과 확인 | 테스트 실패 메시지처럼 사용자가 보는 결과도 읽기 쉽게 만든다 |
| 테스트 실행 | 리팩터링 후에도 기존 동작이 유지되는지 확인한다 |
| 작은 개선 반복 | 한 번에 완성하려 하지 않고 조금씩 개선한다 |

좋은 코드는 처음부터 완벽하게 만들어지는 것이 아니라, 실제 코드를 읽고 문제를 발견하고 작은 단위로 고치면서 만들어진다. 클린 코드 15장은 JUnit 내부 코드를 통해 읽기 좋은 이름, 작은 메서드, 중복 제거, 테스트 기반 리팩터링이 왜 중요한지 보여준다.

## 개인적인 해석 및 인사이트

테스트 코드는 단순히 기능이 맞는지 확인하는 도구를 넘어서, 실패했을 때 개발자가 문제를 빠르게 이해할 수 있도록 도와야 한다는 점이 중요하게 느껴졌고 테스트 프레임워크 내부의 코드도 사용자에게 보이는 메시지와 내부 구조를 함께 고려해야 한다고 이해했다.

결국 클린 코드 15장에서 말하는 JUnit 내부 살펴보기는 좋은 코드란 특별한 기술로 한 번에 만들어지는 것이 아니라, 이름을 명확히 하고, 메서드를 작게 나누고, 중복을 줄이고, 테스트를 기반으로 안전하게 개선하는 과정을 통해 계속 다듬어지는 결과라는 점을 보여주는 장이라고 느꼈다.
