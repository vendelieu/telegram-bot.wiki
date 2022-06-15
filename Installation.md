### Repository
In order to add a library to your project, you will need to add a `Jitpack` repository.

Depending on which building script you use, the following a few examples:

##### pom.xml
```xml
<repositories>
    <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
    </repository>
</repositories>
```
##### gradle.build
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}
```

##### build.gradle.kts
```gradle
repositories {
    maven("https://jitpack.io")
}
```

### Dependency
Next you need to add the dependency itself, as parameter `tgbotVersion` in further examples use the latest version: 
[![](https://jitpack.io/v/vendelieu/telegram-bot.svg)](https://jitpack.io/#vendelieu/telegram-bot) 

example: `com.github.vendelieu:telegram-bot:1.0.0`

##### pom.xml
```xml
<dependency>
    <groupId>com.github.vendelieu</groupId>
    <artifactId>telegram-bot</artifactId>
    <version>$tgbotVersion</version>
</dependency>
```
##### gradle.build
```gradle
dependencies {
    implementation 'com.github.vendelieu:telegram-bot:$tgbotVersion'
}
```

##### build.gradle.kts
```gradle
dependencies {
    implementation("com.github.vendelieu:telegram-bot:$tgbotVersion")
}
```

## Next step
* [First bot](https://github.com/vendelieu/telegram-bot/wiki/First-bot)