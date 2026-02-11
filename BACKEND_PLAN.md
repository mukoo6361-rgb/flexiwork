# 🚀 FLEXIWORK BACKEND - IMPLEMENTATION PLAN

## 📋 OVERVIEW

We'll build a complete backend for FlexiWork with:
- ✅ Real database (PostgreSQL/MongoDB)
- ✅ RESTful API (Node.js + Express)
- ✅ Real SMS OTP authentication
- ✅ User management
- ✅ Gig management
- ✅ Payment tracking
- ✅ Leaderboard system
- ✅ Admin panel APIs

---

## 🏗️ TECHNOLOGY STACK

### **Backend:**
- **Runtime:** Node.js
- **Framework:** Express.js
- **Language:** JavaScript/TypeScript
- **API Style:** RESTful

### **Database:**
- **Option 1:** PostgreSQL (Recommended for production)
- **Option 2:** MongoDB (Flexible, easier to start)
- **ORM:** Prisma (PostgreSQL) or Mongoose (MongoDB)

### **Authentication:**
- **SMS OTP:** Twilio / MSG91 / Firebase
- **JWT:** JSON Web Tokens for sessions
- **Encryption:** bcrypt for passwords

### **Hosting:**
- **Backend:** Railway / Render / Heroku
- **Database:** Railway / Supabase / MongoDB Atlas
- **Frontend:** GitHub Pages (already set up)

---

## 📊 DATABASE SCHEMA

### **Tables/Collections:**

1. **users** (students)
   - id (UUID/ObjectId)
   - phone (unique)
   - name
   - email
   - college_id
   - city_id
   - gig_score
   - league
   - reliability_score
   - streak_count
   - badges (JSON)
   - created_at
   - updated_at

2. **colleges**
   - id
   - name
   - city_id
   - is_verified
   - created_at

3. **cities**
   - id
   - name
   - state
   - is_active
   - base_hourly_rate

4. **gigs**
   - id
   - title
   - description
   - brand_name
   - city_id
   - venue_name
   - venue_address
   - latitude
   - longitude
   - gig_date
   - start_time
   - end_time
   - spots_total
   - spots_filled
   - pay_amount
   - min_league
   - status (open/closed/completed)
   - created_at

5. **gig_assignments**
   - id
   - gig_id
   - student_id
   - status (pending/confirmed/completed/cancelled)
   - check_in_time
   - check_out_time
   - rating
   - created_at

6. **payments**
   - id
   - student_id
   - gig_id
   - amount
   - status (pending/completed)
   - payment_date
   - created_at

7. **otp_logs**
   - id
   - phone
   - otp_code
   - expires_at
   - verified
   - created_at

8. **admins**
   - id
   - email
   - password_hash
   - role (super_admin/admin)
   - created_at

---

## 🔌 API ENDPOINTS

### **Authentication:**
```
POST   /api/auth/send-otp          # Send OTP to phone
POST   /api/auth/verify-otp        # Verify OTP and login
POST   /api/auth/refresh-token     # Refresh JWT token
POST   /api/auth/logout            # Logout user
```

### **Students:**
```
GET    /api/students/me            # Get current student profile
PUT    /api/students/me            # Update profile
GET    /api/students/leaderboard   # Get leaderboard
GET    /api/students/:id           # Get student by ID (admin)
```

### **Gigs:**
```
GET    /api/gigs                   # List all available gigs
GET    /api/gigs/:id               # Get gig details
POST   /api/gigs/:id/apply         # Apply for a gig
GET    /api/gigs/my-gigs           # Get student's gigs
POST   /api/gigs/:id/checkin       # Check in to gig
POST   /api/gigs/:id/checkout      # Check out from gig
```

### **Admin:**
```
POST   /api/admin/login            # Admin login
POST   /api/admin/gigs             # Create new gig
PUT    /api/admin/gigs/:id         # Update gig
DELETE /api/admin/gigs/:id         # Delete gig
GET    /api/admin/students         # List all students
PUT    /api/admin/students/:id     # Update student
GET    /api/admin/analytics        # Get analytics
```

### **Payments:**
```
GET    /api/payments/wallet        # Get wallet balance
GET    /api/payments/history       # Get payment history
POST   /api/payments/withdraw      # Request withdrawal
```

---

## 🔐 SECURITY FEATURES

1. **JWT Authentication**
   - Access tokens (15 min expiry)
   - Refresh tokens (7 days expiry)
   - Secure HTTP-only cookies

2. **OTP Security**
   - 6-digit random OTP
   - 5-minute expiry
   - Rate limiting (max 3 attempts)
   - Hashed storage

3. **API Security**
   - CORS configuration
   - Rate limiting
   - Input validation
   - SQL injection prevention
   - XSS protection

4. **Data Protection**
   - Password hashing (bcrypt)
   - Encrypted sensitive data
   - HTTPS only in production

---

## 📁 PROJECT STRUCTURE

```
flexiwork-backend/
├── src/
│   ├── config/
│   │   ├── database.js       # Database connection
│   │   ├── jwt.js            # JWT configuration
│   │   └── sms.js            # SMS provider config
│   ├── models/
│   │   ├── User.js           # User model
│   │   ├── Gig.js            # Gig model
│   │   ├── College.js        # College model
│   │   └── ...
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── gigController.js
│   │   ├── studentController.js
│   │   └── adminController.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── gigs.js
│   │   ├── students.js
│   │   └── admin.js
│   ├── middleware/
│   │   ├── auth.js           # JWT verification
│   │   ├── validation.js     # Input validation
│   │   └── errorHandler.js   # Error handling
│   ├── services/
│   │   ├── smsService.js     # SMS OTP service
│   │   ├── scoringService.js # GigScore calculation
│   │   └── leaderboardService.js
│   └── utils/
│       ├── logger.js
│       └── helpers.js
├── prisma/
│   └── schema.prisma         # Database schema
├── .env                      # Environment variables
├── .env.example
├── package.json
└── server.js                 # Entry point
```

---

## 🚀 IMPLEMENTATION PHASES

### **Phase 1: Setup & Database** (Day 1)
- [ ] Initialize Node.js project
- [ ] Set up Express server
- [ ] Configure database (PostgreSQL/MongoDB)
- [ ] Create database schema
- [ ] Set up Prisma/Mongoose

### **Phase 2: Authentication** (Day 2)
- [ ] Implement OTP generation
- [ ] Integrate SMS provider (Twilio/MSG91)
- [ ] Create JWT authentication
- [ ] Build login/logout endpoints
- [ ] Add rate limiting

### **Phase 3: Core APIs** (Day 3-4)
- [ ] Student profile APIs
- [ ] Gig listing APIs
- [ ] Gig application system
- [ ] Check-in/check-out system
- [ ] Scoring engine

### **Phase 4: Admin Panel** (Day 5)
- [ ] Admin authentication
- [ ] Gig management APIs
- [ ] Student management APIs
- [ ] Analytics endpoints

### **Phase 5: Advanced Features** (Day 6-7)
- [ ] Leaderboard system
- [ ] Payment tracking
- [ ] Wallet system
- [ ] Notifications
- [ ] File uploads (profile pics)

### **Phase 6: Testing & Deployment** (Day 8)
- [ ] API testing
- [ ] Error handling
- [ ] Deploy to Railway/Render
- [ ] Connect frontend to backend
- [ ] Production testing

---

## 🔧 ENVIRONMENT VARIABLES

```env
# Server
NODE_ENV=development
PORT=5000
API_URL=http://localhost:5000

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/flexiwork
# OR for MongoDB:
# MONGODB_URI=mongodb://localhost:27017/flexiwork

# JWT
JWT_SECRET=your-super-secret-key-change-this
JWT_EXPIRES_IN=15m
REFRESH_TOKEN_SECRET=your-refresh-secret
REFRESH_TOKEN_EXPIRES_IN=7d

# SMS Provider (choose one)
# Twilio
TWILIO_ACCOUNT_SID=your-account-sid
TWILIO_AUTH_TOKEN=your-auth-token
TWILIO_PHONE_NUMBER=+1234567890

# MSG91
MSG91_AUTH_KEY=your-msg91-key
MSG91_SENDER_ID=FLEXIW

# Firebase (optional)
FIREBASE_API_KEY=your-firebase-key

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:5173

# Admin
ADMIN_EMAIL=admin@flexiwork.com
ADMIN_PASSWORD=change-this-password
```

---

## 💰 COST ESTIMATE

### **Free Tier (Development):**
- ✅ Railway: $5 free credit/month
- ✅ Supabase: Free PostgreSQL
- ✅ MongoDB Atlas: 512MB free
- ✅ Render: Free tier available
- ✅ Twilio: Free trial credits

### **Production (Estimated):**
- Backend Hosting: $5-10/month
- Database: $0-10/month
- SMS OTP: $0.01-0.05 per SMS
- Total: ~$10-25/month

---

## 🎯 NEXT STEPS

### **Option 1: PostgreSQL + Prisma (Recommended)**
- More structured
- Better for complex queries
- Type-safe
- Great for production

### **Option 2: MongoDB + Mongoose**
- Easier to start
- Flexible schema
- Good for rapid development
- Great for MVP

---

## ❓ QUESTIONS FOR YOU:

1. **Database preference?**
   - PostgreSQL (recommended)
   - MongoDB (easier)

2. **SMS provider?**
   - Twilio (most reliable, $$$)
   - MSG91 (India-focused, cheaper)
   - Firebase (easiest, free tier)

3. **Hosting preference?**
   - Railway (recommended, $5/month)
   - Render (free tier available)
   - Heroku (paid only)

4. **Timeline?**
   - Quick MVP (3-4 days)
   - Full production (1-2 weeks)

---

## 🚀 READY TO START?

**I can start building immediately!**

**Just tell me:**
1. Database choice (PostgreSQL or MongoDB)
2. SMS provider (Twilio, MSG91, or Firebase)
3. Any specific features you want first

**Let's build this! 🔥**
