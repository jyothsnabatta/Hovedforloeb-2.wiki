# Library File Manager

## 1. Introduction

This documentation explains client-side programming through the **Library File Manager** in the `LibraryGUI_ClientSide` project.

The file manager lets a user:
- View available files
- Upload a file
- Download a file
- Delete a file
- Refresh the file list

The client-side interface is built with **HTML, CSS, JavaScript, jQuery, and AJAX**. The ASP.NET Core application provides the API that performs file operations on the server.

## 2. Client-Side and Server-Side Programming

**Client-side programming** runs in the user's browser. It controls the page layout, responds to user actions, checks user input, and updates the interface.

**Server-side programming** runs on the server. In this project, the ASP.NET Core `FilesController` receives API requests and reads, saves, downloads, or deletes files.

Example flow when uploading a file:

1. The user chooses a file in the browser.
2. JavaScript checks the file size and extension.
3. JavaScript sends the file to the API with an HTTP `POST` request.
4. The server checks the file again and saves it in the `Uploads` folder.
5. The browser shows the response and reloads the file list.

Client-side checks improve usability, but they are not security boundaries. The server must validate uploaded files too. This project performs checks on both client and server.

## 3. Project Files

| File | Purpose |
|---|---|
| `wwwroot/client/index.html` | Defines the file manager page and its controls |
| `wwwroot/client/style.css` | Styles the page, buttons, and file list |
| `wwwroot/client/script.js` | Implements file loading, upload, download, delete, and event handling |
| `Controllers/FilesController.cs` | Provides the API endpoints used by the browser |
| `Program.cs` | Registers controllers and maps the API routes |

The HTML references `style.css` and loads `script.js` with the `defer` attribute. The script also loads jQuery from the application's local URL.

## 4. HTML: Page Structure

The HTML contains:
- A heading, “Library File Manager”
- A file input with ID `fileInput`
- An Upload button with ID `uploadButton`
- A message paragraph with ID `uploadMessage`
- A Refresh Files button with ID `refreshButton`
- An unordered list with ID `fileList`

Example:

```html
<input type="file" id="fileInput">
<button id="uploadButton">Upload</button>
<p id="uploadMessage"></p>

<button id="refreshButton">Refresh Files</button>
<ul id="fileList"></ul>
```

The IDs give JavaScript and jQuery a way to find the elements and respond to user actions.

## 5. CSS: Styling the Interface

`style.css` controls how the page looks. For example, it:
- Uses Arial as the font
- Adds a light background to the page
- Centres the main container
- Styles upload and refresh buttons in blue
- Styles download buttons in blue and delete buttons in red
- Adds spacing and a background to each file-list item

HTML defines the structure; CSS controls the presentation. Keeping them separate makes the page easier to maintain.

## 6. JavaScript and jQuery

JavaScript provides the behaviour of the file manager. jQuery is used to select elements, attach event handlers, and make AJAX requests.

For example:

```javascript
$("#refreshButton").on("click", function () {
    loadFiles();
});
```

`$("#refreshButton")` selects the refresh button. `.on("click", ...)` registers a click handler. When the user clicks the button, `loadFiles()` is called.

The script uses `$(function () { ... })` to register its setup code after the document is ready.

## 7. Loading and Displaying Files

The `loadFiles()` function sends a `GET` request to the API:

```javascript
$.ajax({
    url: apiBaseUrl,
    type: "GET",
    success: function (files) {
        $("#fileList").empty();
        // Build and display list items
    },
    error: function (xhr) {
        $("#fileList").empty();
        $("#fileList").append(
            $("<li>").text("Could not load files. Error: " + xhr.status)
        );
    }
});
```

When the request succeeds, the script clears the current list and creates a list item for each returned file. Each item contains the file name, a Download button, and a Delete button.

The code uses `.text(file)` for the file name rather than treating the file name as HTML. This is a safer way to display text supplied by the API.

If there are no files, the page displays “No files available.” If the request fails, it displays an error message.

## 8. AJAX and API Communication

AJAX allows the browser to communicate with the server without navigating away from the page for each operation.

The client defines this API base URL in `script.js`:

```javascript
var apiBaseUrl = "https://localhost:7167/api/Files";
```

The URL is configured for the developer's local environment. It may need to be changed when the application runs on another port or host.

The API endpoints in `FilesController` are:

| HTTP method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/Files` | Return the list of files |
| `POST` | `/api/Files` | Upload a file |
| `GET` | `/api/Files/download/{fileName}` | Download a file |
| `DELETE` | `/api/Files/{fileName}` | Delete a file |

The API returns data or a status code. The JavaScript success and error callbacks decide what the user sees.

## 9. Uploading Files and Validation

The `uploadFile()` function:
1. Gets the selected file from `fileInput`.
2. Checks whether a file was selected.
3. Checks whether the file is larger than 10 MB.
4. Checks whether the extension is one of `.txt`, `.pdf`, `.docx`, `.csv`, `.json`, or `.xml`.
5. Adds the file to a `FormData` object.
6. Sends it to the API with a `POST` request.
7. Displays the result and reloads the list after a successful upload.

Example client-side checks:

```javascript
if (!file) {
    $("#uploadMessage").text("Please choose a file first.");
    return;
}

if (file.size > maxFileSize) {
    $("#uploadMessage").text(
        "The file is too large. Maximum size is 10 MB."
    );
    return;
}
```

The upload request sets `processData: false` and `contentType: false`, allowing the browser and jQuery to send the `FormData` correctly.

The server repeats the size and extension checks in `FilesController.Upload`. The server also uses `Path.GetFileName()` before creating the destination path. Server-side checks matter because a user can bypass browser-side JavaScript.

## 10. Downloading Files

The `downloadFile(fileName)` function sends a `GET` request to the download endpoint. It asks AJAX to receive the response as a binary `Blob`.

The script then:
1. Creates a `Blob` from the returned data.
2. Creates a temporary browser URL with `URL.createObjectURL()`.
3. Creates a temporary `<a>` element with the file name as its download name.
4. Clicks the link to start the download.
5. Removes the link and releases the temporary URL.

If the request fails, the script displays an alert and writes details to the browser console.

## 11. Deleting Files

The `deleteFile(fileName)` function first asks the user to confirm the deletion.

If the user cancels, the function stops. If the user confirms, JavaScript sends a `DELETE` request to the API. When deletion succeeds, the file list is reloaded.

This gives the user a chance to cancel an accidental click. The server also checks whether the file exists before deleting it.

## 12. Events and Event Delegation

The script attaches click handlers to the Upload and Refresh buttons.

Download and Delete buttons are created dynamically when `loadFiles()` builds the list. Therefore, their handlers use **event delegation**:

```javascript
$("#fileList").on("click", ".download-button", function () {
    var fileName = $(this).attr("data-file");
    downloadFile(fileName);
});
```

The handler is attached to the existing `fileList` element. When a click bubbles up from a matching `.download-button`, the handler reads the file name from its `data-file` attribute.

This works for buttons added to the list after the initial page load. A handler attached directly to a button before that button exists would not automatically cover future buttons.

## 13. DOM Manipulation and Partial Updates

The **Document Object Model (DOM)** is the browser's tree-like representation of the HTML page. JavaScript can use the DOM to read, create, update, and remove page elements.

In this project, jQuery manipulates the DOM with methods such as:
- `.empty()` — clears the file list
- `.append()` — adds list items and buttons
- `.text()` — sets text content
- `.val("")` — clears the file input after a successful upload

After upload or deletion, the script calls `loadFiles()` to update the file list. It does not explicitly navigate to another page or reload the whole document. This is a partial interface update: the list is refreshed while the surrounding page remains in place.

This is different from Blazor's rendering model elsewhere in the project. The standalone file manager updates DOM elements directly through JavaScript and jQuery.

## 14. Error Handling and User Feedback

The file manager gives feedback for common outcomes:
- No file selected
- File too large
- File extension not allowed
- Upload succeeded or failed
- File list could not be loaded
- Download or deletion failed
- User cancelled a deletion

Showing understandable messages helps users know what happened. HTTP status codes and response text can also help during debugging. In a production application, error messages should be useful without exposing sensitive server details.

## 15. Security and Limitations

The current code demonstrates several useful practices:
- It limits file size to 10 MB on both client and server.
- It restricts file extensions on both client and server.
- It uses `Path.GetFileName()` on the server to avoid using a supplied path as a destination path.
- It checks whether a file exists before downloading or deleting it.
- It displays file names as text in the list.

Further improvements to consider:
- Do not rely on the file extension alone to identify safe file content; validate content where appropriate.
- Consider how duplicate file names should be handled. The current upload uses `FileMode.Create`, which can overwrite an existing file with the same name.
- Apply appropriate authentication and authorization if only certain users should manage files.
- Review cross-origin settings for deployment. `Program.cs` currently defines a permissive CORS policy; production systems should allow only trusted origins when cross-origin access is needed.
- Use the correct deployment API URL rather than assuming the local development port.
- Verify download and delete access rules before deploying the application.

## 16. Testing Checklist

Use this checklist to test the application and record the actual results.

- [ ] Open the file manager and check that the existing files are displayed.
- [ ] Click Refresh Files and confirm the list updates.
- [ ] Try uploading without selecting a file.
- [ ] Try uploading a file larger than 10 MB.
- [ ] Try uploading a file with an unsupported extension.
- [ ] Upload an allowed file and confirm it appears in the list.
- [ ] Download a file and check that the downloaded file opens correctly.
- [ ] Click Delete and cancel; confirm the file remains.
- [ ] Delete a test file and confirm it disappears from the list.
- [ ] Stop or misconfigure the API and observe the error message.
- [ ] Check that the page does not navigate away during normal AJAX operations.

Record what actually happened rather than marking tests as passed before running them.

## 17. Reflection

The project demonstrates how client-side code improves the user experience by responding to events, checking input early, communicating with an API, and updating the DOM without a full page navigation.

HTML provides the controls, CSS styles them, JavaScript defines the logic, jQuery simplifies element selection and event handling, and AJAX sends requests to the server. The server remains responsible for file operations and validation that must not be trusted to the browser.

One important learning point is that client-side validation is for usability, not security. A reliable application checks important rules again on the server.

### Questions to reflect on

1. What is the difference between client-side and server-side programming?
2. Why does the file manager use AJAX?
3. What is the DOM, and where does the project update it?
4. Why is event delegation useful for the Download and Delete buttons?
5. Why does the server validate the file even though JavaScript already checks it?
6. What happens when an API request fails?
7. What would you improve before deploying the file manager?

## 18. Summary

The Library File Manager is a practical example of client-side programming. It uses HTML, CSS, JavaScript, jQuery, DOM manipulation, events, AJAX, and browser file APIs to provide interactive file management. It communicates with an ASP.NET Core API, which performs the actual file operations and repeats important validation on the server.
