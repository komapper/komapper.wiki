## Upgrading to Version 3.0

### SQL Partials

The specifications for SQL Partials have been updated.

#### Old specifications

In Komapper v2.2, the specifications were as follows:

1. The `KomapperPartial` annotation was applied to a `const` property.
2. The `const` property was referenced from the SQL template of the `KomapperCommand` annotation.

```kotlin
@KomapperPartial(
    """
    /*%if pagination != null */
    limit /* pagination.limit */0 offset /*pagination.offset*/0
    /*%end*/
    """,
)
private const val paginationPartial = ""

class Pagination(val limit: Int, val offset: Int)

@KomapperCommand(
    """
    select * from address order by address_id
    /*> paginationPartial */
    """,
)
class UsePartial(val pagination: Pagination?) : Many<Address>({ selectAsAddress() })
```

#### New specifications

In Komapper v3.0, the specifications are as follows:

1. The `KomapperPartial` annotation is applied to a class.
2. The class in step 1 is passed as a parameter to the class annotated with the `KomapperCommand` annotation.
3. The parameter from step 2 is referenced in the SQL template of the `KomapperCommand` annotation.

```kotlin
@KomapperPartial(
    """
    limit /* limit */0 offset /* offset */0
    """,
)
data class Pagination(val limit: Int, val offset: Int)

@KomapperCommand(
    """
    select * from address order by address_id
    /*> pagination */
    """,
)
class UsePartial(val pagination: Pagination?) : Many<Address>({ selectAsAddress() })
```
