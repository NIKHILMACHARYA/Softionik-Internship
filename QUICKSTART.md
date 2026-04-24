# Quick Start Guide

## Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v14.0 or higher) - [Download](https://nodejs.org/)
- **MongoDB** (v4.0 or higher) - [Download](https://www.mongodb.com/try/download/community)
- **npm** or **yarn** - Comes with Node.js
- **Git** - [Download](https://git-scm.com/)

## Installation Steps

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Internship-at-Softionik--main
```

### 2. Setup Backend

```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Create .env file
# Copy the content below and save as .env
```

**Backend .env file:**
```env
DATABASE_LOCAL=mongodb://localhost:27017/softionik
PORT=3243
NODE_ENV=development
```

```bash
# Start the backend server
npm start

# Server will run on http://localhost:3243
```

### 3. Setup Frontend (Open new terminal)

```bash
# Navigate to frontend directory (from project root)
cd frontend

# Install dependencies
npm install

# Start the development server
npm run dev

# Application will run on http://localhost:3000
```

## Verify Installation

### Check Backend
Open browser or Postman and test:
```
GET http://localhost:3243/api/list-students
```
You should receive a JSON response.

### Check Frontend
Open browser and navigate to:
```
http://localhost:3000
```
You should see the application homepage.

## Common Issues & Solutions

### Issue: MongoDB Connection Failed
**Solution:**
1. Ensure MongoDB is running:
   ```bash
   # Windows
   net start MongoDB
   
   # Mac/Linux
   sudo systemctl start mongod
   ```
2. Verify connection string in `.env` file

### Issue: Port Already in Use
**Solution:**
1. Change the port in `.env` file (backend)
2. Update API URL in `frontend/config.js`

### Issue: npm install fails
**Solution:**
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall
npm install
```

### Issue: Module not found errors
**Solution:**
```bash
# Ensure you're in the correct directory
pwd

# Reinstall specific module
npm install <module-name>
```

## Development Workflow

1. **Start MongoDB** (if not running)
2. **Start Backend Server** - Terminal 1
   ```bash
   cd backend
   npm start
   ```
3. **Start Frontend Dev Server** - Terminal 2
   ```bash
   cd frontend
   npm run dev
   ```
4. **Open Browser** - Navigate to `http://localhost:3000`

## Testing the Application

### Test Backend APIs (Using Postman)

1. **Add Student:**
   ```
   POST http://localhost:3243/api/add-student
   Content-Type: application/json
   
   Body:
   {
     "student_name": "John Doe",
     "student_email": "john@example.com",
     "student_usn": "1AB20CS001",
     "student_branch": "Computer Science"
   }
   ```

2. **Get All Students:**
   ```
   GET http://localhost:3243/api/list-students
   ```

### Test Frontend

1. Open `http://localhost:3000`
2. Navigate to Student Management
3. Add a new student
4. View the student list
5. Edit/Delete operations

## Production Build

### Backend
```bash
cd backend
npm start  # Runs with nodemon in production
```

### Frontend
```bash
cd frontend
npm run build
npm start
```

## Database Setup (Optional)

### Import Sample Data

If you have sample data:
```bash
# Using mongoimport
mongoimport --db softionik --collection students --file students.json --jsonArray
```

### Create Database Indexes

Connect to MongoDB:
```bash
mongo
use softionik

# Create indexes for better performance
db.students.createIndex({ "student_email": 1 })
db.employees.createIndex({ "email": 1 })
```

## Environment Configuration

### Development
- Backend: `http://localhost:3243`
- Frontend: `http://localhost:3000`
- Database: `mongodb://localhost:27017/softionik`

### Production (Example)
Update `.env` files accordingly:
- Backend: Your production server URL
- Frontend: Update `config.js` with production API URL
- Database: MongoDB Atlas connection string

## Next Steps

1. ✅ Explore the application features
2. ✅ Read the [README.md](README.md) for detailed documentation
3. ✅ Check [STRUCTURE.md](STRUCTURE.md) for project architecture
4. ✅ Review individual README files in `backend/` and `frontend/`
5. ✅ Start developing new features!

## Need Help?

- Check the main [README.md](README.md)
- Review code comments in files
- Test APIs using Postman
- Check browser console for frontend errors
- Check terminal logs for backend errors

## Useful Commands

```bash
# Backend
npm start          # Start server with nodemon
npm test          # Run tests (if configured)

# Frontend
npm run dev       # Development server
npm run build     # Production build
npm start         # Start production server
npm run lint      # Run linter

# Database
mongo             # Open MongoDB shell
mongod            # Start MongoDB daemon
```

---

**Happy Coding! 🚀**
