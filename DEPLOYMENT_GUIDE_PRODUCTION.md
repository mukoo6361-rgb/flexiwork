# 🚀 PRODUCTION DEPLOYMENT GUIDE

## ✅ PRE-DEPLOYMENT CHECKLIST

- [x] Backend uses `process.env.PORT`
- [x] Backend uses `process.env.FRONTEND_URL` for CORS
- [x] Prisma schema uses PostgreSQL with `env("DATABASE_URL")`
- [x] Frontend uses `VITE_API_BASE_URL` environment variable
- [x] All secrets in environment variables (not hardcoded)
- [x] `.gitignore` excludes `.env` files

---

## 📋 DEPLOYMENT PLAN

### **Stack:**
- **Frontend:** Vercel (Free Tier)
- **Backend:** Render (Free Tier)
- **Database:** Render PostgreSQL (Free Tier)

### **Total Cost:** $0/month

---

## 🔧 STEP 1: BACKEND DEPLOYMENT (Render)

### **1.1 Create Render Account**
1. Go to [render.com](https://render.com)
2. Sign up with GitHub (free)
3. Authorize Render to access your repository

### **1.2 Create PostgreSQL Database**
1. Click "New +" → "PostgreSQL"
2. **Name:** `flexiwork-db`
3. **Database:** `flexiwork`
4. **User:** (auto-generated)
5. **Region:** Oregon (or closest to you)
6. **Plan:** Free
7. Click "Create Database"
8. **Wait 2-3 minutes** for database to provision
9. **Copy Internal Database URL** (starts with `postgresql://`)

### **1.3 Deploy Backend Service**
1. Click "New +" → "Web Service"
2. Connect your GitHub repository
3. **Name:** `flexiwork-backend`
4. **Region:** Oregon (same as database)
5. **Branch:** `main`
6. **Root Directory:** `backend`
7. **Environment:** Node
8. **Build Command:**
   ```
   npm install && npx prisma generate
   ```
9. **Start Command:**
   ```
   npm start
   ```
10. **Plan:** Free

### **1.4 Add Environment Variables**

Click "Advanced" → "Add Environment Variable"

```
NODE_ENV=production
PORT=10000
DATABASE_URL=<paste-internal-database-url-from-step-1.2>
JWT_SECRET=<generate-random-32-char-string>
REFRESH_TOKEN_SECRET=<generate-random-32-char-string>
FRONTEND_URL=https://flexiwork.vercel.app
SMS_PROVIDER=console
ADMIN_EMAIL=admin@flexiwork.com
ADMIN_PASSWORD=Admin@123
OTP_EXPIRY_MINUTES=5
OTP_MAX_ATTEMPTS=3
```

**To generate secrets:**
```bash
# In terminal
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### **1.5 Deploy**
1. Click "Create Web Service"
2. Wait 5-10 minutes for deployment
3. **Your backend URL:** `https://flexiwork-backend.onrender.com`

### **1.6 Run Database Migrations**

After deployment completes:

1. Go to your service → "Shell" tab
2. Run:
   ```bash
   npx prisma db push
   node init-db.js
   node seed.js
   ```

**OR** use Render's "Manual Deploy" with build command:
```
npm install && npx prisma generate && npx prisma db push && node init-db.js && node seed.js
```

---

## 🎨 STEP 2: FRONTEND DEPLOYMENT (Vercel)

### **2.1 Create Vercel Account**
1. Go to [vercel.com](https://vercel.com)
2. Sign up with GitHub (free)
3. Authorize Vercel

### **2.2 Import Project**
1. Click "Add New..." → "Project"
2. Import your GitHub repository
3. **Framework Preset:** Vite
4. **Root Directory:** `./` (root)
5. **Build Command:** `npm run build`
6. **Output Directory:** `dist`

### **2.3 Add Environment Variable**

Click "Environment Variables"

```
VITE_API_BASE_URL=https://flexiwork-backend.onrender.com/api
```

**⚠️ IMPORTANT:** Replace `flexiwork-backend` with your actual Render service name!

### **2.4 Deploy**
1. Click "Deploy"
2. Wait 2-3 minutes
3. **Your frontend URL:** `https://flexiwork.vercel.app`

---

## 🔄 STEP 3: UPDATE BACKEND CORS

After frontend is deployed, update backend environment variable:

1. Go to Render → Your backend service
2. Environment → Edit `FRONTEND_URL`
3. Change to: `https://flexiwork.vercel.app`
4. Click "Save Changes"
5. Service will auto-redeploy

---

## ✅ STEP 4: VERIFICATION

### **4.1 Test Backend Health**
```bash
curl https://flexiwork-backend.onrender.com/health
```

**Expected:**
```json
{
  "status": "ok",
  "message": "FlexiWork API is running"
}
```

### **4.2 Test Frontend**
1. Go to `https://flexiwork.vercel.app`
2. Click "Login"
3. Enter phone: `9876543210`
4. Check Render logs for OTP
5. Enter OTP and login
6. **Success!** ✅

### **4.3 Test Admin**
1. Go to `https://flexiwork.vercel.app/admin`
2. Login with:
   - Email: `admin@flexiwork.com`
   - Password: `Admin@123`
3. View dashboard
4. **Success!** ✅

---

## 🔒 SECURITY CHECKLIST

- [x] No secrets in frontend code
- [x] No secrets in Git repository
- [x] Database URL only on backend
- [x] JWT secrets only on backend
- [x] CORS only allows frontend domain
- [x] HTTPS enforced (automatic on Vercel/Render)
- [x] Environment variables properly set

---

## 📊 DEPLOYMENT SUMMARY

### **URLs:**
```
Frontend:  https://flexiwork.vercel.app
Backend:   https://flexiwork-backend.onrender.com
Database:  (internal only, not publicly accessible)
```

### **Environment Variables:**

**Backend (Render):**
```
NODE_ENV=production
PORT=10000
DATABASE_URL=<from-render-postgres>
JWT_SECRET=<random-32-chars>
REFRESH_TOKEN_SECRET=<random-32-chars>
FRONTEND_URL=https://flexiwork.vercel.app
SMS_PROVIDER=console
ADMIN_EMAIL=admin@flexiwork.com
ADMIN_PASSWORD=Admin@123
OTP_EXPIRY_MINUTES=5
OTP_MAX_ATTEMPTS=3
```

**Frontend (Vercel):**
```
VITE_API_BASE_URL=https://flexiwork-backend.onrender.com/api
```

---

## 🔧 TROUBLESHOOTING

### **Backend won't start:**
- Check Render logs for errors
- Verify DATABASE_URL is set
- Verify Prisma generate ran successfully

### **Database connection failed:**
- Use **Internal Database URL** (not External)
- Check database is in same region as backend
- Verify DATABASE_URL format

### **Frontend can't reach backend:**
- Check VITE_API_BASE_URL is correct
- Verify CORS allows frontend domain
- Check backend is running (visit /health)

### **CORS errors:**
- Update FRONTEND_URL on backend
- Redeploy backend after changing
- Clear browser cache

---

## 🚀 CONTINUOUS DEPLOYMENT

### **Auto-deploy on Git push:**

**Vercel:**
- Automatically deploys on push to `main`
- Preview deployments for PRs

**Render:**
- Automatically deploys on push to `main`
- Can disable auto-deploy if needed

### **Manual deploy:**

**Vercel:**
- Go to project → Deployments → "Redeploy"

**Render:**
- Go to service → "Manual Deploy" → "Deploy latest commit"

---

## 💰 FREE TIER LIMITS

### **Render Free Tier:**
- ✅ 750 hours/month (enough for 1 service)
- ✅ Spins down after 15 min inactivity
- ✅ Cold start: ~30 seconds
- ✅ 512 MB RAM
- ✅ PostgreSQL: 1 GB storage

### **Vercel Free Tier:**
- ✅ Unlimited deployments
- ✅ 100 GB bandwidth/month
- ✅ Automatic HTTPS
- ✅ Global CDN
- ✅ Preview deployments

**Total Cost:** $0/month ✅

---

## 📚 USEFUL COMMANDS

### **View Render Logs:**
```bash
# In Render dashboard
Service → Logs (live tail)
```

### **Run Prisma Commands on Render:**
```bash
# In Render Shell
npx prisma db push
npx prisma studio
npx prisma migrate deploy
```

### **Redeploy Frontend:**
```bash
# Locally
git push origin main

# Or in Vercel dashboard
Deployments → Redeploy
```

---

## ✅ DEPLOYMENT COMPLETE!

**Your FlexiWork app is now live in production!**

**Frontend:** https://flexiwork.vercel.app  
**Backend:** https://flexiwork-backend.onrender.com  
**Cost:** $0/month

**Next steps:**
1. Test all features
2. Monitor Render logs
3. Set up custom domain (optional)
4. Add monitoring (optional)

**Congratulations!** 🎉
