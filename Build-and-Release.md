# Build & Release

- Java 21, Paper/Purpur 1.21+
- Maven build:
```powershell
mvn -q -DskipTests package
```
- CI builds on pushes and tags beginning with `v`
- Tagged releases attach `SchemFlow-<version>-all.jar`
