# JPA - Java Persistence API

---

## Hibernate DDL Auto Strategy

### What Happens When App Starts with `ddl-auto=update`?

When you set `spring.jpa.hibernate.ddl-auto=update` in your configuration and start the application, **Hibernate automatically manages your database schema**:

1. **Check if table exists**

   - Hibernate inspects the database
   - Looks for the `tasks` table (or your entity table name)

2. **If table doesn't exist**

   - Creates it automatically with all columns matching your entity fields
   - Sets up constraints (@Id, @Column, etc.)
   - Creates indexes and relationships

3. **If table already exists**
   - Compares existing table structure with your @Entity class
   - Adds any new columns you added to the entity
   - Does NOT drop existing columns (safe update mode)

### Example Flow:

```
App Start
    ↓
Hibernate reads @Entity classes
    ↓
Checks database for "tasks" table
    ↓
    ├─ Table doesn't exist → CREATE TABLE tasks (...)
    └─ Table exists → ALTER TABLE tasks ADD COLUMN ... (if needed)
    ↓
App runs successfully
```

### DDL Auto Options:

| Option        | Behavior                            | Use Case                   |
| ------------- | ----------------------------------- | -------------------------- |
| `create`      | Drop and recreate on every startup  | Development only           |
| `create-drop` | Create on start, drop on shutdown   | Testing                    |
| `update`      | Create if missing, update if exists | Development/Production     |
| `validate`    | Verify schema matches entities      | Production (safe)          |
| `none`        | Do nothing                          | Production (manual schema) |

---

# JPA Annotations - Complete Guide

---

## 1. @Entity Annotation

### What is @Entity?

- **@Entity** tells Spring/Hibernate that your Java class represents a **database table**
- It marks a POJO (Plain Old Java Object) as a persistent entity
- Without this annotation, the class is just a regular Java class and won't be mapped to the database

### How it Works:

```java
@Entity
public class Task {
    private Long id;
    private String title;
    private String description;
}
```

### Key Points:

- Must be applied at the **class level**
- **Mandatory** for any class you want to persist in the database
- Hibernate automatically creates a table for this class
- Default table name = class name (e.g., `Task` → `task` table in DB)
- All fields become columns in the database table (by default)

### Example Flow:

```
Java Class → @Entity → Database Table
Task class → @Entity → task table in PostgreSQL
```

---

## 2. @Table Annotation

### What is @Table?

- **@Table** allows you to customize the database **table name** and other table-level settings
- Gives you control over how the table is created in the database
- Works together with @Entity

### How it Works:

```java
@Entity
@Table(name = "task_table")
public class Task {
    private Long id;
    private String title;
}
```

### Commonly Used @Table Attributes:

| Attribute           | Purpose                   | Example                                                                  |
| ------------------- | ------------------------- | ------------------------------------------------------------------------ |
| `name`              | Specify custom table name | `@Table(name = "tasks")`                                                 |
| `schema`            | Specify database schema   | `@Table(schema = "public")`                                              |
| `uniqueConstraints` | Add unique constraints    | `@Table(uniqueConstraints = {@UniqueConstraint(columnNames = "email")})` |
| `indexes`           | Create database indexes   | `@Table(indexes = @Index(columnList = "title"))`                         |
| `catalog`           | Specify database catalog  | `@Table(catalog = "mydb")`                                               |

### Examples:

**Basic Usage:**

```java
@Entity
@Table(name = "tasks")  // Table name in DB will be "tasks"
public class Task {
    private Long id;
    private String title;
}
```

**With Schema:**

```java
@Entity
@Table(name = "task", schema = "public")  // Creates table in public schema
public class Task {
    private Long id;
    private String title;
}
```

**With Unique Constraint:**

```java
@Entity
@Table(name = "users", uniqueConstraints = {
    @UniqueConstraint(columnNames = "email")  // email must be unique
})
public class User {
    private Long id;
    private String email;
}
```

### Default Behavior (Without @Table):

- Table name = Class name in lowercase
- `Task` class → `task` table
- `User` class → `user` table

---

## 3. @Id Annotation

### What is @Id?

- **@Id** marks a field as the **PRIMARY KEY** of the table
- Every entity **must have exactly one** @Id field
- The primary key uniquely identifies each row in the database
- Cannot be null

### How it Works:

```java
@Entity
public class Task {
    @Id
    private Long id;  // This is the PRIMARY KEY

    private String title;
    private String description;
}
```

### Key Points:

- **Required** for every @Entity class
- Must be unique for each record
- Cannot be NULL
- Typically used for autoincrementing integers or UUIDs
- Hibernate uses this to identify and update records

### Supported Data Types for @Id:

```java
@Id
private Long id;              // Most common

@Id
private Integer id;           // Also common

@Id
private String id;            // For string-based IDs (UUIDs, etc.)

@Id
private UUID id;              // For UUID primary keys
```

### Example:

```java
@Entity
public class User {
    @Id
    private Long userId;       // PRIMARY KEY

    private String name;
    private String email;
}
```

**Equivalent SQL:**

```sql
CREATE TABLE user (
    user_id BIGINT PRIMARY KEY,
    name VARCHAR(255),
    email VARCHAR(255)
);
```

---

## 4. @GeneratedValue Annotation

### What is @GeneratedValue?

- **@GeneratedValue** tells Hibernate to **automatically generate** values for the @Id field
- You don't have to manually assign IDs - the database generates them
- Used together with @Id

### How it Works:

```java
@Entity
public class Task {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;  // Auto-generated by database

    private String title;
}
```

### GeneratedValue Strategies:

| Strategy   | Purpose                 | Use Case                        | SQL                          |
| ---------- | ----------------------- | ------------------------------- | ---------------------------- |
| `IDENTITY` | Database auto-increment | Most common (MySQL, PostgreSQL) | `SERIAL` or `AUTO_INCREMENT` |
| `SEQUENCE` | Database sequence       | PostgreSQL, Oracle              | Uses database sequence       |
| `TABLE`    | Separate table for IDs  | Portable across databases       | Creates sequence table       |
| `UUID`     | Generates UUID          | When you need UUID primary key  | `UUID` type                  |

### 1. IDENTITY Strategy (Most Common)

```java
@Entity
public class Task {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;  // Database auto-increments: 1, 2, 3...

    private String title;
}
```

**Database Result:**

```
id | title
---|-------
1  | Task One
2  | Task Two
3  | Task Three
```

### 2. SEQUENCE Strategy (PostgreSQL/Oracle)

```java
@Entity
@SequenceGenerator(name = "task_seq", sequenceName = "task_sequence", allocationSize = 1)
public class Task {
    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "task_seq")
    private Long id;

    private String title;
}
```

#### SEQUENCE Strategy - Deep Dive (Very Important!)

**SEQUENCE** is the most powerful and flexible ID generation strategy. It requires **two parts**: database side and Java side.

---

#### Step 1: Database Side (PostgreSQL)

**1️⃣ Create a sequence (number generator)**

```sql
CREATE SEQUENCE task_sequence
START WITH 1
INCREMENT BY 1;
```

This creates a sequence that generates: `1, 2, 3, 4, 5, ...`

**2️⃣ Create a table**

```sql
CREATE TABLE task (
    id BIGINT PRIMARY KEY,
    title VARCHAR(255)
);
```

⚠️ **Important**: The table itself does NOT generate IDs. The sequence does!

---

#### Step 2: Java Side (JPA Entity)

Now we tell JPA how to use that database sequence:

```java
@Entity
@SequenceGenerator(
    name = "task_seq",                    // 👈 Java nickname
    sequenceName = "task_sequence",       // 👈 ACTUAL database sequence name
    allocationSize = 1
)
public class Task {

    @Id
    @GeneratedValue(
        strategy = GenerationType.SEQUENCE,
        generator = "task_seq"            // 👈 Use the generator above
    )
    private Long id;

    private String title;
}
```

---

#### Step 3: Understanding the Names

**What is `task_seq`?**

👉 `task_seq` is just a **nickname** (internal reference) in your Java code

**Mapping:**

| Java Code  | Database        | Meaning                                                                          |
| ---------- | --------------- | -------------------------------------------------------------------------------- |
| `task_seq` | `task_sequence` | When Java says `task_seq`, it really means the database sequence `task_sequence` |

**Think of it like this:**

```
@SequenceGenerator(
    name = "task_seq",            // 👈 This is like giving it a "label" in Java
    sequenceName = "task_sequence" // 👈 This is the REAL name in the database
)

When saving: Java → "use task_seq" → Actually uses → "task_sequence"
```

---

#### How It Works When You Save:

```java
Task task = new Task();
task.setTitle("Buy groceries");
taskRepository.save(task);  // What happens next?
```

**Flow:**

1. You call `save()`
2. Hibernate sees @GeneratedValue with SEQUENCE strategy
3. Hibernate calls the database sequence: `SELECT NEXTVAL('task_sequence')`
4. Database returns the next number: `1`
5. Hibernate inserts with that ID:
   ```sql
   INSERT INTO task (id, title) VALUES (1, 'Buy groceries');
   ```
6. ID is automatically assigned!

---

#### SEQUENCE vs IDENTITY - When to Use?

| Feature            | SEQUENCE                     | IDENTITY                   |
| ------------------ | ---------------------------- | -------------------------- |
| Works with         | PostgreSQL, Oracle, DB2      | MySQL, H2, SQL Server      |
| Pre-allocates IDs  | Yes (more efficient)         | No (gets from DB)          |
| Better performance | ✅ Yes                       | ❌ Slower for bulk inserts |
| Portable           | ✅ Yes (custom control)      | ❌ DB-specific             |
| Configuration      | Complex (@SequenceGenerator) | Simple (@GeneratedValue)   |

**Use SEQUENCE for:** PostgreSQL in production (best performance)

**Use IDENTITY for:** MySQL or when you want simplicity

---

#### `allocationSize` Explained

```java
@SequenceGenerator(
    name = "task_seq",
    sequenceName = "task_sequence",
    allocationSize = 1        // 👈 What does this do?
)
```

**allocationSize** controls how Hibernate fetches IDs:

- `allocationSize = 1`: Gets 1 ID at a time (more DB calls, slower)
- `allocationSize = 50`: Gets 50 IDs at once (fewer DB calls, faster)

**Example with `allocationSize = 50`:**

```
First call: Get IDs 1-50 (1 DB call)
Save 50 tasks with IDs 1-50 (no more DB calls)

Next call: Get IDs 51-100 (1 DB call)
Save 50 more tasks with IDs 51-100
```

⚠️ **Gotcha**: If you restart the app with `allocationSize = 50`, you might skip IDs!

Example:

```
Before restart: Got IDs 1-50, used only 30 (skipped 31-50)
After restart: Next allocation starts at 51 (30 IDs wasted!)
```

**Best Practice**: Use `allocationSize = 1` in development, `allocationSize = 50` in production.

---

### 3. UUID Strategy (Modern Approach)

```java
@Entity
public class Task {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;  // Auto-generates UUID: 550e8400-e29b-41d4-a716-446655440000

    private String title;
}
```

### Without @GeneratedValue (Manual Assignment):

```java
@Entity
public class Task {
    @Id
    private Long id;  // You MUST set this manually

    private String title;
}

// When saving:
Task task = new Task();
task.setId(1L);           // Must manually set ID
task.setTitle("My Task");
taskRepository.save(task);
```

---

## 5. @Column Annotation

### What is @Column?

- **@Column** customizes how a field is mapped to a database **column**
- Allows you to specify column name, constraints, and other properties
- Optional - Hibernate creates columns automatically, but @Column gives you control

### How it Works:

```java
@Entity
public class User {
    @Id
    private Long id;

    @Column(name = "full_name", length = 100, nullable = false)
    private String name;

    @Column(unique = true, nullable = false)
    private String email;
}
```

### Commonly Used @Column Attributes:

| Attribute          | Purpose               | Example                                                       | Default    |
| ------------------ | --------------------- | ------------------------------------------------------------- | ---------- |
| `name`             | Custom column name    | `@Column(name = "user_name")`                                 | Field name |
| `length`           | String length         | `@Column(length = 50)`                                        | 255        |
| `nullable`         | Allow NULL values     | `@Column(nullable = false)`                                   | true       |
| `unique`           | Column must be unique | `@Column(unique = true)`                                      | false      |
| `columnDefinition` | Custom SQL            | `@Column(columnDefinition = "VARCHAR(50) DEFAULT 'Unknown'")` | Auto       |
| `precision`        | Decimal places        | `@Column(precision = 10, scale = 2)`                          | -          |
| `insertable`       | Allow in INSERT       | `@Column(insertable = false)`                                 | true       |
| `updatable`        | Allow in UPDATE       | `@Column(updatable = false)`                                  | true       |

### Detailed Examples:

#### 1. Basic Column Name Mapping:

```java
@Entity
public class User {
    @Id
    private Long id;

    @Column(name = "user_name")  // Maps to "user_name" column instead of "name"
    private String name;
}
```

**Equivalent SQL:**

```sql
CREATE TABLE user (
    id BIGINT PRIMARY KEY,
    user_name VARCHAR(255)
);
```

#### 2. Column with Constraints:

```java
@Entity
public class User {
    @Id
    private Long id;

    @Column(name = "email", nullable = false, unique = true, length = 100)
    private String email;  // NOT NULL, UNIQUE, VARCHAR(100)
}
```

**Equivalent SQL:**

```sql
CREATE TABLE user (
    id BIGINT PRIMARY KEY,
    email VARCHAR(100) NOT NULL UNIQUE
);
```

#### 3. Decimal Column (Price, Salary):

```java
@Entity
public class Product {
    @Id
    private Long id;

    @Column(precision = 10, scale = 2)  // Total 10 digits, 2 after decimal
    private BigDecimal price;  // Example: 9999.99
}
```

**Equivalent SQL:**

```sql
CREATE TABLE product (
    id BIGINT PRIMARY KEY,
    price NUMERIC(10, 2)  -- Can store: 99999999.99
);
```

#### 4. Non-updatable Column (Created Date):

```java
@Entity
public class Post {
    @Id
    private Long id;

    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt;  // Can set once, but cannot update

    @Column(name = "updated_at")
    private LocalDateTime updatedAt;  // Can update
}
```

#### 5. Default Values:

```java
@Entity
public class Account {
    @Id
    private Long id;

    @Column(columnDefinition = "VARCHAR(255) DEFAULT 'ACTIVE'")
    private String status;  // Default value: 'ACTIVE'
}
```

---

## Complete Example - Putting It All Together

```java
import javax.persistence.*;
import java.time.LocalDateTime;
import java.util.UUID;

@Entity
@Table(name = "tasks", schema = "public",
       uniqueConstraints = {@UniqueConstraint(columnNames = "title")})
public class Task {

    // Primary Key - Auto-generated
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "task_id")
    private Long id;

    // Title - Required, Unique, Max 200 chars
    @Column(name = "task_title", nullable = false, length = 200, unique = true)
    private String title;

    // Description - Optional, can be long
    @Column(name = "task_description", length = 2000)
    private String description;

    // Status - Has default value
    @Column(name = "status", columnDefinition = "VARCHAR(50) DEFAULT 'PENDING'")
    private String status;

    // Created Time - Cannot be updated
    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;

    // Updated Time - Can be updated
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    // Getters and Setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }

    // ... other getters/setters
}
```

**Generated SQL:**

```sql
CREATE TABLE tasks (
    task_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    task_title VARCHAR(200) NOT NULL UNIQUE,
    task_description VARCHAR(2000),
    status VARCHAR(50) DEFAULT 'PENDING',
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP
);
```

---

## Summary Table

| Annotation        | Purpose                          | Required            | Example                                               |
| ----------------- | -------------------------------- | ------------------- | ----------------------------------------------------- |
| `@Entity`         | Marks class as database entity   | YES                 | `@Entity`                                             |
| `@Table`          | Customizes table name/properties | NO                  | `@Table(name = "tasks")`                              |
| `@Id`             | Marks primary key field          | YES (one per class) | `@Id private Long id;`                                |
| `@GeneratedValue` | Auto-generates ID values         | Usually             | `@GeneratedValue(strategy = GenerationType.IDENTITY)` |
| `@Column`         | Customizes column properties     | NO                  | `@Column(nullable = false, length = 100)`             |

---

## Quick Reference

```java
// Minimal Entity
@Entity
public class Task {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;
}

// Full-Featured Entity
@Entity
@Table(name = "tasks")
public class Task {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id")
    private Long id;

    @Column(name = "title", nullable = false, length = 200)
    private String title;

    @Column(name = "description", length = 2000)
    private String description;
}
```
