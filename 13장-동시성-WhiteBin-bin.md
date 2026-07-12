<img width="480" height="762" alt="image" src="https://github.com/user-attachments/assets/f8ff2477-dea4-4716-8fe8-f554db183b22" />

## 핵심 개념 정리

### 동시성

동시성은 여러 작업이 같은 시간대에 함께 진행되는 것처럼 보이게 만드는 프로그래밍 방식이다.

클린 코드 13장에서 말하는 핵심은 동시성이 성능을 높여줄 수는 있지만, 코드의 복잡도와 버그 가능성도 함께 높인다는 점인데 특히 여러 스레드가 같은 데이터를 동시에 읽고 수정하면 실행 순서에 따라 결과가 달라질 수 있고, 이런 문제는 항상 재현되지 않기 때문에 디버깅하기 어렵다.

좋은 동시성 코드는 단순히 스레드를 많이 만드는 코드가 아니라, 공유 데이터를 줄이고, 책임을 분리하고, 동시성 문제를 테스트할 수 있게 만든 코드다.

- 동시성은 여러 작업을 독립적으로 실행하게 만드는 방식이다.
- 동시성은 성능과 응답성을 높일 수 있지만 코드 복잡도도 증가시킨다.
- 공유 데이터를 여러 스레드가 동시에 건드리면 예상하기 어려운 문제가 생긴다.
- 동시성 코드는 생성, 실행, 데이터 접근, 종료 흐름을 명확하게 분리해야 한다.

### 동시성이 필요한 이유

#### 느린 작업을 기다리는 동안 다른 일을 처리할 수 있다

동시성은 주로 I/O 대기 시간이 길거나, 여러 요청을 동시에 처리해야 하는 상황에서 필요하다.

예를 들어 웹 서버는 한 사용자의 요청이 데이터베이스 응답을 기다리는 동안 다른 사용자의 요청을 처리할 수 있어야 하는데 만약 모든 요청을 한 줄로 세워 순서대로 처리한다면, 한 요청이 오래 걸릴 때 전체 시스템의 응답성이 떨어진다.

```java
public class ReportService {
    private final UserClient userClient;
    private final OrderClient orderClient;

    public ReportService(UserClient userClient, OrderClient orderClient) {
        this.userClient = userClient;
        this.orderClient = orderClient;
    }

    public Report createReport(Long userId) {
        User user = userClient.findUser(userId);
        List<Order> orders = orderClient.findOrders(userId);

        return new Report(user, orders);
    }
}
```

위 코드는 사용자 조회가 끝난 뒤 주문 조회를 실행하고 두 작업이 서로 의존하지 않는다면 병렬로 실행해서 전체 대기 시간을 줄일 수 있다.

```java
public class ReportService {
    private final UserClient userClient;
    private final OrderClient orderClient;
    private final ExecutorService executorService;

    public ReportService(UserClient userClient,
                         OrderClient orderClient,
                         ExecutorService executorService) {
        this.userClient = userClient;
        this.orderClient = orderClient;
        this.executorService = executorService;
    }

    public Report createReport(Long userId) throws Exception {
        Future<User> userFuture = executorService.submit(() -> userClient.findUser(userId));
        Future<List<Order>> orderFuture = executorService.submit(() -> orderClient.findOrders(userId));

        User user = userFuture.get();
        List<Order> orders = orderFuture.get();

        return new Report(user, orders);
    }
}
```

이처럼 동시성은 작업 간 의존성이 낮고 대기 시간이 큰 경우에 효과적이지만 무조건 병렬로 만든다고 좋은 것은 아니다. 공유 자원, 예외 처리, 타임아웃, 종료 처리까지 함께 고려해야 한다.

- 동시성은 응답성과 처리량을 높이는 데 도움을 줄 수 있다.
- I/O 대기 시간이 긴 작업에서 특히 효과적이다.
- 서로 의존하지 않는 작업은 병렬로 처리할 수 있다.
- 동시성을 적용할 때는 복잡도 증가 비용도 함께 고려해야 한다.

### 동시성의 어려움

#### 실행 순서를 예측하기 어렵다

동시성 코드가 어려운 이유는 실행 순서가 매번 같지 않기 때문이다.

싱글 스레드 코드는 위에서 아래로 순서대로 실행되기 때문에 흐름을 따라가기 쉽지만 멀티 스레드 환경에서는 어떤 스레드가 먼저 실행될지, 어느 시점에 멈췄다가 다시 실행될지 예측하기 어렵다.

```java
public class Counter {
    private int count = 0;

    public void increase() {
        count++;
    }

    public int getCount() {
        return count;
    }
}
```

겉으로 보면 `count++`는 단순한 코드처럼 보이지만 실제로는 값을 읽고, 1을 더하고, 다시 저장하는 여러 단계로 나뉜다.

두 스레드가 동시에 `increase()`를 호출하면 둘 다 같은 값을 읽고 같은 결과를 저장할 수 있다.

```java
Counter counter = new Counter();

Thread t1 = new Thread(counter::increase);
Thread t2 = new Thread(counter::increase);

t1.start();
t2.start();
```

기대하는 결과는 2지만, 실행 순서에 따라 1이 될 수도 있는데 이런 문제를 경쟁 상태라고 한다.

- 멀티 스레드 코드는 실행 순서가 고정되어 있지 않다.
- 단순해 보이는 연산도 내부적으로 여러 단계로 나뉠 수 있다.
- 여러 스레드가 같은 값을 동시에 수정하면 결과가 틀어질 수 있다.
- 동시성 버그는 항상 발생하지 않기 때문에 찾기 어렵다.

### 동시성 방어 원칙

#### 공유 데이터를 줄여라

동시성 문제를 줄이는 가장 좋은 방법은 여러 스레드가 같은 데이터를 공유하지 않게 만드는 것이다.

공유 데이터가 많을수록 동기화해야 할 지점이 늘어나고, 동기화가 늘어날수록 코드가 복잡해지며 반대로 각 스레드가 자기 데이터만 다루면 충돌 가능성이 크게 줄어든다.

```java
public class OrderProcessor {
    private int successCount = 0;

    public void process(Order order) {
        // 주문 처리
        successCount++;
    }
}
```

이 코드는 여러 스레드가 `successCount`를 동시에 수정하면 값이 틀어질 수 있다.

더 안전한 방식은 각 작업의 결과를 따로 반환하고, 마지막에 한 곳에서 합치는 것이다.

```java
public class OrderProcessor {
    public ProcessResult process(Order order) {
        // 주문 처리
        return ProcessResult.success();
    }
}
```

```java
int successCount = results.stream()
        .filter(ProcessResult::isSuccess)
        .mapToInt(result -> 1)
        .sum();
```

공유 상태를 없애면 동시성 제어 자체가 단순해진다.

- 공유 데이터는 동시성 문제의 주요 원인이다.
- 가능한 한 각 스레드가 독립적인 데이터를 다루게 만든다.
- 공유 값을 직접 수정하기보다 결과를 모아서 합치는 방식이 안전하다.
- 공유 상태가 적을수록 동기화 코드도 줄어든다.

### 단일 책임 원칙을 지켜라

#### 동시성 관련 코드는 비즈니스 로직과 분리하라

동시성 코드는 일반 비즈니스 로직보다 훨씬 복잡해서 핵심 로직과 스레드 생성, 실행, 동기화, 종료 처리 코드가 섞이면 코드를 이해하기 어려워진다.

```java
public class MailService {
    public void sendAll(List<Mail> mails) {
        ExecutorService executorService = Executors.newFixedThreadPool(5);

        for (Mail mail : mails) {
            executorService.submit(() -> {
                validate(mail);
                send(mail);
                saveHistory(mail);
            });
        }

        executorService.shutdown();
    }

    private void validate(Mail mail) {
        // 검증
    }

    private void send(Mail mail) {
        // 메일 발송
    }

    private void saveHistory(Mail mail) {
        // 발송 이력 저장
    }
}
```

이 코드는 메일 발송 규칙과 스레드 풀 관리가 한 클래스에 섞여 있다.

동시성 실행 책임을 별도 클래스로 분리하면 핵심 로직이 더 선명해진다.

```java
public class MailSender {
    public void send(Mail mail) {
        validate(mail);
        sendMail(mail);
        saveHistory(mail);
    }

    private void validate(Mail mail) {
        // 검증
    }

    private void sendMail(Mail mail) {
        // 메일 발송
    }

    private void saveHistory(Mail mail) {
        // 발송 이력 저장
    }
}
```

```java
public class ParallelMailExecutor {
    private final ExecutorService executorService;
    private final MailSender mailSender;

    public ParallelMailExecutor(ExecutorService executorService, MailSender mailSender) {
        this.executorService = executorService;
        this.mailSender = mailSender;
    }

    public void sendAll(List<Mail> mails) {
        for (Mail mail : mails) {
            executorService.submit(() -> mailSender.send(mail));
        }
    }
}
```

이렇게 하면 `MailSender`는 메일 발송의 핵심 규칙만 담당하고, `ParallelMailExecutor`는 병렬 실행 방식만 담당한다.

- 동시성 코드는 별도 책임으로 분리하는 것이 좋다.
- 비즈니스 로직 안에 스레드 관리 코드가 섞이면 읽기 어렵다.
- 핵심 로직과 실행 방식을 분리하면 테스트하기 쉬워진다.
- 스레드 풀, 큐, 동기화, 종료 처리는 별도 계층에서 다루는 것이 좋다.

### 자료 범위를 제한하라

#### 동기화 영역은 작게 유지하라

공유 데이터를 사용할 수밖에 없다면 접근 범위를 최대한 작게 제한해야 한다.

자바에서는 `synchronized`를 사용해서 한 번에 하나의 스레드만 특정 코드에 들어오게 만들 수 있지만 너무 넓은 범위를 동기화하면 성능이 떨어지고, 너무 많은 락이 생기면 데드락 위험이 커질 수 있다.

```java
public class Stock {
    private int quantity;

    public synchronized void decrease(int amount) {
        if (quantity < amount) {
            throw new IllegalArgumentException("재고가 부족합니다.");
        }

        quantity -= amount;
    }
}
```

이 코드는 재고 확인과 차감을 하나의 동기화된 메서드로 묶어서 동시에 여러 스레드가 재고를 잘못 차감하지 못하게 한다.

반대로 동기화가 필요한 부분보다 훨씬 넓은 범위를 잠그면 불필요한 대기 시간이 늘어난다.

```java
public synchronized void order(Order order) {
    validate(order);
    decreaseStock(order);
    requestPayment(order);
    sendNotification(order);
}
```

위 코드는 결제 요청이나 알림 발송처럼 오래 걸릴 수 있는 작업까지 락 안에 들어가 있어서 가능하면 공유 데이터 수정 부분만 동기화하고 외부 I/O는 락 밖으로 빼는 것이 좋다.

- 공유 데이터에 접근하는 코드는 보호해야 한다.
- 동기화 범위는 가능한 한 작게 유지한다.
- 오래 걸리는 I/O 작업을 락 안에서 수행하면 성능이 떨어진다.
- 락이 많아질수록 데드락 가능성도 커진다.

### 자료 사본을 사용하라

#### 복사해서 처리하면 충돌을 줄일 수 있다

공유 데이터를 직접 수정하지 않고 사본을 만들어 처리하면 동시성 문제를 줄일 수 있다.

예를 들어 여러 스레드가 같은 리스트를 순회하면서 수정하면 예외가 발생하거나 결과가 꼬일 수 있다.

```java
public class UserGroup {
    private final List<User> users = new ArrayList<>();

    public void sendMessage(String message) {
        for (User user : users) {
            user.send(message);
        }
    }

    public void addUser(User user) {
        users.add(user);
    }
}
```

한 스레드가 `sendMessage()`로 리스트를 순회하는 동안 다른 스레드가 `addUser()`를 호출하면 문제가 생길 수 있다.

사본을 만들어 순회하면 원본 리스트 변경의 영향을 줄일 수 있다.

```java
public class UserGroup {
    private final List<User> users = new ArrayList<>();

    public void sendMessage(String message) {
        List<User> snapshot;

        synchronized (users) {
            snapshot = new ArrayList<>(users);
        }

        for (User user : snapshot) {
            user.send(message);
        }
    }

    public void addUser(User user) {
        synchronized (users) {
            users.add(user);
        }
    }
}
```

이 방식은 복사 비용이 들지만, 락을 잡고 있는 시간을 줄이고 순회 중 변경 문제를 피할 수 있다.

- 공유 컬렉션을 직접 순회하고 수정하면 위험하다.
- 사본을 만들어 처리하면 충돌 가능성을 줄일 수 있다.
- 사본 사용은 메모리 비용이 들지만 코드가 단순해질 수 있다.
- 읽기 작업이 많고 쓰기 작업이 적은 경우 특히 유용하다.

### 스레드는 가능한 독립적으로 구현하라

#### 각 스레드가 자기 일만 하게 만들어라

가장 안전한 동시성 구조는 각 스레드가 독립적으로 동작하는 구조다.

각 작업이 필요한 데이터를 입력으로 받고, 처리 결과를 반환하며, 내부 공유 상태를 수정하지 않는다면 스레드 간 간섭이 줄어든다.

```java
public class ImageResizeTask implements Callable<ResizeResult> {
    private final Image image;

    public ImageResizeTask(Image image) {
        this.image = image;
    }

    @Override
    public ResizeResult call() {
        Image resizedImage = image.resize(300, 300);
        return new ResizeResult(image.getName(), resizedImage);
    }
}
```

이 작업은 외부 공유 상태를 직접 수정하지 않고, 입력 이미지 하나를 처리한 뒤 결과를 반환한다.

```java
List<Future<ResizeResult>> futures = images.stream()
        .map(image -> executorService.submit(new ImageResizeTask(image)))
        .toList();
```

이런 구조에서는 각 작업이 서로 독립적이기 때문에 동시성 문제가 줄어든다.

- 각 스레드는 가능한 한 독립적으로 실행되어야 한다.
- 공유 상태를 직접 수정하지 말고 결과를 반환하게 만든다.
- 작업 단위를 작고 명확하게 나누면 테스트하기 쉽다.
- 독립적인 작업은 병렬 처리하기 쉽고 문제 발생 범위도 좁다.

### 라이브러리를 이해하고 사용하라

#### 직접 만들기보다 검증된 도구를 사용하라

동시성 도구를 직접 구현하는 것은 위험한데 큐, 락, 스레드 풀, 원자 연산 같은 기능은 언어와 라이브러리가 제공하는 검증된 도구를 사용하는 것이 좋다.

예를 들어 단순 카운터가 필요하다면 직접 `synchronized`를 붙이기보다 `AtomicInteger`를 사용할 수 있다.

```java
public class VisitCounter {
    private final AtomicInteger count = new AtomicInteger(0);

    public void increase() {
        count.incrementAndGet();
    }

    public int getCount() {
        return count.get();
    }
}
```

작업을 생산자와 소비자 구조로 분리해야 한다면 `BlockingQueue`를 사용할 수 있다.

```java
public class LogWorker implements Runnable {
    private final BlockingQueue<String> queue;

    public LogWorker(BlockingQueue<String> queue) {
        this.queue = queue;
    }

    @Override
    public void run() {
        while (!Thread.currentThread().isInterrupted()) {
            try {
                String message = queue.take();
                writeLog(message);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
    }

    private void writeLog(String message) {
        // 로그 저장
    }
}
```

검증된 라이브러리를 사용하면 직접 동기화 코드를 작성하는 것보다 안전하고 의도를 드러내기 쉽다.

- 동시성 도구는 직접 구현하기보다 표준 라이브러리를 사용하는 것이 좋다.
- `AtomicInteger`, `ConcurrentHashMap`, `BlockingQueue`, `ExecutorService` 같은 도구를 이해해야 한다.
- 라이브러리를 사용하더라도 동작 방식과 한계는 알아야 한다.
- 검증된 도구는 코드의 안정성과 가독성을 높인다.

### 실행 모델을 이해하라

#### 생산자-소비자, 읽기-쓰기, 식사하는 철학자 문제를 이해하라

동시성 코드는 자주 등장하는 실행 모델을 이해하면 설계하기 쉬워진다.

대표적으로 생산자-소비자 모델이 있고 생산자는 데이터를 만들고 큐에 넣으며, 소비자는 큐에서 데이터를 꺼내 처리한다.

```java
public class LogProducer {
    private final BlockingQueue<String> queue;

    public LogProducer(BlockingQueue<String> queue) {
        this.queue = queue;
    }

    public void publish(String message) throws InterruptedException {
        queue.put(message);
    }
}
```

```java
public class LogConsumer implements Runnable {
    private final BlockingQueue<String> queue;

    public LogConsumer(BlockingQueue<String> queue) {
        this.queue = queue;
    }

    @Override
    public void run() {
        while (!Thread.currentThread().isInterrupted()) {
            try {
                String message = queue.take();
                save(message);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
    }

    private void save(String message) {
        // 저장
    }
}
```

이 구조에서는 생산자와 소비자가 직접 서로를 호출하지 않고 큐를 통해 느슨하게 연결된다.

읽기-쓰기 문제도 자주 등장하고 읽는 작업은 동시에 여러 개가 가능하지만 쓰는 작업은 단독으로 처리해야 하는 경우다. 

이런 경우 `ReadWriteLock` 같은 도구를 사용할 수 있다.

```java
public class ProductCache {
    private final Map<Long, Product> cache = new HashMap<>();
    private final ReadWriteLock lock = new ReentrantReadWriteLock();

    public Product get(Long id) {
        lock.readLock().lock();
        try {
            return cache.get(id);
        } finally {
            lock.readLock().unlock();
        }
    }

    public void put(Long id, Product product) {
        lock.writeLock().lock();
        try {
            cache.put(id, product);
        } finally {
            lock.writeLock().unlock();
        }
    }
}
```

동시성 모델을 이해하면 문제 상황에 맞는 도구를 고르기 쉬워진다.

- 생산자-소비자 모델은 큐를 사이에 두고 작업을 분리한다.
- 읽기-쓰기 모델은 읽기와 쓰기의 동시성 조건을 다르게 다룬다.
- 실행 모델을 모르면 잘못된 락이나 큐 사용으로 문제가 생길 수 있다.
- 동시성 설계는 작업 흐름과 데이터 공유 방식을 함께 봐야 한다.

### 동기화 메서드 사이 의존성을 피하라

#### 락이 여러 개 얽히면 위험하다

동기화된 메서드가 서로를 호출하거나, 여러 락을 서로 다른 순서로 잡으면 데드락 위험이 커진다.

```java
public class Account {
    private int balance;

    public synchronized void withdraw(int amount) {
        balance -= amount;
    }

    public synchronized void deposit(int amount) {
        balance += amount;
    }
}
```

두 계좌 사이에서 송금 기능을 만든다고 할 때, 각 계좌의 락을 제각각 잡으면 위험할 수 있다.

```java
public void transfer(Account from, Account to, int amount) {
    synchronized (from) {
        synchronized (to) {
            from.withdraw(amount);
            to.deposit(amount);
        }
    }
}
```

어떤 스레드는 A 계좌를 먼저 잠그고 B 계좌를 기다리고, 다른 스레드는 B 계좌를 먼저 잠그고 A 계좌를 기다리면 서로 영원히 기다리는 데드락이 발생할 수 있다.

이를 줄이려면 락을 잡는 순서를 항상 동일하게 유지하거나, 더 높은 수준의 동시성 도구를 사용하는 것이 좋다.

```java
public void transfer(Account from, Account to, int amount) {
    Account first = from.getId() < to.getId() ? from : to;
    Account second = from.getId() < to.getId() ? to : from;

    synchronized (first) {
        synchronized (second) {
            from.withdraw(amount);
            to.deposit(amount);
        }
    }
}
```

- 여러 락을 사용할 때는 데드락을 조심해야 한다.
- 락을 잡는 순서를 일관되게 유지해야 한다.
- 동기화된 메서드 사이의 복잡한 호출 관계는 피하는 것이 좋다.
- 가능하면 락 개수를 줄이고 더 단순한 구조를 선택한다.

### 동시성 코드 테스트

#### 반복해서 실행하고 다양한 상황을 만들어라

동시성 버그는 항상 발생하지 않아서 한 번 테스트가 통과했다고 안전하다고 단정하면 안 된다.

동시성 코드는 여러 번 반복해서 실행하고, 스레드 수를 바꿔보고, 실행 순서가 흔들릴 수 있는 환경을 만들어 테스트해야 한다.

```java
@Test
void 동시에_카운터를_증가시킨다() throws Exception {
    VisitCounter counter = new VisitCounter();
    ExecutorService executorService = Executors.newFixedThreadPool(10);

    for (int i = 0; i < 1000; i++) {
        executorService.submit(counter::increase);
    }

    executorService.shutdown();
    executorService.awaitTermination(3, TimeUnit.SECONDS);

    assertEquals(1000, counter.getCount());
}
```

이런 테스트는 여러 스레드가 동시에 같은 객체를 사용할 때 결과가 안정적인지 확인하는 데 도움이 된다.

또한 동시성 코드는 실제 운영 환경과 비슷한 조건에서도 테스트해야 한다. 

CPU 코어 수, 스레드 수, I/O 지연, 타임아웃, 예외 상황에 따라 문제가 달라질 수 있기 때문이다.

- 동시성 테스트는 여러 번 반복해야 한다.
- 스레드 수와 실행 환경을 바꿔가며 테스트하는 것이 좋다.
- 우연히 통과한 테스트를 안정성의 증거로 착각하면 안 된다.
- 실패를 재현하기 어렵기 때문에 로그와 관찰 지점을 잘 남겨야 한다.

### 코드에 보조 코드를 넣어 테스트하라

#### 실행 순서를 흔들어 문제를 드러낼 수 있다

동시성 문제는 특정 실행 순서에서만 발생하는 경우가 많아서 테스트할 때 일부러 실행 흐름을 흔들어 보면 숨어 있는 문제가 드러날 수 있다.

예를 들어 짧은 대기 시간을 넣거나, 스레드를 양보하게 만들어 다른 스레드가 끼어들 기회를 늘릴 수 있다.

```java
public class UnsafeCounter {
    private int count = 0;

    public void increase() {
        int current = count;
        Thread.yield();
        count = current + 1;
    }

    public int getCount() {
        return count;
    }
}
```

`Thread.yield()`는 현재 실행 중인 스레드가 다른 스레드에게 실행 기회를 양보할 수 있게 한다. 

이런 코드는 운영 코드에 남기면 안 되지만, 테스트 목적으로 실행 순서를 흔들어 문제를 발견하는 데 사용할 수 있다.

```java
@Test
void 안전하지_않은_카운터는_동시에_증가하면_문제가_생길_수_있다() throws Exception {
    UnsafeCounter counter = new UnsafeCounter();
    ExecutorService executorService = Executors.newFixedThreadPool(10);

    for (int i = 0; i < 1000; i++) {
        executorService.submit(counter::increase);
    }

    executorService.shutdown();
    executorService.awaitTermination(3, TimeUnit.SECONDS);

    assertNotEquals(1000, counter.getCount());
}
```

이런 방식은 동시성 코드가 얼마나 실행 순서에 취약한지 확인하는 데 도움이 된다.

- 동시성 버그는 실행 순서에 따라 드러난다.
- 테스트에서는 실행 순서를 일부러 흔드는 전략이 필요할 수 있다.
- 대기, 양보, 반복 실행을 통해 숨은 문제를 찾을 수 있다.
- 테스트용 보조 코드는 운영 코드와 분리해야 한다.

### 동시성 설계 기준 정리

| 기준 | 좋은 방식 |
|------|----------|
| 책임 분리 | 동시성 코드와 비즈니스 로직을 분리 |
| 공유 데이터 | 가능한 한 공유 상태를 줄이기 |
| 동기화 범위 | 필요한 부분만 작게 동기화 |
| 자료 사본 | 공유 컬렉션은 사본을 만들어 처리할 수 있음 |
| 독립성 | 각 스레드가 독립적으로 작업하게 구성 |
| 라이브러리 | 직접 구현보다 검증된 동시성 도구 사용 |
| 실행 모델 | 생산자-소비자, 읽기-쓰기 같은 모델 이해 |
| 락 관리 | 여러 락의 순서와 의존성을 단순하게 유지 |
| 테스트 | 반복 실행, 다양한 환경, 실행 순서 흔들기 |
| 관찰 가능성 | 로그와 실패 정보를 남겨 문제를 추적 가능하게 만들기 |

좋은 동시성 코드는 공유 데이터를 최소화하고, 비즈니스 로직과 실행 방식을 분리하며, 표준 라이브러리를 이용해 명확한 실행 모델을 만든다. 그리고 한 번의 테스트 통과에 의존하지 않고 여러 조건에서 반복적으로 검증해야 한다.

## 개인적인 해석 및 인사이트

이전에는 동시성을 단순히 스레드를 여러 개 만들어서 빠르게 처리하는 방식이라고 생각할 수 있었는데, 13장을 정리하면서 동시성의 핵심은 빠르게 만드는 것보다 안전하게 나누고 실행 순서를 예측하지 않아도 문제가 없게 만드는 것이라는 점이 중요하게 느껴졌다.

특히 `count++`처럼 아주 단순해 보이는 코드도 멀티 스레드 환경에서는 읽기, 증가, 저장 단계로 나뉘기 때문에 결과가 틀어질 수 있다는 점이 인상적이었는데 동시성 문제를 해결할 때는 무조건 `synchronized`를 붙이는 것이 아니라, 공유 데이터를 줄이고, 작업 단위를 독립적으로 만들고, 필요한 경우 `AtomicInteger`, `BlockingQueue`, `ExecutorService` 같은 검증된 도구를 쓰는 것이 더 좋은 방향이라고 이해했다.

결국 클린 코드 13장에서 말하는 깨끗한 동시성 코드는 여러 스레드를 쓰는 코드가 아니라, 여러 스레드가 실행되어도 비즈니스 로직이 흐려지지 않고, 데이터 충돌이 적고, 테스트와 추적이 가능한 코드라고 정리할 수 있다.
