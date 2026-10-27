# Library Management Application

## 1. Introduction

GUI stands for **Graphical User Interface**. It allows users to interact with an application through visual elements such as buttons, menus, tables, forms, and dialog boxes instead of entering commands in a terminal.

For this topic, I use my **LibraryGUI** project. It is a web application built with Blazor and C#. The application displays library data and provides a user interface for working with books, authors, members, and loans.

This Wiki explains the main parts of the interface, how users interact with it, and how the GUI connects to the application's database.

## 2. Learning Goals

My goals for this topic are to:
- Understand the purpose of a graphical user interface.
- Explain how Blazor components build a web interface.
- Use buttons, dropdowns, forms, tables, and modal dialogs.
- Handle user actions and update the interface.
- Understand how the GUI communicates with application data.
- Make the interface easier to understand and use.
- Test the interface and reflect on what I have learned.

## 3. Technologies Used

| Technology | Purpose in this project |
|---|---|
| C# | Application logic and event handlers |
| Blazor | Builds interactive web UI components using Razor |
| Razor (`.razor`) files | Combine HTML-like markup with C# |
| Entity Framework Core | Connects the application to database entities |
| SQL Server / LocalDB | Stores library data |
| CSS | Controls layout, colours, spacing, and appearance |
| Bootstrap CSS | Provides common styling and layout utilities |

The project targets .NET 8. Its `Program.cs` configures Razor components with Interactive Server rendering and registers the database context and services.

## 4. Main Application Layout

The layout is defined in `Components/Layout/MainLayout.razor`. It creates a sidebar and a main content area.

The layout includes:
- **LibraryGUI branding** in the sidebar.
- **Home and About navigation links**.
- A toolbar that displays the application title.
- A language selector in the toolbar.
- A main content area where the current page is displayed.

The layout uses CSS Grid to create a sidebar and a larger content section. CSS also sets the colours, spacing, navigation link styles, and toolbar appearance.

The main layout is shared, so common navigation and the toolbar do not need to be written again on every page.

## 5. The Home Page

The main interface is in `Components/Pages/Home.razor`. It is the main page for viewing and managing library data.

### 5.1 Choosing a Database Table

The user can choose which table to display:
- Books
- Authors
- Members
- Loans

The selected table controls which data and columns appear in the table display. The selection is connected to the C# variable `selectedTable` using Blazor's `@bind` syntax.

### 5.2 Displaying Data in Tables

The `TableDisplay.razor` component displays the selected data in a table. Each table has columns appropriate to its data.

Examples:
- Books show the ID, title, author, and actions.
- Authors show the ID, name, and actions.
- Members show the ID, name, email, and actions.
- Loans show IDs, loan date, return date, and actions.

The component receives data and event callbacks through parameters. This allows the table display to be reused for different types of library data.

### 5.3 Add, Edit, and Delete Actions

The Home page provides an **Add** button and edit/delete buttons in the table rows.

- **Add:** opens a dialog with fields for the selected data type.
- **Edit:** opens a dialog for the selected record.
- **Delete:** opens a confirmation dialog before removing a record.
- **Save:** submits the form data to the page's save logic.
- **Cancel or close:** closes the dialog without continuing the current action.

The form fields depend on the selected table. For example, a book form has a title and author selector; a member form has name and email fields; and a loan form has book, member, loan date, and return date fields.

These actions make the GUI more convenient than editing database records directly.

## 6. Rendering, Partial Rendering, Render Tree, and DOM

### 6.1 Rendering

Rendering is the process of turning the application's current state into a visible user interface. For example, when the user selects `Books` from the table dropdown, the selected table state changes and Blazor renders the relevant component.

The process is:

1. The user performs an action.
2. The component state changes or an event callback runs.
3. Blazor evaluates the component's output.
4. The browser display updates to reflect the new state.

Rendering does not necessarily mean that the whole page is downloaded and rebuilt from scratch.

### 6.2 Partial Rendering

Partial rendering means updating the part of the user interface that needs to change instead of manually reloading the entire page.

In this project, the selected table can change while the shared layout remains in place. For example, selecting `Members` instead of `Books` changes the table content while the sidebar and toolbar remain visible.

Blazor has built-in component rendering. When component state changes or an event handler completes, Blazor determines what UI output has changed and sends the necessary updates to the browser.

### 6.3 Render Tree

The render tree is Blazor's representation of a component's rendered output. Blazor compares the previous and current rendered output to determine what changes are needed.

For example, changing the selected table can cause the table component's output to change from the Books columns and rows to the Members columns and rows.

### 6.4 DOM

DOM stands for **Document Object Model**. It is the browser's object representation of the HTML document.

Blazor calculates the required UI changes and applies updates to the browser DOM. The browser then displays the updated content.

**User action → Component state changes → Blazor renders and compares output → Browser DOM updates → User sees the change**

### 6.5 Partial View and Blazor Component

In MVC or Razor Pages, a partial view is a reusable piece of page markup. In this Blazor project, `TableDisplay.razor` serves a similar purpose by separating the table display from the parent Home page.

It is technically a Blazor component, not an MVC partial view. It can receive parameters and callbacks from its parent, which makes the UI easier to reuse and maintain.

### 6.6 How to Demonstrate Partial Rendering

To demonstrate this in the running application:

1. Open the Home page and select Books.
2. Select Members from the dropdown.
3. Show that the table content changes while the shared layout remains visible.
4. Explain that Blazor renders the affected component and applies the required DOM updates.

I should only claim that the page updates without a full reload after verifying this behaviour in the running application.

## 7. Language Selection and Application State

The toolbar contains a language selector with a flag image. The user can choose English or Danish.

`LanguageSelector.razor` calls the shared `LanguageState` service when the selection changes. The layout uses the selected language to display the title as either **Library System** or **Bibliotek System**.

The intended behaviour is that changing the language updates the title without clearing the selected table. Choosing another table should also preserve the selected language.

### Important distinction: State and Session

In the current project, `LanguageState` is registered as a singleton service. This is shared application state; it is not automatically the same as ASP.NET Core session storage.

ASP.NET Core Session normally stores values through session middleware and a session cookie. The `Program.cs` configuration reviewed for this project does not register session services or call `UseSession()`. Therefore, this implementation should not be described as ASP.NET Core Session unless session middleware and storage are added.

The accurate description for the current project is that the selected language is stored in the shared `LanguageState` service and used to update the title. Verify the behaviour across page navigation and separate users, because a singleton can share state across users in a server application unless designed for the intended scope.

The assignment asks for the language to be remembered when a different table is selected. This should be tested explicitly.

## 8. Reusable Components

A component is a separate part of the user interface that can be reused in different places.

### 6.1 `TableDisplay.razor`

This component displays Books, Authors, Members, or Loans. It receives the selected table name, lists of records, and callbacks for editing and deleting.

Example of an event callback from a table row:

```razor
<button @onclick="() => OnEdit.InvokeAsync(book.Id)">
    Edit
</button>
```

When the user clicks the button, the component calls the edit callback with the book ID. The parent page can then open the appropriate edit dialog.

### 6.2 `ModalDialog.razor`

This component displays a dialog when `IsVisible` is true. It accepts a title and `ChildContent`, which allows the parent page to place different forms or messages inside the same dialog component.

```razor
<ModalDialog IsVisible="@showEditDialog"
             Title="@GetDialogTitle()"
             OnClose="CloseEditDialog">
    <!-- The selected form is displayed here -->
</ModalDialog>
```

The close button calls the `Close` method, which invokes the `OnClose` callback. Reusing one dialog component avoids repeating the same dialog structure for each form.

## 9. Interactive User Actions in Blazor

Blazor allows C# methods to respond to UI events.

### 7.1 Button Clicks

The `@onclick` directive connects a button to a method. For example, the Add button opens a dialog, while Edit and Delete buttons pass the selected record ID to a callback.

### 7.2 Data Binding

The `@bind` directive connects a UI control to a C# property or field.

```razor
<input class="form-control" @bind="memberName" />
```

When the user changes the input, the bound value is updated. The application can then use that value when saving the form.

### 7.3 Conditional UI

Razor supports `@if` and `else if` statements. The Home page uses conditional logic to show the correct fields for the selected table. `ModalDialog.razor` also uses a condition to decide whether the dialog should be visible.

These features let the interface respond to the current selection and application state.

## 10. Database Connection and Data Models

The GUI uses Entity Framework Core to work with library data.

### 8.1 Database Context

`Data/LibraryDbContext.cs` defines the database sets:
- `Books`
- `Authors`
- `Members`
- `Loans`

The context also configures sample authors, books, members, and loans through model seeding. This provides example records for the application.

The database connection is configured in `appsettings.json` using the `LibraryConnection` connection string, and `Program.cs` registers `LibraryDbContext` with SQL Server.

### 8.2 Data Models

The models describe the main library entities:

- **Book:** has an ID, title, author ID, and optional author navigation property.
- **Author:** has an ID, name, and collection of books.
- **Member:** has an ID, name, email, and collection of loans.
- **Loan:** has an ID, book ID, member ID, loan date, optional return date, and navigation properties for its book and member.

These models connect the GUI to the structure of the library data. The GUI can display related information, such as a book's author.

### 8.3 Saving Changes

The Home page injects `LibraryDbContext` and uses its data when displaying and managing library records. The page's save and delete logic performs the relevant database operations.

The GUI is therefore the user-facing part of the application, while Entity Framework Core handles communication between C# objects and the database.

## 11. Database Monitor

The `DatabaseMonitor.razor` component displays the number of rows in the Authors, Books, Members, and Loans tables.

The `DatabaseMonitorService` runs as a background service. It creates a dependency-injection scope when it needs a database context, counts the rows in the tables, and checks whether the counts have changed. It checks every two seconds and raises a `DataChanged` event when it detects a change.

The UI component listens for that event, retrieves updated table information, and asks Blazor to refresh the display.

This demonstrates how a GUI can show changing information without requiring the user to manually refresh the page. In the current implementation, the monitor detects changes in table row counts and table names; it does not detect every possible change to a record if the row counts remain the same.

## 12. Styling and Visual Design

The application uses CSS in its layout and component stylesheet files. The main layout defines the sidebar, toolbar, navigation links, and content spacing. Other CSS files provide additional page and application styling.

Visual design matters because users should be able to understand where they are, which data they are viewing, and what actions they can take.

Examples from this project include:
- A clear sidebar for navigation.
- A toolbar showing the application title.
- Tables with headings and action buttons.
- Forms grouped inside modal dialogs.
- Separate styles for edit, delete, save, and cancel actions.
- A language selector in the toolbar.

## 13. Testing the GUI

Before presenting the project, I should test the following:

- The application starts and the Home page loads.
- The table selector switches between Books, Authors, Members, and Loans.
- The correct columns appear for each selected table.
- Add opens the correct form for each table.
- Edit loads the correct record and saves changes.
- Delete displays its confirmation dialog and handles the chosen action.
- Cancel and close buttons close the dialogs as expected.
- The language selector changes the selected language and toolbar title.
- The database monitor displays table row counts and updates when those counts change.
- The layout and controls remain readable at different browser sizes.
- Invalid or missing form values are handled appropriately.
- The database connection and initial sample data work in the environment used for the presentation.

I should only mark a test as successful after I have actually tried it.

## 14. Reflection

### What I Learned

Through the LibraryGUI project, I learned how a web interface can be built from reusable Blazor components. The Home page combines a table selector, a data table, forms, and modal dialogs. Event handlers connect buttons to C# methods, while data binding connects form fields and dropdowns to application state.

I also learned how the GUI connects to Entity Framework Core and the library database. The database monitor demonstrates how a background service can notify a component when table row counts change.

### Challenges and Improvements

One important part of GUI development is keeping the interface and application data in sync. Reusable components help reduce repeated markup, but their parameters and callbacks must be connected correctly.

I should continue testing add, edit, and delete operations for each table, verify form validation, and check how the layout behaves on smaller screens. I should also verify which labels change when Danish is selected, because the current language state changes the toolbar title but does not automatically translate all page text.

Before presenting, I will run the application, capture screenshots of the main features, and practise explaining how the components communicate.

## 15. Conclusion

The LibraryGUI project demonstrates how a graphical user interface can make library data easier to view and manage. Blazor components create the pages, tables, forms, buttons, and dialogs. C# event handlers respond to user actions, while Entity Framework Core connects the application to the database.

The reusable table and dialog components help organise the code, the language selector demonstrates shared state, and the database monitor demonstrates updating the interface when table row counts change. Testing usability, data operations, and error handling is an important part of completing the GUI topic.