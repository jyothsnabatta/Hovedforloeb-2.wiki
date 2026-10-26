# LINQ – Manipulation of Data in C#

## 1. Introduction

LINQ stands for **Language Integrated Query**. It is a C# feature for searching, filtering, sorting, grouping, and transforming data.

LINQ can work with:
- **LINQ to Objects:** collections in memory, such as `List<Product>`.
- **LINQ to XML:** data stored in XML documents.
- **LINQ with Entity Framework Core (EF Core):** data stored in a database.

This Wiki documents four LINQ project areas: LINQ concepts, an electronics shop collection project, an XML project, and an EF Core database project.

## 2. Learning Goals

My goals are to explain Lambda Expressions, Extension Methods, Anonymous Types, Query Operators, Query Expressions, and Expression Trees; query and manipulate collections; use LINQ to XML; use LINQ with EF Core; and understand EF Core performance considerations.

## 3. Important LINQ Concepts

### 3.1 Lambda Expressions

A lambda expression is a short way to write a function. LINQ uses lambdas to describe which items to select.

```csharp
var expensiveProducts = products
    .Where(p => p.Price > 5000);
```

The expression `p => p.Price > 5000` checks each product and keeps products priced above 5000.

### 3.2 Extension Methods

Extension methods add methods to a type without changing the original type. LINQ methods such as `Where()`, `Select()`, and `OrderBy()` are commonly used as extension methods.

My concepts project also calls a custom extension method:

```csharp
var expensiveProducts = products.ExpensiveProducts();
```

The method definition, such as in `ProductExtensions.cs`, must be included in the project for this to compile.

### 3.3 Anonymous Types

An anonymous type lets me select properties without creating a separate class.

```csharp
var productInfo = products.Select(p => new
{
    p.Name,
    p.Category,
    p.Price
});
```

### 3.4 Query Operators

| Method | Purpose |
|---|---|
| `Where()` | Filters items |
| `Select()` | Selects or transforms values |
| `OrderBy()` / `OrderByDescending()` | Sorts items |
| `ThenBy()` | Adds another sorting rule |
| `Distinct()` | Removes duplicate values |
| `Any()` / `All()` | Checks whether any or all items match |
| `Count()` | Counts items |
| `Sum()` / `Average()` | Calculates a sum or average |
| `GroupBy()` | Groups items by a key |
| `Take()` / `Skip()` | Selects a subset of items |
| `First()` / `FirstOrDefault()` | Gets the first item, with different empty-result behaviour |
| `SelectMany()` | Flattens nested collections |

### 3.5 Query Expressions

LINQ can use query-expression syntax:

```csharp
var sortedProducts =
    from p in products
    orderby p.Price descending
    select p;
```

This is similar in purpose to method syntax:

```csharp
var sortedProducts = products.OrderByDescending(p => p.Price);
```

### 3.6 Expression Trees

An expression tree represents an expression as data. It can be inspected or translated by another system.

```csharp
using System.Linq.Expressions;

Expression<Func<Product, bool>> condition =
    p => p.Price > 5000;

var predicate = condition.Compile();
var expensiveProducts = products.Where(predicate);
```

`Compile()` creates a delegate that can run in .NET code. In this example, it is used to filter an in-memory collection.

## 4. LINQ to Objects: Electronics Shop

### 4.1 Overview

The `LinqElektronikButik` console project uses a collection of 12 products. Its menu contains ten exercises covering filtering, selection, sorting, conditions, analysis, grouping, pagination, tags, and a final report.

LINQ to Objects queries data already held in memory.

### 4.2 Filtering with `Where()`

```csharp
var computers = products
    .Where(p => p.Category == "Computer");

var expensiveProducts = products
    .Where(p => p.Price > 5000);

var gamingProducts = products
    .Where(p => p.Name.Contains("Gaming"));
```

These queries find computers, products above a price threshold, and products with “Gaming” in the name.

### 4.3 Selecting and Transforming with `Select()`

```csharp
var productNames = products.Select(p => p.Name);

var productDetails = products.Select(p => new
{
    p.Name,
    p.Category,
    p.Price
});

var descriptions = products.Select(p =>
    $"{p.Name} costs {p.Price}");
```

`Select()` can return one property, an anonymous object, or formatted text.

### 4.4 Sorting

```csharp
var cheapestFirst = products.OrderBy(p => p.Price);

var mostExpensiveFirst = products
    .OrderByDescending(p => p.Price);

var categoryThenPrice = products
    .OrderBy(p => p.Category)
    .ThenBy(p => p.Price);
```

`OrderBy()` sorts ascending, `OrderByDescending()` sorts descending, and `ThenBy()` adds a secondary sort.

### 4.5 Unique Values and Conditions

```csharp
var categories = products
    .Select(p => p.Category)
    .Distinct();

bool hasExpensiveProduct = products.Any(p => p.Price > 10000);

bool allHaveNames = products
    .All(p => !string.IsNullOrWhiteSpace(p.Name));
```

`Distinct()` removes repeated categories. `Any()` is true if at least one item matches; `All()` is true only if every item matches.

### 4.6 Calculations

```csharp
int productCount = products.Count();
decimal totalPrice = products.Sum(p => p.Price);
decimal averagePrice = products.Average(p => p.Price);

var cheapestProduct = products
    .OrderBy(p => p.Price)
    .FirstOrDefault();

var mostExpensiveProduct = products
    .OrderByDescending(p => p.Price)
    .FirstOrDefault();
```

These queries calculate the count, sum, average, cheapest product, and most expensive product. `FirstOrDefault()` can return the default value when the collection is empty, so the result should be checked before use.

### 4.7 Grouping

```csharp
var productsByCategory = products.GroupBy(p => p.Category);

foreach (var group in productsByCategory)
{
    Console.WriteLine(group.Key);
    Console.WriteLine($"Count: {group.Count()}");
    Console.WriteLine($"Average price: {group.Average(p => p.Price)}");
}
```

`GroupBy()` creates a group for each category. Each group can be analysed using methods such as `Count()`, `Average()`, `Min()`, and `Max()`.

### 4.8 Top Products and Pagination

```csharp
var topThreeExpensive = products
    .OrderByDescending(p => p.Price)
    .Take(3);

var fiveCheapest = products
    .OrderBy(p => p.Price)
    .Take(5);
```

Pagination can use `Skip()` and `Take()`:

```csharp
int pageNumber = 2;
int pageSize = 3;

var page = products
    .OrderBy(p => p.Name)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize);
```

The ordering makes page results predictable. Page two skips the first three items and takes the next three.

### 4.9 Nested Collections and Tags

```csharp
var allTags = products.SelectMany(p => p.Tags);

var uniqueTags = allTags.Distinct();

var gamingProductsWithTag = products
    .Where(p => p.Tags.Contains("Gaming"));
```

`SelectMany()` combines nested tag collections into one sequence. This makes it possible to list all tags, find unique tags, and find products with a particular tag.

### 4.10 Final Report

The collection project combines LINQ methods into a report with overall product statistics, category statistics, the most expensive and cheapest products, filtered lists, and tag information.

```csharp
var categoryReport = products
    .GroupBy(p => p.Category)
    .Select(g => new
    {
        Category = g.Key,
        Count = g.Count(),
        AveragePrice = g.Average(p => p.Price),
        MinimumPrice = g.Min(p => p.Price),
        MaximumPrice = g.Max(p => p.Price)
    });
```

This combines grouping and projection to create a summary for each category.

## 5. LINQ to XML

### 5.1 Overview

The `LinqElektronikButikXML` project loads product data from `products.xml` with `XDocument`, reads product values, queries products, and demonstrates creating, updating, and deleting XML elements.

### 5.2 Loading XML

```csharp
using System.Xml.Linq;

XDocument document = XDocument.Load("products.xml");
```

The program reads product elements and extracts values such as name, category, and price. The XML element names and file path must match what the code expects.

### 5.3 Querying and Changing XML Data

After reading XML data into product objects, the project uses LINQ methods such as `Where()` to filter products.

The XML project demonstrates:
- **Create:** add a product element, such as a Gaming Chair.
- **Read:** load the XML document and display products.
- **Update:** find the Gaming Chair and change its price.
- **Delete:** remove the Gaming Chair element.
- **Save:** write changes back to the XML file.

**Testing note:** The current program creates the Gaming Chair, updates its price to 2500, and then deletes it during the same run. Therefore, it will not remain in the file at the end. To inspect the created or updated element, pause before the delete operation or temporarily disable that section.

The file must exist at the expected path, and values such as price must be in a valid format. Invalid numeric text can cause parsing errors.

## 6. LINQ with Entity Framework Core

### 6.1 Overview

The `LinqElektronikButikEF` project uses `StoreDbContext` and Entity Framework Core (EF Core) to query and change products in a database. EF Core can translate many LINQ queries into SQL. Unlike LINQ to Objects, the database can perform filtering and sorting before results are loaded into the application.

### 6.2 Querying Products

```csharp
var expensiveProducts = dbContext.Products
    .Where(p => p.Price > 5000)
    .OrderByDescending(p => p.Price)
    .ToList();
```

`Where()` filters the query, `OrderByDescending()` sorts it, and `ToList()` executes the query and loads the results.

### 6.3 CRUD

CRUD means Create, Read, Update, and Delete. The EF Core project demonstrates adding a product, reading products, updating a product price, deleting a product, and checking the result.

A general create pattern is:

```csharp
var product = new Product
{
    Name = "Example Product",
    Category = "Accessories",
    Price = 1000
};

dbContext.Products.Add(product);
dbContext.SaveChanges();
```

This is an illustrative pattern; the actual properties must match the project's `Product` entity. EF Core changes are commonly saved with `SaveChanges()` or `SaveChangesAsync()`.

### 6.4 Grouping Sales Data

The project sets sales quantities and groups products by category to calculate total units sold.

```csharp
var salesByCategory = dbContext.Products
    .GroupBy(p => p.Category)
    .Select(g => new
    {
        Category = g.Key,
        TotalUnitsSold = g.Sum(p => p.UnitsSold)
    })
    .ToList();
```

This assumes the entity has a `UnitsSold` property and that it is mapped in the database model.

### 6.5 Product Specifications

The EF Core project also works with specifications such as brand, processor, RAM, storage, resolution, screen size, and refresh rate. It demonstrates querying products by a specification, such as finding Lenovo products. Whether these values persist correctly depends on the entity and EF Core mapping configuration.

## 7. EF Core Performance

A query that works well with a small dataset may become slow with many database records. Query design can affect how much data is transferred and how much work is done by the database.

### 7.1 Filter Before Loading Results

```csharp
var computers = dbContext.Products
    .Where(p => p.Category == "Computer")
    .ToList();
```

Filtering before `ToList()` allows the database to return only matching rows, rather than loading all rows and filtering them in application memory.

### 7.2 Select Only Needed Properties

```csharp
var productSummaries = dbContext.Products
    .Select(p => new
    {
        p.Name,
        p.Price
    })
    .ToList();
```

Projection can reduce the amount of data transferred when the application only needs a few properties.

### 7.3 Use `AsNoTracking()` for Read-Only Queries

```csharp
var productsForDisplay = dbContext.Products
    .AsNoTracking()
    .ToList();
```

`AsNoTracking()` can reduce change-tracking overhead for read-only queries. Normal tracking is useful when I plan to modify entities and save changes.

### 7.4 Avoid Unnecessary Queries

I should avoid repeating the same database query unnecessarily and avoid loading every record when only a small page is needed. Pagination can help with large result sets.

### 7.5 Measure Performance

I should not claim that one query is faster without testing. I can compare execution time under the same conditions, inspect SQL generated by EF Core, examine database query plans, and test with larger datasets. Database indexes may help frequently filtered or joined columns, but they also use storage and can add overhead to writes. The best choice depends on the workload.

### 7.6 Choosing the Right Approach

| Approach | Suitable use |
|---|---|
| LINQ to Objects | Data already loaded into memory, such as a list |
| LINQ to XML | Data stored in an XML document |
| LINQ with EF Core | Data stored in a relational database |

The data source and application requirements should guide the choice. The syntax can look similar, but query execution differs between these approaches.

## 8. Testing Checklist

Before presenting the projects, I should:
- Build and run each project and capture screenshots or console output.
- Make sure `ProductExtensions.cs` and the `Product` class are included in the concepts project.
- Check that `products.xml` exists at the expected path and uses the expected element names and value formats.
- Confirm EF Core's database provider, connection string, entity mappings, and database setup.
- Check whether test data is added every time the EF Core project runs and whether cleanup works.
- Verify that product specifications are saved and read correctly.
- Be ready to explain what each LINQ method does and why I used it.

## 9. Reflection

### LINQ Concepts
I learned that LINQ supports method syntax and query-expression syntax. Lambda expressions describe conditions, anonymous types let me select properties, and expression trees represent expressions as data. Compiling an expression tree creates a delegate that can run in .NET code.

### LINQ to Objects
The electronics shop exercises helped me practise filtering, selecting, sorting, removing duplicates, checking conditions, calculating statistics, grouping, pagination, and querying nested tags. Combining LINQ methods makes it possible to create a report without writing every operation manually with loops.

### LINQ to XML
The XML project helped me learn how to load XML data, query it, and create, update, and delete elements. I also need to check file paths, element names, and data formats.

### Entity Framework Core
The EF Core project helped me connect LINQ with database queries and CRUD operations. I practised grouping sales data and querying product specifications. I learned that EF Core may translate LINQ queries into SQL, so query design affects how much data is retrieved.

### What I Need to Improve
I need to keep testing the applications, check that changes are saved correctly, and practise explaining my code in my own words. I also need to measure EF Core query performance before drawing conclusions about speed. Before presenting, I will run each project, capture evidence of the results, and review the parts I find difficult.

## 10. Conclusion

LINQ provides a consistent way to query data in C#. Across my four project areas, I explored LINQ concepts, queried an in-memory collection, worked with XML data, and used EF Core with a database. The projects demonstrate filtering, sorting, grouping, analysis, and data manipulation. Understanding the data source and how a query is executed helps me choose the right approach and consider performance.
