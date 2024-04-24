## Introduction

The Spring Starter Library for Telegram Bots is an auto-configuration module that integrates Telegram bot functionalities into Spring Boot applications. It leverages the power of Spring Boot's dependency injection and configuration properties to automatically configure Telegram bots based on the provided configuration. This library is particularly useful for developers looking to build Telegram bots using Kotlin and Spring Boot, offering a streamlined approach to bot development and management.

## Key Features

- **Auto-Configuration**: The library automatically configures Telegram bots based on the provided configuration properties, eliminating the need for manual setup.
- **Configuration Properties**: It supports configuration properties for easy customization of bot settings, such as bot tokens, package names, and identifiers.
- **Spring Integration**: Seamlessly integrates with the Spring ecosystem, utilizing Spring's dependency injection and application context for managing bot instances.
- **Coroutine Support**: Leverages Kotlin coroutines for asynchronous bot operations, ensuring efficient and non-blocking execution.

## Getting Started

To use the Spring Starter Library for Telegram Bots, you need to include it as a dependency in your Spring Boot project. The library is designed to work with Spring Boot applications and requires the Spring Boot framework to function.

### Dependency

Add the following dependency to your `build.gradle` or `pom.xml` file:

```gradle
dependencies {
    implementation 'eu.vendeli:spring-starter:<version>'
}
```

Replace `<version>` with the latest version of the library.

### Configuration

The library uses Spring Boot's `@ConfigurationProperties` to bind configuration properties. You can define your bot configurations in the `application.properties` or `application.yml` file of your Spring Boot application.

```yaml
ktgram:
 autoStartPolling: true
 bot:
    - token: YOUR_BOT_TOKEN
      pckg: com.example.bot
      identifier: MyBot
```

### Usage

Once the library is included and configured, it automatically creates and configures Telegram bot instances based on the provided configuration.

It also supports multiple bot instances, to initialize several ones just declare it as new entry in bot section:

```yaml
ktgram:
 autoStartPolling: true
 bot:
    - token: YOUR_BOT_TOKEN
    - token: SECOND_BOT_TOKEN
```

## Advanced Configuration

For more advanced configurations, such as customizing bot behavior or integrating with other Spring components, you can extend the `BotConfiguration` class and change bot configuration through its `applyCfg` method, you can see example [there](https://github.com/vendelieu/telegram-bot_template/blob/spring-bot/src/main/kotlin/com/example/springbot/configuration/BotConfig.kt).

> [!TIP]
> To configure each initialized instance with a custom configuration, distinguish them by their identifier (the BotConfiguration class also has an identifier).

## Conclusion

The Spring Starter Library for Telegram Bot offers a powerful and flexible way to integrate Telegram bots into Spring Boot applications. With its auto-configuration capabilities, support for configuration properties, and seamless integration with the Spring ecosystem, it simplifies the development and management of Telegram bots. Whether you're building a simple bot or a complex application, this library provides the tools you need to get started quickly and efficiently.