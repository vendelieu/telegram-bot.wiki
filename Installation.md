### Repository
In order to add a library to your project, you will need to add a `MavenCentral` repository.

Depending on which building script you use, the following a few examples:

##### pom.xml

In maven there's no official support of ksp, so you should search actual way to add it to your project.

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
plugins {
    id 'com.google.devtools.ksp' version '1.9.22-1.0.16' // or another appropriate version
}

dependencies {
    implementation 'eu.vendelieu:telegram-bot:x.y.z'
    ksp 'eu.vendeli:ksp:x.y.z'
}
```

##### build.gradle.kts
```gradle
plugins {
    id("com.google.devtools.ksp") version "1.9.22-1.0.16" // or another appropriate version
}

dependencies {
    implementation("eu.vendelieu:telegram-bot:x.y.z")
    ksp("eu.vendeli:ksp:x.y.z")
}
```

## Next step
* [First bot](https://github.com/vendelieu/telegram-bot/wiki/First-bot)