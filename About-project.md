# The principles that guided the creation.

### Annotations Magic.

The basic interaction with the library is done on the basis of annotations, which simplifies working with commands and
gives the possibility to separate by context.\
It is very similar to the `Spring RestController`.

The main goal was to reduce the time spent on commands routing.

_Also, if you want to avoid commands via annotations, you can use manual processing._

### Less time to the bot interface - More time to the business logic behind it.

*Create application - Put annotation on - Write business logic.*\
This keeps development to a minimum of interactions with the library interface, and allows you to focus on the business
logic.

### The interface should be lightweight.

The library interface is intentionally not complicated by all sorts of filters, steps, exception handling and other all
sorts of features to not complicate the basic processing as the library API already gives the opportunity to build the
necessary actions yourself.

## See also
* [Installation](https://github.com/vendelieu/telegram-bot/wiki/Installation)
* [First bot](https://github.com/vendelieu/telegram-bot/wiki/First-bot)
