# Frontend - Employee & Student Management System

Next.js/React frontend application for managing employees, students, and administrative data.

## 🚀 Quick Start

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

Application will run on `http://localhost:3000`

3. Build for production:
```bash
npm run build
npm start
```

## 📁 Structure

```
frontend/
├── pages/            # Next.js pages and routes
│   ├── employee/    # Employee management pages
│   ├── student/     # Student management pages
│   ├── country/     # Country management pages
│   ├── state/       # State management pages
│   ├── city/        # City management pages
│   └── image/       # Image management pages
├── actions/         # API call functions
├── public/          # Static assets
│   ├── css/        # Stylesheets
│   ├── js/         # JavaScript files
│   ├── images/     # Images
│   └── fonts/      # Font files
├── styles/          # SASS/CSS modules
└── config.js        # Configuration file
```

## 🎨 Features

- Responsive dashboard with sidebar navigation
- CRUD operations for all entities
- Data tables with search and pagination
- Image upload functionality
- Form validation
- Sweet alerts for user notifications
- PDF generation capabilities

## 🛠️ Technologies

- **Next.js 12** - React framework
- **React 17** - UI library
- **Bootstrap 5** - CSS framework
- **React Bootstrap** - Bootstrap components for React
- **Axios** - HTTP client
- **SweetAlert2** - Beautiful alerts
- **React Bootstrap Table** - Data tables
- **SASS** - CSS preprocessor
- **jsPDF** - PDF generation
- **html2canvas** - Screenshot generation

## 🔌 API Integration

Configure the API base URL in `config.js`:

```javascript
export const API_URL = 'http://localhost:3243/api';
```

## 📄 Pages

- `/` - Home/Landing page
- `/login` - Admin login
- `/dashboard` - Main dashboard
- `/employee/*` - Employee management
- `/student/*` - Student management
- `/country/*` - Country management
- `/state/*` - State management
- `/city/*` - City management
- `/image/*` - Image management

## 🎨 Styling

The application uses:
- Bootstrap 5 for base styling
- SASS for custom styles
- CSS modules for component-specific styles
- Responsive design for all screen sizes

## 🚀 Deployment

Build the application:
```bash
npm run build
```

Start production server:
```bash
npm start
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)