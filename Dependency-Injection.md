Also, if you want to use some libraries for [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) you can redefine the [`ClassManager`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-class-manager/index.html) interface, \
using your preferred mechanism and pass it on when initializing the bot.

```kotlin
fun main() = runBlocking {
    val bot = TelegramBot("BOT_TOKEN", "com.example.controllers") {
        classManager = ClassManagerImpl()
    }

    bot.handleUpdates()
}
```

[`ClassManagerImpl`](https://github.com/vendelieu/telegram-bot/blob/master/telegram-bot/src/main/kotlin/eu/vendeli/tgbot/core/ClassManagerImpl.kt) is used by default to invoke annotated methods.