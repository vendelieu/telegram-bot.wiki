The bot can also provide the ability to remember some data through the [`UserData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-chat-data/index.html) and [`ChatData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-user-data/index.html) interfaces.

- [`userData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot/-telegram-bot/user-data.html) is a user-level cache.
- [`chatData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot/-telegram-bot/chat-data.html) is a class-level cache, i.e. the cache will be stored until the user moves to a command or input that is in a
  different class. (in manual mode it will work like as user data)

By default, implementation is provided through `ConcurrentHashMap` but can be changed to your own through [`UserData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-chat-data/index.html) and [`ChatData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-user-data/index.html) interfaces using
the data storage tools of your choice.

To change, all you need to do is assign via TelegramBot:

```kotlin
fun main() = runBlocking {
    val bot = TelegramBot("BOT_TOKEN", "com.example.controllers") {
        context {
          userData = UserDataImpl()
          chatData = ChatDataImpl()
        }
    }

    bot.handleUpdates()
}
```