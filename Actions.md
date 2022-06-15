# All requests is Actions
All telegram api requests are various kinds of [`TgAction`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces/-tg-action/index.html) interfaces that implementing different methods such as [`SendMessageAction`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.api/-send-message-action/index.html), \
which, in turn, are wrapped in the form of [`message()`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.api/message.html)-type functions for the convenience of the library interface.

![Actions (3)](https://user-images.githubusercontent.com/3987067/173958841-931a295d-297b-4039-89e6-671001e31bf3.png)

Each `TgAction` may be able of having its own possible methods, depending on the available [`Features`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces.features/-features/index.html).

You can read more in the [Features section](https://github.com/vendelieu/telegram-bot/wiki/Features).
