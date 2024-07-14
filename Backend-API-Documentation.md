
# Backend API Documentation

## Overview

The backend is built with FastAPI and provides various endpoints to manage books, tags, bookmarks, and more. It also serves EPUB files and allows interaction with the book metadata stored in JSON files.

## API Endpoints

### Book Management

#### Delete a Book

- **Endpoint**: `/delBook`
- **Method**: `GET`
- **Parameters**: `id` (string)
- **Description**: Deletes a book by its ID.

```http
GET /delBook?id=book_id
```

#### Get Bookmarks

- **Endpoint**: `/getBookMarks`
- **Method**: `GET`
- **Parameters**: `id` (string)
- **Description**: Retrieves bookmarks for a specific book by its ID.

```http
GET /getBookMarks?id=book_id
```

#### Add Bookmark

- **Endpoint**: `/addBookMark`
- **Method**: `POST`
- **Body**: JSON containing `id`, `name`, and `cfiValue`
- **Description**: Adds a new bookmark to a book.

```http
POST /addBookMark
Content-Type: application/json

{
  "id": "book_id",
  "name": "bookmark_name",
  "cfiValue": "cfi_value"
}
```

#### Delete Bookmark

- **Endpoint**: `/delBookMark`
- **Method**: `POST`
- **Body**: JSON containing `id` and `mark`
- **Description**: Deletes a bookmark from a book.

```http
POST /delBookMark
Content-Type: application/json

{
  "id": "book_id",
  "mark": "bookmark_name"
}
```

#### Get Book by ID

- **Endpoint**: `/getBook`
- **Method**: `GET`
- **Parameters**: `id` (string)
- **Description**: Retrieves the details of a book by its ID.

```http
GET /getBook?id=book_id
```

### Tag Management

#### Add a Tag

- **Endpoint**: `/addTag`
- **Method**: `GET`
- **Parameters**: `tagName` (string)
- **Description**: Adds a new tag to the global tag list.

```http
GET /addTag?tagName=tag_name
```

#### Delete a Tag

- **Endpoint**: `/delTag`
- **Method**: `GET`
- **Parameters**: `tagName` (string)
- **Description**: Deletes a tag from the global tag list.

```http
GET /delTag?tagName=tag_name
```

#### Add a Tag to a Book

- **Endpoint**: `/addBookTag`
- **Method**: `POST`
- **Body**: JSON containing `id` and `Tag`
- **Description**: Adds a tag to a specific book.

```http
POST /addBookTag
Content-Type: application/json

{
  "id": "book_id",
  "Tag": "tag_name"
}
```

#### Delete a Tag from a Book

- **Endpoint**: `/delBookTag`
- **Method**: `POST`
- **Body**: JSON containing `id` and `Tag`
- **Description**: Deletes a tag from a specific book.

```http
POST /delBookTag
Content-Type: application/json

{
  "id": "book_id",
  "Tag": "tag_name"
}
```

### File Serving

#### Serve EPUB Files

- **Endpoint**: `/epubBooks/{filename}`
- **Method**: `GET`
- **Parameters**: `filename` (string)
- **Description**: Serves an EPUB file.

```http
GET /epubBooks/filename.epub
```

### Miscellaneous

#### Read a Book

- **Endpoint**: `/Read`
- **Method**: `GET`
- **Parameters**: `id` (string)
- **Description**: Returns the URL to read a book by its ID.

```http
GET /Read?id=book_id
```

#### Get Cover Image

- **Endpoint**: `/getCover`
- **Method**: `GET`
- **Parameters**: `id` (string)
- **Description**: Retrieves the cover image of a book by its ID.

```http
GET /getCover?id=book_id
```

#### Get All Tags

- **Endpoint**: `/getTags`
- **Method**: `GET`
- **Description**: Retrieves all global tags.

```http
GET /getTags
```

#### Get Book Tags

- **Endpoint**: `/getBookTags`
- **Method**: `GET`
- **Parameters**: `id` (string)
- **Description**: Retrieves all tags for a specific book by its ID.

```http
GET /getBookTags?id=book_id
```

#### Home

- **Endpoint**: `/home`
- **Method**: `GET`
- **Parameters**: `tag` (optional, string)
- **Description**: Retrieves all books, optionally filtered by a tag.

```http
GET /home?tag=tag_name
```

#### Add Folder

- **Endpoint**: `/addFolder`
- **Method**: `GET`
- **Parameters**: `path` (string)
- **Description**: Adds a new folder to the library.

```http
GET /addFolder?path=folder_path
```

#### Add Book

- **Endpoint**: `/addBook`
- **Method**: `GET`
- **Parameters**: `path` (string)
- **Description**: Adds a new book to the library.

```http
GET /addBook?path=file_path
```

#### Hello World

- **Endpoint**: `/`
- **Method**: `GET`
- **Description**: Returns a simple hello world message.

```http
GET /
```

## Middleware

The application uses CORS middleware to allow requests from all origins. You can adjust this configuration based on your requirements.

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Adjust this based on your actual requirements
    allow_credentials=True,
    allow_methods=["GET", "POST"],
    allow_headers=["*"],
)
```

## Helper Functions

### Safe Path

Ensures that file paths are safe and within the allowed directories.

```python
def safe_path(directory, filename):
    safe_path = os.path.abspath(os.path.join(directory, filename))
    if not safe_path.startswith(os.path.abspath(directory)):
        raise HTTPException(status_code=404, detail="File not found")
    return safe_path
```

### Initialization

Initializes the application by setting up necessary directories and configurations.

```python
intalise()
```

## Request-Response Flow Diagram

```mermaid
graph TD;
    A[Client] -->|Request| B[API Endpoint];
    B -->|Process Request| C[Business Logic];
    C -->|Access Data| D[Database / File System];
    D -->|Return Data| C;
    C -->|Prepare Response| B;
    B -->|Response| A;
```

