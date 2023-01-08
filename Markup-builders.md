The library interface provides a convenient interface for assembling buttons in a markup.

Of course, this does not prohibit you from using basic approaches.

Here are examples:

# Inline Keyboard Markup

This builder allows you to build inline buttons with any combination of parameters.

```kotlin
inlineKeyboardMarkup {
    "name" callback "callbackData"         //
    "buttonName" url "https://google.com"  //--- these two buttons will be in the same row.
    newLine() // or br()
    "otherButton" webAppInfo "data"       // this will be in other row

    // you can also use a different style within the builder:
    callbackData("buttonName") { "callbackData" }
}

```

More details can be seen in the library [documentation](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.utils.builders/-inline-keyboard-markup-builder/index.html).

# Reply Keyboard Markup

This builder allows you to build menu buttons.

```kotlin
replyKeyboardMarkup {
  + "Menu button"     // you can add buttons by using unary plus operator
  + "Menu button 2"
  br() // go to second row
  "Send polls 👀" requestPoll true   // button with parameter

  options {
    resizeKeyboard = true
  }
}
```

Additional options applicable to the keyboard can be seen in [`ReplyKeyboardMarkupOptions`](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.types.internal.options/-reply-keyboard-markup-options/index.html).

See the builder [documentation](https://vendelieu.github.io/telegram-bot/-telegram%20-bot/eu.vendeli.tgbot.utils.builders/-reply-keyboard-markup-builder/index.html) for more details about the methods.

### Where they should be?

If you do not understand where to put the interface, the final version should look something like this:

```kotlin
message { "text" }.markup {
  replyKeyboardMarkup { // or inline version
    + "Menu button"
  }
}.send(to = user, via = bot)
```

