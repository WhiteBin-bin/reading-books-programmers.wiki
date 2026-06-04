<img width="808" height="708" alt="image" src="https://github.com/user-attachments/assets/ae691a5b-15a0-451c-93e2-079bdca8345f" />

## 핵심 개념 정리

### 점진적인 개선

점진적인 개선은 처음부터 완벽한 코드를 만들려고 하기보다, 동작하는 코드를 만든 뒤 테스트를 기반으로 조금씩 구조를 개선해 나가는 방식이다.

클린 코드 14장에서 말하는 핵심은 깨끗한 코드는 한 번에 완성되는 것이 아니라는 점인데 처음에는 기능을 구현하는 데 집중할 수 있지만, 그 상태에서 멈추면 코드가 점점 복잡해지기 때문에 동작을 보장하는 테스트를 만든 뒤, 중복을 제거하고, 책임을 나누고, 이름을 개선하면서 코드를 점진적으로 깨끗하게 만들어야 한다.

좋은 개발자는 처음부터 완벽한 코드를 작성하는 사람이 아니라, 지저분해진 코드를 알아보고 안전하게 개선할 수 있는 사람이다.

- 깨끗한 코드는 한 번에 만들어지지 않는다.
- 먼저 동작하게 만들고, 테스트로 보호한 뒤, 구조를 개선한다.
- 리팩터링은 기능을 바꾸는 작업이 아니라 구조를 개선하는 작업이다.
- 점진적인 개선은 코드를 안전하게 성장시키는 방법이다.

### 처음부터 깨끗한 코드는 나오기 어렵다

#### 기능 구현과 구조 개선은 분리해서 생각하라

처음 코드를 작성할 때는 문제를 이해하는 과정이 함께 진행되기 때문에 처음부터 완벽한 구조를 잡기는 어렵다.

예를 들어 명령줄 인자를 파싱하는 기능을 만든다고 하면 처음에는 문자열을 읽고 조건문으로 처리하는 방식으로 빠르게 시작할 수 있다.

```java
public class Args {
    private final String[] args;

    public Args(String[] args) {
        this.args = args;
    }

    public boolean hasLogging() {
        for (String arg : args) {
            if (arg.equals("-l")) {
                return true;
            }
        }

        return false;
    }

    public int getPort() {
        for (int i = 0; i < args.length; i++) {
            if (args[i].equals("-p")) {
                return Integer.parseInt(args[i + 1]);
            }
        }

        return 8080;
    }
}
```

처음에는 이 정도 코드로도 동작할 수 있지만 옵션이 늘어나면 조건문과 반복문이 계속 늘어나고, 파싱 규칙이 클래스 하나에 몰리게 된다.

```java
public String getDirectory() {
    for (int i = 0; i < args.length; i++) {
        if (args[i].equals("-d")) {
            return args[i + 1];
        }
    }

    return ".";
}
```

이런 코드가 계속 추가되면 처음에는 단순했던 클래스가 금방 복잡해져서 기능을 동작하게 만든 뒤에는 구조를 다시 봐야 한다.

- 처음 작성한 코드는 문제를 이해하는 과정의 결과물이다.
- 기능 구현 코드가 그대로 좋은 설계가 되는 것은 아니다.
- 옵션과 조건이 늘어날수록 구조 개선이 필요해진다.
- 동작하는 코드에서 멈추지 말고 읽기 좋은 코드로 바꿔야 한다.

### 테스트가 먼저 있어야 한다

#### 테스트는 리팩터링의 안전장치다

점진적인 개선을 하려면 테스트가 필요하고 테스트가 없으면 코드를 고친 뒤 기능이 그대로 동작하는지 확신하기 어렵다.

```java
class ArgsTest {
    @Test
    void 로깅_옵션을_읽는다() {
        Args args = new Args(new String[]{"-l"});

        assertTrue(args.hasLogging());
    }

    @Test
    void 포트_옵션을_읽는다() {
        Args args = new Args(new String[]{"-p", "9090"});

        assertEquals(9090, args.getPort());
    }

    @Test
    void 포트_옵션이_없으면_기본값을_사용한다() {
        Args args = new Args(new String[]{});

        assertEquals(8080, args.getPort());
    }
}
```

이런 테스트가 있으면 내부 구조를 바꿔도 외부 동작이 유지되는지 확인할 수 있다.

리팩터링의 핵심은 기능을 추가하는 것이 아니라, 이미 동작하는 코드를 더 이해하기 쉽고 변경하기 쉽게 만드는 것이기 때문에 리팩터링 전후로 테스트 결과는 같아야 한다.

- 테스트는 리팩터링을 안전하게 해준다.
- 테스트가 없으면 구조 개선이 기능 변경으로 이어질 위험이 크다.
- 리팩터링 전후에 외부 동작은 같아야 한다.
- 점진적인 개선은 테스트와 함께 진행되어야 한다.

### 지저분해지는 신호를 인식하라

#### 코드가 커지기 시작하면 책임을 의심하라

코드가 지저분해지는 신호는 비교적 분명한데 조건문이 계속 늘어나고, 같은 반복문이 여러 번 나오고, 하나의 클래스가 너무 많은 타입을 처리하기 시작하면 구조를 개선해야 한다.

```java
public Object getValue(String option) {
    for (int i = 0; i < args.length; i++) {
        if (args[i].equals("-" + option)) {
            if (option.equals("l")) {
                return true;
            }

            if (option.equals("p")) {
                return Integer.parseInt(args[i + 1]);
            }

            if (option.equals("d")) {
                return args[i + 1];
            }
        }
    }

    if (option.equals("l")) {
        return false;
    }

    if (option.equals("p")) {
        return 8080;
    }

    if (option.equals("d")) {
        return ".";
    }

    throw new IllegalArgumentException("지원하지 않는 옵션입니다.");
}
```

이 코드는 여러 문제를 가지고 있다.

반환 타입이 `Object`라서 사용하는 쪽에서 형변환이 필요하고, 옵션 종류가 늘어날 때마다 조건문을 수정해야 하며, 기본값 규칙도 한 메서드 안에 섞여 있다.

지저분한 코드는 한 번에 폭발적으로 나빠지지 않고 작은 조건문, 작은 중복, 애매한 이름이 쌓이면서 점점 수정하기 어려워진다.

- 조건문이 계속 늘어나면 구조를 의심해야 한다.
- `Object`나 형변환이 많아지면 타입 설계가 흐려진 것이다.
- 하나의 메서드가 여러 종류의 규칙을 처리하면 변경에 취약해진다.
- 작은 지저분함을 방치하면 큰 설계 문제가 된다.

### 책임을 분리하라

#### 옵션마다 처리 책임을 나눌 수 있다

복잡한 조건문을 줄이려면 역할을 나눠야 하는데 명령줄 옵션을 처리하는 경우 옵션 타입마다 값을 읽고 기본값을 제공하는 책임을 별도 객체로 분리할 수 있다.

```java
public interface OptionParser<T> {
    T parse(String[] args, String optionName);

    T defaultValue();
}
```

```java
public class BooleanOptionParser implements OptionParser<Boolean> {
    @Override
    public Boolean parse(String[] args, String optionName) {
        for (String arg : args) {
            if (arg.equals("-" + optionName)) {
                return true;
            }
        }

        return defaultValue();
    }

    @Override
    public Boolean defaultValue() {
        return false;
    }
}
```

```java
public class IntegerOptionParser implements OptionParser<Integer> {
    private final int defaultValue;

    public IntegerOptionParser(int defaultValue) {
        this.defaultValue = defaultValue;
    }

    @Override
    public Integer parse(String[] args, String optionName) {
        for (int i = 0; i < args.length; i++) {
            if (args[i].equals("-" + optionName)) {
                return Integer.parseInt(args[i + 1]);
            }
        }

        return defaultValue();
    }

    @Override
    public Integer defaultValue() {
        return defaultValue;
    }
}
```

```java
public class StringOptionParser implements OptionParser<String> {
    private final String defaultValue;

    public StringOptionParser(String defaultValue) {
        this.defaultValue = defaultValue;
    }

    @Override
    public String parse(String[] args, String optionName) {
        for (int i = 0; i < args.length; i++) {
            if (args[i].equals("-" + optionName)) {
                return args[i + 1];
            }
        }

        return defaultValue();
    }

    @Override
    public String defaultValue() {
        return defaultValue;
    }
}
```

이렇게 나누면 각 클래스는 하나의 타입을 파싱하는 책임만 가진다.

- 복잡한 조건문은 책임이 섞였다는 신호일 수 있다.
- 타입별 처리 규칙은 별도 클래스로 분리할 수 있다.
- 각 클래스가 하나의 이유로만 변경되게 만드는 것이 좋다.
- 책임 분리는 코드 이해도와 테스트 편의성을 높인다.

### 자료구조를 도입하라

#### 조건문 대신 매핑 구조로 바꿀 수 있다

옵션 이름과 파서를 연결하는 구조를 만들면 조건문을 줄일 수 있다.

```java
public class Args {
    private final String[] args;
    private final Map<String, OptionParser<?>> parsers = new HashMap<>();

    public Args(String[] args) {
        this.args = args;
        parsers.put("l", new BooleanOptionParser());
        parsers.put("p", new IntegerOptionParser(8080));
        parsers.put("d", new StringOptionParser("."));
    }

    public boolean getBoolean(String optionName) {
        OptionParser<Boolean> parser = getParser(optionName);
        return parser.parse(args, optionName);
    }

    public int getInt(String optionName) {
        OptionParser<Integer> parser = getParser(optionName);
        return parser.parse(args, optionName);
    }

    public String getString(String optionName) {
        OptionParser<String> parser = getParser(optionName);
        return parser.parse(args, optionName);
    }

    @SuppressWarnings("unchecked")
    private <T> OptionParser<T> getParser(String optionName) {
        OptionParser<?> parser = parsers.get(optionName);

        if (parser == null) {
            throw new IllegalArgumentException("지원하지 않는 옵션입니다: " + optionName);
        }

        return (OptionParser<T>) parser;
    }
}
```

이 구조에서는 새로운 옵션을 추가할 때 파서를 등록하면 되고 모든 로직이 하나의 거대한 조건문에 몰리는 것보다 변경 지점이 명확하다.

물론 이 코드도 완벽하지는 않다. 

제네릭 형변환이 들어가고, 옵션 스키마가 생성자 안에 고정되어 있지만 이전 코드보다 책임이 나뉘었고, 다음 개선 방향도 더 잘 보인다.

- 조건문이 많을 때는 Map 같은 자료구조로 관계를 표현할 수 있다.
- 옵션 이름과 처리 객체를 연결하면 변경 지점이 명확해진다.
- 구조를 한 번에 완벽하게 만들 필요는 없다.
- 개선된 구조는 다음 리팩터링 방향을 더 잘 드러낸다.

### 작게 바꾸고 계속 검증하라

#### 한 번에 크게 고치면 위험하다

점진적인 개선에서 중요한 것은 한 번에 너무 많이 바꾸지 않는 것이다.

코드를 크게 갈아엎으면 문제가 생겼을 때 어느 변경이 원인인지 찾기 어렵고 반대로 작은 단위로 바꾸고 테스트를 실행하면 안전하게 개선할 수 있다.

```java
// 1단계: 중복된 기본값을 상수로 분리
private static final int DEFAULT_PORT = 8080;
private static final String DEFAULT_DIRECTORY = ".";
```

```java
// 2단계: 포트 조회 로직을 별도 메서드로 분리
private int findPort(String[] args) {
    for (int i = 0; i < args.length; i++) {
        if (args[i].equals("-p")) {
            return Integer.parseInt(args[i + 1]);
        }
    }

    return DEFAULT_PORT;
}
```

```java
// 3단계: 포트 파서를 별도 클래스로 이동
public class IntegerOptionParser {
    public int parse(String[] args, String optionName, int defaultValue) {
        for (int i = 0; i < args.length; i++) {
            if (args[i].equals("-" + optionName)) {
                return Integer.parseInt(args[i + 1]);
            }
        }

        return defaultValue;
    }
}
```

이처럼 작은 단계로 나누면 각 단계마다 테스트를 실행할 수 있고, 실패했을 때 원인을 찾기 쉽다.

- 리팩터링은 작은 단계로 진행해야 한다.
- 작은 변경 후 테스트를 실행하면 안정성이 높아진다.
- 한 번에 크게 고치면 실패 원인을 찾기 어렵다.
- 점진적인 개선은 빠른 수정이 아니라 안전한 수정이다.

### 이름을 개선하라

#### 이름은 구조를 이해하게 만드는 도구다

점진적인 개선 과정에서 이름은 매우 중요하다.

처음에는 `getValue`, `data`, `flag` 같은 이름으로 시작할 수 있지만, 코드가 커질수록 이런 이름은 의도를 숨긴다. 

이름을 바꾸는 것만으로도 코드의 구조가 더 잘 보일 수 있다.

```java
public Object getValue(String name) {
    // 옵션 값 조회
}
```

이 이름은 무엇의 값을 가져오는지 모호하다.

```java
public int getPort() {
    return getInt("p");
}

public boolean isLoggingEnabled() {
    return getBoolean("l");
}

public String getDirectory() {
    return getString("d");
}
```

이렇게 바꾸면 호출하는 쪽에서 코드의 의도를 더 쉽게 이해할 수 있다.

```java
if (args.isLoggingEnabled()) {
    logger.start();
}

server.start(args.getPort(), args.getDirectory());
```

좋은 이름은 주석 없이도 코드가 하는 일을 설명한다.

- 이름은 코드의 의도를 드러내야 한다.
- 모호한 이름은 리팩터링 과정에서 계속 개선해야 한다.
- 호출하는 쪽에서 자연스럽게 읽히는 이름이 좋다.
- 좋은 이름은 구조를 이해하는 시간을 줄인다.

### 중복을 제거하라

#### 반복되는 로직은 하나의 개념으로 묶어라

점진적인 개선에서 중복 제거는 핵심이다.

중복은 단순히 코드 줄 수가 반복되는 것만 의미하지 않아서 같은 정책, 같은 규칙, 같은 판단이 여러 곳에 흩어져 있으면 그것도 중복이다.

```java
public int getPort() {
    for (int i = 0; i < args.length; i++) {
        if (args[i].equals("-p")) {
            return Integer.parseInt(args[i + 1]);
        }
    }

    return 8080;
}

public String getDirectory() {
    for (int i = 0; i < args.length; i++) {
        if (args[i].equals("-d")) {
            return args[i + 1];
        }
    }

    return ".";
}
```

두 메서드는 타입만 다를 뿐 옵션을 찾는 흐름이 반복된다.

```java
private Optional<String> findOptionValue(String optionName) {
    for (int i = 0; i < args.length; i++) {
        if (args[i].equals("-" + optionName) && i + 1 < args.length) {
            return Optional.of(args[i + 1]);
        }
    }

    return Optional.empty();
}
```

```java
public int getPort() {
    return findOptionValue("p")
            .map(Integer::parseInt)
            .orElse(8080);
}

public String getDirectory() {
    return findOptionValue("d")
            .orElse(".");
}
```

중복을 제거하면 수정할 지점이 줄어들고, 같은 규칙을 여러 곳에서 다르게 구현할 위험도 줄어든다.

- 중복은 변경 비용을 높인다.
- 같은 규칙이 여러 곳에 있으면 버그 가능성이 커진다.
- 반복되는 흐름은 별도 메서드나 클래스로 추출할 수 있다.
- 중복 제거는 좋은 구조를 드러내는 과정이다.

### 오류 처리를 분리하라

#### 정상 흐름과 예외 흐름을 섞지 마라

명령줄 인자 파싱 같은 코드는 오류 상황도 많고 없는 옵션을 요청할 수도 있고, 정수가 와야 하는 곳에 문자열이 올 수도 있고, 옵션 값이 누락될 수도 있다.

이런 오류 처리를 정상 로직과 마구 섞으면 코드가 복잡해진다.

```java
public int getPort() {
    for (int i = 0; i < args.length; i++) {
        if (args[i].equals("-p")) {
            if (i + 1 >= args.length) {
                throw new IllegalArgumentException("포트 값이 없습니다.");
            }

            try {
                return Integer.parseInt(args[i + 1]);
            } catch (NumberFormatException e) {
                throw new IllegalArgumentException("포트는 숫자여야 합니다.");
            }
        }
    }

    return 8080;
}
```

이 코드는 동작은 하지만 정상 흐름보다 오류 처리가 더 많이 보인다.

오류 메시지와 검증 책임을 별도 메서드로 분리하면 읽기 쉬워진다.

```java
public int getPort() {
    return findOptionValue("p")
            .map(this::parsePort)
            .orElse(8080);
}

private int parsePort(String value) {
    try {
        return Integer.parseInt(value);
    } catch (NumberFormatException e) {
        throw new IllegalArgumentException("포트는 숫자여야 합니다: " + value);
    }
}
```

```java
private Optional<String> findOptionValue(String optionName) {
    for (int i = 0; i < args.length; i++) {
        if (args[i].equals("-" + optionName)) {
            if (i + 1 >= args.length) {
                throw new IllegalArgumentException("옵션 값이 없습니다: " + optionName);
            }

            return Optional.of(args[i + 1]);
        }
    }

    return Optional.empty();
}
```

- 오류 처리는 필요하지만 정상 흐름을 가리면 안 된다.
- 예외 메시지와 검증 책임은 별도로 분리할 수 있다.
- 오류 상황도 테스트해야 한다.
- 정상 흐름이 먼저 읽히도록 코드를 정리하는 것이 좋다.

### 리팩터링은 기능 추가와 다르다

#### 구조를 바꿀 때는 동작을 유지해야 한다

리팩터링은 새로운 기능을 추가하는 작업이 아니고 외부에서 보이는 동작은 그대로 두고 내부 구조를 개선하는 작업이다.

그래서 리팩터링 중에는 새로운 기능 추가를 섞지 않는 것이 좋다.

기능 추가와 구조 변경을 동시에 하면 문제가 생겼을 때 원인을 찾기 어렵다.

```java
// 기능 추가와 리팩터링을 동시에 하는 나쁜 흐름
// 1. 옵션 파서 구조 변경
// 2. 새로운 옵션 추가
// 3. 기본값 정책 변경
// 4. 예외 메시지 변경
```

이렇게 여러 목적의 변경이 한 번에 들어가면 리뷰하기도 어렵고, 테스트가 실패했을 때 어디가 문제인지 찾기도 어렵다.

더 좋은 흐름은 목적을 나누는 것이다.

```java
// 좋은 흐름
// 1. 기존 동작을 테스트로 고정
// 2. 내부 구조만 리팩터링
// 3. 테스트 통과 확인
// 4. 새로운 옵션 기능 추가
// 5. 새 기능 테스트 추가
```

리팩터링은 코드를 더 좋은 상태로 만들기 위한 정리 작업이고, 기능 추가는 시스템의 동작을 확장하는 작업이며 둘을 구분해야 변경을 안전하게 관리할 수 있다.

- 리팩터링은 외부 동작을 바꾸지 않는다.
- 기능 추가와 구조 개선은 가능한 한 분리한다.
- 변경 목적이 섞이면 테스트 실패 원인을 찾기 어렵다.
- 커밋도 기능 추가와 리팩터링을 나눠서 관리하는 것이 좋다.

### 점진적인 개선 흐름 정리

| 단계 | 설명 |
|------|------|
| 동작 코드 작성 | 먼저 요구사항을 만족하는 코드를 만든다 |
| 테스트 작성 | 현재 동작을 테스트로 고정한다 |
| 문제 신호 확인 | 중복, 긴 메서드, 많은 조건문, 모호한 이름을 찾는다 |
| 작은 리팩터링 | 메서드 추출, 클래스 분리, 이름 변경을 작게 진행한다 |
| 테스트 실행 | 변경 후 기존 동작이 유지되는지 확인한다 |
| 책임 분리 | 하나의 클래스나 메서드가 너무 많은 일을 하지 않게 나눈다 |
| 중복 제거 | 반복되는 흐름이나 정책을 하나의 개념으로 묶는다 |
| 오류 처리 정리 | 정상 흐름과 예외 흐름을 구분한다 |
| 기능 추가 분리 | 리팩터링과 새 기능 추가를 섞지 않는다 |
| 반복 개선 | 한 번에 끝내지 않고 계속 조금씩 개선한다 |

좋은 코드는 처음 작성한 결과물이 아니라, 코드를 읽고 문제를 발견하고 이름을 바꾸고 책임을 나누고 중복을 제거하는 과정에서 만들어진다. 결국 점진적인 개선은 깨끗한 코드를 만드는 현실적인 방법이다.

## 개인적인 해석 및 인사이트

이전에는 코드를 처음 작성할 때부터 좋은 구조를 완성해야 한다고 생각할 수 있었는데, 14장을 정리하면서 실제로는 처음부터 완벽한 코드를 만들기보다 동작하는 코드를 만든 뒤 테스트를 기반으로 계속 다듬는 과정이 더 중요하다는 점이 크게 느껴졌다.

특히 리팩터링은 단순히 코드를 예쁘게 바꾸는 일이 아니라, 기능은 그대로 유지하면서 나중에 변경하기 쉬운 구조로 바꾸는 작업이라는 점이 중요했는데 테스트가 없으면 이런 개선이 위험해지기 때문에, 테스트는 단순히 정답 확인용이 아니라 코드를 안전하게 고칠 수 있게 해주는 보호 장치라고 이해했다.

결국 클린 코드 14장에서 말하는 점진적인 개선은 기능 구현에서 끝나는 것이 아니라, 동작하는 코드를 다시 살펴보며 중복을 줄이고, 이름을 더 명확하게 바꾸고, 책임을 적절히 나누는 과정을 통해 코드가 계속해서 읽기 쉽고 변경하기 좋은 방향으로 성장하도록 만드는 태도라고 느꼈다.
