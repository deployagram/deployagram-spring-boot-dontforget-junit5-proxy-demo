# Deployagram Spring Boot DontForget demo (JUnit 5, HTTP Proxy, Kafka)

A Spring Boot version of DontForget. It reads book suggestions from Kafka and emails the reader through the Emailer. Its
service test calls the Emailer through the [Deployagram](https://deployagram.com) HTTP Proxy, so both sides of the call are
recorded.

It is the Proxy counterpart of [`deployagram-spring-boot-dontforget-wiremock-junit5-demo`](../deployagram-spring-boot-dontforget-wiremock-junit5-demo),
which records the Emailer with a WireMock listener instead.

## What it does

The app listens on `SuppliedSuggestionsTopic`. Each message is a suggestion from BookOverflow:

```json
{
  "email": "test@deployagram.com",
  "suggestion": { "name": "Refactoring", "edition": "1st", "format": "paperback", "authors": ["Fowler Martin", "Beck Kent"] }
}
```

For each message it calls the Emailer:

```
POST /Emailer/email
{ "email": "...", "subject": "Don't forget to check this out!", "body": "We think you've recently considered Refactoring (Fowler, Beck). The 1st edition is available in paperback!" }
```

## What it is for

* test a Kafka consumer that calls an HTTP service, with the Deployagram HTTP Proxy recording the call;
* write the tests in **JUnit 5**, with **given / when / then** steps.

## Tech

* Java 21, Spring Boot, Gradle (checked-in wrapper)
* Spring Kafka, Testcontainers
* JUnit 5, Awaitility
* Deployagram: `deployagram-annotations-junit5`, `deployagram-kafka-interceptors`

## Project layout

```
src/main/java/com/deployagram/demo/
    DeployagramSpringBootDemoApplication.java   the Spring Boot application
    config/AppConfig.java                       the Emailer client configuration
    kafka/SuggestionConsumer.java               @KafkaListener on SuppliedSuggestionsTopic
    kafka/SuggestionMessage.java                the suggestion, as BookOverflow publishes it
    model/EmailRequest.java                     the email the Emailer receives
    service/EmailerService.java                 POST /Emailer/email
src/main/resources/application.properties       the Emailer URL and the Kafka consumer settings
src/test/java/com/deployagram/demo/deployagramspringbootdemo/
    DeployagramSpringBootDemoApplicationTests.java   the service test, with the Proxy routes
    TestcontainersConfiguration.java                 Kafka, in Testcontainers
    TestBootApplication.java                         the application used by the test
```

## Run the tests

You need Java 21, Docker running, and the Deployagram images pulled.

Java 21 is set by the `.sdkmanrc` file in this folder. Run `sdk env` here, or turn on SDKMAN's auto-env, before you build. Shells that don't load SDKMAN, such as IDE run configurations and CI, need `JAVA_HOME` set to a Java 21 JDK instead.

Create two files in this folder. Both are listed in `.gitignore`. **Never commit them.**

`.env`

```
DEPLOYAGRAM_LICENSE_KEY=<your licence key>
DEPLOYAGRAM_CLOUD_USERNAME=<your Deployagram Cloud username>
DEPLOYAGRAM_CLOUD_PASSWORD=<your Deployagram Cloud password>
DEPLOYAGRAM_CLIENT_ID=<your Deployagram client ID>
```

`.deployagram` contains your licence file (the `-----BEGIN LICENSE FILE-----` block).

From the command line, the `set -a` line exports the variables in `.env` for the Gradle run:

```bash
sdk env
set -a; source .env; set +a
./gradlew test
```

From IntelliJ IDEA, the run configuration does not read `.env`. Add the same variables to the run configuration's
environment variables, or use the EnvFile plugin pointed at `.env`. Without `DEPLOYAGRAM_LICENSE_KEY`, the proxy starts with
a placeholder licence key, and the test fails.

The `@Deployagram` annotation starts the Collector and the HTTP Proxy in Docker, if they are not already running.

### What the test checks

`messageIsProcessed` publishes a suggestion for `test@deployagram.com` to `SuppliedSuggestionsTopic`, and checks that the
Emailer receives the matching email through the Proxy.

## Deployagram instrumentation

* `@Deployagram(startEnvironment = true, proxyPort = ...)` starts the Collector and the Proxy.
* `@DeployagramConfigEntry` declares the Proxy route for the Emailer. The Proxy records the call from `DontForget` to `Emailer`.
* `deployagram-kafka-interceptors` reports each consumed record under `DontForget`.

## History

If you inspect the commits, you will find:

* Created new Spring Boot project
* Created functional app: reads from a Kafka topic and calls another app over HTTP, with a service test that writes to the topic and checks the HTTP test double is called
* Deployagram instrumentation for HTTP
* Deployagram instrumentation for Kafka Consumer

## [License](./LICENSE)
