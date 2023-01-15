# Syntax Sugar

This repository provides some syntax sugar for our Sublab repositories.

## OR extension for Nullable values

```kotlin
val nilString: String? = nil
val emptyString: String = nilString.orEmpty() // ""
val defaultString: String = nilString.or("defaultValue") // "defaultValue"

val nilInt: Int32? = nil
val zeroInt: Int32 = nilInt.or(0) // 0
```

All nullable types in Kotlin now can use *.or()* method to back up default value
