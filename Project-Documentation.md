### ## Task Manager – Project Documentation
This project is a full MERN (MongoDB, Express, React, Node.js) task management application that I developed for my final assignment. The aim was to build a complete system that supports creating, updating, deleting and managing tasks, and then extend it with more advanced features such as filtering, sorting, a calendar view, a dashboard, and dark mode.

Throughout the project, I followed the structure used in the module labs but expanded the app with extra functionality and styling to meet a higher standard.

## 1. Project Overview
The application allows users to add tasks with a title, description, category, priority, due date and due time. Tasks can be searched, filtered, sorted, edited and deleted. I added colour-coded badges, overdue highlighting, and a “Due Soon” indicator to help users see which tasks need attention.

A calendar view displays tasks visually based on their due dates, while the dashboard shows charts such as tasks per category and the ratio of completed to active tasks. The application also includes a dark mode toggle that updates the entire UI, including the calendar.

The backend serves the entire React frontend from the same port (4000), using a production build. The project is connected to MongoDB Atlas, so no local MongoDB installation is required.

## 2. Technologies Used
# Frontend
* React (Vite)
* React Router
* Axios
* Chart.js and react-chartjs-2
* React Calendar
* Custom CSS and dark mode

# Backend
* Node.js and Express
* Mongoose for MongoDB
* CORS
* Path utilities to serve the build folder

# Database
* MongoDB Atlas cluster
I created a database user and used the Atlas connection string to link the backend to the cloud database.

## 3. Project Structure
I used a two-folder structure, one for the frontend and one for the backend:
* client/ → React app
* server/ → API, database connection, routing, and serving the React build
After building the frontend, the backend serves everything from one place (port 4000).

## 4. Backend Explanation
The backend uses Express to handle routes for CRUD operations:
* Getting all tasks
* Creating a task
* Updating a task (including marking a task completed or uncompleted)
* Deleting a task
Mongoose is used to define the task schema, and Atlas hosts the database.
After building the frontend, Express also serves the React app using:
* express.static() to expose the build folder
* A catch-all route to load index.html for any unknown routes
This means the entire application — frontend and backend — runs from the same server.

## 5. Frontend Explanation
The frontend is built using React and React Router. The main pages I created include:
* Home (CRUD interface, filters, sorting, badges, overdue highlighting)
* Add Task
* Edit Task
* Calendar
* Dashboard
* Navbar with dark mode toggle

Home Page
This page includes search, category filter, priority filter and sorting options. Tasks are displayed in cards with colour-coded badges. Overdue tasks show in red and items due within 24 hours show a “Due Soon” badge.
Calendar Page
The calendar highlights days that contain tasks, including overdue ones. Clicking a date shows the tasks due on that day.
Dashboard Page

This page shows:
* Tasks per category (bar chart)
* Completed vs active tasks (pie chart)
Charts update automatically based on the tasks in the database.
* Dark Mode
* Dark mode updates:
* Backgrounds
* Text
* Cards
* Buttons
* Calendar colours
It works by toggling a class on the body element.

## 6. Build and Deployment Process
To serve the entire application from one port, I built the React frontend using:
npm run build
This generated a dist folder, which I placed in the client directory. The backend loads this folder automatically when the server starts.
The entire app now runs at:
http://localhost:4000

7. What I Learned
Through this project I learned how to:
* Build a full MERN application from scratch
* Connect to MongoDB Atlas instead of running a database locally
* Serve a React frontend from an Express backend
* Implement multiple pages with React Router
* Use external libraries such as Chart.js and React Calendar
* Add dark mode and theme variables
* Implement sorting, filtering and data visualisation
* Deploy an entire React app from a single backend server