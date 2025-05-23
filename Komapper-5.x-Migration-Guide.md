## Upgrading to Version 5.3

### Spring and Spring Boot Versions

Spring Framework 5 and Spring Boot 2 are no longer supported.  
Please upgrade to Spring Framework 6 and Spring Boot 3.

See also [#1583](https://github.com/komapper/komapper/pull/1583).

## Upgrading to Version 5.0

### Renaming of Spring Bean Names

If you are using any of the following modules, this change may affect you:

- org.komapper:komapper-spring-boot-autoconfigure-jdbc
- org.komapper:komapper-spring-boot-autoconfigure-r2dbc

Due to [#1449](https://github.com/komapper/komapper/pull/1449), the names of automatically configured beans have been changed. If you are referencing these bean names, please update them to the new names.