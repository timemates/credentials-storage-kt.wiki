### Adding dependency

**1. Add it in your root settings.gradle.kts at the end of repositories:**
```kotlin
dependencyResolutionManagement {
    repositories {
        // TODO
    }
}
```

**2. Add the dependency:**
```kotlin
val commonMain by getting {
    dependencies {
        implementation("TODO")
    }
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

And now, you can go to [Usage examples](https://github.com/kotleni/credentials-manager-lib/wiki/Usage-examples).