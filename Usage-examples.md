### Storing values example
```kotlin
val credentialsStorage: CredentialsStorage

credentialsStorage.setString("key", "y9vad9")
credentialsStorage.setInt("key", 1)
credentialsStorage.setLong("key", 1L)
credentialsStorage.setBoolean("key", false)
```

### Getting values example
```kotlin
val credentialsStorage: CredentialsStorage

val string: String? = credentialsStorage.getString("key")
val int: Int? = credentialsStorage.getInt("key")
val long: Long? = credentialsStorage.getLong("key")
val boolean: Boolean? = credentialsStorage.getBoolean("key")
```