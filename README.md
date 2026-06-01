# TaskFlow - Task Management Application

## Overview
TaskFlow is a full-stack task management application built using the MERN stack. Users can create, update, delete, and track tasks with secure authentication.

## Features
- User Authentication (JWT)
- Task CRUD Operations
- Task Status Tracking
- Responsive Design
- Protected Routes
- MongoDB Database

## Tech Stack
- React.js
- Node.js
- Express.js
- MongoDB
- JWT Authentication

## Installation

### Clone Repository

git clone https://github.com/yourusername/taskflow-task-manager.git

### Backend Setup

cd server
npm install
npm start

### Frontend Setup

cd client
npm install
npm start

## Environment Variables

Create a .env file inside server:

PORT=5000
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_secret_key

## Screenshots

(Add screenshots here)

## API Endpoints

### Auth
POST /api/auth/register
POST /api/auth/login

### Tasks
GET /api/tasks
POST /api/tasks
PUT /api/tasks/:id
DELETE /api/tasks/:id

## Author
Your Name
