# Node.js Setup & Backend Access Control Guide

## 🎯 Overview

This guide covers:
1. Installing and configuring Node.js
2. Setting up the backend server
3. Implementing role-based access control (RBAC)
4. Testing authorized access

---

## Part 1: Node.js Installation & Setup

### Step 1: Download Node.js

**Official Website**: https://nodejs.org/

**Recommended Version**: LTS (Long Term Support)
- Current LTS: v20.x or v22.x
- Stable and production-ready

### Step 2: Install Node.js

1. Download installer for Windows (`.msi` file)
2. Run the installer
3. Accept license agreement
4. Choose "Install for all users" (recommended)
5. Use default installation path
6. Check box: "Automatically install necessary tools"
7. Click Install

**Installation takes 2-3 minutes**

### Step 3: Verify Installation

Open PowerShell and run:
```powershell
node --version
npm --version
```

Expected output:
```
v20.x.x  (or v22.x.x)
10.x.x
```

### Step 4: Update npm (Optional but recommended)

```powershell
npm install -g npm@latest
```

---

## Part 2: Backend Server Setup

### Step 1: Navigate to Backend Folder

```powershell
cd c:\Users\xoaas\forensic_app_backend
```

### Step 2: Install Dependencies

```powershell
npm install
```

This installs all packages from `package.json`:
- Express.js (web framework)
- MongoDB driver
- JWT authentication
- bcryptjs (password hashing)
- Morgan (logging)
- Helmet (security headers)
- CORS (cross-origin support)

**Takes 1-2 minutes**

### Step 3: Create `.env` Configuration File

**From `.env.example`**:
```powershell
copy .env.example .env
```

**Edit `.env` file** with your settings:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/forensic_db
# For MongoDB Atlas (cloud):
# MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/forensic_db

# JWT Authentication
JWT_SECRET=your_super_secret_key_here_change_this
JWT_EXPIRE=7d

# Access Control
ADMIN_EMAIL=admin@police.gov
SUPERVISOR_EMAILS=supervisor1@police.gov,supervisor2@police.gov

# Server Security
CORS_ORIGIN=http://192.168.1.100:3000
```

### Step 4: Start Backend Server

```powershell
npm run dev
```

**Expected output**:
```
✅ Server running on port 5000
✅ MongoDB connected to forensic_db
✅ API listening at http://localhost:5000/api
```

**Keep terminal open** - server runs in foreground

---

## Part 3: Role-Based Access Control (RBAC)

### User Roles

| Role | Permissions | Examples |
|------|------------|----------|
| **Investigator** | Read/write own cases | Create cases, add evidence |
| **Supervisor** | Read/write team cases | Approve cases, reassign |
| **Admin** | Full access | Manage users, system config |

### Authentication Flow

```
1. User Registers/Logs In
   ↓
2. Backend validates credentials (bcrypt)
   ↓
3. JWT token created with role embedded
   ↓
4. Token sent to Flutter app
   ↓
5. App stores token securely (SecureStorage)
   ↓
6. Token included in all API requests
   ↓
7. Backend validates token and role
   ↓
8. Access granted/denied based on permissions
```

### JWT Token Structure

```json
{
  "userId": "507f1f77bcf86cd799439011",
  "email": "investigator@police.gov",
  "role": "investigator",
  "department": "Homicide",
  "iat": 1704067200,
  "exp": 1704672000
}
```

---

## Part 4: Testing Backend Access

### Test 1: Health Check

**URL**: http://localhost:5000/api/health

**Response**:
```json
{
  "status": "ok",
  "timestamp": "2024-01-27T12:00:00Z",
  "version": "1.0.0"
}
```

### Test 2: User Registration

**Method**: POST  
**URL**: http://localhost:5000/api/auth/register

**Request Body**:
```json
{
  "name": "John Investigator",
  "email": "john@police.gov",
  "password": "SecurePassword123!",
  "role": "investigator",
  "badge": "INV-12345",
  "department": "Homicide"
}
```

**Response**:
```json
{
  "success": true,
  "message": "User registered successfully",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Investigator",
    "email": "john@police.gov",
    "role": "investigator"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Test 3: User Login

**Method**: POST  
**URL**: http://localhost:5000/api/auth/login

**Request Body**:
```json
{
  "email": "investigator@police.gov",
  "password": "SecurePassword123!"
}
```

**Response**:
```json
{
  "success": true,
  "message": "Login successful",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Investigator",
    "email": "investigator@police.gov",
    "role": "investigator"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Test 4: Create Case (Requires Authorization)

**Method**: POST  
**URL**: http://localhost:5000/api/cases

**Headers**:
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
```

**Request Body**:
```json
{
  "caseNumber": "CASE-2024-001",
  "title": "Robbery Investigation",
  "description": "Suspected robbery at downtown store",
  "investigator": "John Investigator",
  "priority": "high"
}
```

**Response** (if authorized):
```json
{
  "success": true,
  "message": "Case created successfully",
  "case": {
    "_id": "507f1f77bcf86cd799439012",
    "caseNumber": "CASE-2024-001",
    "title": "Robbery Investigation",
    "status": "active",
    "createdAt": "2024-01-27T12:00:00Z"
  }
}
```

**Response** (if NOT authorized):
```json
{
  "success": false,
  "message": "Unauthorized: Invalid or missing token",
  "status": 401
}
```

---

## Part 5: Testing with Postman

### Step 1: Import Collection

1. Open Postman
2. Import file: `Postman_Collection.json`
3. Collection appears in left sidebar

### Step 2: Create Environment

1. Click "Environments"
2. Create new environment
3. Add variables:

```
Variable: base_url
Value: http://localhost:5000/api

Variable: token
Value: (leave blank - will be set after login)

Variable: user_email
Value: investigator@police.gov

Variable: user_password
Value: SecurePassword123!
```

### Step 3: Test Endpoints

**Order to test**:
1. POST `/auth/register` - Create new user
2. POST `/auth/login` - Get token
3. POST `/cases` - Create case (requires token)
4. GET `/cases` - List cases (requires token)
5. POST `/suspects` - Add suspect
6. POST `/evidence` - Add evidence

---

## Part 6: Troubleshooting

### Problem: "Cannot find command: npm"

**Solution**:
1. Restart PowerShell
2. Or restart computer
3. Or add Node.js to PATH manually

### Problem: "MongoDB connection failed"

**Solution**:
1. Ensure MongoDB is running (if local)
2. Check `MONGODB_URI` in `.env`
3. For Atlas: verify IP whitelist

### Problem: "Port 5000 already in use"

**Solution**:
```powershell
# Find process using port 5000
netstat -ano | findstr :5000

# Kill process (replace PID)
taskkill /PID 12345 /F

# Or change PORT in .env
```

### Problem: "JWT token invalid"

**Solution**:
1. Verify token in Authorization header
2. Token format: `Bearer <token>`
3. Not: `Bearer token: <token>`
4. Check token hasn't expired

### Problem: "Access Denied - Role not authorized"

**Solution**:
1. Check user's role: `investigator`, `supervisor`, `admin`
2. Only admin can delete users
3. Only supervisor can reassign cases
4. Investigators can only see their own cases

---

## Part 7: Security Best Practices

### 1. Secure .env File
- **Never commit `.env` to Git**
- Add to `.gitignore`
- Keep backup safe

### 2. Strong Passwords
- Minimum 12 characters
- Mix of uppercase, lowercase, numbers, symbols
- Don't reuse passwords

### 3. JWT Secret
- Use long, random string
- Change quarterly
- Don't share with anyone

### 4. HTTPS in Production
- Use SSL certificate
- Enable HTTPS only
- Force redirects

### 5. Database Backups
- Backup daily
- Test restores monthly
- Keep offsite copy

---

## Part 8: Production Deployment

### For Windows Server

```powershell
# Install PM2 (process manager)
npm install -g pm2

# Start backend with PM2
pm2 start server.js --name "forensic_api"

# Auto-restart on server reboot
pm2 startup
pm2 save
```

### For Linux (AWS, DigitalOcean, etc.)

```bash
# SSH into server
ssh user@your_server.com

# Clone repository
git clone https://github.com/your_org/forensic_app_backend.git

# Install Node.js
curl -sL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install nodejs

# Install PM2
sudo npm install -g pm2

# Setup environment
cp .env.example .env
# Edit .env with production values

# Install dependencies
npm install

# Start server
pm2 start server.js --name "forensic_api"
```

---

## Part 9: Monitoring & Logs

### View Live Logs

```powershell
# Start server with logging
npm run dev

# In separate terminal, check logs
npm run logs
```

### Check Server Health

```powershell
# Ping health endpoint
curl http://localhost:5000/api/health
```

**Response**:
```json
{ "status": "ok" }
```

---

## Checklist: Backend Setup Complete

- [ ] Node.js installed (`node --version` works)
- [ ] npm installed (`npm --version` works)
- [ ] Backend folder: `c:\Users\xoaas\forensic_app_backend`
- [ ] `.env` file created with settings
- [ ] Dependencies installed: `npm install`
- [ ] Server starts: `npm run dev`
- [ ] Health check works: `http://localhost:5000/api/health`
- [ ] MongoDB connected
- [ ] Can register user
- [ ] Can login user
- [ ] Can create case (with token)
- [ ] Token validation working
- [ ] RBAC enforced

---

## 🎯 Next Steps

1. **Install Node.js** - Visit nodejs.org
2. **Setup backend** - Follow Part 2 above
3. **Test endpoints** - Use Postman collection
4. **Update Flutter app** - Set IP to your computer
5. **Deploy app** - Run `flutter run -d CPH2665`
6. **Test authorized access** - Create case via app

---

## 📚 Related Documentation

- `BACKEND_API_INTEGRATION.md` - Full API methods
- `API_DOCUMENTATION.md` - Endpoint reference
- `BACKEND_SETUP_GUIDE.md` - Original setup
- `QUICK_REFERENCE.md` - Commands reference

---

**Status**: ✅ **Complete Setup Guide**

Your backend is now secure with role-based access control. Only authorized users can access and modify case data! 🔐
