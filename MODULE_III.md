[Back to Table of Contents](./README.md)

---

### 🌟 A Thought for Every Learner

> **कर्मण्येवाधिकारस्ते मा फलेषु कदाचन।**  
> **मा कर्मफलहेतुर्भूर्मा ते सङ्गोऽस्त्वकर्मणि॥**
>
> *“You have the right to perform your duty, but not to the fruits of your actions.”*
>
> — **श्रीमद्भगवद्गीता, अध्याय 2, श्लोक 47 (Bhagavad Gita 2.47)**

*Keep learning, keep practising, and give your best effort. Focus on the work and let progress follow.*

---

                                                                 ##DAY--->1

## 1. What is JDBC & Why It Is Needed

* **Definition:** JDBC (Java Database Connectivity) is a standard Java API acting as a translation bridge between Java applications and relational databases (MySQL, PostgreSQL, Oracle, SQL Server) to connect, execute SQL, and process results.
* **Three Core Benefits:**
  1. **Standardization:** Provides a single uniform API across all database vendors.
  2. **Platform Independence:** Run the same database code across different operating systems.
  3. **Core Connectivity:** Handles connection management, SQL execution, and transactions.

---

## 2. JDBC vs. ORM (Hibernate / JPA)

* **Key Takeaway:** ORMs sit on top of JDBC and use it internally to automate SQL generation, object mapping, and connection handling.

| Feature | JDBC (Low-Level API) | ORM / Hibernate / JPA (High-Level) |
| :--- | :--- | :--- |
| **Focus** | Raw SQL queries & ResultSet management | Mapping Java Objects (POJOs) to DB tables |
| **Portability** | Requires manual SQL adjustments per DB | Database-agnostic (auto-generates SQL) |
| **Performance** | Highly tunable via custom SQL | Slight overhead, but offers caching |

---

## 3. JDBC Architecture, DriverManager & Packages

* **Four Architecture Components:** Java Application → JDBC API (Connection, Statement, ResultSet) → JDBC Driver Manager → Vendor JDBC Driver → Database.
* **`java.sql.DriverManager`:** Automatically scans the classpath to load drivers (since JDBC 4.0; older versions required `Class.forName(...)`) and opens connections via `DriverManager.getConnection(url, user, password)`.
* **Two Standard Packages:**
  * `java.sql`: Core classes/interfaces (`DriverManager`, `Connection`, `Statement`, `ResultSet`, `SQLException`).
  * `javax.sql`: Enterprise/advanced features like connection pooling (`DataSource`, `ConnectionPoolDataSource`, `RowSet`).

---

## 4. The 4 Types of JDBC Drivers

* **Type 1 (JDBC-ODBC Bridge):** Translates JDBC to ODBC; requires client ODBC setup (Deprecated).
* **Type 2 (Native API):** Converts JDBC to vendor-specific native calls; requires native client libraries.
* **Type 3 (Network Protocol / Middleware):** Uses a middleware server to translate protocols; connects to multiple DBs.
* **Type 4 (Thin Driver - Industry Standard):** 100% Pure Java; communicates directly with the database over a network socket—fast and requires no native libraries.

---

## 5. Standard 6-Step JDBC Workflow (PostgreSQL Reference)

1. **Get Driver Ready:** Add the driver JAR (e.g., `postgresql-42.2.20.jar`, class `org.postgresql.Driver`) to your project's classpath.
2. **Connect to Database:** Open a `Connection` using the vendor URL (`jdbc:postgresql://localhost:5432/demo_db`).
3. **Create Statement:** Create a `Statement` or `PreparedStatement`.
4. **Execute SQL:** Run queries or updates.
5. **Process Results:** Loop through the `ResultSet`.
6. **Close Resources:** Close `ResultSet`, `Statement`, and `Connection` to prevent leaks.

### 📝 Source Code (JDBCConnectionSetup)
```java
// Classic JDBC connection setup
String url = "jdbc:postgresql://localhost:5432/demo_db";
Connection conn = DriverManager.getConnection(url, "user", "password");
```

### 3️⃣ Execution Output / Behavior Illustration (JDBCConnectionSetup)
```text
// Note: Snippet illustration without a full class/main() wrapper.
// DriverManager locates the PostgreSQL Type 4 driver on the classpath, authenticates with ("user", "password"), and returns an active Connection object to demo_db.

## 1. Step-by-Step PostgreSQL JDBC Implementation

* **Step 1 — Load the Driver (JDBC 4.0+):** Drivers load automatically at startup as long as the PostgreSQL JAR is in the classpath (`Class.forName("org.postgresql.Driver")` is optional now).
* **Step 2 — Establish the Connection:** Call `DriverManager.getConnection(url, user, password)` using the PostgreSQL URL format (`jdbc:postgresql://localhost:5432/demodb`, where `5432` is the default port and `postgres` is the common default user).
* **Steps 3, 4 & 5 — Create Statement, Execute & Process Results:**
  * Use `conn.createStatement()` to build a `Statement`.
  * Run `stmt.executeQuery(sql)` to get a `ResultSet`.
  * Loop through rows with `while (rs.next())` and extract values by column name or index (`rs.getInt(...)`, `rs.getString(...)`).
* **Step 6 — Close Resources (try-with-resources):** Always declare `Connection`, `Statement`, and `ResultSet` inside a `try (...)` block so Java closes them automatically and prevents database connection leaks.

---

## 2. Complete Unified Example

### 📝 Source Code (PostgresJdbcDemo.java)
```java
import java.sql.*;

public class PostgresJdbcDemo {
    public static void main(String[] args) {
        String url = "jdbc:postgresql://localhost:5432/demodb";
        String user = "postgres";
        String password = "mypassword";
        String sql = "SELECT user_id, user_name, user_email FROM users";

        // Auto-closes Connection, Statement, and ResultSet
        try (Connection conn = DriverManager.getConnection(url, user, password);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {

            while (rs.next()) {
                int id = rs.getInt("user_id");
                String name = rs.getString("user_name");
                String email = rs.getString("user_email");
                System.out.printf("ID: %d, Name: %s, Email: %s%n", id, name, email);
            }
        } catch (SQLException e) {
            System.err.println("Database error: " + e.getMessage());
        }
    }
}
```

### 3️⃣ Execution Output (PostgresJdbcDemo)
```text
ID: 1, Name: Alice, Email: alice@example.com
ID: 2, Name: Bob, Email: bob@example.com
// (Outputs each row retrieved from the 'users' table in demodb, then automatically closes ResultSet, Statement, and Connection)
```

## 1. Prerequisites & Adding the Driver JAR (Without Maven)

* **Download Driver:** Get the PostgreSQL JDBC JAR file (e.g., `postgresql-42.7.15.jar` for Java 8+) and add it manually to your project's classpath.
* **IntelliJ IDEA Setup:** Right-click project → Open Module Settings → Libraries → + → Java → select `postgresql-42.x.x.jar` → Apply & Run.
* **Eclipse Setup:** Right-click project → Build Path → Add External JARs → select PostgreSQL JDBC JAR → Run.
* **Database URL Format:** `jdbc:postgresql://<host>:<port>/<database>` (e.g., `jdbc:postgresql://localhost:5432/demodb`).

---

## 2. PostgreSQL Database & Table Setup (demodb)

### 📝 SQL Script (`demodb` Setup)
```sql
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    salary NUMERIC
);

INSERT INTO employees (name, email, salary) VALUES
('Amit Sharma', 'amit.sharma@example.com', 55000),
('Priya Verma', 'priya.verma@example.com', 62000),
('Rahul Singh', 'rahul.singh@example.com', 48000);
```

### 3️⃣ Execution Output (PostgreSQL Console)
```text
CREATE TABLE
INSERT 0 3
```

---

## 3. The 6-Step JDBC Workflow Summary

| Step | Action | Java API Component | PostgreSQL Implementation Detail |
| :--- | :--- | :--- | :--- |
| **1** | Load the Driver | `java.lang.Class` | Automatic in JDBC 4.0+ (`org.postgresql.Driver`) once JAR is in classpath. |
| **2** | Establish Connection | `DriverManager` | Uses `jdbc:postgresql://localhost:5432/demodb`, username, and password to open a `Connection`. |
| **3** | Create a Statement | `Connection` | `conn.createStatement()` creates a `Statement` object to carry SQL. |
| **4** | Execute the Query | `Statement` | Runs the SQL query using `stmt.executeQuery(...)`. |
| **5** | Process the Results | `ResultSet` | Loops through `ResultSet` (`while (rs.next())`) to extract row data. |
| **6** | Close Resources | `AutoCloseable` | Automatically closes `ResultSet`, `Statement`, and `Connection` via try-with-resources. |

## Key Highlights from PostgresQueryExecutor

* **Configuration Constants:** Stores `DB_URL`, `DB_USER`, and `DB_PASSWORD` as `private static final` constants at the top of the class for clean, maintainable setup.
* **Automatic Driver Loading (Step 1):** Uses JDBC 4.0+'s `ServiceLoader` mechanism, so no `Class.forName(...)` call is needed when the JAR is on the classpath.
* **Nested try-with-resources (Steps 2, 3, 4 & 6):**
  * **Outer `try`:** Opens `Connection` and `Statement`, guaranteeing both close automatically at the end.
  * **Inner `try`:** Opens `ResultSet` from `stmt.executeQuery(sql)`, ensuring `rs` closes immediately after the loop finishes.
* **Data Type Mapping (Step 5):** Uses `rs.getBigDecimal("salary")` to accurately read SQL `NUMERIC` currency/decimal values without floating-point rounding errors (alongside `getInt` and `getString`).
* **Structured Error Diagnostics:** Catches `SQLException` and prints both `e.getMessage()` and `e.getSQLState()` (the standard 5-character SQL error code) for easier debugging.

---

## Minimal Skeleton Pattern

### 📝 Source Code (PostgresQueryExecutor)
```java
try (Connection conn = DriverManager.getConnection(DB_URL, DB_USER, DB_PASSWORD);
     Statement stmt = conn.createStatement();
     ResultSet rs = stmt.executeQuery("SELECT id, name, email, salary FROM employees")) {

    while (rs.next()) {
        int id = rs.getInt("id");
        String name = rs.getString("name");
        BigDecimal salary = rs.getBigDecimal("salary");
    }
} catch (SQLException e) {
    System.err.println(e.getSQLState() + ": " + e.getMessage());
}
```

### 3️⃣ Execution Output / Behavior Illustration (PostgresQueryExecutor)
```text
// Note: Snippet illustration without a full class/main() wrapper or println statements inside the loop.
// Iterates through each row of the 'employees' table (e.g., id=1, name="Amit Sharma", salary=55000; id=2, name="Priya Verma", salary=62000; id=3, name="Rahul Singh", salary=48000) and automatically closes ResultSet, Statement, and Connection.
```

## 1. Database Server & Schema Setup

* **Server Prerequisites:** Ensure your database server is running and a target database (e.g., `demodb`) exists before executing Java code.
  * **PostgreSQL:** Default port `5432` | Uses `SERIAL` for auto-increment primary keys.
  * **MySQL:** Default port `3306` | Uses `AUTO_INCREMENT` for auto-increment primary keys.

### 📝 SQL Script (`users` Table Setup)
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,            -- Use AUTO_INCREMENT in MySQL
    user_name VARCHAR(100) NOT NULL,
    user_email VARCHAR(100) UNIQUE
);

INSERT INTO users (user_name, user_email) VALUES ('Alice', 'alice@example.com');
INSERT INTO users (user_name, user_email) VALUES ('Bob', 'bob@example.com');
```

### 3️⃣ Execution Output (Database Console)
```text
CREATE TABLE
INSERT 0 1
INSERT 0 1
```

---

## 2. Maven Driver Configuration (pom.xml)

* **Build Tool Dependency:** Instead of manually adding JARs, add the driver dependency to Maven's `pom.xml` (or Gradle's `build.gradle`). Maven automatically places the JAR on the classpath so JDBC 4.0+ loads `org.postgresql.Driver` automatically.

### 📝 Source Code (`pom.xml` Dependency)
```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <version>42.7.3</version>
</dependency>
```

### 3️⃣ Execution Output / Behavior Illustration (Maven Build)
```text
// Note: XML dependency configuration for pom.xml.
// Upon running 'mvn compile' or reloading the Maven project, Maven downloads postgresql-42.7.3.jar and adds it to the project classpath for automatic JDBC 4.0+ driver loading.
```

---

## 3. First JDBC Program Takeaways

* **6-Step Execution Flow:**
  1. **Load Driver:** Handled automatically by JDBC 4.0+ via the classpath.
  2. **Connect:** `DriverManager.getConnection(DB_URL, DB_USER, DB_PASSWORD)`.
  3. **Create Statement:** `conn.createStatement()`.
  4. **Execute Query:** `stmt.executeQuery(sql)` returns a `ResultSet`.
  5. **Process Results:** Loop with `while (rs.next())` and extract columns via `rs.getInt(...)` and `rs.getString(...)` (Note: ensure the `SELECT` column name matches the table definition, e.g., `id` vs. `user_id`).
  6. **Close Resources:** Outer and inner try-with-resources blocks automatically close `ResultSet`, `Statement`, and `Connection`.

## 1. The Three Core JDBC Interfaces (java.sql)

Every database interaction flows through these three interfaces in sequence: Connection → Statement → ResultSet.
* **A. Connection (Active Database Session):**
  * **Role:** Manages the physical connection, authentication, and transaction boundaries.
  * **Created via:** `DriverManager.getConnection(...)`.
  * **Key Methods:** `createStatement()`, `prepareStatement(sql)`, `setAutoCommit(boolean)`, `commit()`, `rollback()`, `close()`.
* **B. Statement (SQL Query Executor):**
  * **Role:** Sends static SQL queries to the database.
  * **Created via:** `conn.createStatement()`.
  * **Key Execution Methods:**
    * `executeQuery(sql)`: For `SELECT` queries → returns a `ResultSet`.
    * `executeUpdate(sql)`: For `INSERT`, `UPDATE`, `DELETE`, and DDL → returns `int` (number of affected rows).
    * `execute(sql)`: For dynamic/unknown SQL → returns `boolean` (`true` if a `ResultSet` was produced).
* **C. ResultSet (Row Cursor & Data Reader):**
  * **Role:** Holds the tabular data returned by `SELECT` and acts as a row-by-row cursor.
  * **Created via:** `stmt.executeQuery(sql)`.
  * **Key Methods:**
    * `next()`: Advances the cursor to the next row (must be called once to reach the first row; returns `false` when no rows remain).
    * **Getters:** `getInt(...)`, `getString(...)`, `getFloat(...)`, `getDate(...)` (accepts either column name or 1-based column index).

---

## 2. JDBC Exception Handling

* **Checked Exceptions:** Core JDBC methods throw checked exceptions, requiring `try-catch` blocks or `throws` declarations.

| Exception / Class | Package | Behavior & Purpose |
| :--- | :--- | :--- |
| `SQLException` | `java.sql` | Base checked exception for fatal database errors (bad credentials, invalid SQL, deadlocks, constraint violations). |
| `SQLWarning` | `java.sql` | Non-fatal warning (e.g., data truncation); execution continues, and warnings must be checked manually via `conn.getWarnings()`. |

---

## 3. Resource Management (finally vs. try-with-resources)

* **Why Closing Matters:** `Connection`, `Statement`, and `ResultSet` hold finite database/memory resources; leaving them open causes memory leaks and exhausts connection pools.
* **Legacy `finally` Pattern (Pre-Java 7):** Required verbose nested `try-catch` blocks inside `finally` to close resources in reverse order (`ResultSet` → `Statement` → `Connection`).
* **Modern Standard (Java 7+):** Always use try-with-resources (`try (Connection conn = ...; Statement stmt = ...)`), which implements `AutoCloseable` to close resources automatically and cleanly even when exceptions occur.

### 📝 Source Code (ResourceManagement)
```java
// Modern clean cleanup using try-with-resources
try (Connection conn = DriverManager.getConnection(url, user, pass);
     Statement stmt = conn.createStatement();
     ResultSet rs = stmt.executeQuery("SELECT * FROM users")) {

    while (rs.next()) {
        System.out.println(rs.getString("user_name"));
    }
} catch (SQLException e) {
    System.err.println("SQL Error: " + e.getMessage());
}
```

### 3️⃣ Execution Output / Behavior Illustration (ResourceManagement)
```text
// Note: Snippet illustration without a full class/main() wrapper.
Alice
Bob
// (Prints each user_name from the 'users' table, then automatically closes ResultSet, Statement, and Connection in reverse order)
```

## 1. Lab Overview & UserDirectory Takeaways

* **Maven Automation (`pom.xml`):** Declaring `org.postgresql:postgresql:42.7.3` automatically places the driver JAR on the classpath—eliminating manual JAR downloads.
* **Core Interface Chain:** `Connection` (physical session) → `Statement` (SQL envelope) → `ResultSet` (row cursor/iterator).
* **Cursor Behavior:** The `ResultSet` cursor starts before the first row; calling `rs.next()` moves it to row 1 and returns `true` if a row exists.

---

## 2. Answers to Step 3 (Conceptual Analysis & Debugging)

1. **The Maven Mystery (Why no `Class.forName(...)`?):** Since JDBC 4.0+, the `DriverManager` uses Java's `ServiceLoader` mechanism to automatically scan the classpath and load any JDBC driver JAR containing a `META-INF/services/java.sql.Driver` file.
2. **Interface Dependency (Can `Statement` be created before `Connection`?):** No. A `Statement` cannot exist on its own; it is a factory product created by an active `Connection` object (`conn.createStatement()`), so `Connection` must always be created first.
3. **Exception Handling (Offline Database Server):** `java.sql.SQLException` (the base checked exception for all database connectivity and execution failures).
4. **The Result Iterator (Empty `users` Table):** On its very first call, `rs.next()` returns `false`, so the `while (rs.next())` loop body is skipped completely (executes 0 times) without throwing an error.

---

## 3. Answer to Step 4 (Resource Leak & try-with-resources)

* **The Problem:** Leaving `Connection` objects unclosed exhausts PostgreSQL's `max_connections` pool, crashing the application for new users.
* **How try-with-resources Solves It:** Because `Connection`, `Statement`, and `ResultSet` all implement `java.lang.AutoCloseable`, declaring them inside `try (...)` guarantees that the JVM automatically calls `.close()` on each resource in reverse order (`ResultSet` → `Statement` → `Connection`) the moment the block exits—whether normally or via an exception—without needing a `finally` block.

## 1. CRUD Operations in JDBC

SQL execution splits into Queries (reading data) and Updates (modifying data):

| Operation | SQL Command | JDBC Method | Return Type |
| :--- | :--- | :--- | :--- |
| **Create** | `INSERT` | `executeUpdate()` | `int` (rows affected) |
| **Read** | `SELECT` | `executeQuery()` | `ResultSet` |
| **Update** | `UPDATE` | `executeUpdate()` | `int` (rows affected) |
| **Delete** | `DELETE` | `executeUpdate()` | `int` (rows affected) |

---

## 2. Dynamic SQL & SQL Injection Danger

* Never concatenate user input into SQL strings (`"WHERE user_name = '" + inputName + "'`).
* A malicious input like `"Alice' OR '1'='1"` alters the query logic and causes SQL Injection (solved properly using `PreparedStatement` in the next chapter).

---

## 3. Mapping ResultSet to POJOs

* Rather than passing raw `ResultSet` objects across layers, convert each row into a POJO (Plain Old Java Object) and collect them into a `List<User>`.

### 📝 Source Code (ResultSetToPojo)
```java
List<User> userList = new ArrayList<>();
String sql = "SELECT id, user_name, user_email FROM users";

try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
     Statement stmt = conn.createStatement();
     ResultSet rs = stmt.executeQuery(sql)) {

    while (rs.next()) {
        User user = new User(
            rs.getInt("id"),
            rs.getString("user_name"),
            rs.getString("user_email")
        );
        userList.add(user);
    }
}
```

### 3️⃣ Execution Output / Behavior Illustration (ResultSetToPojo)
```text
// Note: Snippet illustration without a full class/main() wrapper.
// Iterates over the ResultSet rows from the 'users' table, maps each row into a User POJO, and populates userList:
// userList -> [User(1, "Alice", "alice@example.com"), User(2, "Bob", "bob@example.com")]
```

---

## 4. Common SQL Mistakes & Performance Best Practices

* **4 Common Mistakes to Avoid:**
  1. **Hardcoding Column Indexes:** Prefer `rs.getString("user_name")` over `rs.getString(1)` so schema changes don't break your code.
  2. **Ignoring SQL NULLs:** `rs.getInt()` returns `0` for `NULL` columns—use `rs.wasNull()` to verify if it was actually `NULL`.
  3. **Missing Spaces When Concatenating SQL:** `"SELECT * FROM users" + "WHERE id=1"` produces `...usersWHERE id=1` (syntax error).
  4. **Case Sensitivity:** PostgreSQL stores unquoted column names in lowercase (`user_name`).
* **3 Performance Rules:**
  1. **Avoid `SELECT *`:** Fetch only the columns your POJO needs to save bandwidth and memory.
  2. **Keep Transactions Short:** Long transactions hold locks and block other users.
  3. **Reuse Connections:** Opening physical connections is expensive (leading to Connection Pooling).

## 1. Transactions, ACID Properties & Two-Phase Commit (2PC)

* **ACID Properties:**
  * **Atomicity:** "All or nothing" — if one step fails, the entire transaction rolls back.
  * **Consistency:** Database transitions from one valid state to another.
  * **Isolation:** Concurrent transactions do not interfere with each other.
  * **Durability:** Committed changes survive crashes permanently.
* **Two-Phase Commit (2PC):** Used in distributed systems spanning multiple databases/services:
  1. **Prepare Phase:** Coordinator asks all participants if they are ready to commit.
  2. **Commit Phase:** Commits only if all reply "Yes"; otherwise tells everyone to roll back.

---

## 2. Manual Transaction Control (commit, rollback, Savepoint)

* **Auto-Commit:** Enabled by default (`true`), treating every single SQL statement as an instant, permanent transaction.
* **Manual Mode (`conn.setAutoCommit(false)`):** Groups multiple statements into one transaction controlled via:
  * `conn.commit()`: Permanently saves all changes in the transaction.
  * `conn.rollback()`: Reverts all uncommitted changes on error.
  * `Savepoint`: Creates an intermediate checkpoint inside a long transaction so you can roll back partially (`conn.rollback(savepoint)`) without undoing the whole transaction.

### 📝 Source Code (ManualTransactionControl)
```java
try (Connection conn = DriverManager.getConnection(URL, USER, PASS)) {
    conn.setAutoCommit(false); // Start transaction

    try (PreparedStatement withdraw = conn.prepareStatement("UPDATE accounts SET balance = balance - ? WHERE id = ?");
         PreparedStatement deposit  = conn.prepareStatement("UPDATE accounts SET balance = balance + ? WHERE id = ?")) {

        withdraw.setDouble(1, 500.0); withdraw.setInt(2, 1); withdraw.executeUpdate();
        deposit.setDouble(1, 500.0);  deposit.setInt(2, 2);  deposit.executeUpdate();

        conn.commit(); // Permanently save both updates
    } catch (SQLException e) {
        conn.rollback(); // Undo both if either fails
    }
}
```

### 3️⃣ Execution Output / Behavior Illustration (ManualTransactionControl)
```text
// Note: Snippet illustration without a full class/main() wrapper.
// 1. Auto-commit is disabled so both UPDATE statements execute within a single atomic transaction.
// 2. Account id=1 balance decreases by 500.0, and Account id=2 balance increases by 500.0.
// 3. If both updates succeed, conn.commit() permanently persists both changes; if any SQLException occurs, conn.rollback() reverts both changes.
```

---

## 3. Transaction Isolation Levels (conn.setTransactionIsolation(...))

| Isolation Level | Problem Prevented | Trade-Off / Behavior |
| :--- | :--- | :--- |
| `TRANSACTION_READ_UNCOMMITTED` | None | Fastest; allows Dirty Reads (reading uncommitted changes). |
| `TRANSACTION_READ_COMMITTED` | Dirty Reads | Only reads committed data. |
| `TRANSACTION_REPEATABLE_READ` | Non-repeatable Reads | Re-reading the same row within a transaction always yields identical values. |
| `TRANSACTION_SERIALIZABLE` | Phantom Reads | Highest safety, slowest speed; executes transactions sequentially. |

---

## 4. Batch Processing & Real-World Use Cases

* **`Statement.addBatch(sql)`:** Queues different static SQL statements (e.g., `INSERT` + `UPDATE`) into a single network round-trip.
* **`PreparedStatement.addBatch()`:** Queues the same parameterized SQL query with different values repeatedly (best performance).
* **Common Scenarios:** E-commerce checkout (inventory deduction + order creation), bank transfers (debit + credit), and user registration (`users` + `user_profiles`).


```

## Quick Flashcard Recap

* **`CallableStatement` (`conn.prepareCall("{call ...}")`):**
  * **`IN`:** Input parameter to DB.
  * **`OUT`:** Output from DB → call `registerOutParameter(pos, Types.XXX)` before `execute()`, then read with `getXXX(pos)`.
  * **`INOUT`:** Both input and updated output.
* **Multiple ResultSets:** Loop with `while (hasResults)` → `cstmt.getResultSet()` → advance using `hasResults = cstmt.getMoreResults()`.
* **BLOB vs. CLOB:**
  * **BLOB:** Binary files (images, audio, PDFs).
  * **CLOB:** Massive text (logs, articles).
* **Golden Rules for Large Objects:**
  1. Never `SELECT *` on tables holding BLOBs/CLOBs.
  2. Stream via `setBinaryStream()` / `getBinaryStream()` to avoid `OutOfMemoryError`.
  3. Use lazy loading (fetch large files only on explicit user download).

## 1. Why DriverManager Fails at Scale vs. Connection Pooling

* **The Cost of `DriverManager.getConnection()`:** Every call opens a physical network socket, runs a DB handshake, verifies credentials, and initializes a new DB session. Under heavy traffic (e.g., 1,000 concurrent users), this causes high latency and `"Too many connections"` crashes.
* **How Connection Pooling (`javax.sql.DataSource`) Works:** Maintains a pool of pre-opened, reusable physical connections. Your app borrows a connection via `dataSource.getConnection()` and returns it to the pool when `conn.close()` is called (instead of destroying the socket).

---

## 2. HikariCP Setup & Key Configuration Properties

* **HikariCP (`com.zaxxer:HikariCP:5.1.0`):** The fastest, industry-standard Java connection pool (default in Spring Boot).
* **Core Pool Properties (`HikariConfig`):**
  * `maximumPoolSize`: Max concurrent active connections (too low = threads wait; too high = exhausts DB RAM).
  * `minimumIdle`: Minimum warm idle connections kept ready during low traffic.
  * `idleTimeout`: Max time (ms) an idle connection sits in the pool before being retired.
  * `connectionTimeout`: Max time (ms) a thread waits for a free connection before throwing an exception.

### 📝 Source Code (HikariCPSetup)
```java
HikariConfig config = new HikariConfig();
config.setJdbcUrl("jdbc:postgresql://localhost:5432/yourdbname");
config.setUsername("postgres");
config.setPassword("yourpassword");
config.setMaximumPoolSize(10);
config.setMinimumIdle(5);
config.setConnectionTimeout(20000);

HikariDataSource dataSource = new HikariDataSource(config);
```

### 3️⃣ Execution Output / Behavior Illustration (HikariCPSetup)
```text
// Note: Snippet illustration without a full class/main() wrapper.
// Initializes HikariPool-1 with up to 10 maximum connections and 5 minimum idle warm connections ready for immediate borrowing via dataSource.getConnection().
```

---

## 3. JDBC in Multi-Threaded Applications (Thread Safety)

* **The Golden Rule:** Never share a single `Connection` object across multiple threads (concurrent `commit()` or `rollback()` calls will corrupt transactions).
* **3 Thread-Safety Rules:**
  1. **Borrow per thread/task:** Call `DatabasePool.getConnection()` inside the worker method/thread.
  2. **Always use try-with-resources:** Automatically returns the borrowed connection to the pool immediately when the task completes.
  3. **Keep `Statement` & `ResultSet` local:** Declare them as method-local variables so no other thread can access them.


## 1. JDBC Best Practices (Preventing Resource Leaks)

* **Always use try-with-resources (Java 7+):** Automatically closes `Connection`, `Statement`, and `ResultSet` even when exceptions occur, preventing the #1 cause of production failures (resource leakage).
* **Avoid `SELECT *`:** Fetch only the columns you need to save memory and network bandwidth.
* **Use `PreparedStatement`:** Never concatenate variables into raw `Statement` queries; this prevents SQL Injection.
* **Use Batch Updates:** Group multiple inserts/updates into batches to minimize network round-trips.

---

## 2. Performance Tuning Tips

* **Fetch Size (`statement.setFetchSize(100)`):** Increases the number of rows fetched per database round-trip (default is often `10`), speeding up large reports.
* **Connection Pooling:** Always use a pool like HikariCP in production.
* **Database Indexing:** Ensure `WHERE` clause columns are properly indexed on the database side.
* **Short Transaction Boundaries:** Keep transactions brief to avoid holding row locks for too long.

---

## 3. Architecture: DAO Pattern, Layers & DTOs

* **DAO (Data Access Object) Pattern:** Encapsulates all raw SQL inside dedicated classes (e.g., `userDao.save(user)`), keeping SQL isolated from the rest of the codebase.
* **4-Tier Layered Architecture:**
  1. **Presentation Layer:** User input / Web Controllers / `main` method.
  2. **Service Layer:** Business logic and transaction management (e.g., age validation before saving).
  3. **DAO / Repository Layer:** Pure SQL and data access logic.
  4. **Database:** Physical data storage.
* **DTO (Data Transfer Object):** Lightweight objects used to pass data safely between layers without exposing sensitive database fields (e.g., sending a `UserDTO` with `username` and `email` instead of a `User` entity containing `password`).

---

## 4. Spring JDBC & JDBC vs. ORM (Hibernate/JPA)

* **Spring JDBC (`JdbcTemplate`):** Eliminates ~80% of raw JDBC boilerplate by automatically managing connections, row mapping, and exception translation (turning 20 lines of `SELECT` code into ~3 lines).

| Use Raw / Spring JDBC When... | Use ORM (Hibernate / JPA) When... |
| :--- | :--- |
| You need absolute maximum performance. | You want faster development speed. |
| You run complex, specialized SQL reports. | You perform standard CRUD operations. |
| You work with small, simple databases. | You manage complex object relationships. |
| You need complete control over every query. | You want the framework to generate SQL for you. |

