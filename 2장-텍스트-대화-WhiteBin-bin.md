## 핵심 개념 정리

### 텍스트 대화

텍스트 대화형 AI 애플리케이션은 사용자가 입력한 질문을 AI 모델에 전달하고, 모델이 생성한 텍스트를 사용자에게 반환하는 방식으로 동작한다.

```text
사용자 질문
    ↓
Spring Back-End
    ↓
AI 모델 호출
    ↓
텍스트 응답 생성
    ↓
사용자에게 응답 전달
```

각 AI 모델 제공자는 서로 다른 요청 URL과 인증 방식, 요청 및 응답 데이터 구조를 사용한다. 애플리케이션에서 각 모델의 API를 직접 호출하면 모델을 변경할 때마다 관련 코드를 함께 수정해야 한다.

Spring AI는 이러한 차이를 `Chat Model API`로 추상화한다. 개발자는 OpenAI, Anthropic, Gemini와 같은 모델 제공자의 세부 API 구조보다 Spring AI가 제공하는 공통 인터페이스를 중심으로 애플리케이션을 구현할 수 있다.

### Chat Model API

`Chat Model API`는 텍스트 생성형 AI 모델에 요청을 전달하고 응답을 받기 위한 공통 인터페이스이다.

Spring AI의 Chat Model API는 다음과 같은 주요 객체로 구성된다.

| 구성 요소 | 설명 |
| :-: | :- |
| `ChatModel` | AI 모델에 동기 방식으로 요청을 보내고 응답을 반환한다. |
| `StreamingChatModel` | AI 모델이 생성하는 응답을 스트리밍 방식으로 반환한다. |
| `Prompt` | AI 모델에 전달할 메시지와 모델 옵션을 포함한다. |
| `Message` | 시스템 지시 사항이나 사용자 질문과 같은 개별 메시지를 표현한다. |
| `ChatResponse` | AI 모델이 생성한 결과와 메타데이터를 포함한다. |
| `Generation` | AI 모델이 생성한 개별 응답 후보를 표현한다. |
| `ChatOptions` | 모델명, 온도, 최대 토큰 수 등의 실행 옵션을 설정한다. |

`ChatModel`의 주요 메서드는 다음과 같다.

```java
public interface ChatModel {

    String call(String message);

    ChatResponse call(Prompt prompt);
}
```

`call(String message)`는 문자열 질문을 전달하고 문자열 응답을 받는 가장 간단한 방식이다.

`call(Prompt prompt)`는 메시지와 모델 옵션을 포함한 `Prompt`를 전달하고, 생성 결과와 메타데이터를 포함하는 `ChatResponse`를 반환한다.

```text
String
  └─ 간단한 질문과 응답

Prompt
  ├─ Message
  └─ ChatOptions

ChatResponse
  ├─ Generation
  └─ Response Metadata
```

따라서 응답 텍스트만 필요하다면 문자열 기반 메서드를 사용할 수 있고, 응답 생성 정보나 토큰 사용량과 같은 추가 정보가 필요하다면 `Prompt`와 `ChatResponse`를 사용하는 것이 적합하다.

### ChatModel 사용하기

OpenAI Starter 의존성과 API Key가 올바르게 설정되면 Spring Boot의 자동 설정을 통해 `ChatModel` 구현체가 스프링 빈으로 등록된다.

API Key는 소스 코드에 직접 작성하지 않고 환경변수를 통해 주입하는 것이 좋다.

```yaml
spring:
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
```

환경변수는 다음과 같이 설정할 수 있다.

```bash
export OPENAI_API_KEY="발급받은 API Key"
```

Windows PowerShell에서는 다음 명령을 사용할 수 있다.

```powershell
$env:OPENAI_API_KEY="발급받은 API Key"
```

등록된 `ChatModel`은 생성자 주입을 통해 서비스에서 사용할 수 있다.

```java
import lombok.RequiredArgsConstructor;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class AiService {

    private final ChatModel chatModel;

    public String generateText(String question) {
        return chatModel.call(question);
    }
}
```

`chatModel.call(question)`을 호출하면 Spring AI가 다음 작업을 수행한다.

1. 문자열을 AI 모델이 처리할 수 있는 요청 구조로 변환한다.
2. 설정된 AI 모델 제공자의 API를 호출한다.
3. 모델 제공자의 응답을 Spring AI의 공통 응답 구조로 변환한다.
4. 생성된 텍스트를 문자열로 반환한다.

Controller에서는 사용자 질문을 받아 서비스에 전달한다.

```java
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequiredArgsConstructor
public class AiController {

    private final AiService aiService;

    @GetMapping("/chat-model")
    public String chat(
            @RequestParam String question
    ) {
        return aiService.generateText(question);
    }
}
```

다음과 같이 요청하면 AI 모델이 생성한 전체 답변을 한 번에 받을 수 있다.

```http
GET /chat-model?question=Spring AI가 무엇인지 설명해줘
```

### Prompt와 ChatResponse 사용하기

문자열 기반의 `call()`은 사용하기 간단하지만 모델이 반환한 세부 응답 구조를 확인하기 어렵다.

응답 객체나 모델 실행 정보를 사용해야 한다면 `Prompt`와 `ChatResponse`를 이용할 수 있다.

```java
import lombok.RequiredArgsConstructor;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class AiService {

    private final ChatModel chatModel;

    public String generateText(String question) {
        Prompt prompt = new Prompt(question);

        ChatResponse chatResponse = chatModel.call(prompt);

        return chatResponse
                .getResult()
                .getOutput()
                .getText();
    }
}
```

`Prompt`는 AI 모델에 전달할 입력을 표현하고 `ChatResponse`는 모델이 반환한 전체 응답을 표현한다.

```text
Prompt
  └─ UserMessage
       └─ 사용자의 질문

ChatResponse
  ├─ Result
  │    └─ AssistantMessage
  │         └─ 생성된 답변
  └─ Metadata
       └─ 모델 및 토큰 사용 정보
```

`getResult()`는 여러 생성 결과 중 대표 결과를 반환하고, `getOutput()`은 AI가 생성한 `AssistantMessage`를 반환한다. 마지막으로 `getText()`를 호출해 실제 답변 문자열을 얻는다.

단순한 답변 출력에는 문자열 기반 `call()`이 편리하지만 다음과 같은 요구사항이 있다면 `ChatResponse`를 직접 사용하는 것이 적합하다.

- 응답 생성에 사용된 모델 정보 확인
- 토큰 사용량 확인
- 응답 종료 원인 확인
- 여러 생성 결과 처리
- 응답 로그 및 모니터링 정보 수집

### ChatModel 스트리밍 응답

일반적인 `call()` 방식은 AI 모델이 답변 생성을 완료할 때까지 기다린 후 전체 결과를 한 번에 반환한다.

답변이 길어지면 사용자는 첫 번째 결과가 생성되었음에도 전체 생성이 끝날 때까지 기다려야 한다. 이를 개선하기 위해 생성된 응답 일부를 순차적으로 전달하는 스트리밍 방식을 사용할 수 있다.

```text
일반 응답

AI 모델: [전체 답변 생성 완료]
                    ↓
사용자:   [전체 답변 출력]


스트리밍 응답

AI 모델: [Spring] → [AI는] → [AI 모델을] → [연동하는]
              ↓          ↓            ↓             ↓
사용자:   [Spring] → [Spring AI는] → [Spring AI는 AI 모델을] ...
```

Spring AI의 `StreamingChatModel`은 `stream()` 메서드를 제공한다.

```java
public interface StreamingChatModel {

    Flux<String> stream(String message);

    Flux<ChatResponse> stream(Prompt prompt);
}
```

`Flux`는 0개 이상의 데이터를 비동기적으로 전달하는 Project Reactor의 Publisher 타입이다. AI 모델이 응답을 생성할 때마다 새로운 데이터 조각이 `Flux`를 통해 전달된다.

서비스에서는 다음과 같이 스트리밍 응답을 구현할 수 있다.

```java
import lombok.RequiredArgsConstructor;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.stereotype.Service;
import reactor.core.publisher.Flux;

@Service
@RequiredArgsConstructor
public class AiService {

    private final ChatModel chatModel;

    public Flux<String> generateStreamText(String question) {
        return chatModel.stream(question);
    }
}
```

Controller는 `Flux<String>`을 그대로 반환할 수 있다.

```java
import lombok.RequiredArgsConstructor;
import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;

@RestController
@RequiredArgsConstructor
public class AiController {

    private final AiService aiService;

    @GetMapping(
        value = "/chat-model/stream",
        produces = MediaType.TEXT_EVENT_STREAM_VALUE
    )
    public Flux<String> stream(
            @RequestParam String question
    ) {
        return aiService.generateStreamText(question);
    }
}
```

`MediaType.TEXT_EVENT_STREAM_VALUE`는 응답 데이터를 `text/event-stream` 형식으로 전달하도록 지정한다. 서버는 연결을 즉시 종료하지 않고, 새로운 응답 조각이 생성될 때마다 클라이언트에 데이터를 전송한다.

`Prompt`와 `ChatResponse`를 사용하는 스트리밍 방식은 다음과 같다.

```java
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.prompt.Prompt;
import reactor.core.publisher.Flux;

public Flux<String> generateStreamText(String question) {
    Prompt prompt = new Prompt(question);

    Flux<ChatResponse> responseFlux = chatModel.stream(prompt);

    return responseFlux.map(chatResponse ->
            chatResponse
                    .getResult()
                    .getOutput()
                    .getText()
    );
}
```

`Flux<ChatResponse>`에는 각 응답 조각의 텍스트뿐 아니라 응답과 관련된 추가 정보도 포함될 수 있다. 응답 텍스트만 필요하다면 `map()`을 사용해 각각의 `ChatResponse`를 문자열로 변환할 수 있다.

### 동기 응답과 스트리밍 응답 비교

| 구분 | 동기 응답 | 스트리밍 응답 |
| :-: | :- | :- |
| 메서드 | `call()` | `stream()` |
| 반환 타입 | `String`, `ChatResponse` | `Flux<String>`, `Flux<ChatResponse>` |
| 응답 시점 | 전체 생성 완료 후 반환 | 생성된 일부 결과부터 순차 반환 |
| 구현 복잡도 | 비교적 단순함 | 클라이언트의 스트림 처리 필요 |
| 사용자 경험 | 긴 응답에서는 대기 시간이 크게 느껴질 수 있음 | 답변 생성 과정을 바로 확인할 수 있음 |
| 적합한 기능 | 짧은 분류, 요약, 값 추출 | 챗봇, 긴 문서 생성, 실시간 대화 |

스트리밍은 AI 모델 자체의 전체 처리 시간을 반드시 줄여주는 것은 아니다. 다만 첫 번째 응답을 사용자에게 보여주는 시점을 앞당겨 사용자가 체감하는 대기 시간을 줄일 수 있다.

따라서 응답 길이와 서비스의 사용자 경험을 고려해 동기 방식과 스트리밍 방식을 선택해야 한다.

### ChatClient 사용하기

`ChatModel`은 AI 모델과 직접 통신하기 위한 비교적 낮은 수준의 인터페이스이다.

`ChatClient`는 `ChatModel`을 기반으로 프롬프트 작성과 모델 호출, 응답 변환 과정을 메서드 체이닝 방식으로 구성할 수 있도록 지원하는 상위 수준의 API이다.

```text
ChatClient
    ↓
Prompt 생성
    ↓
ChatModel 호출
    ↓
ChatResponse 처리
    ↓
String 또는 객체 반환
```

`ChatClient`는 Spring의 `WebClient`나 `RestClient`와 유사한 플루언트 API를 제공한다.

Spring Boot 자동 설정을 통해 등록된 `ChatClient.Builder`를 주입받아 `ChatClient`를 생성할 수 있다.

```java
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

@Service
public class AiService {

    private final ChatClient chatClient;

    public AiService(ChatClient.Builder chatClientBuilder) {
        this.chatClient = chatClientBuilder.build();
    }

    public String generateText(String question) {
        return chatClient
                .prompt()
                .user(question)
                .call()
                .content();
    }
}
```

각 메서드의 역할은 다음과 같다.

| 메서드 | 설명 |
| :-: | :- |
| `prompt()` | 새로운 프롬프트 작성을 시작한다. |
| `user(question)` | 사용자 메시지를 추가한다. |
| `call()` | 동기 방식으로 AI 모델을 호출하도록 지정한다. |
| `content()` | 생성된 응답에서 텍스트 내용만 반환한다. |

다음 코드는 동일한 요청을 `ChatModel`과 `ChatClient`로 각각 구현한 예시이다.

```java
// ChatModel
String answer = chatModel.call(question);
```

```java
// ChatClient
String answer = chatClient
        .prompt()
        .user(question)
        .call()
        .content();
```

간단한 질문에서는 `ChatModel`의 코드가 더 짧지만 시스템 메시지, 사용자 메시지, 모델 옵션, Advisor 등의 설정이 추가되면 `ChatClient`의 플루언트 API가 요청 구조를 더 명확하게 표현할 수 있다.

### ChatClient 스트리밍 응답

`ChatClient`에서도 `call()` 대신 `stream()`을 사용하면 스트리밍 응답을 받을 수 있다.

```java
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;
import reactor.core.publisher.Flux;

@Service
public class AiService {

    private final ChatClient chatClient;

    public AiService(ChatClient.Builder chatClientBuilder) {
        this.chatClient = chatClientBuilder.build();
    }

    public Flux<String> generateStreamText(String question) {
        return chatClient
                .prompt()
                .user(question)
                .stream()
                .content();
    }
}
```

`stream().content()`는 AI 모델이 생성하는 텍스트를 `Flux<String>`으로 반환한다.

응답의 세부 정보까지 확인해야 한다면 `content()` 대신 `chatResponse()`를 사용할 수 있다.

```java
Flux<ChatResponse> responseFlux = chatClient
        .prompt()
        .user(question)
        .stream()
        .chatResponse();
```

ChatClient의 주요 응답 방식은 다음과 같다.

| 호출 방식 | 반환 메서드 | 결과 |
| :-: | :-: | :- |
| 동기 | `call().content()` | 응답 텍스트 |
| 동기 | `call().chatResponse()` | 전체 응답과 메타데이터 |
| 스트리밍 | `stream().content()` | 텍스트 조각 스트림 |
| 스트리밍 | `stream().chatResponse()` | 응답 객체 스트림 |

### ChatModel과 ChatClient 비교

| 구분 | ChatModel | ChatClient |
| :-: | :- | :- |
| 추상화 수준 | 비교적 낮은 수준 | 높은 수준 |
| 호출 방식 | 메서드를 직접 호출 | 플루언트 API 사용 |
| 기본 입력 | `String`, `Prompt` | `prompt()`, `user()`, `system()` |
| 응답 처리 | 직접 응답 구조 탐색 | `content()`, `chatResponse()` 등 제공 |
| 세부 제어 | `Prompt`와 `ChatResponse` 직접 제어에 적합 | 요청 작성과 후처리 구성을 일관되게 표현 |
| 확장성 | 단순 모델 호출에 적합 | Advisor, 대화 기억, RAG, 도구 호출 확장에 적합 |

`ChatClient`가 `ChatModel`을 대체하는 별도의 AI 모델 호출 기술인 것은 아니다. `ChatClient` 내부에서도 최종적으로 `ChatModel`을 사용해 AI 모델을 호출한다.

따라서 두 API의 차이는 호출 가능 여부가 아니라 애플리케이션에서 AI 요청을 어느 수준의 추상화로 구성할 것인지에 있다.

### 텍스트 대화 요청 흐름

Spring AI를 사용한 텍스트 대화의 전체 흐름은 다음과 같다.

```text
1. 사용자가 질문 입력
          ↓
2. Controller가 요청 수신
          ↓
3. Service가 Prompt 구성
          ↓
4. ChatModel 또는 ChatClient 호출
          ↓
5. Spring AI가 제공자별 요청 형식으로 변환
          ↓
6. 외부 AI 모델 API 호출
          ↓
7. 외부 응답을 ChatResponse로 변환
          ↓
8. 전체 응답 또는 스트리밍 응답 반환
```

Spring AI를 사용하더라도 외부 AI 모델 API 호출은 네트워크 통신이므로 다음과 같은 실패 상황을 고려해야 한다.

- API Key 인증 실패
- 요청 한도 및 사용량 초과
- 모델 제공자의 일시적인 장애
- 네트워크 연결 실패 및 타임아웃
- 지원하지 않는 모델이나 옵션 지정
- 스트리밍 도중 연결 종료

따라서 실제 서비스에서는 단순히 AI 모델을 호출하는 것뿐 아니라 타임아웃, 재시도, 예외 변환, 사용량 제한, 로깅과 같은 운영 정책도 함께 설계해야 한다.

또한 기본적인 `ChatClient` 요청은 상태를 저장하지 않는다. 이전 질문과 답변을 다음 요청에 자동으로 포함하지 않으므로 대화의 문맥을 유지하려면 대화 기록을 직접 전달하거나 이후에 배우는 Chat Memory 기능을 적용해야 한다.

## 코드 링크

https://www.hanbit.co.kr/support/supplement_survey.html?pcode=B1665872775

## 개인적인 해석 및 인사이트

`ChatModel`을 사용하면서 Spring AI가 모델 제공자의 API를 단순히 감싸는 라이브러리가 아니라, AI 모델과 애플리케이션 사이의 경계를 정의하는 추상화 계층이라는 점을 확인할 수 있었다.

애플리케이션은 `Prompt`라는 공통 입력 형식으로 요청을 전달하고 `ChatResponse`라는 공통 출력 형식으로 결과를 받는다. 따라서 모델 제공자가 변경되더라도 Controller나 Service의 핵심 처리 흐름을 유지할 수 있고, 모델별 차이는 설정이나 구현체 영역으로 제한할 수 있다.

또한 `call()`과 `stream()`의 차이는 단순히 반환 타입이 `String`인지 `Flux`인지에 그치지 않는다고 생각했다.

`call()`은 전체 응답이 완성된 후 반환되므로 구현과 후처리가 단순하지만, 긴 답변에서는 사용자가 오랫동안 빈 화면을 보게 될 수 있다. 반면 `stream()`은 생성된 답변을 순차적으로 전달해 첫 응답을 빠르게 보여줄 수 있지만 스트림 연결 관리, 중간 오류 처리, 클라이언트 측 데이터 조합까지 함께 고려해야 한다.

따라서 스트리밍 적용 여부는 기술적으로 구현할 수 있는가보다 서비스의 응답 길이와 사용자 경험, 오류 처리 방식에 따라 결정해야 한다고 이해했다.

`ChatClient`는 `ChatModel`보다 더 강력한 모델을 사용하는 방식이 아니라, 프롬프트 작성부터 모델 호출과 응답 변환까지의 과정을 읽기 쉬운 형태로 구성하기 위한 API라고 생각한다.

단순한 모델 호출은 `ChatModel`만으로도 충분하지만 시스템 메시지, 실행 옵션, 대화 기록, RAG, 도구 호출과 같은 기능이 추가되면 하나의 요청을 구성하는 요소가 많아진다. 이때 `ChatClient`를 사용하면 각 구성 요소를 플루언트 API로 연결하여 AI 요청의 의도를 코드에 명확하게 표현할 수 있다.
