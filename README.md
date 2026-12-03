# message-queue

Spring Boot에서 메시지 브로커를 쓰는 방법을 정리한 예제입니다.
폴더마다 독립된 프로젝트입니다.

| 폴더 | 내용 |
|---|---|
| [activemq-sample](activemq-sample) | ActiveMQ Queue로 메시지 발행·수신 |
| [activemq-topic-sample](activemq-topic-sample) | ActiveMQ Topic으로 여러 구독자에게 메시지 전달 |
| [activemq-sample-01](activemq-sample-01) | 한 프로젝트에서 Queue와 Topic을 함께 사용 |
| [activemq-stomp-sample](activemq-stomp-sample) | WebSocket(STOMP) 메시지를 ActiveMQ로 중계, 인터셉터와 에러 핸들러 적용 |
| [vue-stomp/stomp-sample](vue-stomp/stomp-sample) | STOMP 예제에 연결하는 Vue 3 클라이언트 |
| [rabbitmq-sample](rabbitmq-sample) | RabbitMQ Queue로 메시지 발행·수신 |

환경: Spring Boot 3.1 · JDK 17

## 실행

브로커는 Docker로 띄웁니다. 계정은 각 이미지의 기본값을 사용합니다.

ActiveMQ

```bash
docker run -p 61616:61616 -p 61613:61613 -p 8161:8161 rmohr/activemq
```

RabbitMQ

```bash
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:management
```

각 폴더에서 애플리케이션을 실행한 뒤 `http/message.http` 파일로 메시지를 보냅니다. 애플리케이션은 9091 포트를 사용합니다.

```bash
./gradlew bootRun
```

## 관련 글

- [ActiveMQ + STOMP 연동하기](https://tychejin.tistory.com/422)
- [STOMP 사용 시 Interceptor 및 errorHandling 적용](https://tychejin.tistory.com/423)
