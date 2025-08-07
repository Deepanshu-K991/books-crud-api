# Books REST API

A simple Express.js REST API for managing books.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the server:
   ```bash
   npm start
   ```

The server will run on `http://localhost:3000`

## API Endpoints

### GET /books
Returns all books in the collection.

**Response:**
```json
[
  {
    "id": 1,
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald"
  }
]
```

### POST /books
Adds a new book to the collection.

**Request Body:**
```json
{
  "title": "New Book Title",
  "author": "Author Name"
}
```

**Response:**
```json
{
  "id": 4,
  "title": "New Book Title",
  "author": "Author Name"
}
```

### PUT /books/:id
Updates an existing book by ID.

**Request Body:**
```json
{
  "title": "Updated Book Title",
  "author": "Updated Author Name"
}
```

**Response:**
```json
{
  "id": 1,
  "title": "Updated Book Title",
  "author": "Updated Author Name"
}
```

### DELETE /books/:id
Deletes a book by ID.

**Response:**
```json
{
  "message": "Book deleted successfully",
  "deletedBook": {
    "id": 1,
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald"
  }
}
```

## Testing the API

You can test the API using tools like:
- Postman
- cURL
- Thunder Client (VS Code extension)

### Example cURL commands:

**Get all books:**
```bash
curl http://localhost:3000/books
```

**Add a new book:**
```bash
curl -X POST http://localhost:3000/books \
  -H "Content-Type: application/json" \
  -d '{"title": "Pride and Prejudice", "author": "Jane Austen"}'
```

**Update a book:**
```bash
curl -X PUT http://localhost:3000/books/1 \
  -H "Content-Type: application/json" \
  -d '{"title": "Updated Title", "author": "Updated Author"}'
```

**Delete a book:**
```bash
curl -X DELETE http://localhost:3000/books/1
```
