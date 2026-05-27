# PlayVault Curator

PlayVault Curator is a Java/Maven desktop app for helping users manage game storage. It combines:

- a JavaFX UI
- Steam API/library classes
- game data mapping utilities
- a deletion-ranking algorithm in `Games2Delete`

## Project structure

```text
src/main/java/
├── Games2Delete/                 # Deletion ranking and uninstall suggestion logic
└── PlayVaultCurator/
    ├── API/                      # Steam API/library models
    ├── DataMapping/              # Converts Steam/local game data
    ├── UI/                       # JavaFX user interface
    └── util/                     # Utility classes
src/main/resources/               # CSS and dummy data
```

## Run

This project uses Maven and JavaFX.

```bash
mvn javafx:run
```

If your Java version is older than the version in `pom.xml`, either install the matching JDK or update the Maven compiler release in `pom.xml`.

## Notes

This clean repository was rebuilt from the project branch ZIPs and excludes old Git metadata, IntelliJ workspace files, macOS metadata, and duplicate branch ZIP files.
