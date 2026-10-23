# Database Programming – Library Database Application

## 1. Project Overview

This C# console application was developed for my Database Programming assignment. It uses **.NET 8, ADO.NET, `Microsoft.Data.SqlClient`, and Microsoft SQL Server** to manage library members, books, authors, and loans.

The application demonstrates CRUD operations, SQL joins, normalization concepts, SQL injection protection, stored procedures, database permissions, input validation, error handling, performance analysis, and indexing.

## 2. Technologies

| Technology | Purpose |
|---|---|
| C# and .NET 8 | Application development |
| ADO.NET | Communication between C# and SQL Server |
| `Microsoft.Data.SqlClient` | SQL Server database access |
| SQL Server | Database management |
| SQL Server Management Studio (SSMS) | Database administration and testing |
| GitHub Wiki | Project documentation |

## 3. Project Architecture

```text
Presentation
    Program.cs
        |
        v
Application
    MemberService.cs
        |
        v
Domain
    IMemberRepository.cs
    Member.cs
        ^
        |
Infrastructure
    MemberRepository.cs
    DatabaseConnection.cs
        |
        v
SQL Server
    LibraryDatabase
```

- **Presentation:** `Program.cs` displays the console menu, receives input, calls the service layer, and displays results.
- **Application:** `MemberService.cs` contains application logic and validation.
- **Domain:** `Member.cs` represents a member. `IMemberRepository.cs` defines repository operations without SQL Server details.
- **Infrastructure:** `MemberRepository.cs` implements database operations using ADO.NET. `DatabaseConnection.cs` creates SQL Server connections.

Separating responsibilities makes the application easier to understand, test, and maintain.

## 4. Database Tables and Relationships

The database contains these tables:

- `Members` stores member information.
- `Books` stores book information.
- `Authors` stores author information.
- `Loans` stores loan information and connects members with books.
- `BookAuthors` connects books with authors.

`Loans` connects a member to a book using `MemberId` and `BookId`. `BookAuthors` can represent a many-to-many relationship: a book can have multiple authors, and an author can write multiple books.

The exact keys and constraints should be confirmed from `LibraryDatabase.sql`.

## 5. CRUD Operations with ADO.NET

CRUD means **Create, Read, Update, and Delete**.

### 5.1 Create – INSERT

```csharp
string sql = @"
    INSERT INTO Members (Name, Email, Phone)
    VALUES (@Name, @Email, @Phone);";

using SqlConnection connection =
    DatabaseConnection.CreateConnection();

using SqlCommand command = new SqlCommand(sql, connection);

command.Parameters.AddWithValue("@Name", member.Name);
command.Parameters.AddWithValue("@Email", member.Email);
command.Parameters.AddWithValue(
    "@Phone",
    string.IsNullOrWhiteSpace(member.Phone)
        ? DBNull.Value
        : member.Phone);

connection.Open();
command.ExecuteNonQuery();
```

`ExecuteNonQuery()` executes the INSERT command without returning a result set.

### 5.2 Read – SELECT

```sql
SELECT MemberId, Name, Email, Phone
FROM Members;
```

The application uses `SqlDataReader` to read returned rows.

### 5.3 Update – UPDATE

```sql
UPDATE Members
SET Name = @Name,
    Email = @Email,
    Phone = @Phone
WHERE MemberId = @MemberId;
```

Parameters provide the new values and identify the member to update.

### 5.4 Delete – DELETE

```sql
DELETE FROM Members
WHERE MemberId = @MemberId;
```

The application checks the selected role before calling the repository's delete method. Database permissions should also restrict deletion at the SQL Server level.

## 6. SQL Queries and INNER JOIN

SQL joins combine related information stored in different tables.

### 6.1 Members, Borrowed Books and Loan Dates

```sql
USE LibraryDatabase;
GO

SELECT
    Members.Name AS MemberName,
    Books.Title AS BookTitle,
    Loans.LoanDate,
    Loans.ReturnDate
FROM dbo.Loans
INNER JOIN dbo.Members
    ON Loans.MemberId = Members.MemberId
INNER JOIN dbo.Books
    ON Loans.BookId = Books.BookId;
GO
```

This query displays the member's name, borrowed book title, loan date, and return date.

- `INNER JOIN` connects rows when matching IDs exist in the joined tables.
- `AS` gives an output column a clearer name, such as `MemberName`.

### 6.2 Books and Their Authors

```sql
USE LibraryDatabase;
GO

SELECT
    Books.Title AS BookTitle,
    Authors.FirstName + N' ' + Authors.LastName AS AuthorName
FROM dbo.BookAuthors
INNER JOIN dbo.Books
    ON BookAuthors.BookId = Books.BookId
INNER JOIN dbo.Authors
    ON BookAuthors.AuthorId = Authors.AuthorId;
GO
```

This query displays book titles and authors' full names. `BookAuthors` connects books and authors. The `+` operator combines the first name, a space, and the last name. `N' '` is a Unicode string containing a space.

`INNER JOIN` returns rows with matching records in the joined tables.

## 7. Database Normalization

### 7.1 What is normalization?

Normalization organizes data into tables to reduce unnecessary duplication and improve consistency.

### 7.2 First Normal Form (1NF)

1NF means each column contains a single value in each row, and each row can be uniquely identified. For example, multiple borrowed book titles should not be stored together in one column in `Members`; loan information belongs in `Loans`.

### 7.3 Second Normal Form (2NF)

2NF means the table is in 1NF and every non-key column depends on the whole candidate key, not just part of a composite key. If `BookAuthors` uses `BookId` and `AuthorId` as a composite key, the book title belongs in `Books` and the author's name belongs in `Authors`.

### 7.4 Third Normal Form (3NF)

3NF means the table is in 2NF and non-key columns do not depend on other non-key columns. For example, author names should be stored in `Authors` rather than repeated for every book by that author.

### 7.5 Reflection on normalization

I learned that normalization can reduce duplicate data and make updates easier to maintain. To confirm that my actual database fully satisfies 1NF, 2NF, and 3NF, I need to examine the table definitions, keys, constraints, and functional dependencies in `LibraryDatabase.sql`.

## 8. SQL Injection Protection

### 8.1 What is SQL Injection?

SQL Injection is a security vulnerability that occurs when untrusted input changes the meaning of an SQL command. It can allow unauthorized access to or modification of data.

### 8.2 Unsafe example

Do not use this pattern:

```csharp
// Unsafe example — do not use.
string sql =
    "SELECT * FROM Members WHERE Email = '" + email + "'";
```

This combines user input directly with SQL text. The input may change how the command is interpreted.

### 8.3 Parameterized query

```csharp
string sql =
    "SELECT * FROM Members WHERE Email = @Email";

using SqlCommand command = new SqlCommand(sql, connection);
command.Parameters.AddWithValue("@Email", email);

using SqlDataReader reader = command.ExecuteReader();

while (reader.Read())
{
    Console.WriteLine(reader["Name"]);
}
```

SQL Server receives the SQL command and parameter values separately. This helps ensure that the email is treated as a value rather than executable SQL code.

Input validation is useful, but parameterization is the main protection against SQL injection for these queries. Check `MemberRepository.cs` to verify how the actual application passes parameters.

## 9. Stored Procedures

### 9.1 What is a stored procedure?

A stored procedure is a named collection of SQL statements stored in SQL Server. A C# application can execute it through ADO.NET. The project uses a procedure named `GetMemberById`.

### 9.2 Example: GetMemberById

```sql
CREATE OR ALTER PROCEDURE GetMemberById
    @MemberId INT
AS
BEGIN
    SET NOCOUNT ON;

    BEGIN TRY
        IF @MemberId <= 0
        BEGIN
            THROW 50001,
                'Member ID must be greater than zero.',
                1;
        END;

        SELECT MemberId, Name, Email, Phone
        FROM Members
        WHERE MemberId = @MemberId;
    END TRY
    BEGIN CATCH
        THROW;
    END CATCH
END;
```

The procedure checks that the ID is greater than zero and retrieves the matching member. `THROW` raises a custom SQL error for an invalid ID.

### 9.3 Calling it from C#

```csharp
using SqlCommand command = new SqlCommand(
    "GetMemberById",
    connection);

command.CommandType =
    System.Data.CommandType.StoredProcedure;

command.Parameters.AddWithValue("@MemberId", memberId);
```

`CommandType.StoredProcedure` tells ADO.NET that the command refers to a stored procedure. The ID is passed as a parameter.

Stored procedures can organize and reuse SQL logic, but they do not automatically prevent SQL injection. Avoid building unsafe dynamic SQL from untrusted input.

## 10. Database Permissions and Least Privilege

The principle of least privilege means each account should receive only the permissions it needs.

For the permission exercise, the intended permissions on `dbo.Members` were:

| Database account | Intended permissions |
|---|---|
| `LibraryAppUser` | SELECT, INSERT, UPDATE |
| `LibraryAppAdmin` | SELECT, INSERT, UPDATE, DELETE |

The normal account was tested in SSMS by attempting a DELETE operation, and SQL Server returned a permission-denied error. The administrator account was tested separately.

```sql
SELECT HAS_PERMS_BY_NAME(
    'dbo.Members',
    'OBJECT',
    'DELETE'
) AS CanDelete;
```

A result of `0` means the account does not have effective DELETE permission; `1` means it does.

**Security limitation:** The C# application uses Windows authentication through its connection string. The separate SQL account permissions were demonstrated in SSMS, but the application is not yet using those accounts. The application's role-selection menu is a demonstration, not secure user authentication.

## 11. Input Validation

Input validation checks values before the application attempts to save or use them.

```csharp
if (string.IsNullOrWhiteSpace(member.Name))
{
    throw new ArgumentException("Name cannot be empty.");
}
```

```csharp
if (member.Email.Length > 150)
{
    throw new ArgumentException(
        "Email cannot contain more than 150 characters.");
}
```

The service also checks that the email contains `@`, that the name is no longer than 100 characters, and that the phone number does not exceed 30 characters.

The program uses `int.TryParse()` to check numeric member IDs. The project documentation also reports NOT NULL constraints and a unique constraint on member email.

Validation improves data quality and gives users clearer feedback. Database constraints provide an additional layer of protection.

## 12. Error Handling and Logging

The application handles database errors using `SqlException` from `Microsoft.Data.SqlClient`.

```csharp
catch (SqlException ex)
{
    Console.WriteLine();
    Console.WriteLine("A database error occurred:");
    Console.WriteLine(ex.Message);
}
```

Other exceptions are handled separately, including `UnauthorizedAccessException` and `ArgumentException`. The project also uses a file logger for operation and error information.

In a production application, detailed technical error information should be logged securely rather than always shown to end users.

## 13. Performance Analysis

### 13.1 Query used for performance testing

```sql
USE LibraryDatabase;
GO

SELECT
    Loans.LoanId,
    Members.Name AS MemberName,
    Books.Title AS BookTitle,
    Loans.LoanDate,
    Loans.ReturnDate
FROM Loans
INNER JOIN Members
    ON Loans.MemberId = Members.MemberId
INNER JOIN Books
    ON Loans.BookId = Books.BookId
WHERE Loans.MemberId = 2;
GO
```

This query retrieves loans for the member whose ID is `2`, along with the related member and book information.

### 13.2 Measure execution time

```sql
SET STATISTICS TIME ON;

SELECT *
FROM Loans
WHERE MemberId = 2;

SET STATISTICS TIME OFF;
GO
```

Results appear in the SSMS **Messages** tab.

- **CPU time:** Processor time used by the query.
- **Elapsed time:** Total time taken to execute the query.

A small database may show `0 ms` CPU time because the operation is very fast or the measurement is rounded.

### 13.3 Measure reads

```sql
SET STATISTICS IO ON;

SELECT *
FROM Loans
WHERE MemberId = 2;

SET STATISTICS IO OFF;
GO
```

- **Logical reads** indicate data pages accessed from memory.
- **Physical reads** indicate pages read from storage.
- **Scan count** gives information about scan operations started.

Logical reads are useful for comparing how much data SQL Server accesses before and after optimization.

### 13.4 Actual Execution Plan

In SSMS:

1. Open the query.
2. Press `Ctrl + M` to enable the Actual Execution Plan.
3. Execute the query.
4. Open the Execution Plan tab.
5. Inspect the operations used by SQL Server.

The plan may contain Index Seek, Index Scan, Table Scan, Nested Loops, or Hash Match. An Index Seek can locate matching entries directly. A scan is not automatically inefficient; SQL Server may choose one when it is cheaper for a small table or when many rows must be returned.

## 14. Indexing and Optimization

### 14.1 What is an index?

An index is a database structure that can help SQL Server find data efficiently. Indexes can improve read performance, but require storage and maintenance when data changes.

### 14.2 Clustered index

A clustered index determines how table data rows are organized at the leaf level of the index. A table can have only one clustered index.

The project documentation reports that `Loans` already has a clustered primary-key index on `LoanId`. This was checked using:

```sql
EXEC sp_helpindex 'Loans';
GO
```

I did not create another clustered index because one already existed. This taught me to inspect existing indexes before adding new ones.

### 14.3 Nonclustered index

A nonclustered index is a separate structure containing indexed key values and references to table rows. `MemberId` was selected as a candidate because the performance query filters loans using this column.

```sql
CREATE NONCLUSTERED INDEX IX_Loans_MemberId
ON Loans(MemberId);
GO
```

To avoid trying to create the same index twice:

```sql
IF NOT EXISTS
(
    SELECT 1
    FROM sys.indexes
    WHERE name = 'IX_Loans_MemberId'
      AND object_id = OBJECT_ID('Loans')
)
BEGIN
    CREATE NONCLUSTERED INDEX IX_Loans_MemberId
    ON Loans(MemberId);
END
ELSE
BEGIN
    PRINT 'IX_Loans_MemberId already exists.';
END;
GO
```

Verify the indexes using:

```sql
EXEC sp_helpindex 'Loans';
GO
```

The index may help SQL Server find matching loans, particularly as the table grows. It does not guarantee that every query will run faster.

### 14.4 Compare performance before and after indexing

Run the same query before and after creating the index:

```sql
SET STATISTICS TIME ON;
SET STATISTICS IO ON;

SELECT
    Loans.LoanId,
    Members.Name AS MemberName,
    Books.Title AS BookTitle,
    Loans.LoanDate,
    Loans.ReturnDate
FROM Loans
INNER JOIN Members
    ON Loans.MemberId = Members.MemberId
INNER JOIN Books
    ON Loans.BookId = Books.BookId
WHERE Loans.MemberId = 2;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
GO
```

Record the real results from the SSMS Messages tab.

| Measurement | Before index | After index |
|---|---|---|
| CPU time | Record actual result | Record actual result |
| Elapsed time | Approximately 7 ms in initial test | Record actual result |
| Logical reads on `Loans` | 2 in initial test | Record actual result |
| Physical reads | Record actual result | Record actual result |

The initial test showed approximately 7 ms elapsed time and 2 logical reads on `Loans`. Exact measurements can vary between executions.

If logical reads decrease, the query may be accessing fewer data pages. If elapsed time decreases, execution may be faster. However, elapsed time alone does not prove the index caused an improvement.

The database contains a small amount of data, so the difference may be minimal. SQL Server may choose a scan because scanning a small table can be cheaper.

**Important:** Do not invent the after-index measurements. Run the test and record the actual results before claiming that performance improved.

### 14.5 Advantages and disadvantages of indexes

**Advantages**
- Can improve searches and filtering.
- Can reduce the amount of data SQL Server needs to examine.
- Can help certain joins and sorting operations.
- May become more useful as the database grows.

**Disadvantages**
- Require additional storage.
- Need maintenance when rows are inserted, updated, or deleted.
- Too many indexes can slow down data modification operations.
- An unsuitable index may provide little or no benefit.

I learned that adding an index to every column is not a good optimization strategy. Indexes should be selected based on query patterns and measurements.

## 15. Testing

The project documentation describes these tests:

| Test | Expected result |
|---|---|
| Display all members | Existing members are displayed |
| Create a member | A new row is inserted |
| Update a member | The selected member's information changes |
| Find member by ID | The matching member is returned |
| Enter an invalid numeric ID | The application displays an input error |
| Use a non-admin role to delete | The service rejects the operation |
| Call `GetMemberById` with a valid ID | The procedure returns the matching member |
| Call `GetMemberById` with ID `0` | SQL Server raises the custom error |
| Attempt DELETE using `LibraryAppUser` in SSMS | SQL Server denies permission |
| Check DELETE permission as `LibraryAppAdmin` | Permission check returns `1` |

Repeat tests if the code or database permissions change. Performance tests should also be repeated using the same query and comparable conditions.

## 16. Challenges and Solutions

### Challenge 1: An index already existed

SQL Server reported that `IX_Loans_MemberId` already existed when the script was run again.

**Solution:** Use an `IF NOT EXISTS` check so the script creates the index only when it is missing.

### Challenge 2: Understanding performance output

The SSMS Messages tab contained output from several SQL statements.

**Solution:** Run the performance query separately before and after indexing to identify the relevant statistics.

### Challenge 3: Interpreting a small performance difference

The database is small, so an index may not produce a noticeable improvement.

**Solution:** Consider logical reads, CPU time, elapsed time, and the execution plan instead of judging performance from a single measurement.

## 17. Reflection

### What did I learn about database programming?

I learned how a C# application communicates with SQL Server using ADO.NET. I practiced CRUD operations, SQL joins, parameterized queries, stored procedures, input validation, exception handling, and database permissions.

### Why is normalization useful?

Normalization helps reduce duplicate data and makes information easier to maintain. Separate tables allow related data to be combined with SQL joins.

### Why are parameterized queries important?

They separate SQL commands from user-supplied values and help prevent SQL injection.

### Why use a stored procedure?

A stored procedure stores SQL logic in SQL Server. It can accept parameters, validate them, retrieve data, and raise errors.

### Why use indexes?

Indexes may make queries faster by helping SQL Server find data more efficiently. Their effect must be measured rather than assumed.

### What would I improve?

I would implement real authentication instead of allowing the user to select an administrator role, connect the application through appropriately restricted database credentials, improve secure configuration and logging, and test performance with a larger and more realistic dataset.

## 18. Conclusion

This project demonstrates a C# application that communicates with SQL Server using ADO.NET. It includes CRUD operations, SQL joins, normalization concepts, parameterized queries, a stored procedure, input validation, exception handling, database permission tests, performance analysis, and indexing.

The most important lesson is that database programming involves more than making queries work. A good solution should also be secure, maintainable, and tested. Performance improvements should be based on measurements and execution plans, and database security should use parameterization, appropriate permissions, and proper authentication.
