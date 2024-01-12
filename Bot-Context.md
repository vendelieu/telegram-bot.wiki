<p align="center">
  <img src="https://github.com/vendelieu/telegram-bot/assets/3987067/2d9d612e-1cb9-4731-b4fc-f9968bd9f769" alt="Bot context diagram" />
</p>


The bot can also provide the ability to remember some data through the [`UserData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-chat-data/index.html) and [`ChatData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-user-data/index.html) interfaces.

- [`userData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot/-telegram-bot/user-data.html) is a user-level data.
- [`chatData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot/-telegram-bot/chat-data.html) is a class-level data, i.e. the data will be stored until the user moves to a command or input that is in a
  different class. (in function mode it will work like as user data)

By default, implementation is provided through [`ConcurrentHashMap`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/java.util.concurrent.-concurrent-map/) but can be changed to your own through [`UserData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-chat-data/index.html) and [`ChatData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-user-data/index.html) interfaces using
the data storage tools of your choice.

To change, all you need to do is assign via TelegramBot:

```kotlin
fun main() = runBlocking {
    val bot = TelegramBot("BOT_TOKEN") {
        context {
          userData = UserDataImpl()
          chatData = ChatDataImpl()
        }
    }

    bot.handleUpdates()
}
```

# See also

* [Home](https://github.com/vendelieu/telegram-bot/wiki)
* [Update parsing](https://github.com/vendelieu/telegram-bot/wiki/Update-parsing)