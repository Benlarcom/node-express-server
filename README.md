# Full-Stack React and Express Employee Application

## Description

This is a full-stack web application built using:

  - React (Frontend)
  - Express.js (Backend)
  - React Router v6
  - Axios

The application displays employee information and allows filtering by department.

## Features

  - View all employees
  - View employees by department
  - REST API using Express
  - React Router navigation
  - Axios data fetching
  - Responsive CSS styling

## Technologies Used

### Frontend

  - React
  - React Router DOM v6
  - Axios
  - CSS

### Backend

  - Node.js
  - Express.js
  - CORS

## Project Structure

my-fullstack-app/ with two folders backend and frontend.


## Installation and Setup

### Backend Setup

Open terminal:

cd backend
npm install
npm start

Backend server runs on:

http://localhost:5000

### Frontend Setup

Open another terminal:

cd frontend
npm install
npm start

Frontend runs on:

http://localhost:3000


## API Endpoint

GET /api/employees

Returns employee data in JSON format.

## Application Routes

  - Home page
  - employees (View all employees)
  - /department/IT (View IT department employees)
  - /department/HR (View HR department employees)

## Common Errors and Fixes

### CORS Error

Make sure backend includes:

app.use(cors());

### Network Error

Ensure backend server is running before starting frontend.

### Missing Module Error

Run:

npm install


## Author

LeonardMDev

Contact:

  - GitHub: https://github.com/Benlarcom
  - LinkedIn: https://www.linkedin.com/in/leonard-makgopa
