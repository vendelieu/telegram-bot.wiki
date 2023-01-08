# Our first bot

Let's look at an example of the simplest echo bot:

```kotlin
fun main() = runBlocking {
    val bot = TelegramBot("BOT_TOKEN")

    bot.handleUpdates {
        onMessage {
             message(data.text ?: "").send(data.from?.id ?: 0, bot)
        }
    }
}
```
Let's go through the steps of what is what:
#### 1. `fun main() = runBlocking {}`
To work with the bot we have to create an entry point into the asynchronous world, for this we use `runBlocking` so that we don't have problems with the main function.\
You can read more about it in the kotlin official [documentation](https://kotlinlang.org/docs/coroutines-basics.html). 

#### 2. `TelegramBot("BOT_TOKEN")`

Next comes the initialization of the bot itself, the first parameter is the `token`.

You can see more parameters and possible functions in documentation [there](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot/-telegram-bot/index.html).

#### 3. `bot.handleUpdates {}`
Next is the shortcut for the lower method [`bot.update.setListener`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.core/-telegram-update-handler/set-listener.html), which sets the behavior that will be applied to incoming updates and starts listening in [long-polling](https://en.wikipedia.org/wiki/Push_technology#Long_polling) mode.

Inside its lambda, you can define the actions that will be applied to each update, which will also be available inside the lambda as a context parameter `update`, in manual mode there's also provided [`ActionContext<T>`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types.internal/-action-context/index.html) where `T` is action related type and data with that type always will be provided in `data` parameter of `ActionContext` as you can see in its structure.

#### 4. `message {}.send()`
Here, we immediately duplicate the message we receive by sending through the `message {}` function, which is the [SendMessageAction](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.api/-send-message-action/index.html) interface. \
You can also instantiate the actions directly if that's more comfortable for you. 

You can read more about `Actions` and their hierarchy in the appropriate [section](https://github.com/vendelieu/telegram-bot/wiki/Actions).

_All sources can be found in the template repository with [examples](https://github.com/vendelieu/telegram-bot_template) - [Echo bot sample](https://github.com/vendelieu/telegram-bot_template/tree/echo)_

## See also
* [Actions](https://github.com/vendelieu/telegram-bot/wiki/Actions)
* [Features](https://github.com/vendelieu/telegram-bot/wiki/Features)
* [Updates handling](https://github.com/vendelieu/telegram-bot/wiki/Updates-handling)
* [Manual Dsl](https://github.com/vendelieu/telegram-bot/wiki/Manual-Dsl)