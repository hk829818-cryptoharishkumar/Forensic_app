# Deployment Quick Start Guide

Choose your deployment path below based on your needs.

---

## Option 1: Local Testing (START HERE)

**Time**: 30 minutes | **Cost**: Free | **Complexity**: Easy

### Prerequisites
- Node.js installed
- MongoDB installed or MongoDB Atlas account
- Flutter installed and configured

### Steps

1. **Install MongoDB locally** (skip if using MongoDB Atlas)
   ```bash
   # Download from https://www.mongodb.com/try/download/community
   # Run installer and follow wizard
   # Verify: mongod --version
   ```

2. **Set up backend environment**
   ```bash
   cd c:\Users\xoaas\forensic_app_backend
   copy .env.example .env
   # Edit .env and set MongoDB URI:
   # MONGODB_URI=mongodb://localhost:27017/forensic_db
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Start backend server**
   ```bash
   npm run dev
   ```
   ✅ Should see: "Server running on port 5000" and "Connected to MongoDB"

5. **Test connection**
   ```bash
   curl http://localhost:5000/api/health
   ```
   ✅ Should return: `{"status":"OK"}`

6. **Start Flutter app**
   - Keep backend running in one terminal
   - Open new terminal in Flutter project
   ```bash
   flutter run
   ```

7. **Test registration**
   - Open app, create account with test email
   - Should complete successfully
   - Data saved to MongoDB

### Verify It Works
- [ ] Backend server starts without errors
- [ ] Health check endpoint responds
- [ ] Flutter app can register new user
- [ ] Can create a test case
- [ ] Data persists after app restart

---

## Option 2: DigitalOcean Deployment (RECOMMENDED FOR PRODUCTION)

**Time**: 1-2 hours | **Cost**: $6-12/month | **Complexity**: Medium

### Why DigitalOcean?
✅ Perfect for police departments (steady cost, no surprises)
✅ Easy deployment from GitHub
✅ Scalable when you need it
✅ Good documentation and support
✅ Your data stays organized

### Prerequisites
- DigitalOcean account (sign up at https://www.digitalocean.com)
- Backend code pushed to GitHub
- MongoDB Atlas account (https://www.mongodb.com/cloud/atlas)

### Steps

1. **Push code to GitHub**
   ```bash
   cd c:\Users\xoaas\forensic_app_backend
   git init
   git add .
   git commit -m "Initial backend commit"
   git remote add origin https://github.com/YOUR_USERNAME/forensic_backend.git
   git branch -M main
   git push -u origin main
   ```

2. **Set up MongoDB Atlas**
   - Create cluster on MongoDB Atlas (free tier available)
   - Get connection string (looks like: `mongodb+srv://user:pass@cluster.mongodb.net/...`)
   - Copy to clipboard

3. **Create DigitalOcean App**
   - Log in to DigitalOcean
   - Click "Create" → "App Platform"
   - Select "GitHub"
   - Authorize and select your forensic_backend repository
   - DigitalOcean auto-detects Node.js
   - Click "Edit Plan" (optional, adjust resource size)
   - Continue to environment variables

4. **Set Environment Variables**
   - Add these variables in DigitalOcean:
   ```
   MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/forensic_db
   JWT_SECRET=your_super_secret_key_change_this
   NODE_ENV=production
   PORT=8080
   ```

5. **Deploy**
   - Click "Create Resources"
   - Wait 3-5 minutes for deployment
   - You'll get a public URL (e.g., https://forensic-backend-abc123.ondigitalocean.app)

6. **Update Flutter App**
   - Edit `lib/services/api_client.dart`
   - Change `_baseUrl`:
   ```dart
   static const String _baseUrl = 'https://forensic-backend-abc123.ondigitalocean.app/api';
   ```
   - Rebuild and deploy app

### Verify Deployment
```bash
curl https://your-app-url.ondigitalocean.app/api/health
```
✅ Should return: `{"status":"OK"}`

### Ongoing Maintenance
- DigitalOcean auto-deploys on git push
- Monitor app performance in dashboard
- Set up alerts if needed
- Backup MongoDB Atlas regularly

---

## Option 3: Heroku Deployment (FAST SETUP - NO FREE TIER)

**Time**: 30 minutes | **Cost**: $7-50/month (no free tier) | **Complexity**: Easy

### Prerequisites
- Heroku account (https://www.heroku.com)
- Heroku CLI installed
- MongoDB Atlas account
- Code pushed to GitHub

### Steps

1. **Install Heroku CLI**
   ```bash
   # Download from https://devcenter.heroku.com/articles/heroku-cli
   # Verify: heroku --version
   ```

2. **Login to Heroku**
   ```bash
   heroku login
   ```

3. **Create Heroku app**
   ```bash
   cd c:\Users\xoaas\forensic_app_backend
   heroku create forensic-app-backend
   ```

4. **Add MongoDB**
   ```bash
   heroku addons:create mongolab
   ```

5. **Set environment variables**
   ```bash
   heroku config:set JWT_SECRET=your_secret_key
   heroku config:set NODE_ENV=production
   ```

6. **Deploy**
   ```bash
   git push heroku main
   ```
   Wait for deployment to complete (~2 minutes)

7. **Test deployment**
   ```bash
   heroku open
   # Browser opens your app's home page
   # Test API: https://forensic-app-backend.herokuapp.com/api/health
   ```

### Update Flutter App
```dart
static const String _baseUrl = 'https://forensic-app-backend.herokuapp.com/api';
```

### Verify
```bash
curl https://forensic-app-backend.herokuapp.com/api/health
```

---

## Option 4: AWS EC2 Deployment (MOST FLEXIBLE)

**Time**: 2-3 hours | **Cost**: Free tier (1 year), then ~$10-20/month | **Complexity**: Hard

### Prerequisites
- AWS account
- MongoDB Atlas account
- Knowledge of SSH and Linux basics

### Overview
1. Launch EC2 instance (Ubuntu 22.04)
2. Install Node.js and dependencies
3. Configure MongoDB connection
4. Deploy backend using PM2 process manager
5. Set up domain/IP pointing to instance
6. Configure SSL certificate

### Detailed Steps (Simplified)

1. **Launch EC2 Instance**
   - Log in to AWS Console
   - Go to EC2 → Instances → Launch Instance
   - Select Ubuntu 22.04 (free tier eligible)
   - Instance type: t2.micro (free tier)
   - Create key pair (download .pem file safely)
   - Allow HTTP (80) and HTTPS (443) in security group
   - Launch instance

2. **Connect to instance**
   ```bash
   # On your computer
   ssh -i "your-key.pem" ubuntu@your-instance-ip
   ```

3. **Install Node.js**
   ```bash
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt-get install -y nodejs
   node --version
   ```

4. **Clone your backend**
   ```bash
   git clone https://github.com/YOUR_USERNAME/forensic_backend.git
   cd forensic_backend
   npm install
   ```

5. **Install PM2 (process manager)**
   ```bash
   sudo npm install -g pm2
   pm2 start server.js --name "forensic-backend"
   pm2 save
   ```

6. **Set environment variables**
   ```bash
   nano .env
   # Add your MongoDB URI and JWT secret
   # Ctrl+X to save
   ```

7. **Set up SSL with Let's Encrypt** (optional but recommended)
   ```bash
   sudo apt-get install certbot
   ```

### Access Your App
- Public URL: `http://your-instance-ip:5000/api/health`
- Or domain: `http://your-domain.com/api/health`

### Considerations
- Need to manage server patches and updates
- Requires SSH access and Linux knowledge
- Best for organizations with IT support

---

## Deployment Comparison

| Feature | Local | DigitalOcean | Heroku | AWS |
|---------|-------|--------------|--------|-----|
| Setup Time | 30 min | 1 hour | 30 min | 2+ hrs |
| Cost | Free | $6/mo | $7+/mo | $0-20/mo |
| Difficulty | Easy | Medium | Easy | Hard |
| Auto-Scale | No | Yes | Yes | Yes |
| Maintenance | None | Low | Low | High |
| Best For | Testing | Production | Quick demo | Enterprise |
| Data Privacy | Local | Good | Good | Best |

---

## Recommended Path for Police Department

### Development Phase (Local Testing)
1. Use local MongoDB
2. Test all features locally
3. Get team feedback

### Pilot Phase (Small Team Testing)
1. Deploy to DigitalOcean
2. Limited user accounts
3. Test in real environment
4. Gather feedback

### Production Phase (Department-wide)
1. DigitalOcean (recommended) or AWS
2. Proper domain name
3. SSL/HTTPS certificate
4. MongoDB Atlas or managed database
5. Team training
6. Gradual rollout to all units

---

## Monitoring After Deployment

### Key Metrics to Track
- ✅ Backend uptime (target: 99.9%)
- ✅ Response time (target: <200ms)
- ✅ Database size (grow over time)
- ✅ User count
- ✅ Cases created per day

### Tools for Monitoring
- **Uptime**: UptimeRobot.com (free)
- **Logs**: DigitalOcean dashboard
- **Errors**: Sentry.io or Rollbar
- **Performance**: New Relic or Datadog

---

## Security Checklist Before Production

- [ ] Change `JWT_SECRET` to strong random string
- [ ] Set `NODE_ENV=production`
- [ ] Use HTTPS (SSL certificate)
- [ ] Configure MongoDB backups
- [ ] Set up firewall rules
- [ ] Enable error logging
- [ ] Test with real user accounts
- [ ] Document admin procedures
- [ ] Plan disaster recovery
- [ ] Get department IT approval

---

## Rollback Plan

If something goes wrong:

1. **Local**: Kill `npm run dev`, check logs, fix code, restart
2. **DigitalOcean**: GitHub → Revert commit → Auto-redeploy
3. **Heroku**: `heroku rollback` (goes to previous version)
4. **AWS**: SSH to instance, check PM2 logs, restart app

---

## Getting Help

1. **Technical Issues**: Check logs in respective platform dashboard
2. **MongoDB Issues**: Check MongoDB Atlas console
3. **API Issues**: Test with Postman first
4. **Network Issues**: Check firewall and security groups
5. **Flutter Issues**: Run `flutter doctor` and check device logs

---

## Next Steps

1. **Immediate**: Deploy locally and test (30 minutes)
2. **This week**: Choose production platform and deploy (1-2 hours)
3. **This month**: Get team using the system (training + support)
4. **Ongoing**: Monitor, update, collect feedback

---

**Ready to deploy?**

1. **Start local**: Follow "Option 1: Local Testing"
2. **Then pick your platform**: DigitalOcean recommended for police
3. **Document your setup**: Keep notes for team reference
4. **Train your team**: Show them how to use the system

**Questions?** See documentation files or reach out to development team.

