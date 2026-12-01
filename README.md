# Thogakade Shop Management

## Requirements

- JDK 26 or newer
- Maven 3.9 or newer
- Either a running MySQL server or the built-in H2 database

## MySQL setup

MySQL remains the default database. Start MySQL, create a database named `Thogakade`, then apply `thogakade_shop_management_system/src/main/resources/db/schema.sql` to that database. The application does not create or alter MySQL tables automatically.

The legacy local defaults are `jdbc:mysql://localhost:3306/Thogakade`, username `root`, and password `1234`. Override them with `THOGAKADE_DB_URL`, `THOGAKADE_DB_USERNAME`, and `THOGAKADE_DB_PASSWORD`; the corresponding JVM properties are `thogakade.db.url`, `thogakade.db.username`, and `thogakade.db.password`. JVM properties take precedence over environment variables, and an explicitly empty password override is honored for local servers that do not require a password. Do not commit real credentials.

## Run with a local database

To run without installing MySQL, select the persistent embedded H2 database explicitly. From PowerShell, set the URL before launching:

```powershell
$env:THOGAKADE_DB_URL = 'jdbc:h2:file:./data/Thogakade'
mvn javafx:run
```

The H2 schema is initialized idempotently on first connection. The database files are stored under `thogakade_shop_management_system/data` and are excluded from version control. To switch back to MySQL, clear `THOGAKADE_DB_URL` and restart the app.

## Build and test

Run `mvn clean verify` from `thogakade_shop_management_system`. The JavaFX Maven launcher configures the module path and the native access required by JavaFX 26.
