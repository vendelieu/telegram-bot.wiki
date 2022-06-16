The bot can also provide the ability to remember some data through the [`BotUserData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces/-bot-chat-data/index.html) and [`BotChatData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces/-bot-user-data/index.html) interfaces.

- [`userData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot/-telegram-bot/user-data.html) is a user-level cache.
- [`chatData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot/-telegram-bot/chat-data.html) is a class-level cache, i.e. the cache will be stored until the user moves to a command or input that is in a
  different class. ([`userData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot/-telegram-bot/user-data.html) must be present for this scheme to work correctly)

These tools are not provided by default, but can be implemented through [`BotUserData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces/-bot-chat-data/index.html) and [`BotChatData`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces/-bot-user-data/index.html) interfaces using
the data storage tools of your choice.

To install, all you need to do is assign via TelegramBot:

```kotlin
suspend fun main() {
    val bot = TelegramBot("BOT_TOKEN", "com.example.controllers")
    bot.userData = BotUserDataImpl()
    bot.chatData = BotChatDataImpl()

    bot.update.setListener {
        handle(it)
    }
}

@TelegramCommand(["/start"])
suspend fun start(user: User, bot: TelegramBot) {
    bot.userData?.set(user.id, "test", "value") // now we can use it in any part of our code
    message { "Hello" }.send(to = user, via = bot)
}

@TelegramCommand(["/test"])
suspend fun test(user: User, bot: TelegramBot) {
    val testVal = bot.userData?.get(user.id, "test").toString()
    message { "stored value: $testVal" }.send(to = user, via = bot)
}
```