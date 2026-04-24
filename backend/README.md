# Backend - Employee & Student Management System

Node.js/Express backend server for managing employees, students, and administrative data.

## 🚀 Quick Start

1. Install dependencies:
```bash
npm install
```

2. Configure environment variables (create `.env` file):
```env
DATABASE_LOCAL=mongodb://localhost:27017/softionik
PORT=3243
NODE_ENV=development
```

3. Start the server:
```bash
npm start
```

Server will run on `http://localhost:3243`

## 📁 Structure

```
backend/
├── controllers/       # Route handlers and business logic
├── models/           # Mongoose schemas and models
├── routes/           # API route definitions
├── validators/       # Input validation middleware
├── public/           # Static files and uploads
├── server.js         # Main server entry point
└── .env             # Environment configuration
```

## 🔌 API Endpoints

All endpoints are prefixed with `/api`

### Students
- `POST /api/add-student` - Create student
- `GET /api/list-students` - List all students
- `POST /api/student_list_byid` - Get student by ID
- `POST /api/student_update` - Update student
- `POST /api/student_delete` - Soft delete student

### Employees
- `POST /api/add-employee` - Create employee
- `GET /api/employee-list` - List all employees
- `POST /api/employee_update` - Update employee
- `POST /api/employee_delete` - Delete employee

### Geographic Data
- Countries: `/api/add-country`, `/api/list-countries`, etc.
- States: `/api/add-state`, `/api/list-states`, etc.
- Cities: `/api/add-city`, `/api/list-cities`, etc.

### Images
- `POST /api/add-image` - Upload image
- `GET /api/list-images` - List images
- `POST /api/update-image` - Update image
- `POST /api/delete-image` - Delete image

## 🛠️ Technologies

- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **Express Validator** - Input validation
- **Multer** - File uploads
- **Moment.js** - Date formatting
- **Morgan** - HTTP logger
- **CORS** - Cross-origin resource sharing

## 📝 Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_LOCAL` | MongoDB connection string | - |
| `PORT` | Server port | 3243 |
| `NODE_ENV` | Environment mode | development |

## 🔒 Security

- Input validation using express-validator
- CORS enabled
- Environment variable protection
- Soft delete implementation

## 🧪 Testing

Use Postman or any API client to test endpoints:

```bash
# Example: Get all students
GET http://localhost:3243/api/list-students

# Example: Add student
POST http://localhost:3243/api/add-student
Content-Type: application/json

{
  "student_name": "John Doe",
  "student_email": "john@example.com",
  "student_usn": "1AB20CS001",
  "student_branch": "Computer Science"
}
```
