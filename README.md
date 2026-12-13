# Week 2 - Notes App Backend

A backend application built using the MERN stack technologies: Node.js, Express.js, and MongoDB.

## Features

- User registration and login
- Password hashing using bcryptjs
- JWT-based authentication
- Notes CRUD operations
- To-Do CRUD operations
- User-specific data access
- MongoDB database integration
- RESTful API endpoints

## Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- bcryptjs
- dotenv
- Postman

## Project Structure

```text
notes-app-backend/
├── middleware/
│   └── auth.js
├── models/
│   ├── note.js
│   ├── todo.js
│   └── user.js
├── routes/
│   ├── auth.js
│   └── todo.js
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

## Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/Suraj5426/Week-2-Notes-App-Backend.git
```

2. Open the project folder:

```bash
cd Week-2-Notes-App-Backend
```

3. Install dependencies:

```bash
npm install
```

4. Create a `.env` file in the root directory:

```env
JWT_SECRET=your_private_random_secret
```

5. Make sure MongoDB is running locally.

6. Start the server:

```bash
node server.js
```

Server URL: `http://localhost:3000`

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Login and receive JWT |

### Notes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/notes` | Get user's notes |
| POST | `/api/notes` | Create a note |
| PUT | `/api/notes/:id` | Update a note |
| DELETE | `/api/notes/:id` | Delete a note |

### To-Do

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/todos` | Get user's tasks |
| POST | `/api/todos` | Create a task |
| PUT | `/api/todos/:id` | Update a task |
| DELETE | `/api/todos/:id` | Delete a task |

## Authentication

Protected Notes and To-Do endpoints require a JWT token.

In Postman, select:

**Authorization → Bearer Token**

Use the token received after successful login.

## Testing

API endpoints were tested using Postman.

## Project Information

- Internship: Full Stack Web Development (MERN)
- Week: 2
- Project: Notes App Backend
- GitHub: https://github.com/Suraj5426/Week-2-Notes-App-Backend

## Learning Outcomes

- Understanding Node.js and Express.js
- Building REST APIs
- Integrating MongoDB using Mongoose
- Implementing authentication and authorization
- Performing CRUD operations
- Testing APIs using Postman
