# Employee & Student Management System

A full-stack MERN application for managing employees, students, and related administrative data, built during an internship at Softionik.

## 🚀 Features

- **Employee Management**: Add, view, edit, and delete employee records
- **Student Management**: Complete CRUD operations for student data
- **Geographic Data**: Manage countries, states, and cities
- **Image Upload**: Handle image uploads with file management
- **RESTful APIs**: Well-structured API endpoints for all operations
- **Responsive UI**: Modern, responsive frontend built with Next.js and React
- **Admin Dashboard**: Comprehensive dashboard for data management

## 📋 Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **Multer** - File upload handling
- **Express Validator** - Input validation
- **Moment.js** - Date/time formatting

### Frontend
- **Next.js** - React framework
- **React 17** - UI library
- **Bootstrap 5** - CSS framework
- **Axios** - HTTP client
- **SweetAlert2** - Beautiful alerts
- **React Bootstrap Table** - Data tables
- **SASS** - CSS preprocessor

## 📁 Project Structure

```
├── backend/                    # Backend server
│   ├── controllers/           # Request handlers
│   ├── models/               # Database schemas
│   ├── routes/               # API routes
│   ├── validators/           # Input validation
│   ├── public/               # Static files
│   ├── server.js             # Server entry point
│   ├── package.json          # Backend dependencies
│   └── .env                  # Environment variables
│
└── frontend/                  # Frontend application
    ├── pages/                # Next.js pages
    ├── actions/              # API action handlers
    ├── public/               # Static assets
    ├── styles/               # SASS/CSS styles
    ├── server.js             # Frontend server
    └── package.json          # Frontend dependencies
```

## 🛠️ Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file in backend root:
```env
DATABASE_LOCAL=mongodb://localhost:27017/softionik
PORT=3243
NODE_ENV=development
```

4. Start the backend server:
```bash
npm start
```
Backend will run on `http://localhost:3243`

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```
Frontend will run on `http://localhost:3000`

## 🔌 API Endpoints

### Students
- `POST /api/add-student` - Add new student
- `GET /api/list-students` - Get all students
- `POST /api/student_list_byid` - Get student by ID
- `POST /api/student_update` - Update student
- `POST /api/student_delete` - Delete student

### Employees
- `POST /api/add-employee` - Add new employee
- `GET /api/employee-list` - Get all employees
- `POST /api/employee_update` - Update employee
- `POST /api/employee_delete` - Delete employee

### Geographic Data
- Country CRUD: `/api/add-country`, `/api/list-countries`, etc.
- State CRUD: `/api/add-state`, `/api/list-states`, etc.
- City CRUD: `/api/add-city`, `/api/list-cities`, etc.

### Images
- `POST /api/add-image` - Upload image
- `GET /api/list-images` - Get all images
- `POST /api/update-image` - Update image
- `POST /api/delete-image` - Delete image

## 🧪 Testing

APIs can be tested using:
- **Postman** - Import collection for all endpoints
- **MongoDB Compass** - Database visualization and queries

## 🎯 Key Achievements

✅ Developed full-stack MERN application with responsive UI  
✅ Built and tested RESTful APIs using Node.js and Express  
✅ Implemented MongoDB with optimized query performance  
✅ Created real-time dashboard with user authentication  
✅ Gained hands-on experience with frontend-backend integration  
✅ Implemented file upload and image management system  

## 📝 Environment Variables

Create `.env` file in backend directory:

```env
# Database
DATABASE_LOCAL=mongodb://localhost:27017/your_database_name

# Server
PORT=3243
NODE_ENV=development

# Add other environment variables as needed
```

## 🔒 Security Features

- Input validation using express-validator
- Environment variable management with dotenv
- Soft delete implementation for data safety
- CORS configuration for API security

## 🤝 Contributing

This project was developed as part of an internship program at Softionik.

## 📧 Contact

For any queries related to this project, please reach out through the internship program coordinator.

## 📄 License

ISC

---

**Tools Used During Development:**
- VS Code - Code editor
- Postman - API testing
- MongoDB Compass - Database management
- Git - Version control
