# To ~~infinity~~ manual handling and beyond!
Although the basic mechanism of working with the bot involves working with annotations, but nevertheless it does not prevent the use of manual update processing.

Moreover, the flexibility of the bot interface also allows you to combine the two modes.

## Manual handling DSL
In most manual processing methods differ in the types of [`Update`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types/-update/index.html) supported, in simple terms you can put a listener on a certain type of data.

By way of example:

```kotlin
suspend fun main() {
    val bot = TelegramBot("BOT_TOKEN", "eu.vendeli.samples.controller")

    bot.update.setListener {
        handle(it) {
            onChosenInlineResult {result->
                println("got a result ${result.resultId} from ${result.from}")
            }
        }
}
```

## Commands and Inputs

It is also possible to process both `commands` and `inputs`, and in contrast to working through annotations, there is support for regex commands.

See example:

```kotlin
suspend fun main() {
    val bot = TelegramBot("BOT_TOKEN", "eu.vendeli.samples.controller")

    bot.update.setListener {
        handle(it) {
            // regular command
            onCommand("/start") { params ->
                message { "Hello" }.send(it.message!!.from!!.id, bot)
            }
            onCommand("""(red|green|blue)""".toRegex()) {
                message { "you typed ${it.update.message?.text} color" }.send(it.message!!.from!!.id, bot)
            }
        }
    }
}
```

In the context of the `onCommand` function, parameters in the format `Map<String, String>` are passed, \
parsed appropriately specified in the parameter [`argsParsingMode`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.core/-manual-handling-dsl/args-parsing-mode.html). 

Two formats are supported - [`ArgsMode.Query`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.core/-manual-handling-dsl/-args-mode/-query/index.html), [`ArgsMode.SpaceKeyValue`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.core/-manual-handling-dsl/-args-mode/-space-key-value/index.html). \
The latter implies a command divided by spaces and with additional parameters that are also separated by spaces. \
If there is a value missing to the key in this mode, an empty string will be assigned.

### Inputs
It is also possible to use inputs through the familiar [`bot.input`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot/-telegram-bot/input.html) mechanism.

```kotlin
suspend fun main() {
    val bot = TelegramBot("BOT_TOKEN", "eu.vendeli.samples.controller")

    bot.update.setListener {
        handle(it) {
            // regular command
            onCommand("/start") { params ->
                val user = it.message!!.from!!.id
                message { "Hello, what's your name?" }.send(user, bot)
                bot.input?.set(user, "testInput")
            }
            onInput("testInput") {
                message { "Hey, nice to meet you, ${it.message?.text}" }.send(it.message!!.from!!.id, bot)
            }
        }
    }
}
```
But it's worth noting that, unlike annotation mode, there is no special processing priority here, and everything depends on the sequence you determine yourself. \
That's why I recommend putting the commands above the inputs, see [Updates handling article](https://github.com/vendelieu/telegram-bot/wiki/Updates-handling#how-things-work-inside).

You can read more about methods in the [`ManualHandlingDsl`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.core/-manual-handling-dsl/index.html) class documentation.