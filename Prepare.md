### Adding dependency

**1. Add TimeMates Maven to your build script:**
```kotlin
repositories {
    maven("https://maven.timemates.org/releases")
}
```

**2. Add the dependency:**
```kotlin
dependencies {
    commonMainImplementation("org.timemates.credentials:credentials-manager:1.0.0")
}
```

### Constructing instance
Create a common factory class or method to obtain a CredentialsStorage instance.

```kotlin
// common
expect class CredentialsStorageFactory {
    fun create(): CredentialsStorage
}
```

```kotlin
// Android
actual class CredentialsStorageFactory(val context: Context) {
    actual fun create(): CredentialsStorage {
        return AndroidEncryptedPrefsCredentials(context)
    }
}
```

```kotlin
// Desktop
actual class CredentialsStorageFactory {
    actual fun create(): CredentialsStorage {
        return DesktopCredentialsStorage(context)
    }
}
```

```kotlin
// Js
actual class CredentialsStorageFactory {
    actual fun create(): CredentialsStorage {
        return JsLocalCredentialsStorage()
    }
}
```

And now, you can go to [Usage examples](https://github.com/timemates/credentials-storage-kt/wiki/Usage-examples).