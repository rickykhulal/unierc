# UniLink - Campus Resource & Communication System

A comprehensive university app for managing notes, communication, updates, and roles across multiple campuses.

## 🎯 Features

### Core Functionality
- **Multi-Campus Support**: Manage 6 different campuses (North, South, East, West, Central, Main)
- **Role-Based Access Control**: Student, Teacher, CR (Class Representative), and Admin roles
- **Notes Sharing**: Upload, browse, and download study materials
- **Campus Chat**: Real-time communication within campus boundaries
- **Announcements**: Post class updates, exam notices, and assignments
- **Verification System**: Manual verification for Teachers and CRs

### Security
- JWT-based authentication
- Campus isolation for chats (users can only send messages in their campus)
- Role-based permissions
- Admin approval system for Teachers/CRs

## 🚀 Tech Stack

### Backend
- **Framework**: FastAPI (Python)
- **Database**: MongoDB with Motor (async driver)
- **Authentication**: JWT + bcrypt
- **API**: RESTful API with role-based endpoints

### Frontend
- **Framework**: React 19
- **Routing**: React Router v7
- **UI Components**: Shadcn/UI (Radix UI primitives)
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Forms**: React Hook Form + Zod validation
- **Notifications**: Sonner

## 📦 Installation

### Prerequisites
- Node.js 16+ & Yarn
- Python 3.11+
- MongoDB

### Backend Setup

```bash
cd backend

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
# Edit .env file with your MongoDB URL
MONGO_URL="mongodb://localhost:27017"
DB_NAME="unilink_db"
JWT_SECRET="your-secret-key-here"
CORS_ORIGINS="*"

# Run the server
uvicorn server:app --reload --host 0.0.0.0 --port 8001
```

### Frontend Setup

```bash
cd frontend

# Install dependencies
yarn install

# Set up environment variables
# Edit .env file
REACT_APP_BACKEND_URL=http://localhost:8001

# Run development server
yarn start
```

## 🔐 Default Credentials

**Admin Account** (pre-configured):
- Email: `admin@unilink.edu`
- Password: `admin123`

## 📚 User Roles

### 🎓 Student
- Auto-verified on signup
- Browse and download notes
- Participate in campus chat
- View announcements
- Access only their own campus chat

### 👨‍🏫 Teacher
- Requires manual verification (ID upload)
- Upload notes and study materials
- Answer student doubts
- Post announcements
- Access all teacher features after verification

### ⭐ CR (Class Representative)
- Requires manual verification
- Post class timings and announcements
- Share classroom links
- Moderate class discussions
- Campus-specific responsibilities

### 🔒 Admin
- Special admin panel access
- Approve Teacher/CR verifications
- Manage all campuses
- Create/delete campuses
- Delete harmful content
- View all users and analytics

## 🏗️ Project Structure

```
unilink-app/
├── backend/
│   ├── server.py              # Main FastAPI application
│   ├── requirements.txt       # Python dependencies
│   └── .env                   # Backend environment variables
├── frontend/
│   ├── src/
│   │   ├── pages/            # Page components
│   │   │   ├── AuthPage.js
│   │   │   ├── Dashboard.js
│   │   │   ├── NotesPage.js
│   │   │   ├── ChatPage.js
│   │   │   ├── AnnouncementsPage.js
│   │   │   ├── ProfilePage.js
│   │   │   └── AdminPanel.js
│   │   ├── components/       # Reusable components
│   │   │   ├── Layout.js
│   │   │   └── ui/          # Shadcn UI components
│   │   ├── App.js           # Main app component
│   │   └── App.css          # Global styles
│   ├── package.json
│   └── .env                  # Frontend environment variables
└── README.md
```

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/signup` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user

### Campuses
- `GET /api/campuses` - List all campuses
- `POST /api/admin/campuses` - Create campus (Admin only)

### Notes
- `GET /api/notes` - List notes (with filters)
- `POST /api/notes` - Upload note (Teacher/Admin only)
- `DELETE /api/notes/{id}` - Delete note

### Chat
- `GET /api/chats?campus_id={id}` - Get campus chats
- `POST /api/chats` - Send message

### Announcements
- `GET /api/announcements` - List announcements
- `POST /api/announcements` - Create announcement (CR/Teacher/Admin)
- `DELETE /api/announcements/{id}` - Delete announcement

### Verification
- `POST /api/verification/request` - Submit verification request
- `GET /api/verification/pending` - List pending verifications (Admin)
- `POST /api/verification/approve/{user_id}` - Approve verification (Admin)

### Admin
- `GET /api/admin/users` - List all users
- `DELETE /api/admin/users/{id}` - Delete user

## 🎨 UI/UX Features

- Clean academic blue/white theme
- Role badges displayed throughout the app
- Responsive design (mobile + desktop)
- Mobile bottom navigation
- Glass-morphism effects
- Smooth animations and transitions
- Modern card-based layouts
- Space Grotesk font for headings
- Inter font for body text

## 🛡️ Security Features

1. **Password Hashing**: bcrypt for secure password storage
2. **JWT Tokens**: Secure authentication with 7-day expiry
3. **Role-Based Access**: Middleware checks for permissions
4. **Campus Isolation**: Users can only interact within their campus
5. **Verification System**: Manual approval for Teachers/CRs
6. **Input Validation**: Pydantic models for API validation

## 📱 Key Screens

1. **Auth Page**: Login/Signup with role selection
2. **Dashboard**: Overview with stats and quick actions
3. **Notes Library**: Browse, filter, and download notes
4. **Campus Chat**: Real-time messaging within campus
5. **Announcements**: View and create campus updates
6. **Profile**: User info and verification status
7. **Admin Panel**: User management and approvals

## 🚀 Deployment

### Environment Variables

**Backend (.env)**:
```
MONGO_URL=mongodb://localhost:27017
DB_NAME=unilink_db
JWT_SECRET=your-production-secret-key
CORS_ORIGINS=https://yourdomain.com
```

**Frontend (.env)**:
```
REACT_APP_BACKEND_URL=https://api.yourdomain.com
```

### Production Considerations
1. Use production MongoDB instance
2. Set strong JWT secret key
3. Configure proper CORS origins
4. Enable HTTPS
5. Set up proper logging
6. Implement rate limiting
7. Add file upload to cloud storage (Firebase/S3)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is open source and available under the MIT License.

## 🆘 Support

For issues and questions:
- Create an issue on GitHub
- Contact the development team

---

**Built with ❤️ for Universities**
