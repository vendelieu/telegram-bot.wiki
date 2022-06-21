### Repository
In order to add a library to your project, you will need to add a `MavenCentral` repository.

Depending on which building script you use, the following a few examples:

##### pom.xml
```xml
<repository>
  <id>central</id>
  <name>mavenCentral</name>
  <url>https://repo1.maven.org/maven2</url>
</repository>
```
##### gradle.build
```gradle
repositories {
    mavenCentral()
}
```

##### build.gradle.kts
```gradle
repositories {
    mavenCentral()
}
```

### Dependency
Next you need to add the dependency itself, as parameter `tgbotVersion` in further examples use the latest version: 
[![Maven Central](https://maven-badges.herokuapp.com/maven-central/eu.vendeli/telegram-bot/badge.svg)](https://maven-badges.herokuapp.com/maven-central/eu.vendeli/telegram-bot)

example: `eu.vendelieu:telegram-bot:1.0.0`

##### pom.xml
```xml
<dependency>
    <groupId>eu.vendeli</groupId>
    <artifactId>telegram-bot</artifactId>
    <version>$tgbotVersion</version>
</dependency>
```
##### gradle.build
```gradle
dependencies {
    implementation 'eu.vendelieu:telegram-bot:$tgbotVersion'
}
```

##### build.gradle.kts
```gradle
dependencies {
    implementation("eu.vendelieu:telegram-bot:$tgbotVersion")
}
```

## Next step
* [First bot](https://github.com/vendelieu/telegram-bot/wiki/First-bot)