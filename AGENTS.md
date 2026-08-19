# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single, self-contained **Java console Address Book** app (Chinese CLI). Source lives in `src/com/company/` (`Main.java` entry point, `Contact.java`, `ContactList.java`). There are no build tools, no dependencies, no tests, and no external services — only a JDK is required (Java 21 is preinstalled; the code targets the Java 8+ standard library).

Because there is nothing to install, the environment `install` step just compiles the sources (do not add package-manager or network steps to it). The compiled `out/` directory is git-ignored and is not carried across a fresh boot, so the environment `start` step recompiles on every boot to keep `out/` ready to run.

### Build

Compile to `out/` (use UTF-8 since the code contains Chinese string literals):

```
javac -encoding UTF-8 -d out src/com/company/*.java
```

### Run

The app is an interactive stdin-driven CLI. Menu commands: `L` (list), `A` (add, then a `name,address,telephone` comma-separated line), `D` (delete by name), `F` (find by name), `X` (exit).

```
java -Dfile.encoding=UTF-8 -cp out com.company.Main
```

Non-interactive smoke test (list, add, find, delete, exit):

```
printf 'L\nA\n张伟,深圳市,13800138000\nF\n张伟\nL\nD\n陈杰\nL\nX\n' | java -Dfile.encoding=UTF-8 -cp out com.company.Main
```

### Gotchas

- Always pass `-encoding UTF-8` to `javac` and `-Dfile.encoding=UTF-8` to `java`; otherwise the Chinese prompts/data can mojibake.
- Storage is an in-memory fixed array (`Contact[100]`) seeded with 3 sample contacts on each launch — there is no persistence, so state resets every run.
- There is no lint or automated test setup in this repo.
