# Actions Methods.
Different actions may have different [`Features`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces.features/-feature/index.html) depending on the Telegram Bot Api, such as:
[`OptionsFeature`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces.features/-options-feature/index.html),
[`MarkupFeature`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces.features/-markup-feature/index.html)
[`EntitiesFeature`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces.features/-entities-feature/index.html)
[`CaptionFeature`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces.features/-caption-feature/index.html).

Let's take a closer look at them:

## Options
For example, [`OptionsFeature`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces.features/-options-feature/index.html) is used to pass optional parameters.

Each action has its own type of options, the corresponding you can see in the `Action` itself in the `options` parameter, in properties section. \
For example, [here](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.api/-send-message-action/options.html) is the parameter for [`SendMessageAction`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.api/-send-message-action/index.html), which contains a [`MessageOptions`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types.internal.options/-message-options/index.html) data class with different parameters.

Example usage:

```kotlin
message{ "*Test*" }.options {
    parseMode = ParseMode.Markdown
}.send(user, bot)
```
## Markup
There is also a method for sending markups that supports different type of [keyboards](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.interfaces/-keyboard/index.html): \
[`ReplyKeyboardMarkup`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types.keyboard/-reply-keyboard-markup/index.html), [`InlineKeyboardMarkup`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types.keyboard/-inline-keyboard-markup/index.html), [`ForceReply`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types.keyboard/-force-reply/index.html), [`ReplyKeyboardRemove`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types.keyboard/-reply-keyboard-remove/index.html).

Example usage:

```kotlin
message{ "*Test*" }.options {
    parseMode = ParseMode.Markdown
}.replyKeyboardMarkup {
    +"Test menu button"
}.send(user, bot)
```

It's mostly convenient to use dsl for collecting keyboard markup, but if needed, you can also add markup manually.

```kotlin
message{ "*Test*" }.markup {
    InlineKeyboardMarkup(
        InlineKeyboardButton("test", callbackData = "testCallback")
    )
}.send(user, bot)

```

```kotlin
message{ "*Test*" }.markup {
    ReplyKeyboardMarkup(
        KeyboardButton("Test menu button")
    )
}.send(user, bot)
```

## Entities
There is also a method for sending [`MessageEntity`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types/-message-entity/index.html).

Example usage:

```kotlin
message{ "Test \$hello" }.replyKeyboardMarkup {
    +"Test menu button"
}.entities {
    5 to 15 url "https://google.com" // add TextLink
    entity(EntityType.Bold, 0, 4)
    entity(EntityType.Cashtag, 5, 5) // backslash doesn't count (because it's used for compiler)
}.send(user, bot)
```

### Contextual entities.

Entities can also be added through the context of some constructs, they are labeled with a specific [EntitiesContextBuilder](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.utils.builders/-entities-context-builder/index.html) interface, it is also present in the caption feature.

Example usage:

```kotlin
message { "usual text " - bold { "this is bold text" } - " continue usual" }.send(user, bot)
```

All kinds of [entity types](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types/-entity-type/index.html?query=enum%20EntityType%20:%20Enum%3CEntityType%3E) are supported.

## Caption
Also, the `caption` method can be used to add captions to media files.

Example usage:

```kotlin
photo { "FILE_ID" }.caption { "Test caption" }.send(user, bot)
```

# See also

* [Actions](https://github.com/vendelieu/telegram-bot/wiki/Actions)
* [FSM | Conversation handling](https://github.com/vendelieu/telegram-bot/wiki/FSM-%7C-Conversation-handling)