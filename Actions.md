# All requests is Actions
All telegram api requests are various kinds of [`TgAction`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-tg-action/index.html) interfaces that implementing different methods such as [`SendMessageAction`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.api/-send-message-action/index.html), \
which have wrapped in the form of [`message()`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.api/message.html)-type functions for the convenience of the library interface.

<p align="center">
    <img src="https://github.com/vendelieu/telegram-bot/assets/3987067/618c5e14-f59f-4baf-ab5e-0dc38246ab85" alt="Actions diagram" />
</p>

Each `Action` may be able of having its own possible methods, depending on the available [`Feature`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces.features/-feature/index.html).

You can read more in the [Features section](https://github.com/vendelieu/telegram-bot/wiki/Features).

# Requests limiting

Library as well supports limiting requests from users:

```kotlin
// ...
val bot = TelegramBot("BOT_TOKEN") {
    rateLimiter { // general limits
        limits = RateLimits(period = 10000, rate = 5)
    }
}

// Limits on certain actions
@CommandHandler(["/start"], RateLimits(period = 1000L, rate = 1L)) // or InputHandler
suspend fun start(user: User, bot: TelegramBot) {
    // ...
}
// In manual mode
onCommand("/start", RateLimits(period = 1000L, rate = 1L)) {
    // ...
}
// ...
```

By default after limit is exceeded bot will send message:

```kotlin
message("Request limit exceeded, try again later.").send(telegramId, bot)
```

But it can be change in configuration

```kotlin
val bot = TelegramBot("...") {
    rateLimiter {
      exceededAction = {telegramId: Long, bot: TelegramBot ->
        message("limit exceeded aaaaa...").send(telegramId, bot) 
          // change message there or do whatever you like
    }
}
```

# See also

* [Bot context](https://github.com/vendelieu/telegram-bot/wiki/Bot-Context)
