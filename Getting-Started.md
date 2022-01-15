## Gradle
```groovy
repositories {
    maven { url = 'https://jitpack.io'}
}

dependencies {
    compileOnly 'com.github.pearl-commissions:api:version'
}
```

## Maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.pearl-commissions</groupId>
        <artifactId>api</artifactId>
        <version>version</version>
    </dependency>
</dependencies>
```