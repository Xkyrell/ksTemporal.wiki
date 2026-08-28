ksTemporal requires JDK 8 or newer.

#### Project Structure
The library is divided into separate modules:
- **`temporal-core`** - provides the core temporal API for creating and manipulating temporal values.
- **`temporal-serializer`** - provides serialization and deserialization of temporal values.

## Gradle Setup (Kotlin DSL)

Add the modules you need to your `build.gradle.kts`:

```kotlin
repositories {
    mavenCentral()
}

dependencies {
    implementation("me.xkyrell:temporal-core:{VERSION}")
    implementation("me.xkyrell:temporal-serializer:{VERSION}") // Optional
}
```
## Gradle Setup (Groovy DSL)

Add the modules you need to your `build.gradle`:

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'me.xkyrell:temporal-core:{VERSION}'
    implementation 'me.xkyrell:temporal-serializer:{VERSION}' // Optional
}
```

> [!NOTE]
> Replace `{VERSION}` with the version you want to use.