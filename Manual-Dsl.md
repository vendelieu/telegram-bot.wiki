# To ~~infinity~~ manual handling and beyond!
Although the basic mechanism of working with the bot involves working with annotations, but nevertheless it does not prevent the use of manual update processing.

Moreover, the flexibility of the bot interface also allows you to combine the two modes.

## Manual handling DSL
In most manual processing methods differ in the types of [`Update`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types/-update/index.html) supported, in simple terms you can put a listener on a certain type of data.

By way of example:

```kotlin
suspend fun main() {
    val bot = TelegramBot("BOT_TOKEN")

    bot.handleUpdates() {
        onChosenInlineResult {
            println("got a result ${data.resultId} from ${data.from}")
        }
    }
}
```

## Commands and Inputs

It is also possible to process both `commands` and `inputs`, and in contrast to working through annotations, there is support for regex commands.

See example:

```kotlin
fun main() = runBlocking {
    val bot = TelegramBot("BOT_TOKEN")

    bot.handleUpdates() {
            // regular command
        onCommand("/start") {
            message { "Hello" }.send(user, bot)
        }
        onCommand("""(red|green|blue)""".toRegex()) {
            message { "you typed ${update.message.text} color" }.send(user, bot)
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
It is also possible to use inputs through the familiar [`bot.inputListener`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot/-telegram-bot/input-listener.html) mechanism.

```kotlin
fun main() = runBlocking {
    val bot = TelegramBot("BOT_TOKEN")

    bot.handleUpdates() {
            // regular command
        onCommand("/start") {
            message { "Hello, what's your name?" }.send(user, bot)
            bot.inputListener.set(user.id, "testInput")
        }
        onInput("testInput") {
            message { "Hey, nice to meet you, ${message.text}" }.send(user, bot)
        }
    }
}
```
Also, you can use input chaining:
```kotlin
inputChain("conversation") {
     message { "Nice to meet you, ${message.text}" }.send(user, bot)
     message { "What is your favorite food?" }.send(user, bot)
}.breakIf({ message.text == "peanut butter" }) { // chain break condition
     message { "Oh, too bad, I'm allergic to it." }.send(user, bot)
     // action that will be applied when match
}.andThen {
     // next input point if break condition doesn't match
}
```

You can read more about methods in the [`ManualHandlingDsl`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.core/-manual-handling-dsl/index.html) class documentation.