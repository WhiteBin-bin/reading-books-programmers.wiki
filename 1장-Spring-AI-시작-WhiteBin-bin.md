## 핵심 개념 정리

### AI 애플리케이션

AI 분야는 크게 새로운 모델과 알고리즘을 만드는 **모델 연구·개발 분야**와, 개발된 모델을 활용해 실제 서비스를 만드는 **AI 애플리케이션 개발 분야**로 구분할 수 있다.

대표적인 AI 응용 서비스는 다음과 같다.

| 응용 서비스 | 설명 |
| :-: | :-: |
| 챗봇형 | 고객 상담, 질의응답, 정보 제공 |
| 가상비서형 | 일정 관리, 이메일 작성, 회의록 작성 |
| 자율형 | 자율주행 차량, 로봇 제어 |

`ChatGPT`나 `Claude Desktop`은 대화형 인터페이스를 통해 정보 조회, 문서 작성, 데이터 분석, 외부 도구 실행 등 다양한 작업을 지원하는 AI 애플리케이션이고 이러한 서비스에서는 사용자의 요청을 분석하고, 필요한 작업을 계획하며, AI 모델이나 외부 도구를 호출하는 **AI 에이전트**가 중요한 역할을 담당한다.

> AI 에이전트란 사용자의 목표를 달성하기 위해 상황을 판단하고, 필요한 작업을 계획하며, AI 모델과 외부 도구를 활용해 작업을 수행하는 소프트웨어 시스템이다.

<img width="900" height="561" alt="AI 애플리케이션 구조" src="https://github.com/user-attachments/assets/c6562f10-465b-475d-980e-af2d830dbb35" />

AI 애플리케이션의 중심에는 AI 에이전트 역할을 수행하는 `REST API` 기반의 `Back-End`가 존재한다.

백엔드는 다음과 같은 역할을 담당한다.
- 사용자의 입력 데이터 검증
- AI 모델에 전달할 데이터 가공
- 사용자 정보나 외부 데이터 보강
- AI 모델 호출
- 모델 응답 후처리
- 외부 API 및 데이터베이스 연동

사용자의 입력과 백엔드에서 추가한 정보를 AI 모델이 이해할 수 있는 형태로 구성한 입력값을 `Prompt`라고 한다.

즉, AI 애플리케이션에서 백엔드는 단순히 AI 모델을 호출하는 역할만 하는 것이 아니라, **사용자의 요청을 AI 모델이 처리할 수 있는 형태로 변환하고 결과를 서비스에 적합한 형태로 제공하는 역할**을 수행한다.

### AI 모델 분류

AI 모델은 크게 `Architecture`와 `Parameter`로 구성된다.

- **Architecture**는 입력 데이터를 어떤 구조와 절차로 처리할 것인지 정의한다.
- **Parameter**는 모델이 학습 과정에서 조정하는 내부 값이다.

동일한 아키텍처를 사용하더라도 파라미터의 개수와 학습 데이터, 학습 방법에 따라 모델의 성능과 특성이 달라질 수 있다.

생성형 AI 모델은 처리할 수 있는 입력과 출력 데이터의 형태에 따라 분류할 수 있다.

<img width="900" height="489" alt="생성형 AI 모델 분류" src="https://github.com/user-attachments/assets/f553a036-b1c7-4bb9-8cb3-71ba6f96fe8c" />

대표적인 데이터 형식은 다음과 같다.

- 텍스트를 입력받아 텍스트를 생성하는 모델
- 텍스트를 입력받아 이미지를 생성하는 모델
- 이미지를 입력받아 텍스트를 생성하는 모델
- 음성을 입력받아 텍스트를 생성하는 모델
- 텍스트, 이미지, 음성 등 여러 형식을 함께 처리하는 멀티모달 모델

따라서 AI 애플리케이션을 개발할 때는 서비스의 요구사항에 따라 적절한 입력 및 출력 형식을 지원하는 모델을 선택해야 한다.

### Spring AI 소개

AI 애플리케이션에서는 프롬프트 생성, AI 모델 호출, 응답 변환, 대화 기록 관리, 외부 데이터 검색 등 여러 처리 과정이 필요하고 이러한 과정을 직접 구현하면 특정 AI 모델의 API 구조에 코드가 강하게 의존하게 되고, 기능이 추가될수록 코드가 복잡해질 수 있다.

따라서 AI 모델과 애플리케이션 사이의 연결 과정을 추상화하고 반복되는 작업을 줄여주는 프레임워크가 필요하다.

파이썬 진영에서는 대표적으로 `LangChain`을 사용하는데 LangChain은 프롬프트 생성, 모델 호출, 응답 처리 등의 과정을 체인 형태로 연결해 AI 애플리케이션의 데이터 흐름을 구성할 수 있도록 지원한다.

자바와 Spring 진영에서는 `Spring AI`를 사용할 수 있다.

Spring AI는 다양한 AI 모델을 일관된 방식으로 사용할 수 있도록 추상화 계층을 제공하며, Spring Boot의 자동 설정을 통해 AI 기능을 기존 Spring 애플리케이션에 쉽게 추가할 수 있도록 지원한다.

<img width="900" height="602" alt="Spring AI 구조" src="https://github.com/user-attachments/assets/f0b4c080-8a31-405a-a8ed-f20e6894b216" />

Spring AI의 주요 특징은 다음과 같다.

- 다양한 AI 모델에 대한 공통 인터페이스 제공
- Spring Boot 기반 자동 설정 지원
- 프롬프트 생성 및 관리
- AI 모델 응답 변환
- 대화 기록 관리
- 벡터 데이터베이스 연동
- 외부 함수 및 도구 호출
- RAG 기반 애플리케이션 구현 지원

Spring AI를 사용하면 외부 AI 모델을 마치 애플리케이션 내부의 라이브러리처럼 호출할 수 있다.

또한 `Spring Boot Starter` 의존성을 활용해 복잡한 초기 설정을 줄이고, 최소한의 코드로 AI 모델과 통신할 수 있다.

[![Spring AI Document](https://github.com/user-attachments/assets/c468698d-33a8-4d91-be61-d7eab521660a)](https://docs.spring.io/spring-ai/reference/index.html)

### Gradle 설정

Spring AI를 사용하려면 `build.gradle`에 Spring AI BOM을 등록해야 한다.

```gradle
ext {
    set('springAiVersion', "1.0.0")
}

dependencyManagement {
    imports {
        mavenBom "org.springframework.ai:spring-ai-bom:${springAiVersion}"
    }
}
```

`BOM`은 관련 라이브러리의 버전을 일관되게 관리하기 위한 설정이고 `Spring AI BOM`을 등록하면 `dependencies` 영역에서 각 Spring AI 라이브러리의 버전을 직접 작성하지 않아도 된다.

필요한 의존성은 다음과 같이 추가한다.

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-webflux'
    implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
    implementation 'org.springframework.ai:spring-ai-starter-model-openai'
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'io.projectreactor:reactor-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}
```

`spring-ai-starter-model-openai`는 OpenAI 모델을 Spring AI의 공통 인터페이스를 통해 사용할 수 있도록 지원하는 Starter 의존성이며 다만 `spring-boot-starter-web`과 `spring-boot-starter-webflux`를 반드시 함께 사용해야 하는 것은 아니다.

일반적인 동기식 MVC 애플리케이션이라면 `spring-boot-starter-web`을 사용하고, 비동기 및 스트리밍 응답이 필요하다면 `spring-boot-starter-webflux` 사용을 고려할 수 있다.

## 코드 링크

https://www.hanbit.co.kr/support/supplement_survey.html?pcode=B1665872775

## 개인적인 해석 및 인사이트

AI 모델마다 요청 형식과 응답 구조가 다르기 때문에 각각의 API를 직접 연동하면 애플리케이션이 특정 모델에 강하게 의존할 수 있고 나중에 사용하는 모델을 변경하거나 여러 모델을 함께 사용하려면 많은 코드를 수정해야 할 가능성이 있다.

Spring AI는 이러한 차이를 공통 인터페이스로 추상화하고, 기존 Spring Boot 프로젝트에서 사용하던 자동 설정과 의존성 주입 방식을 그대로 활용할 수 있도록 지원한다는 점에서 의미가 있다고 생각했고 결국 Spring AI의 핵심은 단순히 AI 모델을 쉽게 호출하는 것에 그치지 않고, AI 기능을 기존 Spring 애플리케이션의 구조 안에서 일관된 방식으로 설계하고 관리할 수 있도록 돕는 것이라고 이해했다.
