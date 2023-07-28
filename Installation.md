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
Next you need to add the dependency itself, last version should be used instead of x.y.z: 
[![Maven Central](https://img.shields.io/maven-central/v/eu.vendeli/telegram-bot?style=flat&label=Maven&logo=apache-maven)](https://search.maven.org/artifact/eu.vendeli/telegram-bot)

example: `eu.vendelieu:telegram-bot:1.0.0`

##### pom.xml
```xml
<dependency>
    <groupId>eu.vendeli</groupId>
    <artifactId>telegram-bot</artifactId>
    <version>x.y.z</version>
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