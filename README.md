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

### Option 1: Docker (Recommended)
- Docker
- Docker Compose

### Option 2: Local Development
- Node.js (v14 or higher)
- MySQL (v8.0 or higher)

## Setup Instructions

### Option A: Docker Setup (Recommended)

1. **Clone the repository and navigate to the project directory**

2. **Create environment file** (optional - defaults will be used if not provided):
```bash
cp .env.example .env
```

Edit `.env` if you want to customize database credentials:
```
DB_NAME=simple_app
DB_USER=root
DB_PASSWORD=rootpassword
```

3. **Build and run with Docker Compose**:
```bash
docker-compose up --build
```

This will start:
- MySQL database on port 3306
- Backend API on port 5000
- Frontend on port 80

4. **Access the application**:
- Frontend: http://localhost
- Backend API: http://localhost:5000

5. **Stop the application**:
```bash
docker-compose down
```

To also remove volumes (database data):
```bash
docker-compose down -v
```

### Option B: Local Development Setup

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

## Docker Commands

### Development
```bash
# Start all services
docker-compose up

# Start in detached mode (background)
docker-compose up -d

# Rebuild and start
docker-compose up --build

# View logs
docker-compose logs -f

# View logs for specific service
docker-compose logs -f backend
```

### Management
```bash
# Stop services
docker-compose stop

# Stop and remove containers
docker-compose down

# Stop and remove containers with volumes (deletes database data)
docker-compose down -v

# Restart specific service
docker-compose restart backend
```

## For Production Deployment

### With Docker
1. Update environment variables in `.env` for your production database
2. Use `docker-compose.prod.yml` if you create one for production optimizations
3. Consider using Docker Swarm or Kubernetes for orchestration
4. Set up proper security (change default passwords, use secrets)

### Without Docker
1. Update environment variables in `.env` for your production database
2. Build the frontend: `cd frontend && npm run build`
3. Configure your server to serve the built frontend and run the backend
4. Ensure MySQL is accessible from your server
5. Consider using a process manager like PM2 for the backend
