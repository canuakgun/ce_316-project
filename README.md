# Integrated Assignment Environment (IAE)

A JavaFX desktop application that automates the grading of programming assignments. Students submit their source code as ZIP files; IAE extracts each submission, compiles it (if needed), runs it against a set of test cases and compares the output with the expected result. The outcome is a per-student pass/fail report.

Developed as a CE 316 course project.

## Features

- Batch grading: one folder of `STUDENTID.zip` files is processed in a single run
- Language-independent: each language is described by a **configuration** (compiler/interpreter, arguments, source file, executable)
- Six built-in configurations: C, C++, Python 3, Java (single-file), Scheme (Racket) and Prolog (SWI-Prolog)
- Custom configurations with a **Test** button, plus import/export as `.iaeconfig` (JSON)
- Projects with multiple test cases (command-line arguments + expected output)
- Live progress dialog during a run, colour-coded results table and a per-student detail pane with a diff
- Local SQLite storage for configurations, projects and reports
- Built-in user manual (Help → User Manual, `F1`)

## Requirements

- JDK 17
- Maven 3.x
- Compilers/interpreters for the languages you grade, available on `PATH`:

| Language | Command |
| -------- | ------- |
| C | `gcc` |
| C++ | `g++` |
| Python 3 | `python` (Windows) / `python3` (Linux, macOS) |
| Java (single-file) | `java` (11 or newer) |
| Scheme | `racket` |
| Prolog | `swipl` |

> **Platform note:** `pom.xml` uses the Windows classifier of the JavaFX artifacts (`<classifier>win</classifier>`) so the fat JAR ships the Windows native libraries. The packaged JAR therefore targets Windows. To run on another OS, change the classifier (`linux`, `mac`, `mac-aarch64`).

## Build and run

```bash
# Run from source
mvn javafx:run

# Build a self-contained fat JAR
mvn package
java -jar target/IntegratedAssignmentEnvironment-1.0-SNAPSHOT.jar

# Run the tests
mvn test
```

The entry point is `com.ce316.iae.Launcher`. It is a separate class that does not extend `Application`, which avoids the "JavaFX runtime components are missing" error when the app is started from a fat JAR.

## Usage

1. **Prepare submissions.** Put one ZIP per student in a folder, named after the 11-digit student ID (e.g. `20230602024.zip`). Each ZIP must contain the source file defined in the configuration (e.g. `main.c`). Subfolders are searched.
2. **Check the configuration.** *Configuration → Manage Configurations* shows the built-in configurations and lets you create, edit, test, import or export your own.
3. **Create a project.** *File → New Project…* (`Ctrl+N`): choose a name, a configuration, the submissions folder and add test cases.
4. **Run.** Select the project and click **Run** (`Ctrl+R`).
5. **Review results.** Select a row in the results table to see the actual output, the diff and the error message.

A step-by-step guide is available in [`walkthrough.md`](walkthrough.md).

### Configuration fields

| Field | Description |
| ----- | ----------- |
| Name | Unique configuration name |
| Compiler Path | Compiler or interpreter command (e.g. `gcc`) |
| Compile Args | Arguments for compiling or interpreting. Supports the placeholders below |
| Source File | File name expected inside each submission (e.g. `main.c`) |
| Output Binary | Relative path of the compiled executable (compiled languages only) |
| Interpreted | If checked, the compile step is skipped and the source file is run directly |

| Placeholder | Expands to |
| ----------- | ---------- |
| `{SOURCE_FILE}` | Absolute path of the student's source file |
| `{OUTPUT_PATH}` | Absolute path where the compiled binary is written |

Example (built-in C configuration): `gcc -o {OUTPUT_PATH} {SOURCE_FILE}`

## How grading works

For every ZIP in the submissions folder:

1. **Student ID.** If the file name contains exactly one 11-digit sequence, it becomes the student ID. Otherwise the submission is `SKIPPED`.
2. **Extraction.** The ZIP is extracted with zip4j. If extraction fails, the submission is `SKIPPED`.
3. **Compilation** (compiled languages only). A failure results in `COMPILE_ERROR` with the compiler output as the error message.
4. **Execution.** Every test case runs the program with the test case's arguments. The timeout is 10 seconds per run; a timeout or crash results in `RUNTIME_ERROR`. Standard error is merged into the captured output.
5. **Comparison.** The output is compared with the expected output after normalizing line endings and collapsing whitespace. A mismatch results in `WRONG_OUTPUT` and a diff of the first failing test case.

A student is `SUCCESS` only if **all** test cases pass. An error in one submission never stops the run.

| Status | Meaning |
| ------ | ------- |
| `SUCCESS` | All test cases passed |
| `COMPILE_ERROR` | Compilation failed |
| `RUNTIME_ERROR` | Crash or timeout |
| `WRONG_OUTPUT` | Output did not match |
| `SKIPPED` | Invalid ZIP name or extraction failed |

## Data storage

IAE stores configurations, projects and reports in a local SQLite database:

```
%APPDATA%\IAE\iae.db
```

On systems without `APPDATA`, the user's home directory is used as the base. `exports/` and `logs/` folders are created next to the database.

## Tech stack

- Java 17, JavaFX 17.0.6 (controls, FXML, web)
- SQLite (`sqlite-jdbc`)
- zip4j for ZIP extraction
- Gson for configuration import/export
- JUnit 5
- Maven (shade plugin for the fat JAR)

## Project structure

```
src/main/java/com/ce316/iae/
├── Launcher.java              # Entry point (fat JAR friendly)
├── IaeApp.java                # JavaFX application, seeds default configurations
├── model/                     # Configuration, Project, TestCase, StudentSubmission,
│                              # StudentResult, Report, SubmissionStatus
├── persistence/
│   └── PersistenceManager.java    # SQLite access (singleton)
├── service/
│   ├── ConfigurationManager.java  # CRUD, defaults, import/export
│   ├── ProjectManager.java
│   ├── ZipProcessor.java          # ZIP listing, extraction, student ID
│   ├── ExecutionEngine.java       # Compile, run, aggregate (observer pattern)
│   ├── OutputComparator.java      # Exact / trimmed / normalized comparison, diff
│   └── ReportManager.java         # Report persistence
└── ui/                        # JavaFX controllers and ThemeManager

src/main/resources/
├── fxml/                      # Main window and dialogs
├── css/theme.css              # Application theme
└── manual/index.html          # In-app user manual

src/test/java/com/ce316/iae/
└── BugfixSmokeTest.java
```

## Documentation

- [`walkthrough.md`](walkthrough.md): user guide
- [`implementation_plan.md`](implementation_plan.md): design decisions and plan
