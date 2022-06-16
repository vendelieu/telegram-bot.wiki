# Our first bot

Let's look at an example of the simplest echo bot:

```kotlin
suspend fun main() {
    val bot = TelegramBot("BOT_TOKEN", "com.github.vendelieu.samples.controller")

    bot.update.setListener {
        message(it.message?.text ?: "").send(it.message?.from?.id ?: 0, bot)
    }
}
```
Let's go through the steps of what is what:
#### 1. `suspend fun main()`
We need the `suspend` function to be able to make requests from the coroutine world (asynchronous) inside. \
You can read more about it in the official [documentation](https://kotlinlang.org/docs/coroutines-basics.html). \
You may also notice that you can use the `runBlocking{}` function to enter the coroutine world: `fun main() = runBlocking {}`

#### 2. `TelegramBot("BOT_TOKEN", "com.github.vendelieu.samples.controller")`

Next comes the initialization of the bot itself, the first parameter is the `token` and the next are the path by which the search `commands` and `inputs`.

You can see more parameters and possible functions in documentation [there](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot/-telegram-bot/index.html).

#### 3. `bot.update.setListener {}`
Next is the [`UpdateHandler`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.core/-telegram-update-handler/index.html) method, which starts listening for updates in [long-polling](https://en.wikipedia.org/wiki/Push_technology#Long_polling) mode.

Inside its lambda, you can define the actions that will be applied to each update, which will also be available inside the lambda as a context parameter `it`.

#### 4. `message {}.send()`
Here, we immediately duplicate the message we receive by sending through the `message {}` function, which is the [SendMessageAction](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.api/-send-message-action/index.html) interface. \
You can also instantiate the actions directly if that's more comfortable for you. 

You can read more about `Actions` and their hierarchy in the appropriate [section](https://github.com/vendelieu/telegram-bot/wiki/Actions).

## Manual handling

It is also possible to manually process updates without annotations and code chunking.

You can use [`ManualHandlingDsl`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.core/-manual-handling-dsl/index.html) for this.

```kotlin
suspend fun main() {
    val bot = TelegramBot("BOT_TOKEN", "com.github.vendelieu.samples.controller")

    bot.update.setListener {
        handle(it) {
            onMessage {
                message { it.message?.text ?: "" }.send(it.message!!.from!!.id, bot)
            }
        }
}
```
Even more than that, they can be easily combined:
```kotlin
suspend fun main() {
    val bot = TelegramBot("BOT_TOKEN", "com.github.vendelieu.samples.controller")

    bot.update.setListener {
        handle(it) // Here we send the update for annotation processing.
        handle(it) { // Here we manually process it afterwards.
            onMessage {
                message { it.message?.text ?: "" }.send(it.message!!.from!!.id, bot)
            }
        }
}
```
Example of combining usage you can see in a [poll sample](https://github.com/vendelieu/telegram-bot/blob/master/samples/poll/src/main/kotlin/com/github/vendelieu/samples/PollApplication.kt).

Manual processing can be convenient for processing certain types of updates.

It is also worth noting that if you define the same commands in the two modes, they can be processed several times. \
You can also read more in a dedicated [article](https://github.com/vendelieu/telegram-bot/wiki/Manual-Dsl).

_All sources can be found in the folder with [examples](https://github.com/vendelieu/telegram-bot/tree/master/samples) - [Echo bot sample](https://github.com/vendelieu/telegram-bot/tree/master/samples/echo)_

## See also
* [Actions](https://github.com/vendelieu/telegram-bot/wiki/Actions)
* [Features](https://github.com/vendelieu/telegram-bot/wiki/Features)
* [Updates handling](https://github.com/vendelieu/telegram-bot/wiki/Updates-handling)
* [Manual Dsl](https://github.com/vendelieu/telegram-bot/wiki/Manual-Dsl)