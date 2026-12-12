# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Build a REST API with FastAPI to manage a small book catalog. Practice defining request and response models, implementing CRUD endpoints, validating input, and returning appropriate HTTP status codes.

## 📝 Tasks

### 🛠️ Create the FastAPI Application

#### Description
Create a FastAPI application for a book catalog. Define a book model with a title, author, and publication year, and start with at least three sample books stored in memory.

#### Requirements
Completed program should:

- Define a Pydantic model that validates a book's title, author, and publication year
- Assign each book a unique integer ID
- Implement `GET /books` to return all books and `GET /books/{book_id}` to return one book
- Return an HTTP 404 response when a requested book ID does not exist
- Start successfully with Uvicorn and expose FastAPI's interactive documentation at `/docs`


### 🛠️ Implement Book Catalog CRUD

#### Description
Extend the API so clients can create, update, and delete books. Keep the data in memory; a database is not required.

#### Requirements
Completed program should:

- Implement `POST /books` to create a book and return HTTP 201
- Implement `PUT /books/{book_id}` to replace an existing book's details
- Implement `DELETE /books/{book_id}` to remove a book and return HTTP 204
- Return HTTP 404 when an update or delete targets a book ID that does not exist
- Validate request bodies and return clear validation errors for invalid book data
- Test listing, retrieving, creating, updating, and deleting books using `/docs` or an HTTP client
