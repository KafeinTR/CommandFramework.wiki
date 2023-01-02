Welcome to the CommandFramework wiki!

Getting Started Guide: 
- [Platforms](https://github.com/KafeinTR/CommandFramework/wiki/Platforms) - How to use CommandFramework with your selected platform?
- [Registration](https://github.com/KafeinTR/CommandFramework/wiki/Registration) - Register a command or command completion/context.
- [Annotations](https://github.com/KafeinTR/CommandFramework/wiki/Annotations) - Use CommandFramework with annotations!
- [Completions](https://github.com/KafeinTR/CommandFramework/wiki/Completions) - Register a completion and use it with your created commands!
- [Contexts](https://github.com/KafeinTR/CommandFramework/wiki/Completions) - Register a context and use it with your created commands!

***

**Use with Maven**
```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>


<!-- FOR JDA -->
<dependency>
    <groupId>com.github.KafeinTR.CommandFramework</groupId>
    <artifactId>jda</artifactId>
    <version>LATEST-VERSION</version>
</dependency>

<!-- FOR BUKKIT -->
<dependency>
    <groupId>com.github.KafeinTR.CommandFramework</groupId>
    <artifactId>bukkit</artifactId>
    <version>LATEST-VERSION</version>
</dependency>
```

***

**Use with gradle:**
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}


// FOR JDA
dependencies {
    implementation 'com.github.KafeinTR.CommandFramework:jda:LATEST-VERSION'
}

// FOR BUKKIT
dependencies {
    implementation 'com.github.KafeinTR.CommandFramework:bukkit:LATEST-VERSION'
}
```