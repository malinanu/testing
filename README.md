# Simple Fullstack App

A simple fullstack application with React frontend, Express backend, and MySQL database.

## Project Structure

```
.
├── backend/
│   ├── server.js          # Express server
│   ├── db.js             # Database connection
│   ├── .env              # Environment variables
│   ├── .env.example      # Example environment variables
│   └── package.json      # Backend dependencies
├── frontend/
│   ├── src/
│   │   ├── App.js        # Main React component
│   │   ├── App.css       # Styles
│   │   └── index.js      # React entry point
│   ├── public/
│   └── package.json      # Frontend dependencies
└── README.md
```

## Prerequisites

- Node.js (v14 or higher)
- MySQL (v8.0 or higher)

## Setup Instructions

### 1. Database Setup

First, make sure MySQL is installed and running. Create a database:

```bash
mysql -u root -p
CREATE DATABASE simple_app;
EXIT;
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Configure environment variables in `backend/.env`:
```
PORT=5000
DB_HOST=localhost
DB_PORT=3306
DB_NAME=simple_app
DB_USER=root
DB_PASSWORD=your_password
```

Start the backend server:
```bash
npm start
```

The server will run on http://localhost:5000

### 3. Frontend Setup

In a new terminal:

```bash
cd frontend
npm install
npm start
```

The React app will run on http://localhost:3000

## Features

- User management (Create, Read, Delete)
- MySQL database with auto-created tables
- Environment variables for configuration
- CORS-enabled API
- Responsive UI

## API Endpoints

- `GET /api/health` - Check server status
- `GET /api/users` - Get all users
- `POST /api/users` - Create a new user
- `DELETE /api/users/:id` - Delete a user

## For Production Deployment

1. Update environment variables in `.env` for your production database
2. Build the frontend: `cd frontend && npm run build`
3. Configure your server to serve the built frontend and run the backend
4. Ensure MySQL is accessible from your server
5. Consider using a process manager like PM2 for the backend
