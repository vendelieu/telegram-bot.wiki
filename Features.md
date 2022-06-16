# Actions Methods.
Different actions may have different [`Features`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces.features/-feature/index.html) depending on the Telegram Bot Api, such as:
[`OptionsFeature`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces.features/-options-feature/index.html),
[`MarkupFeature`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces.features/-markup-feature/index.html)
[`EntitiesFeature`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces.features/-entities-feature/index.html)
[`CaptionFeature`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces.features/-caption-feature/index.html).

Let's take a closer look at them:

## Options
For example, [`OptionsFeature`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces.features/-options-feature/index.html) is used to pass optional parameters.

Each action has its own type of options, the corresponding you can see in the `Action` itself in the `options` parameter, in properties section. \
For example, [here](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.api/-send-message-action/options.html) is the parameter for [`SendMessageAction`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.api/-send-message-action/index.html), which contains a [`MessageOptions`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.types.internal.options/-message-options/index.html) date class with different parameters.

Example usage:

```kotlin
message{ "*Test*" }.options {
    parseMode = ParseMode.Markdown
}.send(user, bot)
```
## Markup
There is also a method for sending markups that supports different type of [keyboards](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.interfaces/-keyboard/index.html): \
[`ReplyKeyboardMarkup`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.types/-reply-keyboard-markup/index.html), [`InlineKeyboardMarkup`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.types/-inline-keyboard-markup/index.html), [`ForceReply`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.types/-force-reply/index.html), [`ReplyKeyboardRemove`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.types/-reply-keyboard-remove/index.html).

Example usage:

```kotlin
message{ "*Test*" }.options {
    parseMode = ParseMode.Markdown
}.markup {
    ReplyKeyboardMarkup(
        KeyboardButton("Test menu button")
    )
}.send(user, bot)
```

### Inline buttons builder

Also, for inline buttons, there is a handy markup build interface.

```kotlin
inlineKeyboardMarkup {
    "name" callback "callbackData"         //---\
    "buttonName" url "https://google.com"  //--- these two buttons will be in the same row.
    newLine() // or br()
    "otherButton" webAppInfo "data"       // this will be in other row

    // you can also use a different style within the builder:
    callbackData("buttonName") { "callbackData" }
}
```
You can also look at other Builder methods [here](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.utils/-inline-keyboard-markup-builder/index.html) in functions section.

But it also does not prevent you from manually building a markup:

```kotlin
InlineKeyboardMarkup(
    InlineKeyboardButton("test", callbackData = "testCallback")
)
```

## Entities
There is also a method for sending [`MessageEntity`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/com.github.vendelieu.tgbot.types/-message-entity/index.html).

Example usage:

```kotlin
message{ "Test \$hello" }.markup {
    ReplyKeyboardMarkup(
        KeyboardButton("Test menu button")
    )
}.entities {
    entity(EntityType.Bold, 0, 4)
    entity(EntityType.Cashtag, 5, 5) // backslash doesn't count (because it's used for compiler)
}.send(user, bot)
```

## Caption
Also, the `caption` method can be used to add captions to media files.

Example usage:

```kotlin
photo { "FILE_ID" }.caption { "Test caption" }.send(user, bot)
```
