## Upgrading to Version 7.0

### JRE 17 or Later Required

JRE 11 to 16 are no longer supported.
All modules now require JRE 17 or later. In previous versions, only the Spring and Quarkus integration modules required JRE 17, while the other modules ran on JRE 11.

Please upgrade your runtime to JRE 17 or later.

See also [#1889](https://github.com/komapper/komapper/pull/1889).

### Kotlin 2.3.21 or Later Required

Kotlin versions earlier than 2.3.21 are no longer supported.

Please upgrade the Kotlin version in your build to 2.3.21 or later, together with a compatible KSP version:

```kotlin
plugins {
    kotlin("jvm") version "2.4.0"
    id("com.google.devtools.ksp") version "2.3.9"
}
```

The verified version combinations are listed in the [Compatibility Matrix](https://github.com/komapper/komapper#compatibility-matrix).

See also [#1889](https://github.com/komapper/komapper/pull/1889).
