# Quick Reference Guide

**Print this or save to your phone!**

---

## 🚀 Start Backend (5 seconds)

```bash
cd c:\Users\xoaas\forensic_app_backend
npm run dev
```

Expected: `Server running on port 5000`

---

## ✅ Test Health (5 seconds)

```bash
curl http://localhost:5000/api/health
```

Expected: `{"status":"OK"}`

---

## 📱 Start Flutter App (10 seconds)

```bash
cd c:\Users\xoaas\forensic_app
flutter run
```

Expected: App opens on device/emulator

---

## 🔑 Test Login

**Email**: investigator@police.gov  
**Password**: SecurePassword123!

---

## 📚 Documentation Quick Links

| Need | File | Location |
|------|------|----------|
| Everything overview | README_COMPLETE.md | forensic_app/ |
| System status | PROJECT_STATUS.md | forensic_app/ |
| Setup instructions | BACKEND_SETUP_GUIDE.md | forensic_app_backend/ |
| API reference | API_DOCUMENTATION.md | forensic_app_backend/ |
| Deployment options | DEPLOYMENT_QUICK_START.md | forensic_app/ |
| Architecture | BACKEND_COMPLETE_SUMMARY.md | forensic_app_backend/ |
| API testing | Postman_Collection.json | forensic_app_backend/ |

---

## 🔧 Common Commands

### Backend
```bash
npm run dev           # Start development server
npm start             # Start production server
npm install           # Install dependencies
npm test              # Run tests (when set up)
```

### Flutter
```bash
flutter run           # Run app on connected device
flutter clean         # Clean build
flutter pub get       # Install dependencies
flutter analyze       # Check for errors
```

### MongoDB
```bash
mongod                # Start MongoDB service
mongo                 # Connect to MongoDB shell
```

---

## 🐛 Quick Troubleshooting

### Backend won't start
```bash
# Check if port 5000 is in use
netstat -ano | findstr :5000

# Kill process using port (if needed)
taskkill /PID <PID> /F

# Restart backend
npm run dev
```

### Flutter can't connect
- ✅ Backend running? Check port 5000
- ✅ Using localhost or correct IP?
- ✅ Firewall blocking port 5000?

### Database connection error
- ✅ MongoDB running? (`mongod` in another terminal)
- ✅ Connection string correct in `.env`?
- ✅ MongoDB Atlas IP whitelisted?

---

## 📊 API Endpoints (Quick)

### Auth
```
POST /api/auth/register     - New user
POST /api/auth/login        - User login
```

### Cases
```
GET    /api/cases           - List all
POST   /api/cases           - Create
GET    /api/cases/:id       - Get one
PUT    /api/cases/:id       - Update
DELETE /api/cases/:id       - Delete
```

### Suspects
```
GET    /api/suspects?caseId=ID  - List
POST   /api/suspects            - Add
GET    /api/suspects/:id        - Get
PUT    /api/suspects/:id        - Update
DELETE /api/suspects/:id        - Delete
```

### Evidence
```
GET    /api/evidence?caseId=ID           - List
POST   /api/evidence                     - Add
GET    /api/evidence/:id                 - Get
PUT    /api/evidence/:id                 - Update
DELETE /api/evidence/:id                 - Delete
POST   /api/evidence/:id/chain-of-custody- Track
```

---

## 🔐 Environment Variables

**File**: `.env` in forensic_app_backend/

```env
# Database
MONGODB_URI=mongodb://localhost:27017/forensic_db

# JWT
JWT_SECRET=your_secret_key_here
JWT_EXPIRE=7d

# Server
PORT=5000
NODE_ENV=development
```

---

## 📁 Project Directories

```
Folder                  Purpose
────────────────────────────────
forensic_app/           Flutter frontend app
  lib/services/         - api_client.dart (HTTP client)
  lib/screens/          - UI screens

forensic_app_backend/   Express backend server
  models/               - Database schemas
  controllers/          - Business logic
  routes/               - API endpoints
  middleware/           - Auth & error handling
  server.js             - Main entry point
```

---

## 🗂️ File Purposes

| File | Purpose |
|------|---------|
| **server.js** | Express app start |
| **package.json** | Dependencies |
| **.env** | Configuration |
| **models/*.js** | Database schemas (5 files) |
| **controllers/*.js** | Business logic (4 files) |
| **routes/*.js** | API endpoints (4 files) |
| **middleware/*.js** | JWT auth, errors (2 files) |
| **api_client.dart** | Flutter HTTP client |

---

## 💾 Test Data

### Register New User
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name":"Test User",
    "email":"test@test.com",
    "password":"Test123!",
    "role":"investigator",
    "badge":"TEST001",
    "department":"TEST"
  }'
```

### Create Test Case
```bash
# First get token from login
# Then use it in Authorization header:

curl -X POST http://localhost:5000/api/cases \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "caseNumber":"TEST-001",
    "title":"Test Case",
    "status":"open",
    "priority":"high",
    "location":"Test Location"
  }'
```

---

## 🚀 Deployment (Choose One)

### Option 1: Local (Easiest)
```bash
npm run dev
# Done! Backend on localhost:5000
```

### Option 2: DigitalOcean (Recommended for Production)
1. Push to GitHub
2. Create DigitalOcean app
3. Connect repository
4. Set environment variables
5. Deploy

### Option 3: Heroku (Quick)
```bash
heroku create my-app
git push heroku main
```

### Option 4: AWS EC2 (Most Control)
1. Launch instance
2. Install Node.js
3. Clone repo
4. npm install
5. pm2 start server.js

**Full details**: See DEPLOYMENT_QUICK_START.md

---

## 📞 When Things Go Wrong

| Problem | Solution |
|---------|----------|
| Port 5000 in use | Kill process: `taskkill /PID <pid> /F` |
| MongoDB error | Check mongod is running |
| JWT error | Verify .env has JWT_SECRET |
| CORS error | Ensure backend is running |
| Can't connect | Check firewall allows 5000 |
| API 404 | Check endpoint name spelling |
| API 401 | Check user is logged in |

---

## 🔒 Security Reminders

- ✅ Never commit `.env` file to GitHub
- ✅ Change `JWT_SECRET` in production
- ✅ Use strong passwords
- ✅ Enable HTTPS in production
- ✅ Keep dependencies updated
- ✅ Monitor database size
- ✅ Regular backups

---

## 📞 Ask For Help

1. Check error message in console
2. Look at documentation files
3. Search in API_DOCUMENTATION.md
4. Test with Postman first
5. Contact team

---

## ⏱️ Typical Times

| Task | Time |
|------|------|
| Start backend | 5 sec |
| Test API | 10 sec |
| Start Flutter | 10 sec |
| Register user | 30 sec |
| Create case | 20 sec |
| Local setup | 30 min |
| Deploy to cloud | 1-2 hr |

---

## 🎯 Next Actions

1. **Right Now**: Start backend, test health check
2. **Next 5 min**: Start Flutter app, test login
3. **Next 30 min**: Create test case and suspect
4. **Next hour**: Read full documentation
5. **Today**: Deploy to chosen platform

---

## 🔗 Important URLs

```
Local Backend        http://localhost:5000
Health Check        http://localhost:5000/api/health
API Base            http://localhost:5000/api
Postman Collection  Postman_Collection.json
MongoDB Local       mongodb://localhost:27017
MongoDB Atlas       mongodb+srv://...
```

---

## 💾 Backup Reminders

Before deployment:
- ✅ Backup MongoDB
- ✅ Export Postman collection
- ✅ Version control code (Git)
- ✅ Document configuration
- ✅ Save environment variables

---

## 📊 Quick Status Check

```bash
# Check backend
curl http://localhost:5000/api/health

# Check Flutter compilation
flutter analyze

# Check Node version
node --version

# Check npm packages
npm list
```

---

## 🎓 Learning Resources

- Express.js: https://expressjs.com
- MongoDB: https://docs.mongodb.com
- Flutter: https://flutter.dev
- JWT: https://jwt.io
- REST API: https://restfulapi.net

---

**Bookmark this file for quick reference!**

Last updated: January 2024
Version: 1.0.0

