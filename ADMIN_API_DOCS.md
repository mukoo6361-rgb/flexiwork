# 🔐 ADMIN API - COMPLETE DOCUMENTATION

## ✅ ADMIN CONTROLLER READY

**Total Endpoints:** 10
**Features:** Gig management, student management, analytics

---

## 🔑 AUTHENTICATION

### **Admin Login**
```
POST /api/admin/login
```

**Request:**
```json
{
  "email": "admin@flexiwork.com",
  "password": "Admin@123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Login successful",
  "token": "eyJhbGc...",
  "admin": {
    "id": "admin-id",
    "email": "admin@flexiwork.com",
    "name": "Super Admin",
    "role": "super_admin"
  }
}
```

**Token Expiry:** 8 hours

**Use token in all subsequent requests:**
```
Authorization: Bearer <token>
```

---

## 📊 ANALYTICS

### **Get Dashboard Analytics**
```
GET /api/admin/analytics
Authorization: Bearer <admin-token>
```

**Response:**
```json
{
  "success": true,
  "analytics": {
    "students": {
      "total": 150,
      "active": 145,
      "suspended": 5
    },
    "gigs": {
      "total": 50,
      "open": 10,
      "completed": 35
    },
    "applications": {
      "total": 500
    },
    "leagueDistribution": [
      { "league": "Bronze", "count": 50 },
      { "league": "Silver", "count": 40 },
      { "league": "Gold", "count": 30 },
      { "league": "Platinum", "count": 15 },
      { "league": "Elite", "count": 10 }
    ],
    "recentStudents": [...],
    "upcomingGigs": [...]
  }
}
```

---

## 🎯 GIG MANAGEMENT

### **1. Get All Gigs**
```
GET /api/admin/gigs?status=open&cityId=...&page=1&limit=50
Authorization: Bearer <admin-token>
```

**Query Parameters:**
- `status` - Filter by status (open, closed, completed, cancelled)
- `cityId` - Filter by city
- `page` - Page number (default: 1)
- `limit` - Items per page (default: 50)

**Response:**
```json
{
  "success": true,
  "gigs": [
    {
      "id": "gig-id",
      "title": "Product Sampling",
      "brandName": "EnergyBoost",
      "gigDate": "2026-02-15",
      "spotsTotal": 10,
      "spotsFilled": 7,
      "payAmount": 800,
      "status": "open",
      "city": {...},
      "assignments": [...]
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 50,
    "total": 100,
    "pages": 2
  }
}
```

---

### **2. Create Gig**
```
POST /api/admin/gigs
Authorization: Bearer <admin-token>
Content-Type: application/json
```

**Request:**
```json
{
  "title": "Product Sampling - New Energy Drink",
  "description": "Distribute samples at college campus",
  "gigType": "sampling",
  "brandName": "EnergyBoost",
  "cityId": "city-id",
  "venueName": "Mumbai University Campus",
  "venueAddress": "Kalina, Santacruz East, Mumbai",
  "latitude": 19.0728,
  "longitude": 72.8826,
  "gigDate": "2026-02-15",
  "startTime": "10:00",
  "endTime": "16:00",
  "reportingTime": "09:30",
  "spotsTotal": 10,
  "payAmount": 800,
  "requirementsText": "Must be energetic and friendly",
  "minLeague": "Bronze"
}
```

**Required Fields:**
- title
- gigType
- brandName
- cityId
- venueName
- gigDate
- spotsTotal
- payAmount

**Response:**
```json
{
  "success": true,
  "message": "Gig created successfully",
  "gig": {...}
}
```

---

### **3. Update Gig**
```
PUT /api/admin/gigs/:id
Authorization: Bearer <admin-token>
Content-Type: application/json
```

**Request (partial update):**
```json
{
  "title": "Updated Title",
  "spotsTotal": 15,
  "status": "closed"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Gig updated successfully",
  "gig": {...}
}
```

---

### **4. Delete Gig**
```
DELETE /api/admin/gigs/:id
Authorization: Bearer <admin-token>
```

**Note:** Cannot delete gigs with existing applications

**Response:**
```json
{
  "success": true,
  "message": "Gig deleted successfully"
}
```

---

## 👥 STUDENT MANAGEMENT

### **1. Get All Students**
```
GET /api/admin/students?status=active&league=Gold&page=1&limit=50
Authorization: Bearer <admin-token>
```

**Query Parameters:**
- `status` - Filter by status (active, suspended, banned)
- `league` - Filter by league
- `collegeId` - Filter by college
- `cityId` - Filter by city
- `page` - Page number
- `limit` - Items per page

**Response:**
```json
{
  "success": true,
  "students": [
    {
      "id": "student-id",
      "phone": "9876543210",
      "name": "John Doe",
      "email": "john@example.com",
      "gigScore": 75,
      "league": "Gold",
      "reliabilityScore": 85,
      "gigsCompleted": 15,
      "totalEarnings": 12000,
      "walletBalance": 2500,
      "status": "active",
      "college": {...},
      "city": {...},
      "totalGigs": 20
    }
  ],
  "pagination": {...}
}
```

---

### **2. Update Student**
```
PUT /api/admin/students/:id
Authorization: Bearer <admin-token>
Content-Type: application/json
```

**Request:**
```json
{
  "status": "suspended",
  "reliabilityScore": 50,
  "gigScore": 60,
  "league": "Bronze"
}
```

**Use Cases:**
- Suspend/activate student
- Manually adjust scores
- Change league
- Reset penalties

**Response:**
```json
{
  "success": true,
  "message": "Student updated successfully",
  "student": {...}
}
```

---

## 👤 ADMIN MANAGEMENT

### **Create New Admin** (Super Admin Only)
```
POST /api/admin/create
Authorization: Bearer <super-admin-token>
Content-Type: application/json
```

**Request:**
```json
{
  "email": "newadmin@flexiwork.com",
  "password": "SecurePassword123",
  "name": "New Admin",
  "role": "admin"
}
```

**Roles:**
- `super_admin` - Full access, can create admins
- `admin` - Manage gigs and students

**Response:**
```json
{
  "success": true,
  "message": "Admin created successfully",
  "admin": {
    "id": "admin-id",
    "email": "newadmin@flexiwork.com",
    "name": "New Admin",
    "role": "admin"
  }
}
```

---

## 🔒 SECURITY FEATURES

### **Authentication:**
- ✅ bcrypt password hashing
- ✅ JWT tokens (8-hour expiry)
- ✅ Role-based access control
- ✅ Separate admin audience in JWT

### **Rate Limiting:**
- ✅ 60 requests per minute per admin
- ✅ Automatic blocking on excess

### **Audit Logging:**
- ✅ All admin logins logged
- ✅ All gig CRUD operations logged
- ✅ All student updates logged
- ✅ Includes admin ID, timestamp, IP

---

## 📋 COMPLETE ENDPOINT LIST

### **Authentication (1)**
```
POST   /api/admin/login
```

### **Analytics (1)**
```
GET    /api/admin/analytics
```

### **Gig Management (4)**
```
GET    /api/admin/gigs
POST   /api/admin/gigs
PUT    /api/admin/gigs/:id
DELETE /api/admin/gigs/:id
```

### **Student Management (2)**
```
GET    /api/admin/students
PUT    /api/admin/students/:id
```

### **Admin Management (1)**
```
POST   /api/admin/create
```

**Total: 9 endpoints**

---

## 🧪 TESTING

### **1. Login as Admin**
```bash
curl -X POST http://localhost:5000/api/admin/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@flexiwork.com",
    "password": "Admin@123"
  }'
```

### **2. Get Analytics**
```bash
curl http://localhost:5000/api/admin/analytics \
  -H "Authorization: Bearer <token>"
```

### **3. Create Gig**
```bash
curl -X POST http://localhost:5000/api/admin/gigs \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Test Gig",
    "gigType": "sampling",
    "brandName": "TestBrand",
    "cityId": "city-id",
    "venueName": "Test Venue",
    "gigDate": "2026-03-01",
    "startTime": "10:00",
    "endTime": "16:00",
    "reportingTime": "09:30",
    "spotsTotal": 10,
    "payAmount": 800
  }'
```

### **4. Get Students**
```bash
curl http://localhost:5000/api/admin/students?status=active&page=1 \
  -H "Authorization: Bearer <token>"
```

### **5. Suspend Student**
```bash
curl -X PUT http://localhost:5000/api/admin/students/student-id \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"status": "suspended"}'
```

---

## 🎯 USE CASES

### **Daily Operations:**
1. **Login** → Get admin token
2. **Check Analytics** → See dashboard stats
3. **Create Gigs** → Post new opportunities
4. **Monitor Students** → Check performance
5. **Manage Issues** → Suspend/adjust scores

### **Gig Lifecycle:**
1. **Create** → POST /api/admin/gigs
2. **Monitor** → GET /api/admin/gigs
3. **Update** → PUT /api/admin/gigs/:id (change spots, status)
4. **Close** → PUT /api/admin/gigs/:id (status: closed)

### **Student Management:**
1. **View All** → GET /api/admin/students
2. **Filter** → By league, status, college
3. **Suspend** → PUT /api/admin/students/:id
4. **Adjust Scores** → Manual override if needed
5. **Reactivate** → Change status back to active

---

## 🔐 DEFAULT ADMIN ACCOUNT

**Email:** admin@flexiwork.com
**Password:** Admin@123

**⚠️ CHANGE THIS IN PRODUCTION!**

To create in database:
```javascript
// Run: node backend/init-db.js
// This will create the default admin
```

---

## 📊 ADMIN DASHBOARD FEATURES

With these endpoints, you can build:

1. **Analytics Dashboard**
   - Total students/gigs
   - League distribution chart
   - Recent activity feed
   - Upcoming gigs calendar

2. **Gig Management Panel**
   - Create/edit/delete gigs
   - View applications
   - Monitor attendance
   - Close completed gigs

3. **Student Management Panel**
   - Search/filter students
   - View detailed profiles
   - Suspend/activate accounts
   - Adjust scores manually
   - View gig history

4. **Reports**
   - Student performance
   - Gig completion rates
   - Revenue tracking
   - Fraud incidents

---

## ✅ COMPLETE BACKEND STATUS

### **Now Available:**
- ✅ 24 total API endpoints
- ✅ Authentication (5 endpoints)
- ✅ Students (4 endpoints)
- ✅ Gigs (6 endpoints)
- ✅ Admin (9 endpoints)

### **Deferred:**
- ⏳ Payment endpoints (service ready, add when needed)

---

## 🚀 READY TO USE

**Your admin panel backend is complete!**

**You can now:**
1. ✅ Login as admin
2. ✅ Create and manage gigs
3. ✅ Monitor students
4. ✅ View analytics
5. ✅ Suspend/activate accounts
6. ✅ Adjust scores manually
7. ✅ Create new admins
8. ✅ Full CRUD operations

**Build your admin frontend and you're ready to launch!** 🎉
