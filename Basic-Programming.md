## 1. Introduction

Basic programming is the foundation of software development. It includes variables, data types, conditions, loops, methods, collections, and debugging.

For my examples, I use a simple **Library Management System** written in C#.

## 2. Variables and Data Types

A variable stores a value that a program can use.

```csharp
string bookTitle = "The Hobbit";
int publicationYear = 1937;
bool isAvailable = true;
double price = 149.50;
```

- `string` stores text.
- `int` stores whole numbers.
- `bool` stores `true` or `false`.
- `double` stores numbers with decimal values.

Choosing the correct data type helps the program store and process information correctly.

## 3. Value Types and Reference Types

Value types store their values directly. Examples include `int`, `double`, and `bool`.

Reference types store references to objects. Examples include arrays, lists, and objects created from classes. In C#, `string` is also a reference type, although strings are immutable.

```csharp
int numberOfBooks = 10;
List<string> books = new List<string>();
```

Here, `numberOfBooks` is a value-type variable, while `books` is a reference-type variable.

## 4. Conditions

Conditions allow a program to make decisions.

```csharp
if (isAvailable)
{
    Console.WriteLine("The book is available.");
}
else
{
    Console.WriteLine("The book is currently borrowed.");
}
```

The program checks whether the book is available and displays the appropriate message.

## 5. Loops

Loops repeat code. A `foreach` loop is useful for processing each item in a collection.

```csharp
List<string> books = new List<string>
{
    "The Hobbit",
    "Harry Potter",
    "The Lord of the Rings"
};

foreach (string book in books)
{
    Console.WriteLine(book);
}
```

The loop goes through each book in the list and prints its title.

## 6. Methods

A method is a reusable block of code that performs a task.

```csharp
static void DisplayBook(string title)
{
    Console.WriteLine($"Book title: {title}");
}
```

The method accepts a book title as a parameter and displays it.

I can call the method like this:

```csharp
DisplayBook("The Hobbit");
```

Methods help organize code and reduce repetition.

## 7. Arrays and Lists

An array stores a fixed number of elements of the same type.

```csharp
string[] bookCategories =
{
    "Fantasy",
    "History",
    "Science"
};
```

A list can grow or shrink as items are added or removed.

```csharp
List<string> books = new List<string>();

books.Add("The Hobbit");
books.Add("Harry Potter");
books.Remove("The Hobbit");
```

Lists are useful when the number of books changes while the program runs.

## 8. Debugging

Debugging is the process of finding and fixing errors in a program.

Common debugging techniques include:

- Setting breakpoints.
- Stepping through code line by line.
- Inspecting variable values.
- Reading error messages.
- Testing different inputs.

In Visual Studio, the debugger helps me understand what happens while the program runs and identify where errors occur.

## 9. Reflection

I have learned that basic programming concepts help me organize instructions, store information, make decisions, and repeat tasks.

I understand how variables and data types store information, how conditions make decisions, how loops process collections, and how methods help reuse code.

I want to practise debugging more and become better at choosing the right data types and collections for different problems.

## 10. Conclusion

Basic programming provides the foundation for more advanced topics such as object-oriented programming, LINQ, database programming, and GUI development. Understanding these concepts helps me write code that is easier to read, test, and maintain.
