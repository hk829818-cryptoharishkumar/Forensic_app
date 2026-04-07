# Forensic Case Management App - Complete Setup Guide

## Project Structure

Your project now has **two** components:

### 1. **Flutter Mobile App** (c:\Users\xoaas\forensic_app)
- Modern UI with Material Design 3
- Local storage with cloud backup
- AI-powered speech-to-text
- Evidence management
- Suspect tracking
- Case notes with audio

### 2. **Node.js Backend** (c:\Users\xoaas\forensic_app_backend)
- RESTful API for all operations
- MongoDB database
- User authentication (JWT)
- Role-based access control
- Complete case/suspect/evidence management

## Quick Start

### Step 1: Start the Backend

```bash
cd c:\Users\xoaas\forensic_app_backend

# Install dependencies
npm install

# Create .env file
copy .env.example .env

# Edit .env with your configuration
# Required minimum:
# PORT=5000
# MONGODB_URI=mongodb://localhost:27017/forensic_cases
# JWT_SECRET=your_secret_key

# Start server
npm run dev
```

Server will run on: **http://localhost:5000**

### Step 2: Configure Flutter App

Update your Flutter app to use the backend. Create a new initialization file:

File: `lib/services/app_initialization.dart`

```dart
import 'api_client.dart';

class AppInitialization {
  static Future<void> initializeApp() async {
    // Initialize API Client
    const String baseUrl = 'http://192.168.x.x:5000/api'; // Change IP to your backend
    ApiClient().initialize(baseUrl: baseUrl);
    
    // Check backend health
    final isHealthy = await ApiClient().healthCheck();
    if (!isHealthy) {
      print('Warning: Backend is not accessible');
    }
  }
}
```

Then in `lib/main.dart`:

```dart
await AppInitialization.initializeApp();
```

### Step 3: Start Flutter App

```bash
cd c:\Users\xoaas\forensic_app

# Get dependencies
flutter pub get

# Run on device/emulator
flutter run
```

## API Usage Examples

### User Authentication

**Register:**
```dart
final result = await ApiClient().register(
  name: 'John Investigator',
  email: 'john@police.gov',
  password: 'secure_password',
  role: 'investigator',
);
```

**Login:**
```dart
final result = await ApiClient().login(
  email: 'john@police.gov',
  password: 'secure_password',
);
// Token is automatically stored
```

### Case Management

**Create Case:**
```dart
final caseResult = await ApiClient().createCase(
  caseNumber: 'CASE-2026-001',
  title: 'Robbery Investigation',
  description: 'Details here...',
  investigator: 'John Smith',
  location: 'Main Street',
  priority: 'high',
);
```

**Get All Cases:**
```dart
final result = await ApiClient().getAllCases();
final cases = result['cases']; // List of cases
```

**Update Case:**
```dart
await ApiClient().updateCase(
  caseId,
  status: 'in_progress',
  priority: 'critical',
);
```

### Suspect Management

**Create Suspect:**
```dart
final suspectResult = await ApiClient().createSuspect(
  name: 'John Doe',
  description: 'Height: 6ft, Black hair',
  caseId: caseId,
  imageUrl: 'https://s3.../image.jpg',
);
```

**Get Suspects:**
```dart
final result = await ApiClient().getSuspects(caseId);
final suspects = result['suspects'];
```

### Evidence Management

**Create Evidence:**
```dart
await ApiClient().createEvidence(
  type: 'photo',
  description: 'Crime scene photo #1',
  caseId: caseId,
  hash: 'sha256_hash_here',
);
```

## Architecture

### Backend Structure
```
models/          → Database schemas
├── User.js
├── Case.js
├── Suspect.js
├── Evidence.js
└── CaseNote.js

controllers/     → Business logic
├── authController.js
├── caseController.js
├── suspectController.js
└── evidenceController.js

routes/          → API endpoints
├── auth.js
├── cases.js
├── suspects.js
└── evidence.js

middleware/      → Request processing
├── auth.js       (JWT verification)
└── errorHandler.js
```

### Frontend Integration Points
- `lib/services/api_client.dart` - API communication
- `lib/services/cloud_storage_service.dart` - Local + cloud backup
- `lib/services/ai_speech_recognition_service.dart` - AI speech-to-text
- `lib/screens/suspects_screen.dart` - Syncs with backend
- `lib/screens/case_list_screen_modern.dart` - Displays backend data

## Data Flow

```
Flutter App
    ↓
Local Storage (SQLite/JSON)
    ↓ (sync)
API Client (http)
    ↓
Node.js Backend
    ↓
MongoDB Database
```

**Sync Strategy:**
1. All data stored locally first
2. Auto-sync to backend when connected
3. Auto-backup locally every 1 hour
4. Fallback to local data if backend unavailable

## Deployment

### Backend Deployment Options

**Option 1: Heroku (Free tier available)**
```bash
heroku create your-app-name
git push heroku main
```

**Option 2: AWS EC2**
- SSH into instance
- Install Node.js and MongoDB
- Clone repository
- Run with PM2 for process management

**Option 3: DigitalOcean**
- Use App Platform (easiest)
- Or deploy to Droplet manually

**Option 4: Local/On-Premise**
- Run on your police department server
- Behind VPN for security

### Update Flutter App for Production

In `lib/services/app_initialization.dart`:
```dart
const String baseUrl = 'https://your-backend-domain.com/api';
```

## Security Checklist

- [ ] Change JWT_SECRET in .env
- [ ] Enable HTTPS in production
- [ ] Set strong MongoDB password
- [ ] Use environment variables for all secrets
- [ ] Enable CORS only for your domain
- [ ] Implement rate limiting
- [ ] Regular backups of MongoDB
- [ ] SSL certificate for HTTPS
- [ ] User role permissions enforced
- [ ] Audit logging enabled

## Features Implemented

### ✅ Complete
- User authentication (JWT)
- Case management (CRUD)
- Suspect tracking with images
- Evidence chain of custody
- Local storage with auto-backup
- AI speech-to-text
- Modern UI design system
- Cloud storage integration ready

### 🔄 Ready to Implement
- Real-time WebSocket updates
- PDF report generation
- Email notifications
- SMS alerts
- Advanced search/filtering
- Case collaboration
- Admin dashboard
- Analytics & statistics

## Troubleshooting

### Backend Won't Start
```bash
# Check MongoDB is running
mongod

# Check port 5000 is available
netstat -ano | findstr :5000

# Clear node_modules
rm -r node_modules package-lock.json
npm install
```

### Connection Issues
- Check backend URL in Flutter app
- Verify Firebase/API endpoint
- Check firewall rules
- Test with: `curl http://localhost:5000/api/health`

### MongoDB Connection Error
```bash
# Make sure MongoDB is running
# Windows: mongod
# Mac: brew services start mongodb-community
# Linux: sudo systemctl start mongod

# Or use MongoDB Atlas cloud (free tier)
```

## Next Steps

1. **Deploy Backend**: Choose hosting option above
2. **Update Flutter App**: Set backend URL
3. **Test Integration**: Run through all features
4. **Set Up CI/CD**: Auto-deploy on git push
5. **Monitor & Log**: Set up error tracking
6. **Scale Database**: Add MongoDB replica set

## Support Resources

- **Flutter Documentation**: https://flutter.dev/docs
- **Express.js Guide**: https://expressjs.com
- **MongoDB University**: https://university.mongodb.com
- **API Design Best Practices**: https://restfulapi.net

## Contact & Support

For issues or questions:
1. Check README files in each directory
2. Review error logs in browser/terminal
3. Test endpoints with Postman
4. Enable debug logging in Flutter app

---

**Your forensic case management system is now ready for development and deployment!** 🚀
