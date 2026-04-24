# Project Structure

```
Internship-at-Softionik/
│
├── backend/                           # Backend Server (Node.js/Express)
│   ├── controllers/                   # Business logic & request handlers
│   │   ├── adminController.js
│   │   ├── cityController.js
│   │   ├── countrycontroller.js
│   │   ├── imageController.js
│   │   ├── imageuploadController.js
│   │   ├── stateController.js
│   │   ├── studentcontroller.js
│   │   └── testController.js
│   │
│   ├── models/                        # MongoDB schemas
│   │   ├── adminModel.js
│   │   ├── cityModel.js
│   │   ├── countryModel.js
│   │   ├── employeeModel.js
│   │   ├── imageModel.js
│   │   ├── stateModel.js
│   │   ├── studentModel.js
│   │   └── testModel.js
│   │
│   ├── routes/                        # API endpoints
│   │   ├── adminRouter.js
│   │   ├── cityRouter.js
│   │   ├── countryRouter.js
│   │   ├── imageRouter.js
│   │   ├── stateRouter.js
│   │   ├── studentRouter.js
│   │   └── testRouter.js
│   │
│   ├── validators/                    # Input validation
│   │   ├── adminValidator.js
│   │   ├── auth.js
│   │   └── index.js
│   │
│   ├── public/                        # Static files & uploads
│   │   ├── css/
│   │   ├── images/
│   │   └── icons/
│   │
│   ├── .env                          # Environment variables
│   ├── .gitignore                    # Git ignore rules
│   ├── server.js                     # Server entry point
│   ├── package.json                  # Backend dependencies
│   └── README.md                     # Backend documentation
│
├── frontend/                          # Frontend Application (Next.js/React)
│   ├── pages/                        # Next.js pages
│   │   ├── employee/                 # Employee management pages
│   │   │   ├── addEmployee.js
│   │   │   ├── editEmployee.js
│   │   │   ├── viewEmployee.js
│   │   │   ├── editPatient.js
│   │   │   ├── guardianDetails.js
│   │   │   ├── guardianProfile.js
│   │   │   └── patientProfile.js
│   │   │
│   │   ├── student/                  # Student management pages
│   │   │   ├── addStudent.js
│   │   │   ├── editStudent.js
│   │   │   └── viewStudent.js
│   │   │
│   │   ├── country/                  # Country management pages
│   │   │   ├── addCountry.js
│   │   │   ├── editCountry.js
│   │   │   └── viewCountry.js
│   │   │
│   │   ├── state/                    # State management pages
│   │   │   ├── addState.js
│   │   │   ├── editState.js
│   │   │   └── viewState.js
│   │   │
│   │   ├── city/                     # City management pages
│   │   │   ├── addCity.js
│   │   │   ├── editCity.js
│   │   │   └── viewCity.js
│   │   │
│   │   ├── image/                    # Image management pages
│   │   │   ├── addImage.js
│   │   │   ├── editImage.js
│   │   │   └── viewImage.js
│   │   │
│   │   ├── _app.js                   # App wrapper
│   │   ├── _document.js              # Document wrapper
│   │   ├── index.js                  # Home page
│   │   ├── login.js                  # Login page
│   │   ├── dashboard.js              # Dashboard
│   │   ├── sidebar.js                # Sidebar component
│   │   ├── topbar.js                 # Topbar component
│   │   ├── content.js                # Content component
│   │   └── files-upload.component.js # File upload component
│   │
│   ├── actions/                      # API action handlers
│   │   ├── adminAction.js
│   │   ├── cityAction.js
│   │   ├── countryAction.js
│   │   ├── employeeAction.js
│   │   ├── imageAction.js
│   │   ├── stateAction.js
│   │   └── studentAction.js
│   │
│   ├── public/                       # Static assets
│   │   ├── css/                      # Stylesheets
│   │   ├── js/                       # JavaScript files
│   │   ├── images/                   # Images
│   │   ├── fonts/                    # Font files
│   │   └── icons/                    # Icon files
│   │
│   ├── styles/                       # SASS/CSS modules
│   │   ├── globals.css
│   │   ├── Home.module.css
│   │   ├── slide.scss
│   │   ├── variable.scss
│   │   └── partials/
│   │
│   ├── config.js                     # Configuration
│   ├── next.config.js                # Next.js config
│   ├── server.js                     # Custom server
│   ├── package.json                  # Frontend dependencies
│   └── README.md                     # Frontend documentation
│
└── README.md                         # Main project documentation
```

## Quick Reference

### Backend Structure
- **controllers/** - Handle HTTP requests and responses
- **models/** - Define database schemas and models
- **routes/** - Define API endpoints
- **validators/** - Validate incoming data
- **public/** - Serve static files

### Frontend Structure
- **pages/** - Next.js page components (auto-routed)
- **actions/** - API call functions
- **public/** - Static assets (images, CSS, JS)
- **styles/** - Global and modular styles

## File Naming Conventions

- **Models**: `[entity]Model.js` (e.g., studentModel.js)
- **Controllers**: `[entity]Controller.js` or `[entity]controller.js`
- **Routes**: `[entity]Router.js`
- **Actions**: `[entity]Action.js`
- **Pages**: `[action][Entity].js` (e.g., addStudent.js, viewEmployee.js)
