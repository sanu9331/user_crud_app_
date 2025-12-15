Backend - User Management API

This repository contains the backend implementation for a simple User Management system built as part of a Full-Stack Developer (Node.js + React Native) technical assessment.

The backend is developed using Node.js, Express, and MongoDB (Mongoose) and provides basic CRUD APIs to manage users.

--------------------------------------------------

TECH STACK
- Node.js
- Express.js
- MongoDB (Mongoose)
- dotenv
- cors
- nodemon (development)

--------------------------------------------------

PROJECT STRUCTURE

backend-node/
│
├── server.js
├── package.json
├── .gitignore
├── models/
│   └── User.js
├── routes/
│   └── userRoutes.js
├── controllers/
│   └── userController.js

--------------------------------------------------

INSTALLATION & SETUP

1. Clone the repository
git clone <your-backend-repository-url>
cd backend-node

2. Install dependencies
npm install

--------------------------------------------------

ENVIRONMENT VARIABLES

Create a .env file in the root directory and add:

PORT=3000
MONGO_URI=your_mongodb_connection_string

Notes:
- Do NOT commit the .env file
- MongoDB database and collections are created automatically by Mongoose

--------------------------------------------------

RUNNING THE BACKEND

Development mode:
npm run dev

Production mode:
npm start

Expected output:
MongoDB connected
Server running on port 3000

Base URL:
http://localhost:3000

--------------------------------------------------

API ENDPOINTS

POST /api/users
Purpose: Add a new user

Request body:
{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "9876543210"
}


--------------------------------------------------

GET /api/users
Purpose: Fetch all users

--------------------------------------------------

GET /api/users/:id
Purpose: Fetch a single user by ID

--------------------------------------------------

DELETE /api/users/:id
Purpose: Delete a user by ID

--------------------------------------------------

API TESTING

All APIs were tested using Postman.
Testing included:
- Creating users
- Fetching all users
- Fetching user by ID
- Deleting users
- Error handling for invalid inputs

--------------------------------------------------

FRONTEND & BACKEND CONNECTION (EXPLANATION)

The frontend (React Native) communicates with this backend using HTTP requests.
API calls are made using fetch or Axios.
The base URL is configured in the frontend to point to the backend server.
Success responses are handled by showing alerts or updating UI state.
Errors are handled by displaying error messages to the user.

--------------------------------------------------

REAL-WORLD SCENARIO ANSWERS

1. If the frontend is ready but the backend is not implemented:
I would use mock data or dummy APIs to continue frontend development. This allows UI and logic to be completed without blocking progress.

2. If an API is not responding:
I would first check the server logs, endpoint URL, HTTP method, request body, database connection, and environment variables.

3. Securing sensitive data:
Sensitive data like database credentials are stored in environment variables and never committed to GitHub. In production, secrets managers are used.

--------------------------------------------------

NOTES

- Database name and collection are managed automatically by MongoDB and Mongoose
- Clean folder structure is followed
- Async/await is used throughout the project
- CORS is enabled for frontend access

--------------------------------------------------

AUTHOR

Developed as part of a Second Round Technical Assessment for the Full-Stack Developer (Node.js + React Native) role.
