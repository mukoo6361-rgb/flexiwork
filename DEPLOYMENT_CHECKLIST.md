# ✅ DEPLOYMENT CHECKLIST

## 📋 PRE-DEPLOYMENT

### **Code Preparation:**
- [x] Backend uses `process.env.PORT` ✅
- [x] Backend uses `process.env.FRONTEND_URL` for CORS ✅
- [x] Prisma schema uses PostgreSQL ✅
- [x] Prisma uses `env("DATABASE_URL")` ✅
- [x] Frontend uses `VITE_API_BASE_URL` ✅
- [x] No hardcoded secrets ✅
- [x] `.gitignore` excludes `.env` files ✅

### **Files Created:**
- [x] `render.yaml` - Render configuration ✅
- [x] `vercel.json` - Vercel configuration ✅
- [x] `.env.production.example` - Environment template ✅
- [x] Updated `.gitignore` ✅

---

## 🚀 DEPLOYMENT STEPS

### **1. Backend Deployment (Render)**

- [ ] Create Render account
- [ ] Create PostgreSQL database
- [ ] Copy Internal Database URL
- [ ] Create Web Service
- [ ] Configure build command: `npm install && npx prisma generate`
- [ ] Configure start command: `npm start`
- [ ] Add environment variables:
  - [ ] `NODE_ENV=production`
  - [ ] `PORT=10000`
  - [ ] `DATABASE_URL=<from-postgres>`
  - [ ] `JWT_SECRET=<random-32-chars>`
  - [ ] `REFRESH_TOKEN_SECRET=<random-32-chars>`
  - [ ] `FRONTEND_URL=https://flexiwork.vercel.app`
  - [ ] `SMS_PROVIDER=console`
  - [ ] `ADMIN_EMAIL=admin@flexiwork.com`
  - [ ] `ADMIN_PASSWORD=Admin@123`
- [ ] Deploy backend
- [ ] Wait for deployment (5-10 min)
- [ ] Note backend URL: `https://flexiwork-backend.onrender.com`

### **2. Database Setup**

- [ ] Go to Render Shell
- [ ] Run: `npx prisma db push`
- [ ] Run: `node init-db.js`
- [ ] Run: `node seed.js`
- [ ] Verify tables created

### **3. Frontend Deployment (Vercel)**

- [ ] Create Vercel account
- [ ] Import GitHub repository
- [ ] Configure:
  - [ ] Framework: Vite
  - [ ] Build Command: `npm run build`
  - [ ] Output Directory: `dist`
- [ ] Add environment variable:
  - [ ] `VITE_API_BASE_URL=https://flexiwork-backend.onrender.com/api`
- [ ] Deploy frontend
- [ ] Wait for deployment (2-3 min)
- [ ] Note frontend URL: `https://flexiwork.vercel.app`

### **4. Update Backend CORS**

- [ ] Go to Render → Backend service
- [ ] Update `FRONTEND_URL` to actual Vercel URL
- [ ] Save and redeploy

---

## ✅ VERIFICATION

### **Backend Health:**
- [ ] Visit: `https://flexiwork-backend.onrender.com/health`
- [ ] Should return: `{"status":"ok"}`

### **Frontend:**
- [ ] Visit: `https://flexiwork.vercel.app`
- [ ] Page loads successfully
- [ ] No console errors

### **Authentication:**
- [ ] Click "Login"
- [ ] Enter phone: `9876543210`
- [ ] Receive OTP (check Render logs)
- [ ] Enter OTP
- [ ] Login successful ✅

### **Admin Panel:**
- [ ] Visit: `https://flexiwork.vercel.app/admin`
- [ ] Login with admin credentials
- [ ] Dashboard loads ✅

### **API Integration:**
- [ ] Frontend can call backend
- [ ] No CORS errors
- [ ] Data loads correctly

---

## 🔒 SECURITY VERIFICATION

- [ ] No secrets in frontend build
- [ ] No secrets in Git repository
- [ ] Database not publicly accessible
- [ ] HTTPS enforced on both frontend and backend
- [ ] CORS only allows frontend domain
- [ ] JWT secrets only on backend

---

## 📊 DEPLOYMENT INFO

### **URLs:**
```
Frontend:  https://flexiwork.vercel.app
Backend:   https://flexiwork-backend.onrender.com
Admin:     https://flexiwork.vercel.app/admin
```

### **Credentials:**
```
Admin Email:    admin@flexiwork.com
Admin Password: Admin@123
```

### **Test Student:**
```
Phone: 9876543210
OTP:   (check Render logs)
```

---

## 🎯 POST-DEPLOYMENT

- [ ] Test all major features
- [ ] Monitor Render logs for errors
- [ ] Check Vercel analytics
- [ ] Document any issues
- [ ] Share URLs with team

---

## 💡 TIPS

**Render Free Tier:**
- Service spins down after 15 min inactivity
- First request after spin-down takes ~30 seconds
- Keep service warm with uptime monitor (optional)

**Vercel:**
- Automatic deployments on Git push
- Preview deployments for PRs
- Custom domains available (free)

**Monitoring:**
- Render: Built-in logs and metrics
- Vercel: Analytics dashboard
- Both: Email alerts for failures

---

## 🆘 TROUBLESHOOTING

**If backend won't start:**
1. Check Render logs
2. Verify all environment variables set
3. Check DATABASE_URL is correct
4. Try manual deploy

**If frontend can't reach backend:**
1. Check VITE_API_BASE_URL is correct
2. Verify backend is running (/health)
3. Check CORS settings
4. Clear browser cache

**If database connection fails:**
1. Use Internal Database URL (not External)
2. Check database is in same region
3. Verify Prisma schema is correct

---

## ✅ DEPLOYMENT STATUS

- [ ] Backend deployed
- [ ] Database provisioned
- [ ] Frontend deployed
- [ ] CORS configured
- [ ] All tests passing
- [ ] **READY FOR PRODUCTION** 🚀

---

**Total Time:** ~30 minutes  
**Total Cost:** $0/month  
**Status:** Production-Ready
