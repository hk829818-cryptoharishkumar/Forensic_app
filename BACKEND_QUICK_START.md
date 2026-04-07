# Quick Start - Backend Server Setup

## 🚀 Start Backend in 3 Steps

### Step 1: Check Node.js Installation
```powershell
node --version
npm --version
```

If commands not found, install Node.js from: https://nodejs.org/

### Step 2: Start Backend Server
```powershell
cd c:\Users\xoaas\forensic_app_backend
npm install    # First time only
npm run dev
```

### Step 3: Verify It's Running
Open browser and visit: **http://localhost:5000/api/health**

Expected response:
```json
{ "status": "ok", "message": "Server is running" }
```

---

## 📱 Connect Flutter App

### Update IP Address in Flutter App

1. Get your computer's IP:
```powershell
ipconfig
```
Look for: `IPv4 Address: 192.168.x.x`

2. Edit `lib/main.dart` line 13:
```dart
ApiClient().initialize(
  baseUrl: 'http://YOUR_IP:5000/api',  // Replace with your IP
);
```

3. Save and rebuild:
```powershell
cd c:\Users\xoaas\forensic_app
flutter run -d CPH2665
```

---

## ✅ Test Connection

1. Open app on device
2. Look for "Backend Ready" badge in top bar
3. Create a test case
4. Refresh to see it synced

---

## 🔐 Test Credentials

```
Email: investigator@police.gov
Password: SecurePassword123!
```

---

## 🛑 Stop Backend

Press `Ctrl+C` in the terminal running the backend.

---

## 📋 Backend Running Checklist

- [ ] Node.js installed
- [ ] Backend started with `npm run dev`
- [ ] Health check working: http://localhost:5000/api/health
- [ ] IP address found (192.168.x.x)
- [ ] Flutter app updated with correct IP
- [ ] App shows "Backend Ready" badge

---

**Done!** Your forensic case management system is now connected to the backend. 🎉
