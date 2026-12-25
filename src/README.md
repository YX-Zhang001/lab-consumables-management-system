# src/ — Java Backend Source Code

The package root is `lab`, with 26 `.java` files in total. No framework is used — only the JDK's built-in HTTP server and Gson.

| Package | Contents |
| --- | --- |
| `lab` | `Main` (entry point), `DataStore` (JSON persistence), `Table<T>` (generic table), `Json`, `Passwords` (salted hashing), `Times`, `AppHome`, `ApiException` |
| `lab.server` | `WebServer` (JDK `com.sun.net.httpserver`, static resources + API routing), `ApiRouter` (routing / authentication / parameter validation) |
| `lab.service` | `AuthService`, `InventoryService`, `RequestService`, `NotifyService`, `ExportService`, plus the `LoginResult` / `DeleteResult` / `ExportFile` result classes |
| `lab.model` | `Entity` and `UserAccount` / `Consumable` / `StockRecord` / `PurchaseRequest` / `Notification` / `Session` / `ProfileView` |

## Building

The root `pom.xml` already declares `src/` as the source directory and Gson 2.10.1 as a dependency.

**Option 1: IntelliJ IDEA (recommended)**

1. Use `File → Open` to open the project root directory (the one containing `pom.xml`); IDEA will recognize it automatically.
2. Set the Project SDK to JDK 17 or newer.
3. Run configuration: Main class `lab.Main`, program arguments `port=26002 nobrowser`,
   **set the working directory to `tests\dist\` under the project root** (the program reads `web/` and writes `data/` relative to the current directory).

**Option 2: Maven from the command line**

```bash
mvn package          # produces target/lab.jar (main class lab.Main is written into the manifest)
java -cp "target/lab.jar;target/lib/gson-2.10.1.jar" lab.Main port=26002 nobrowser
```

**Option 3: plain javac (without Maven)**

```bash
javac -encoding UTF-8 -cp gson-2.10.1.jar -d out $(find src -name "*.java")
java -cp "out;gson-2.10.1.jar" lab.Main port=26002 nobrowser
```

> Note: `port=26002` matches `scripts\start.bat`. Adding `nobrowser` prevents the browser from opening automatically.

## Replacing the distributable

Once compilation succeeds, overwrite `tests/dist/app/lab.jar` with the new `lab.jar` (the Gson version must remain 2.10.1; otherwise replace `tests/dist/app/gson-2.10.1.jar` first). `runtime/` and the executable only need to be regenerated with jlink + jpackage if you start using features from a newer JDK.

## Conventions

- Package names must match directory names; use IDEA's `Refactor → Move` when moving files.
- `data/` is created automatically by the program in its working directory; do not put business data inside `src/`.
