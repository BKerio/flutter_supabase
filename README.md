# Church Member Management System

A comprehensive church member management system built with Flutter (mobile app), Node.js (backend API), and MySQL (database).

## 🚀 Features

### Mobile App (Flutter)
- **User Authentication**: Secure login and registration system
- **Member Registration**: Comprehensive member profile creation
- **Profile Management**: View and update member information
- **Modern UI**: Beautiful, responsive design with Material Design 3
- **Offline Support**: Local data persistence with SharedPreferences
- **Cross-platform**: Works on Android, iOS, and Web

### Backend API (Node.js)
- **RESTful API**: Clean, well-structured endpoints
- **JWT Authentication**: Secure token-based authentication
- **Input Validation**: Comprehensive request validation
- **Security**: Helmet.js security headers, CORS protection
- **Database Integration**: MySQL with connection pooling
- **Error Handling**: Global error handling and logging

### Database (MySQL)
- **User Management**: Complete member profiles
- **Event System**: Church events and attendance tracking
- **Volunteer Management**: Volunteer opportunities and signups
- **Optimized Schema**: Proper indexing and relationships
- **Data Integrity**: Foreign key constraints and validation

## 📱 Screenshots

The app features a beautiful, modern interface with:
- Gradient backgrounds and card-based layouts
- Intuitive form validation
- Responsive design for all screen sizes
- Professional church-themed styling

## 🛠️ Tech Stack

- **Frontend**: Flutter 3.7+
- **Backend**: Node.js, Express.js
- **Database**: MySQL 8.0+
- **Authentication**: JWT (JSON Web Tokens)
- **Security**: bcryptjs, helmet.js
- **Validation**: express-validator
- **Development**: nodemon, morgan

## 📋 Prerequisites

- Flutter SDK 3.7+
- Node.js 18+
- MySQL 8.0+
- Git

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd churchapp
```

### 2. Database Setup

1. **Install MySQL** (if not already installed)
2. **Create Database**:
   ```bash
   mysql -u root -p
   ```
   ```sql
   CREATE DATABASE church_members;
   USE church_members;
   ```

3. **Run Setup Script**:
   ```bash
   mysql -u root -p church_members < backend/database/setup.sql
   ```

### 3. Backend Setup

1. **Navigate to backend directory**:
   ```bash
   cd backend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Environment Configuration**:
   ```bash
   cp env.example .env
   ```
   
   Edit `.env` file with your database credentials:
   ```env
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=your_password
   DB_NAME=church_members
   DB_PORT=3306
   JWT_SECRET=your_super_secret_jwt_key_here
   JWT_EXPIRES_IN=7d
   PORT=3000
   NODE_ENV=development
   ```

4. **Start the server**:
   ```bash
   # Development mode
   npm run dev
   
   # Production mode
   npm start
   ```

   The API will be available at `http://localhost:3000`

### 4. Flutter App Setup

1. **Navigate to Flutter app directory**:
   ```bash
   cd ..  # Back to root
   ```

2. **Install Flutter dependencies**:
   ```bash
   flutter pub get
   ```

3. **Update API URL** (if needed):
   - For Android emulator: `http://10.0.2.2:3000/api`
   - For physical device: Update `AuthService.baseUrl` in `lib/services/auth_service.dart`

4. **Run the app**:
   ```bash
   flutter run
   ```

## 🔧 Configuration

### API Endpoints

- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user profile
- `PUT /api/auth/profile` - Update user profile
- `POST /api/auth/logout` - User logout
- `GET /health` - Health check

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DB_HOST` | MySQL host | localhost |
| `DB_USER` | MySQL username | root |
| `DB_PASSWORD` | MySQL password | - |
| `DB_NAME` | Database name | church_members |
| `DB_PORT` | MySQL port | 3306 |
| `JWT_SECRET` | JWT signing secret | - |
| `JWT_EXPIRES_IN` | Token expiration | 7d |
| `PORT` | Server port | 3000 |
| `NODE_ENV` | Environment | development |

## 📱 Usage

### Registration
1. Open the app
2. Tap "Sign Up"
3. Fill in all required fields:
   - First Name, Last Name
   - Email Address
   - Phone Number
   - Member ID
   - Password (min 6 chars)
4. Tap "Create Account"

### Login
1. Enter your email and password
2. Tap "Sign In"
3. Access your member dashboard

### Profile Management
- View your complete member information
- Update personal details
- Access quick actions (Events, Directory, Volunteer, Settings)

## 🔒 Security Features

- **Password Hashing**: bcryptjs with 12 salt rounds
- **JWT Tokens**: Secure, time-limited authentication
- **Input Validation**: Comprehensive request validation
- **SQL Injection Protection**: Parameterized queries
- **CORS Protection**: Configurable cross-origin requests
- **Security Headers**: Helmet.js protection

## 🧪 Testing

### API Testing
Use tools like Postman or curl to test endpoints:

```bash
# Health check
curl http://localhost:3000/health

# Register user
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@example.com",
    "phone_number": "+1234567890",
    "member_id": "MEM001",
    "password": "Test123!"
  }'
```

### Flutter Testing
```bash
flutter test
```

## 🚀 Deployment

### Backend Deployment
1. Set `NODE_ENV=production` in `.env`
2. Use PM2 or similar process manager
3. Set up reverse proxy (nginx/Apache)
4. Configure SSL certificates

### Flutter App Deployment
1. **Android**: Generate APK/AAB
   ```bash
   flutter build apk --release
   flutter build appbundle --release
   ```

2. **iOS**: Archive and upload to App Store Connect
3. **Web**: Build and deploy to hosting service
   ```bash
   flutter build web
   ```

## 📁 Project Structure

```
churchapp/
├── lib/                    # Flutter app source
│   ├── models/            # Data models
│   ├── screens/           # UI screens
│   ├── services/          # API services
│   └── main.dart          # App entry point
├── backend/               # Node.js backend
│   ├── config/            # Database configuration
│   ├── middleware/        # Express middleware
│   ├── routes/            # API routes
│   ├── database/          # SQL scripts
│   ├── package.json       # Dependencies
│   └── server.js          # Server entry point
├── android/               # Android-specific files
├── ios/                   # iOS-specific files
├── web/                   # Web-specific files
└── README.md              # This file
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Check the documentation
- Review the code comments

## 🔮 Future Enhancements

- [ ] Push notifications
- [ ] File upload for profile images
- [ ] Advanced event management
- [ ] Member directory with search
- [ ] Attendance tracking
- [ ] Financial contributions
- [ ] Multi-language support
- [ ] Admin dashboard
- [ ] Mobile app for administrators

---

**Built with ❤️ for church communities**
