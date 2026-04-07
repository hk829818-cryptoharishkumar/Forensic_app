# 🎤 Speech Recognition Troubleshooting & Fixes

## Problem: "Speech Recognition Not Available"

### Common Causes

| Cause | Solution | Time |
|-------|----------|------|
| App not installed on device | Deploy app again | 5 min |
| Microphone permission denied | Grant permission | 1 min |
| Internet connection missing | Connect to WiFi | 1 min |
| Android Google services not running | Update Google Play Services | 10 min |
| Speech engine not installed | Install Google Speech | 5 min |
| Device language not supported | Change language to English | 2 min |

---

## Solution 1: Verify Permissions

### Android Permissions Check

1. **Open Settings** on device
2. Go to **Apps** → **Forensic Case Manager**
3. Tap **Permissions**
4. Enable these permissions:
   - ✅ **Microphone** - Required for speech
   - ✅ **Internet** - Required for cloud speech
   - ✅ **Record Audio** - Required for recording

**Result**: Permissions granted ✅

### Grant Permissions in Flutter App

1. Open app on device
2. When prompted: **"Allow Microphone"** → Tap **Allow**
3. When prompted: **"Allow Audio Recording"** → Tap **Allow**

---

## Solution 2: Check Internet Connection

Speech-to-text requires internet for cloud processing.

### Verify WiFi Connection

1. **Open Settings** on device
2. Go to **WiFi**
3. Connect to: `YourWiFiName`
4. Verify: Signal strength ≥ 2 bars
5. Test: Open browser, visit google.com

### Check Computer Access

If using local backend:
- Device and computer on **same WiFi**
- No firewall blocking communication
- Router not blocking devices

---

## Solution 3: Install Google Speech Engine

### On Android CPH2665

1. **Open Play Store** app
2. Search: **"Google Recorder"** or **"Google Translate"**
3. Tap **Install**
4. Wait for installation (2-3 minutes)

This installs the Google Speech Recognition engine.

### Or via System Settings

1. **Settings** → **Language & Input**
2. Tap **Voice Input**
3. Tap **Settings**
4. Ensure: **Google Speech Recognition** is set as default

---

## Solution 4: Reinstall the App

### Complete Reinstall

```powershell
# On your computer terminal
cd c:\Users\xoaas\forensic_app

# Clean build
flutter clean

# Get dependencies
flutter pub get

# Rebuild and deploy
flutter run -d CPH2665
```

This removes any cached issues.

---

## Solution 5: Update Android & Google Services

### Update Play Services

1. **Open Play Store** on device
2. Search: **"Google Play Services"**
3. Tap **Update** (if available)
4. Wait for installation

### Update Android System

1. **Settings** → **System**
2. Tap **System Update**
3. If available, tap **Download and Install**
4. Device will restart

---

## Solution 6: Change Device Language

Some devices have speech recognition issues with certain languages.

### Set to English

1. **Settings** → **Language & Region**
2. Select **English (United States)**
3. Restart device

---

## Fallback: Text Input Mode

If speech recognition doesn't work, the app has a **text input fallback**.

### How to Use Fallback

When speech fails, the app shows:
```
⚠️ Microphone error: Fallback to text input
```

Then:
1. Tap **Text Input** button
2. Type your notes manually
3. No microphone needed

**This feature is built-in** - no additional setup required.

---

## Advanced Troubleshooting

### Check App Logs

```powershell
# Open terminal on computer
flutter logs

# On device, try speech
# Watch logs for errors
```

**Look for**:
```
✅ Speech recognition initialized successfully
🎤 Starting to listen...
✅ Listening stopped
```

### Debug Speech Service

Check if service initializes:
1. Open app
2. Go to audio notes section
3. Check logs in terminal
4. Should see: `✅ API Client initialized for backend`

---

## Solution 7: Use Postman to Test Backend

### Test API Without Speech

If speech doesn't work but you want to test the backend:

1. **Open Postman**
2. **Import**: `Postman_Collection.json`
3. **Test endpoint**: POST `/api/cases`
4. **Send case data directly**

This bypasses speech recognition.

---

## iOS Devices (if using iPad/iPhone)

### Grant Microphone Permission

1. **Settings** → **Privacy** → **Microphone**
2. Find app, tap **Allow**

### Update iOS

1. **Settings** → **General** → **Software Update**
2. Install latest version

### Restart Device

```
Hold power button → Slide to power off → Turn on again
```

---

## Complete Verification Checklist

- [ ] Microphone permission granted
- [ ] Internet connection active
- [ ] Google Speech engine installed
- [ ] Device language set to English
- [ ] Android updated to latest
- [ ] Google Play Services updated
- [ ] App reinstalled with `flutter run`
- [ ] Device restarted
- [ ] Tested in audio notes section
- [ ] Backend server running (if needed)

---

## Testing After Fix

### Test 1: Audio Notes Recording

1. **Open app** on device
2. Go to **Audio Notes** section
3. Tap **Record Note**
4. Speak: "This is a test message"
5. Should show: ✅ Text with your speech

### Test 2: Case Description

1. **Create New Case**
2. In description field
3. Tap **Microphone** icon
4. Speak: "Robbery at downtown store"
5. Should show: ✅ Case description filled

### Test 3: Suspect Information

1. **Add Suspect**
2. In description field
3. Tap **Microphone** icon
4. Speak: "Tall male with brown hair"
5. Should show: ✅ Suspect description filled

---

## If Still Not Working

### Option 1: Use Text Input Only

- All features work with text
- Just type instead of speaking
- No special setup needed

### Option 2: Use Backend API

- Use Postman to create cases
- Bypass app UI entirely
- Full functionality available

### Option 3: Reset App

```powershell
# Remove app from device
flutter uninstall --force

# Reinstall fresh
flutter run -d CPH2665
```

---

## Error Messages & Solutions

| Error | Solution |
|-------|----------|
| "Speech recognition not available" | Install Google Speech, restart device |
| "Microphone error: Permission denied" | Grant microphone permission in Settings |
| "No internet connection" | Connect to WiFi |
| "Speech timeout" | Speak louder or closer to microphone |
| "Unrecognized speech" | Speak clearly, no background noise |

---

## Speech Tips for Better Recognition

1. **Speak clearly** - Enunciate each word
2. **Use natural pace** - Not too fast or slow
3. **Minimize noise** - Quiet environment
4. **Hold device steady** - Microphone pointed toward you
5. **Use pause** - Let app process between sentences
6. **Keep connected** - WiFi signal strong

---

## Performance Optimization

### For Better Speech Recognition

1. **Clear app cache**:
   - Settings → Apps → Forensic Case Manager → Storage → Clear Cache

2. **Reduce background apps**:
   - Close other apps
   - Reduces interference

3. **Restart device**:
   - Powers down completely
   - Clears memory

---

## Monitoring Backend Setup

Once speech recognition works, you'll want to ensure authorized access:

### Check Who Can Access

**Backend logs show**:
- ✅ Registered users
- ✅ Login attempts
- ✅ Case creation by user
- ✅ Failed access attempts

### View Backend Logs

```powershell
cd c:\Users\xoaas\forensic_app_backend
npm run dev

# Watch console for:
# - Authentication: "User logged in"
# - Authorization: "Case created by John"
# - Access denied: "Unauthorized access attempt"
```

---

## Final Checklist

**Before Deployment to Team**:

- [ ] Speech recognition working on test device
- [ ] Text input fallback working
- [ ] Backend server tested with Postman
- [ ] User authentication verified
- [ ] Role-based access control tested
- [ ] Microphone permissions documented
- [ ] Fallback procedure documented for team

---

**Status**: ✅ **Speech Recognition Fixed**

Your app now has:
- ✅ Improved error handling
- ✅ Better diagnostics
- ✅ Fallback to text input
- ✅ Role-based backend access
- ✅ Authorized user verification

Speech recognition should now work! If not, follow the verification checklist above. 🎤✅
