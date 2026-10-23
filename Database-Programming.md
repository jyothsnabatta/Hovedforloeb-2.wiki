# Library Database Application

## 1. Project overview

The Library Database Application is a C# console application connected to Microsoft SQL Server. It demonstrates how an application can store, retrieve, update and delete library data using SQL and ADO.NET.

The database stores library members, books, authors and loans. The project demonstrates relational database design, SQL queries, stored procedures, constraints, validation, seeding, triggers and security concepts.

**Important project distinction:** The files shared show two related implementations:
- The main application uses `MemberService`, a repository and `FileOperationLogger`.
- The separate `Program_SecurityAssignment.cs` demonstrates loan management, database seeding, login/role checks and trigger creation.

They use the same database, but their implementations are not identical. Keep that distinction clear in the Wiki.

## 2. Technologies

- **C#** — application logic and console user interface.
- **Microsoft SQL Server** — relational database.
- **T-SQL** — table definitions, queries, constraints, stored procedures and trigger code.
- **ADO.NET (`Microsoft.Data.SqlClient`)** — database connections, commands, parameters and results.
- **GitHub Wiki** — project documentation.

## 3. Database structure

The database contains five main tables:

| Table | Purpose |
|---|---|
| `Members` | Stores member name, email and phone. |
| `Books` | Stores book title, ISBN and publication year. |
| `Authors` | Stores author names. |
| `Loans` | Connects a member to a borrowed book and stores loan and return dates. |
| `BookAuthors` | Connects books and authors in a many-to-many relationship. |

### Relationships

- One member can have many loans.
- One book can appear in many loan records over time.
- Each loan belongs to one member and one book.
- A book can have multiple authors, and an author can write multiple books. `BookAuthors` represents this many-to-many relationship.

### Keys and constraints

The schema uses primary keys for the main tables and a composite primary key on `BookAuthors(BookId, AuthorId)`. Foreign keys connect loans to members and books, and book-author links to books and authors.

Other rules include:
- Member name and email are required.
- Member email must be unique.
- Book title and ISBN are required.
- ISBN must be unique.
- A return date must be empty or on/after the loan date.

These rules help prevent invalid or inconsistent data.

## 4. Creating and initializing the database

The SQL initialization script creates `LibraryDatabase` if it does not exist and creates tables if they are missing. The main C# `DatabaseInitializer` reads the SQL script, splits it into batches at `GO` lines, and executes each batch.

The security-assignment program has a separate `CreateDatabaseFromSqlFile()` method that reads and executes `Database/LibraryDatabase.sql`.

The setup is designed to be rerun, but the exact behavior depends on the checks in the relevant SQL script.

## 5. Seeding sample data

The security-assignment program contains a C# method named `SeedDatabase()`. It inserts sample members, books, authors, book-author links and loans. It checks whether matching records already exist before inserting them.

Example of the pattern used:

```sql
IF NOT EXISTS (SELECT 1 FROM Members WHERE Email = 'anna@example.com')
BEGIN
    INSERT INTO Members (Name, Email, Phone)
    VALUES ('Anna Jensen', 'anna@example.com', '20112233');
END;
```

**How it works:** If a member with that email does not exist, the sample member is inserted. The actual method uses similar checks for several kinds of records.

The SQL initialization script also inserts sample data. The dedicated C# seeding method is in the separate security-assignment program.

## 6. SQL queries and INNER JOINs

The `LibraryDatabaseQueries.sql` file contains five example queries.

### Example 1: Show members and their loans

```sql
SELECT
    Members.Name AS MemberName,
    Books.Title AS BookTitle,
    Loans.LoanDate,
    Loans.ReturnDate
FROM Loans
INNER JOIN Members
    ON Loans.MemberId = Members.MemberId
INNER JOIN Books
    ON Loans.BookId = Books.BookId;
```

**Explanation:** `Loans` stores the member and book IDs. The `INNER JOIN` operations connect those IDs to the corresponding member names and book titles.

### Example 2: Show books and their authors

```sql
SELECT
    Books.Title AS BookTitle,
    Authors.FirstName + ' ' + Authors.LastName AS AuthorName
FROM BookAuthors
INNER JOIN Books
    ON BookAuthors.BookId = Books.BookId
INNER JOIN Authors
    ON BookAuthors.AuthorId = Authors.AuthorId;
```

**Explanation:** `BookAuthors` is the linking table that supports the many-to-many relationship between books and authors.

### Example 3: Show active loans

```sql
SELECT
    Loans.LoanId,
    Members.Name AS MemberName,
    Books.Title AS BookTitle,
    Loans.LoanDate
FROM Loans
INNER JOIN Members
    ON Loans.MemberId = Members.MemberId
INNER JOIN Books
    ON Loans.BookId = Books.BookId
WHERE Loans.ReturnDate IS NULL
ORDER BY Loans.LoanDate;
```

**Explanation:** `ReturnDate IS NULL` means the book has not been returned. `ORDER BY` sorts the results by loan date.

### Example 4: Show all members

```sql
SELECT MemberId, Name, Email, Phone
FROM Members
ORDER BY MemberId;
```

### Example 5: Show all books

```sql
SELECT BookId, Title, ISBN, PublishedYear
FROM Books
ORDER BY BookId;
```

`INNER JOIN` returns rows where the join conditions match in both joined tables.

## 7. Database Normalization (1NF, 2NF and 3NF)

Normalization is the process of organizing database tables to reduce repeated data and help prevent update, insert and delete anomalies. The Library Database uses separate tables for members, books, authors and loans, rather than storing all information in one large table.

### First Normal Form (1NF)

A table is in 1NF when each field contains a single value and each row can be uniquely identified.

**Example:** A member's name and email are stored in separate columns in `Members`. The table does not store several email addresses in one field.

| MemberId | Name | Email |
|---:|---|---|
| 1 | Anna Jensen | anna@example.com |
| 2 | Peter Hansen | peter@example.com |

Each cell contains one value, and `MemberId` identifies each row.

### Second Normal Form (2NF)

A table is in 2NF when it is in 1NF and every non-key column depends on the whole primary key, not just part of a composite key.

**Example:** `BookAuthors` has a composite primary key consisting of `(BookId, AuthorId)`. It contains only these two key columns, so there are no non-key columns that depend on only one part of the composite key. Book details are stored in `Books`, and author details are stored in `Authors`.

| BookId | AuthorId |
|---:|---:|
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |

The book title belongs in `Books`, not in `BookAuthors`, because the linking table's job is to represent the relationship.

### Third Normal Form (3NF)

A table is in 3NF when it is in 2NF and non-key columns depend on the key, the whole key, and nothing but the key. In other words, non-key columns should not depend on other non-key columns.

**Example:** `Loans` stores `MemberId` and `BookId` as foreign keys instead of repeating the member's name, email and book title in every loan row.

| LoanId | MemberId | BookId | LoanDate | ReturnDate |
|---:|---:|---:|---|---|
| 1 | 1 | 1 | 2026-09-01 | 2026-09-10 |
| 2 | 2 | 2 | 2026-09-05 | NULL |

To display the member name and book title, the application joins `Loans` to `Members` and `Books`. This avoids storing repeated copies of those details in `Loans`.

### How normalization appears in this project

- `Members` stores member information in one place.
- `Books` stores book information in one place.
- `Authors` stores author information in one place.
- `Loans` links members to borrowed books.
- `BookAuthors` links books and authors and uses a composite primary key.

**Why it helps:** If a member changes their email address, the application updates the member record in `Members` instead of updating the same email in many loan records. Separating entities also reduces unnecessary duplication and helps maintain consistent data.

**Note:** These examples explain how the schema is designed to support normalization. For a formal claim that every table satisfies a normal form, check all functional dependencies and business requirements for the full schema.

## 8. CRUD operations with ADO.NET

CRUD means **Create, Read, Update and Delete**.

In the main application:
- `MemberService` validates member input and coordinates operations.
- `IMemberRepository` defines the member data operations.
- `MemberRepository` performs database operations.
- `SqlConnection` connects to SQL Server.
- `SqlCommand` executes SQL commands or stored procedures.
- SQL parameters pass values separately from SQL command text.

The separate security-assignment program demonstrates loan creation, reading active loans, returning loans and deleting members.

### Create — add a member

```sql
INSERT INTO Members (Name, Email, Phone)
VALUES (@Name, @Email, @Phone);
```

Example values could be `Alex Jensen`, `alex@example.com` and `12345678`. In C#, pass them as SQL parameters rather than concatenating them into the query.

### Read — find a member

```sql
SELECT MemberId, Name, Email, Phone
FROM Members
WHERE MemberId = @MemberId;
```

If `@MemberId` is `2`, SQL Server returns the member with ID 2 if that member exists.

### Update — change a member

```sql
UPDATE Members
SET Name = @Name, Email = @Email, Phone = @Phone
WHERE MemberId = @MemberId;
```

The `WHERE` clause is important. Without it, the query could update every member.

### Delete — remove a member

```sql
DELETE FROM Members
WHERE MemberId = @MemberId;
```

The security-assignment program checks that the role is Admin and prevents deletion of a member with an active loan. Foreign-key constraints can also prevent deleting a member who still has related loan records.

## 9. Stored procedures

### `dbo.GetMemberById`

The main application uses a stored procedure to retrieve a member by ID.

```sql
CREATE OR ALTER PROCEDURE dbo.GetMemberById
    @MemberId INT
AS
BEGIN
    SET NOCOUNT ON;

    IF @MemberId <= 0
        THROW 50001, 'Member ID must be greater than zero.', 1;

    SELECT MemberId, Name, Email, Phone
    FROM dbo.Members
    WHERE MemberId = @MemberId;
END;
```

**Example:** An ID of `0` raises an error. A positive ID is used to search for the matching member.

### `dbo.CreateLoan`

The security-assignment SQL file defines a stored procedure that:
1. Checks that the member exists.
2. Checks that the book exists.
3. Checks whether the book already has an active loan.
4. Inserts the new loan with the current date and a `NULL` return date.
5. Returns the new loan ID using `SCOPE_IDENTITY()`.
6. Uses `TRY/CATCH` and `THROW` to pass database errors back to the application.

The C# program calls the procedure with `@MemberId` and `@BookId` parameters.

Example C# call:

```csharp
using var command = new SqlCommand("dbo.CreateLoan", connection);
command.CommandType = System.Data.CommandType.StoredProcedure;
command.Parameters.AddWithValue("@MemberId", memberId);
command.Parameters.AddWithValue("@BookId", bookId);

int newLoanId = Convert.ToInt32(command.ExecuteScalar());
```

`ExecuteScalar()` returns the first column of the first row. Here, that value is the new loan ID.

## 10. Business rules and data integrity

A business rule describes what the application or database allows users to do. Business rules protect data quality and help the system follow the library's requirements.

### Four CRUD business rules

The assignment asks for at least one business rule for each CRUD operation: Create, Read, Update and Delete.

| CRUD operation | Business rule | Why it matters | Where it is checked in the supplied project |
|---|---|---|---|
| **Create** | A member must have a non-empty name and a valid, unique email address. | Prevents incomplete member records and duplicate email addresses. | `MemberService` validates the input; the SQL schema's `NOT NULL` and `UNIQUE` constraints provide database-level protection. |
| **Read** | A member lookup must use an ID greater than zero. | Rejects invalid identifiers before searching the database. | `MemberService` and the `dbo.GetMemberById` stored procedure check the ID. |
| **Update** | A member must be identified by a positive ID, and the new name and email must be valid. | Prevents invalid member information from being saved. | `MemberService` validates the ID and member fields before calling the repository. |
| **Delete** | Only an administrator may delete a member; the security-assignment program also prevents deletion when the member has an active loan. | Protects member records from unauthorized deletion and avoids deleting a member who is still involved in an active loan. | The role check is in the application code; the active-loan check is in the separate security-assignment program. Foreign-key constraints may also prevent deletion when related loan records exist. |

**Important:** These rules refer to the two implementations in the supplied project. The main member application and `Program_SecurityAssignment.cs` are separate programs, so do not claim that a rule is enforced by both programs unless you have integrated and tested it in both.

### Other business and integrity rules

1. **Loan availability:** A book cannot have more than one active loan.
2. **Return dates:** A return date must be `NULL` or on/after the loan date.
3. **Unique values:** Member email and book ISBN must be unique.
4. **Relationships:** A loan must refer to an existing member and book.

Some rules are checked in C#, some in stored procedures, and others by SQL Server constraints. Database-level rules are important because data may be changed by more than one application.

### Reflection

I use application-level business rules to give users clear validation messages and to keep business logic separate from database access. I use database constraints as an additional safety layer, because other programs or direct SQL commands could otherwise insert invalid data. For example, C# can check that an email is not blank, while a `UNIQUE` constraint prevents duplicate emails even if a different application tries to insert one.

To demonstrate these rules, test a valid create, a create with a missing name, a lookup with ID `0`, an update with invalid details, a delete attempt by a non-admin user, and a delete attempt for a member with an active loan. Record the actual results from your own tests.

## 11. Trigger created from C#

The security-assignment program has a method called `CreateLoanTrigger()`. It sends a `CREATE OR ALTER TRIGGER` statement to SQL Server when the program starts.

The trigger is named `trg_PreventMultipleActiveLoans` and runs after `INSERT` or `UPDATE` on `Loans`. It checks whether a book has more than one loan where `ReturnDate IS NULL`. If it finds one, it raises an error and rolls back the transaction.

Simplified example of the trigger's check:

```sql
IF EXISTS (
    SELECT BookId
    FROM Loans
    WHERE ReturnDate IS NULL
    GROUP BY BookId
    HAVING COUNT(*) > 1
)
BEGIN
    RAISERROR('A book cannot have more than one active loan.', 16, 1);
    ROLLBACK TRANSACTION;
    RETURN;
END;
```

The trigger adds a database-side check for the active-loan rule. The stored procedure and C# code also check availability. The trigger should be tested carefully, including under concurrent transactions.

## 12. SQL injection and parameterized queries

SQL injection can happen when untrusted input is added directly to SQL command text.

**Safer example:**

```csharp
string sql = "SELECT MemberId, Name FROM Members WHERE MemberId = @MemberId";
using var command = new SqlCommand(sql, connection);
command.Parameters.AddWithValue("@MemberId", memberId);
```

The query structure stays fixed, and the member ID is passed as a parameter. This reduces SQL injection risk. Apply parameterization consistently to all commands that use user-supplied values.

## 13. User roles and database permissions

The security-assignment program has demonstration accounts for `admin` and `user`. It checks the role before allowing member deletion.

The separate SQL permissions script creates a `LibraryReaderWriter` role and grants `SELECT`, `INSERT` and `UPDATE` on `dbo.Members`, without granting `DELETE`. A database administrator must create database users and assign them to the role before SQL Server enforces those permissions for actual users.

These are two different security layers:
- **C# role check:** controls what the application menu allows.
- **SQL Server permissions:** control what a database principal can do in the database.

The demonstration credentials are hard-coded and are not suitable for production authentication. The application connection strings use Windows integrated authentication; the SQL role only applies when the connecting database user is mapped to it.

## 14. Input validation and error handling

The main `MemberService` checks that names and emails are not blank, checks maximum lengths, validates the email format and requires positive IDs.

The security-assignment program uses `int.TryParse` for menu selections and parameterized SQL for database values. The `dbo.CreateLoan` procedure checks whether the selected member and book exist.

Database exceptions are caught in several operations and shown in the console. The stored procedures use SQL error handling to pass errors back to the application.

## 15. File-based operation logging

The main application has a `FileOperationLogger` that appends timestamped entries to `operation-log.txt`.

```csharp
public void Write(string action, string details)
{
    string line = $"{DateTime.Now:yyyy-MM-dd HH:mm:ss} | {action} | {details}{Environment.NewLine}";
    File.AppendAllText(_path, line);
}
```

Example log entry:

```text
2026-10-23 14:35:00 | CREATE | Created member with email alex@example.com.
```

Each entry contains the time, action and details. `MemberService` logs create, read, update and delete operations, denied delete attempts and caught SQL errors.

The logger does not itself handle errors writing to the file. Also, the separate security-assignment program does not show the same logger integration, so do not claim its operations are logged unless that integration is added and tested.

## 16. Performance and indexing

Primary keys and unique constraints provide supporting indexes. To evaluate query performance, run the query in SQL Server Management Studio and inspect the Actual Execution Plan.

You can also measure SQL Server time and reads:

```sql
SET STATISTICS TIME ON;
SET STATISTICS IO ON;

-- Run the query you want to measure here.

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

Record actual measurements before and after an indexing change if your assignment requires a comparison. Do not claim a query became faster unless your measurements support that conclusion. The supplied query file alone does not prove a performance improvement.

## 17. Testing checklist

Run these tests in your own environment and record the actual result.

| Test | Action | Expected result |
|---|---|---|
| Valid member | Create a member with a name and unique valid email. | Member is saved. |
| Missing name | Try creating a member with a blank name. | Validation error. |
| Duplicate email | Use an email that already exists. | Unique constraint rejects it. |
| Invalid member ID | Call `GetMemberById` with `0`. | Stored procedure raises an error. |
| Active loan | Try loaning a book already on loan. | Operation is rejected. |
| Return loan | Set an active loan's `ReturnDate`. | It no longer appears in the active-loans query. |
| Delete with active loan | Try deleting a member with an active loan. | Business rule prevents deletion. |
| Logging | Perform a member operation in the main app. | Timestamped entry is appended to the log file. |
| Seeding | Run the seed method more than once. | Existing matching sample records are not intentionally inserted again. |
| Trigger | Attempt to create two active loans for one book. | Trigger should reject the invalid state; verify by testing. |

Do not mark a test as passed until you have actually run it.

## 18. Reflection

Working on the Library Database Application helped me understand how C# and SQL Server work together. I learned how primary and foreign keys connect tables, how `INNER JOIN` queries combine related data, and how ADO.NET sends commands to the database.

I also learned that validation in C# should be supported by database constraints and stored procedures. The seeding method helps prepare sample data, and the trigger adds a check for active loans. Logging in the main application can help investigate member operations.

I would improve the project by replacing hard-coded demonstration credentials, verifying database permissions with real database users, testing edge cases and measuring query performance before making claims about speed.

## 19. Conclusion

The supplied files demonstrate relational database design, SQL joins, CRUD operations, stored procedures, constraints, parameterized queries, seeding, trigger creation, role checks and file logging in the main application.

The project provides a foundation for a more reliable database application. Further improvements include stronger authentication, carefully configured SQL Server permissions, more comprehensive tests and documented performance measurements based on actual results.
