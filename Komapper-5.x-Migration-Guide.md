## Upgrading to Version 5.0

### Renaming of Spring Bean Names

If you are using any of the following modules, this change may affect you:

- org.komapper:komapper-spring-boot-autoconfigure-jdbc
- org.komapper:komapper-spring-boot-autoconfigure-r2dbc

Due to [#1449](https://github.com/komapper/komapper/pull/1449), the names of automatically configured beans have been changed. If you are referencing these bean names, please update them to the new names.