# MongoDB Task API

A Node.js REST API for user management with MongoDB and Express.js. This project implements CRUD operations for managing users with a simple authentication system.

## Features

- **User Management**: Create, read, update, and delete users
- **MongoDB Integration**: Persistent data storage with MongoDB
- **REST API**: Full RESTful API with standard HTTP methods
- **CORS Support**: Cross-origin resource sharing enabled
- **Error Handling**: Comprehensive error handling for API operations

## Technology Stack

- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **CORS** - Cross-origin resource sharing middleware

## Prerequisites

Before you begin, ensure you have the following installed:

- Node.js (v14 or higher)
- MongoDB (running locally on default port 27017)
- npm (comes with Node.js)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/vineet1cg/mongodb-task.git
cd mongodb-task
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory:
```
PORT=3000
```

4. Ensure MongoDB is running on `localhost:27017`

## Running the Server

Start the server:
```bash
node server.js
```

You should see:
```
Connected to MongoDB
Server is running on port  3000
```

## API Endpoints

### Base URL
```
http://localhost:3000
```

### Endpoints

#### Health Check
- **GET** `/` - Server status check
  - Response: "Server is running!"

#### User Operations

- **POST** `/one` - Create a single user
  - Body: `{ "name": "string", "password": "string" }`
  - Response: `{ "message": "User created!", "user": {...} }`

- **POST** `/many` - Create multiple users
  - Body: `[{ "name": "string", "password": "string" }, ...]`
  - Response: "Users created!"

- **GET** `/users` - Retrieve all users
  - Response: Array of all users

- **GET** `/users/:id` - Get a user by ID
  - Response: User object with specified ID

- **PUT** `/users/:id` - Update a user (full update)
  - Body: `{ "name": "string", "password": "string" }`
  - Response: `{ "message": "User updated!", "user": {...} }`

- **PATCH** `/users/name/:id` - Partial update (name only)
  - Body: `{ "name": "string" }`
  - Response: `{ "message": "User updated!", "user": {...} }`

- **DELETE** `/users/:id` - Delete a user
  - Response: `{ "message": "User deleted!", "user": {...} }`

## Example Usage

### Create a User
```bash
curl -X POST http://localhost:3000/one \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","password":"secret123"}'
```

### Get All Users
```bash
curl http://localhost:3000/users
```

### Update a User
```bash
curl -X PUT http://localhost:3000/users/{userId} \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","password":"newpassword"}'
```

### Delete a User
```bash
curl -X DELETE http://localhost:3000/users/{userId}
```

## Project Structure

```
mongodb-task/
├── server.js          # Main server file with all routes and models
├── package.json       # Project dependencies
├── .gitignore         # Git ignore rules
├── node_modules/      # Installed dependencies
└── README.md          # This file
```

## Database Schema

### User Schema
```javascript
{
  name: String,
  password: String,
  _id: ObjectId (auto-generated),
  __v: Number (versionKey: false, so not included)
}
```

## Notes

- MongoDB database name: `taskk`
- CORS is enabled for all origins
- The API returns JSON responses for all endpoints
- Error responses include status codes (500 for server errors, 201 for created resources, 200 for successful operations)

## Future Improvements

- Add input validation and sanitization
- Implement proper authentication/authorization
- Add request logging and monitoring
- Implement pagination for large datasets
- Add unit and integration tests
- Separate database schema into models directory
- Add API documentation with Swagger/OpenAPI
- Implement rate limiting

## License

ISC

## Author

Vineet

## Repository

[https://github.com/vineet1cg/mongodb-task](https://github.com/vineet1cg/mongodb-task)
