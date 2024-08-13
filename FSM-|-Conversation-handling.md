The library also supports the FSM mechanism, which is a mechanism for progressive processing of user input with incorrect input handling.

# In theory

Let's imagine a situation where you need to collect a user survey, you can ask for all the data of a person at one step, but with incorrect input of one of the parameters, it will be difficult both for the user and for us, and each step may have a difference depending on certain input data.

Now let's imagine step-by-step input of data, where the bot enters dialogue mode with the user.

<p align="center">
  <img src="https://github.com/vendelieu/telegram-bot/assets/3987067/2e84fa00-e59c-4352-8665-83be3b971e7b" alt="Handling process diagram" />
</p>

Green arrows indicate the process of transitioning through steps without errors, blue arrows mean saving the current state and waiting for re-input (for example, if the user indicated that he is -100 years old, it should ask for age again), and red ones show exit from the entire process due to any command or any other meaning cancellation.

# In practice

Such a mechanism can be implemented in the library through a simple class that implements a certain interface and marked with a specific annotation `@InputChain`.


```kotlin
@InputChain
class Conversation {
    object Name : ChainLink() {
        override val breakCondition = BreakCondition { _, update, _ -> update.text.isEmpty() }
        override val retryAfterBreak = true

        override suspend fun action(user: User, update: ProcessedUpdate, bot: TelegramBot) {
            bot.userData[user, "name"] = update.text

            message { "Oh, ${update.text}, nice to meet you!" }
            message { "How old are you?" }.send(user, bot)
        }

        override suspend fun breakAction(user: User, update: ProcessedUpdate, bot: TelegramBot) {
            message {
                "Please say your name, because that's what well-mannered people do :)"
            }.send(user, bot)
        }
    }

    object Age : ChainLink() {
        override val breakCondition = BreakCondition { _, update, _ -> update.text.toIntOrNull() == null }

        override suspend fun action(user: User, update: ProcessedUpdate, bot: TelegramBot) {
            val name = bot.userData[user, "name"]
            message {
                "I'm not good at remembering, but I remembered you! You're $name and you're ${update.text} years old."
            }.send(user, bot)
        }

        override suspend fun breakAction(user: User, update: ProcessedUpdate, bot: TelegramBot) {
            message {
                "Perhaps it's not nice to ask your age, but maybe you can tell me anyway."
            }.send(user, bot)
        }
    }
}
```

And after we described the mechanism to start the processing, we just need to call the method and specify the initial step, then the library itself will follow the sequence.

```kotlin
bot.inputListener.setChain(user, Conversation.Name)
```

## `ChainStateManager`

There's also a mechanism to automatically save a state from each step.

It requires adding [`ChainStateManager`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces.ctx/-chain-state-manager/index.html) implementation to the parent class,
also in the links themselves you can specify which parameter to save or make transformations through overriding [`stateSelector`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types.internal/-chain-link/state-selector.html) parameter, by default `text` payload is taken.

Default implementation via `ConcurrentHashMap` - [`ChainStateManagerImpl`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.implementations/-chain-state-manager-impl/index.html) is provided, but for serious projects it is recommended to use other solutions :).
