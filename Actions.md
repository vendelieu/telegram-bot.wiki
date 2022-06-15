# All requests is Actions
All telegram api requests are various kinds of [`TgAction`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces/-tg-action/index.html) interfaces that implementing different methods such as [`SendMessageAction`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.api/-send-message-action/index.html), \
which, in turn, are wrapped in the form of [`message()`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.api/message.html)-type functions for the convenience of the library interface.

![Actions (1)](https://user-images.githubusercontent.com/3987067/173956662-fb209997-abed-4a7e-8c84-2020f08cb6ad.png)

Each `TgAction` may be able of having its own possible methods, depending on the available [`Features`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces.features/-features/index.html).

You can read more in the [Features section](https://github.com/vendelieu/telegram-bot/wiki/Features).
