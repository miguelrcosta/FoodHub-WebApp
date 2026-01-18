# Food Hub

Food Hub is a full-stack web application developed in an academic context for the **Programming in Web Environment** course.

The project consists of a **restaurant management platform** that allows users to register restaurants, manage menus and categories, and supports role-based access for administrators, restaurant owners and employees.

The application is built using **Angular** on the frontend and **Node.js (Express)** on the backend, with **MongoDB (NoSQL)** used for data persistence and communication handled through **RESTful APIs**.

---

## Project Overview

The main goal of this project was to design and implement a full-stack web application that simulates a real-world food platform.

The system allows:
- Restaurant owners to register and manage their restaurants and menus
- Administrators to validate or reject restaurants before they become public
- Employees to handle day-to-day restaurant operations
- Public users to browse and filter validated restaurants and menus

The project follows an **MVC (Model-View-Controller)** architectural pattern on the backend to ensure clear separation of concerns.

---

## Project Structure

The project is divided into two main components:

- **Frontend (Angular)**
  - User interface
  - Interaction with the backend through REST APIs
  - Views adapted to different user roles

- **Backend (Node.js + Express)**
  - Business logic and request handling
  - Authentication and authorization
  - MongoDB data models
  - REST API endpoints

Additional components:
- MongoDB for NoSQL data storage
- JWT + Sessions for authentication
- Role-based access control middleware

---

## How to Run the Project

### Backend

Navigate to the backend folder:
```bash
cd backoffice
```

Install dependencies:
```bash
npm install
```

Configure environment variables (e.g. in a .env file):
- MongoDB connection string
- JWT Secret

Start the backend server:
```bash
npm start
```

The backend API will be available at:
```bash
http://localhost:3000
```

### Frontend

Navigate to the frontend folder:
```bash
cd frontoffice
```

Install dependencies:
```bash
npm install
```

Start the Angular development server:
```bash
ng serve
```

Open the application in the browser:
```bash
http://localhost:4200
```

## Core Features

- User authentication with JWT and sessions
- Role-based access control (Admin, Owner, Employee)
- Restaurant registration and validation
- Menu and dish management
- Category management
- Restaurant search and filtering
- MongoDB data persistence

## Technologies Used

- Angular
- TypeScript
- JavaScript
- Node.js
- Express.js
- MongoDB (NoSQL)
- HTML / CSS
- REST APIs
- Swagger (API documentation)
- JWT Authentication

## Notes

- This project was developed strictly for academic purposes.
- The focus is on functionality, architecture and learning outcomes rather than production deployment.
