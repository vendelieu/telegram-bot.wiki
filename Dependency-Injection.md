Also, if you want to use some libraries for [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) you can redefine the [`ClassManager`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces/-class-manager/index.html) interface, \
using your preferred mechanism and pass it on when initializing the bot.

```kotlin
suspend fun main() {
    val bot = TelegramBot("BOT_TOKEN", "com.example.controllers", classManager = ClassManagerImpl())

    bot.update.setListener {
        handle(it)
    }
}
```

[`ClassManagerImpl`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.core/-class-manager-impl/index.html) is used by default.

Which uses the following mechanism:

```kotlin
class ClassManagerImpl : ClassManager {
    override fun getInstance(clazz: Class<*>, vararg initParams: Any?) Any =
        clazz.declaredConstructors.first().newInstance(initParams)
}
```