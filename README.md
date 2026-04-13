# Node.js Task Manager

A simple task manager application built with Node.js and Express. This project was created primarily for learning Docker, as noted in the `package.json`.

## Features
- REST API for managing tasks (Create, Read, Update, Delete)
- In-memory data store (resets on server restart)
- Serves static frontend files from the `public` directory

## Prerequisites
- Node.js installed on your machine

## Getting Started

1. **Install Dependencies**
   Run the following command to install the required dependencies (Express):
   ```bash
   npm install
   ```

2. **Start the Application**
   Run the following command to start the development server:
   ```bash
   npm run dev
   ```
   Or to start it normally:
   ```bash
   npm start
   ```

3. **Access the Application**
   Open your browser and navigate to `http://localhost:3000`.

## API Endpoints

- `GET /api/tasks` - Retrieve a list of all tasks
- `POST /api/tasks` - Create a new task (expects JSON body with `title`)
- `PUT /api/tasks/:id` - Toggle the completion status of a specific task
- `DELETE /api/tasks/:id` - Delete a specific task

## Project Structure

- `server.js`: The main Express application entry point containing API routes and server configuration.
- `public/`: Directory containing static frontend HTML/CSS/JS files.
- `package.json`: Project metadata and dependencies.
