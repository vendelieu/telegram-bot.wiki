# Our first bot

Let's look at an example of the simplest echo bot:

```kotlin
fun main() = runBlocking {
    val bot = TelegramBot("BOT_TOKEN")

    bot.handleUpdates()
}

@CommandHandler(["/start"])
suspend fun start(user: User, bot: TelegramBot) {
    message { "Hello!" }.send(user, bot)
}
```
Let's go through the steps of what is what:

#### 1. `TelegramBot("BOT_TOKEN")`

Next comes the initialization of the bot itself, the first parameter is the `token`.

You can see more parameters and possible functions in documentation [there](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot/-telegram-bot/index.html).

#### 2. `bot.handleUpdates {}`
Next is the shortcut for the another method [`bot.update.setListener`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.core/-telegram-update-handler/set-listener.html), which sets the behavior that will be applied to incoming updates and starts listening in [long-polling](https://en.wikipedia.org/wiki/Push_technology#Long_polling) mode.

#### 2. @CommandHandler(["/start"])
We mark function that will be triggered when given text/command will be catched.

#### 4. `message {}.send()`
Here, we send hello message to user that used `/start` command.

## See also
* [Actions](https://github.com/vendelieu/telegram-bot/wiki/Actions)
* [Features](https://github.com/vendelieu/telegram-bot/wiki/Features)
* [Updates handling](https://github.com/vendelieu/telegram-bot/wiki/Updates-handling)
* [Manual Dsl](https://github.com/vendelieu/telegram-bot/wiki/Manual-Dsl)