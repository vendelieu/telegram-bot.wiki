Library provides plenty of configuration options, full list of which you can see in the [`BotConfiguration`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types.internal.configuration/-bot-configuration/index.html) class description.

There are also two approaches to configuring the bot:

# Configurator lambda

```kotlin
// ...
val bot = TelegramBot("BOT_TOKEN") {
  inputListener = RedisInputListenerImpl()
  classManager = KoinClassManagerImpl()
  logging {
      botLogLevel = LogLvl.DEBUG
  }
}
// ...
```

# ConfigLoader interface

There is also the ability to configure through a special [`ConfigLoader`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-config-loader/index.html) interface,\
 which you can use to load settings from external sources (`properties`, `command line args`, etc.).

The implementation of this interface can be passed through a secondary constructor and the instance will be configured accordingly.

```kotlin
val bot = TelegramBot(ConfigLoaderImpl)
```

By default in jvm target [`EnvConfigLoaderImpl`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.implementations/-env-config-loader-impl/index.html) is provided that gets the configuration from environment parameters.

i.e. you can just call a TelegramBot and pass loader:

```kotlin
val bot = TelegramBot(EnvConfigLoaderImpl)
```

and configuration will be picked up from the environment by such parameters:

```
TGBOT_TOKEN
TGBOT_COMMANDS_PACKAGE
TGBOT_API_HOST 
TGBOT_INPUT_LISTENER
TGBOT_CLASS_MANAGER
TGBOT_RATE_LIMITER

TGBOT_HTTPC_RQ_TIMEOUT_MILLIS
TGBOT_HTTPC_C_TIMEOUT_MILLIS
TGBOT_HTTPC_SOC_TIMEOUT_MILLIS
TGBOT_HTTPC_MAX_RQ_RETRY
TGBOT_HTTPC_RETRY_DELAY

TGBOT_LOG_BOT_LVL
TGBOT_LOG_HTTP_LVL

TGBOT_RATES_PERIOD
TGBOT_RATES_RATE

TGBOT_CTX_USER_DATA
TGBOT_CTX_CHAT_DATA

TGBOT_CMDPRS_CMD_DELIMITER
TGBOT_CMDPRS_PARAMS_DELIMITER
TGBOT_CMDPRS_PARAMVAL_DELIMITER
TGBOT_CMDPRS_RESTRICT_SPC_INCMD
```

Apart from `TGBOT_TOKEN` other parameters are optional, default values will be used instead of missing parameters.

Classes for contexts, etc. will be obtained from the provided path and will be initialized using the primary constructor.

You can also take a look at the [test](https://github.com/vendelieu/telegram-bot/blob/37d41cb9ad2e67d44119791c29bfe08933338924/telegram-bot/src/test/kotlin/eu/vendeli/TelegramBotTest.kt#L206-L260) to get a better idea of the data format.

