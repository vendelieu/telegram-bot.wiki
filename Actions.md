# All requests is Actions
All telegram api requests are various kinds of [`TgAction`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-tg-action/index.html) interfaces that implementing different methods such as [`SendMessageAction`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.api/-send-message-action/index.html), \
which have wrapped in the form of [`message()`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.api/message.html)-type functions for the convenience of the library interface.

<p align="center">
    <img src="https://github.com/vendelieu/telegram-bot/assets/3987067/618c5e14-f59f-4baf-ab5e-0dc38246ab85" alt="Actions diagram" />
</p>

Each `Action` may be able of having its own possible methods, depending on the available [`Feature`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces.features/-feature/index.html).

You can read more in the [Features section](https://github.com/vendelieu/telegram-bot/wiki/Features).

# See also

* [Bot context](https://github.com/vendelieu/telegram-bot/wiki/Bot-Context)
