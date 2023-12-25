# Processors

Before we discuss the processing itself, let's talk about the processors, there are two kinds of them [`ReflectionUpdateHandler`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.core/-reflection-update-handler/index.html) and [`CodegenUpdateHandler`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.core/-codegen-update-handler/index.html).

Processors have their own specific nuances, let's discuss them:

## Codegen handler

if you connect ksp plugin

```gradle
plugins {
    // ...
    id("com.google.devtools.ksp") version "1.9.22-1.0.16" // or another more suitable version
}
```

and specify codgen-processor dependency with lib dependency itself

```gradle
dependencies {
    // ...
    implementation("eu.vendeli:telegram-bot:x.y.z")
    ksp("eu.vendeli:ksp:x.y.z")
}

```

actions will be collected in compile time, also uniqueness of commands takes into account the type of update, i.e. you can have different command for different types of updates, unlike reflection handler.

Also for this processor it is not necessary to specify a package to search for actions.

If you want to limit the area in which the package will be searched, you can pass a parameter to ksp:

```gradle
ksp {
    arg("package", "com.example.mybot")
}
```

note in such a case, in order for the collected actions to be processed correctly, you must also specify the package in the instance itself.

```kotlin
fun main() = runBlocking {
    val bot = TelegramBot("BOT_TOKEN", "com.example.mybot")

    bot.handleUpdates()
    // start long-polling listener
}
```


this condition is added to be able to run multiple bot instances, to specify different packages you need to specify them via `;`


```gradle
ksp {
    arg("package", "com.example.mybot;com.example.mybot2")
}
```

### AutoWiring objects

also to add autowiring objects you need to declare somewhere a `class`/`object` that implements the interface [`Autowiring`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-autowiring/index.html), also you need to annotate it with [`@Injectable`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.annotations/-injectable/index.html), instead of passing it to the bot.


## Reflection processor

Unless you add the ksp plugin and specify a dependency-processor as described above, the bot will use processing via `Reflection`.

The specificity of the processor is that it uses reflection to prepare method parameters and also their invocation.

Also as described above, the command scope is used only to limit one unique action.

### Autowiring

To be able to automatically pass an object to your action you also need to implement the [`Autowiring`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-autowiring/index.html) interface and add it via a bot:

```kotlin
fun main() = runBlocking {
    val bot = TelegramBot("BOT_TOKEN", "com.example.mybot")

    bot.addAutowiringObject(YourClass::class.java) {
        Autowiring { update, bot -> 
            YourClass() // there you need to declare how to get specified object
        }
    }

    bot.handleUpdates()
    // start long-polling listener
}
```

# Annotation mode

Let's take a closer look at the processing.

Updates in annotation mode are processed in a certain priority, which you can see in the image:

<p align="center">
    <img src="https://github.com/vendelieu/telegram-bot/assets/3987067/55e3ce19-460c-4dc0-a870-1fec517b2320" alt="Handling priority" />
</p>


So even if the bot is in input listening mode, this will not prevent the user from switching to another command, \
it also protects against getting the command through the input, i.e. when you listen for example to the username, and you get a `/start` command to input.

and there's also a `UpdateHandler`, which is handled independently of other events and in parallel.

## And what interaction mechanisms are provided?

Let's look at it by examples

### Input listening

Besides the usual commands, the library also provides an input waiting interface that can be used for multistep logic:

```kotlin
@CommandHandler(["/start"])
suspend fun start(user: User, bot: TelegramBot) {
    message { "Hello, please enter your name:" }.send(to = user, via = bot)
    bot.inputListener[user] = "nameInputCatch"
}

@InputHandler(["nameInputCatch"])
suspend fun nameInputCatch(update: ProcessedUpdate, user: User, bot: TelegramBot) {
    message { "My name is Adam, nice to meet you ${update.text}!" }.send(user, bot)
}
```

The basic implementation of waiting inputs uses `ConcurrentHashMap<String, String>`\
but for custom you can use your own implementation of storage based on your preferred tools
(redis/caffeine/etc.).\
All you have to do is implement [`InputListener`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-input-listener/index.html) interface.

The difference between the command and the input in the library context is that the presence of the command is checked in the message/callback and the presence of the input point is checked in the user context and the input is respectively sent to the targeting function as an update (i.e. can be used to handle any kind of update).

### Handling updates by its type

It is also possible to process updates by type, so if a certain type of update arrives, it can be handled separately.

Note that processing by type is done outside of the order of other actions and is done before them.

Here's example:

```kotlin
@UpdateHandler([UpdateType.MESSAGE])
suspend fun handleAllMessages(update: MessageUpdate, user: User, bot: TelegramBot) {
    message { "Hello" }.send(user, bot)
}
```

### Handling unhandled :)

It is also possible to process updates that have not been processed by any command or input.

```kotlin
@UnprocessedHandler
suspend fun unhandledUpdates(user: User, bot: TelegramBot) {
    message { "The bot does not understand what you want him to do." }.send(user, bot)
}
```

### Callback processing

As described in the [about article](https://github.com/vendelieu/telegram-bot/wiki/About-project#commands), callbacks and commands count as one entity by default, so the processing is done by the same mechanism.

(But if you want to have separate processing, the `@CommandHandler` annotation has a [`scope`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.annotations/-command-handler/scope.html) parameter that you can isolate through.)


With the callback you can pass data in the format query parameters, \
e.g. `greeting?name=Adam` in this example greeting is a command and everything after ? is data\
in the format of key=value with `&` separator.

It also possible to change command processing format and its delimiters in configuration.

you must use the parameter name in the target function or use the `@ParamMapping` annotation to pass the data
correctly.

The correct target function for our command `greeting?name=Adam` would be this example:

```kotlin
@CommandHandler(["greeting"])
suspend fun greeting(name: String, user: User, bot: TelegramBot) {
    message { "Hello, $name" }.send(to = user, via = bot)
}
```

or with `@ParamMapping` annotation:

```kotlin
@CommandHandler(["greeting"])
suspend fun greeting(@ParamMapping("name") anyParameterName: String, user: User, bot: TelegramBot) {
    message { "Hello, $anyParameterName" }.send(to = user, via = bot)
}
```

The use of `@ParamMapping` annotation is also very helpful\
when you need to send a large amount of data because the Telegram API has a limit of 64 characters in the callback.
And also it can be used for catching unnamed parameters which passes by 'param_n' pattern, where n is its ordinal.

So you can abbreviate the variable names in the callback itself and use clear readable names in the code.

#### Supported value types

Values passed through the callback can only be of certain java base types as:

- `String`
- `Integer`
- `Long`
- `Short`
- `Float`
- `Double`

If a parameter was declared as a certain type, but the past value does not match, then `null` will be passed.

### Autowiring objects

After explaining the process of transferring data through the callback, a reasonable question may arise, \
what are the objects `User`, `TelegramBot`, `ProcessedUpdate` and how do they get to the target function\
if they are not specified anywhere in the callback, in the command or in the input?

The point is that these are internal library autowiring objects that are automatically passed to the target function if they
have been declared.\
That is, if you need them, you can declare, and they will be transferred, if not, and there will be no problem.

- [`ProcessedUpdate`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types.internal/-processed-update/index.html) - current update processed by bot ([`MessageUpdate`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types.internal/-message-update/index.html), [`CallbackQueryUpdate`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types.internal/-callback-query-update/index.html) works either).
- [`User`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types/-user/index.html) - user object, for those cases when we do not need to use all update, but only user to send him a message.
- And finally [`TelegramBot`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot/-telegram-bot/index.html), this is the instance of the current bot required for sending actions.

It is also possible to add your own autowiring objects with [`Autowiring`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-autowiring/index.html) interface:

```kotlin
data class UserContext(val id: Long)

bot.addAutowiringObject(UserContext::class.java) {
    Autowiring { update, bot -> 
      // You can, for example, take the internal user ID from the database by telegramId
      // db.select().from(User).where(telegram_id = update.user.id)
      UserContext(1)
    }
}
```

# Manual handling

You can read more about manual processing in a [related article](https://github.com/vendelieu/telegram-bot/wiki/Manual-Dsl).

The examples above mostly used the annotation processing method, but there are also other ways to process.

You are free to choose in which way you want to handle updates manually or annotation or even both.

For manual mode you can use [`ManualHandlingDsl`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.core/-manual-handling-dsl/index.html) for this.

```kotlin
fun main() = runBlocking {
    val bot = TelegramBot("BOT_TOKEN")

    bot.handleUpdates {
         onMessage {
             message { data.message?.text ?: "" }.send(data.message?.from!!, bot)
         }
   }
}
```
Even more than that, they can be easily combined:
```kotlin
fun main() = runBlocking {
    val bot = TelegramBot("BOT_TOKEN", "eu.vendeli.samples.controller")

    bot.update.setListener {
        handle(it) // Here we send the update for annotation processing.
        handle(it) { // Here we manually process it afterwards.
            onMessage {
                message { it.message?.text ?: "" }.send(it.message!!.from!!.id, bot)
            }
        }
}
```
Example of combining usage you can see in a [poll sample](https://github.com/vendelieu/telegram-bot_template/blob/poll/src/main/kotlin/com/example/poll/PollApplication.kt).

It is also worth noting that if you define the same commands in the two modes, they can be processed several times. 

The processing will be done in the order in which the handlers are defined.
