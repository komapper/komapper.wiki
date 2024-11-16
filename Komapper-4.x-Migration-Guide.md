## Upgrading to Version 4.0

### EntityNotFoundException

When attempting to update or delete an entity that does not have an optimistic locking version number, an `EntityNotFoundException` will now be thrown if the entity is not present in the database.

Below is an example of an entity class without an optimistic locking version number:

```kotlin
@KomapperEntity
data class Address(
    @KomapperId
    @KomapperAutoIncrement
    val addressId: Int = 0,
    val street: String,
)
```

To handle `EntityNotFoundException`, you can do it as follows:

```kotlin
val address = try {
    db.runQuery {
        QueryDsl.update(a).single(Address(street = "street A"))
    }
} catch (e: EntityNotFoundException) {
    null
}
```

If you prefer the previous behavior, set the `org.komapper.core.suppressEntityNotFoundException` option to `true`:

```kotlin
val address = db.runQuery {
    QueryDsl.update(a).single(Address(street = "street A"))
        .options { it.copy(suppressEntityNotFoundException = true) }
}
```

