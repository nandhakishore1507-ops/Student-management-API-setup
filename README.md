# Student Management REST API

A RESTful API built using Node.js, Express.js, and MySQL to manage student records. It supports creating, retrieving, updating, and deleting student information.

## 🚀 Technologies Used

- Node.js
- Express.js
- MySQL
- MySQL2
- Postman
- dotenv
- CORS

## 📁 Project Structure

```text
student-management-api/
│
├── config/
│   └── db.js
│
├── routes/
│   └── studentRoutes.js
│
├── server.js
├── test-db.js
├── .env
├── package.json
├── package-lock.json
└── README.md
```

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate into the project

```bash
cd student-management-api
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
PORT=5000
DB_HOST=localhost
DB_USER=your_mysql_username
DB_PASSWORD=your_mysql_password
DB_NAME=student_db
```

Replace the database credentials with your own.

### 5. Create the database

Run this SQL in MySQL:

```sql
CREATE DATABASE student_db;

USE student_db;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    department VARCHAR(100),
    age INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 6. Start the server

```bash
npm run dev
```

Server URL:

`http://localhost:5000`

## 📌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/students/register` | Register a student |
| GET | `/api/students` | Get all students |
| GET | `/api/students/:id` | Get student by ID |
| PUT | `/api/students/:id` | Update student |
| DELETE | `/api/students/:id` | Delete student |

## 🧪 Testing

All API endpoints can be tested using Postman.

### Sample JSON

```json
{
  "name": "Arun Kumar",
  "email": "arun@gmail.com",
  "department": "CSE",
  "age": 19
}
```

## 🎯 Project Objective

The main objective of this project is to develop a simple and efficient REST API for managing student information using backend technologies and a relational database.

## 👨‍💻 Author

Your Name

## 📄 License

This project is created for educational purposes.
