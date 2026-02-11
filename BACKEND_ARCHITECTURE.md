# 🏗️ FLEXIWORK BACKEND - PRODUCTION ARCHITECTURE

## 🎯 CORE PRINCIPLES

### **1. Money Protection**
- ✅ No payment without proof of work
- ✅ Escrow system for gig payments
- ✅ Automatic fraud detection
- ✅ Multi-level approval for withdrawals
- ✅ Transaction audit trail

### **2. Time Enforcement**
- ✅ GPS-based check-in/check-out
- ✅ Geofencing (must be at venue)
- ✅ Time-based scoring penalties
- ✅ Late arrival tracking
- ✅ Early departure detection

### **3. Trust & Status Hierarchy**
- ✅ League-based access control
- ✅ Reliability score impacts opportunities
- ✅ Automatic demotion for poor performance
- ✅ Streak-based bonuses
- ✅ Reputation system

### **4. Abuse Prevention**
- ✅ Rate limiting (IP + user-based)
- ✅ Duplicate application detection
- ✅ Fake GPS detection
- ✅ Account suspension logic
- ✅ Blacklist system

### **5. Critical Action Logging**
- ✅ All financial transactions
- ✅ Status changes (league, suspension)
- ✅ Check-in/check-out events
- ✅ Admin actions
- ✅ Failed attempts & anomalies

---

## 🏦 FINANCIAL SYSTEM ARCHITECTURE

### **Payment Flow:**
```
1. Student applies to gig
   ↓
2. Admin approves application
   ↓
3. Payment RESERVED in escrow (not paid yet)
   ↓
4. Student checks in (GPS verified)
   ↓
5. Student works (time tracked)
   ↓
6. Student checks out (GPS verified)
   ↓
7. Admin verifies work quality
   ↓
8. Payment RELEASED to student wallet
   ↓
9. Student requests withdrawal
   ↓
10. Admin approves withdrawal
   ↓
11. Payment processed
```

### **Escrow System:**
- Money reserved when gig confirmed
- Released only after verification
- Auto-refund if student no-show
- Partial payment for partial work

### **Withdrawal Rules:**
- Minimum balance: ₹500
- Maximum per day: ₹10,000
- Requires KYC verification
- 2-factor approval for large amounts
- Processing time: 24-48 hours

---

## ⏰ TIME & ATTENDANCE SYSTEM

### **Check-in Requirements:**
```javascript
✅ Must be within 50m of venue (GPS)
✅ Must be within reporting time window
✅ Photo verification (selfie at venue)
✅ Device fingerprint validation
```

### **Check-out Requirements:**
```javascript
✅ Must be within 50m of venue
✅ Must have worked minimum hours
✅ Photo verification
✅ Quality rating from supervisor
```

### **Penalties:**
```javascript
Late (0-15 min):     -5 reliability points
Late (15-30 min):    -10 reliability points
Late (30+ min):      -20 reliability points, gig cancelled
Early departure:     -15 reliability points, partial payment
No-show:            -50 reliability points, suspension
```

---

## 🏆 LEAGUE & SCORING SYSTEM

### **League Thresholds:**
```
At Risk:    0-29 GigScore
Bronze:     30-59 GigScore
Silver:     60-74 GigScore
Gold:       75-89 GigScore
Platinum:   90-94 GigScore
Elite:      95-100 GigScore
```

### **GigScore Calculation:**
```javascript
GigScore = (
  (gigsCompleted * 10) +
  (reliabilityScore * 0.5) +
  (streakCount * 5) +
  (avgRating * 10) -
  (noShowCount * 20) -
  (lateCount * 5)
) / totalGigsApplied * 100
```

### **Reliability Score:**
```javascript
Base: 100 points

Deductions:
- Late arrival: -5 to -20
- Early departure: -15
- No-show: -50
- Poor rating (<3 stars): -10
- Cancelled gig: -5

Additions:
- Perfect attendance: +5
- 5-star rating: +10
- Streak milestone: +15
- Referral success: +5
```

### **Automatic Demotion:**
```javascript
if (reliabilityScore < 50) {
  league = "At Risk"
  status = "probation"
  maxGigsPerWeek = 2
}

if (noShowCount >= 3 in 30 days) {
  status = "suspended"
  suspensionDays = 30
}
```

---

## 🛡️ FRAUD PREVENTION

### **GPS Spoofing Detection:**
```javascript
1. Check GPS accuracy (must be < 50m)
2. Verify location with cell tower data
3. Check for sudden location jumps
4. Validate device sensors (accelerometer, gyroscope)
5. Cross-reference with previous locations
6. Flag if location changes too fast
```

### **Duplicate Application Prevention:**
```javascript
- One application per gig per student
- Block if already applied to overlapping gig
- Prevent multiple accounts (device fingerprint)
- IP-based rate limiting
```

### **Account Abuse Detection:**
```javascript
Red Flags:
- Multiple accounts from same device
- Rapid successive applications
- GPS location inconsistencies
- Unusual withdrawal patterns
- Fake profile information
- Suspicious referral patterns

Action:
- Automatic flagging
- Manual review required
- Temporary suspension
- Permanent ban for severe cases
```

---

## 📊 AUDIT LOGGING SYSTEM

### **Critical Events to Log:**

**Financial:**
```javascript
- Payment reserved
- Payment released
- Payment refunded
- Withdrawal requested
- Withdrawal approved/rejected
- Wallet balance changes
```

**Attendance:**
```javascript
- Check-in attempt (success/fail)
- Check-out attempt (success/fail)
- GPS location at check-in/out
- Late arrival
- Early departure
- No-show
```

**Status Changes:**
```javascript
- League promotion/demotion
- Reliability score changes
- Suspension/reactivation
- Profile updates
- KYC verification
```

**Admin Actions:**
```javascript
- Gig created/updated/deleted
- Student approved/rejected
- Payment approved/rejected
- Manual score adjustments
- Suspension decisions
```

**Security:**
```javascript
- Failed login attempts
- Suspicious GPS activity
- Rate limit violations
- Duplicate account attempts
- API abuse
```

---

## 🔐 SECURITY LAYERS

### **Layer 1: Authentication**
```javascript
- Phone OTP (6-digit, 5-min expiry)
- JWT tokens (15-min access, 7-day refresh)
- Device fingerprinting
- IP whitelisting for admin
```

### **Layer 2: Authorization**
```javascript
- Role-based access control (RBAC)
- League-based gig access
- Minimum reliability score requirements
- Suspension status checks
```

### **Layer 3: Rate Limiting**
```javascript
- OTP: 3 attempts per hour per phone
- Login: 5 attempts per hour per IP
- API: 100 requests per 15 minutes
- Withdrawal: 3 requests per day
```

### **Layer 4: Data Validation**
```javascript
- Input sanitization
- SQL injection prevention
- XSS protection
- CSRF tokens
- Request size limits
```

### **Layer 5: Monitoring**
```javascript
- Real-time anomaly detection
- Failed attempt tracking
- Suspicious pattern alerts
- Admin notification system
```

---

## 📐 DATABASE CONSTRAINTS

### **Business Rules Enforced at DB Level:**

```sql
-- Prevent negative wallet balance
CHECK (wallet_balance >= 0)

-- Reliability score bounds
CHECK (reliability_score >= 0 AND reliability_score <= 100)

-- GigScore bounds
CHECK (gig_score >= 0 AND gig_score <= 100)

-- Valid league values
CHECK (league IN ('At Risk', 'Bronze', 'Silver', 'Gold', 'Platinum', 'Elite'))

-- Valid status values
CHECK (status IN ('active', 'probation', 'suspended', 'banned', 'incomplete'))

-- Payment amount must be positive
CHECK (amount > 0)

-- Gig spots filled cannot exceed total
CHECK (spots_filled <= spots_total)

-- Check-out must be after check-in
CHECK (check_out_time > check_in_time)

-- Rating must be 1-5
CHECK (rating >= 1 AND rating <= 5)
```

---

## 🎯 BUSINESS LOGIC RULES

### **Gig Application Rules:**
```javascript
Can Apply If:
✅ Profile is complete
✅ League >= gig.minLeague
✅ Reliability >= 60
✅ Not suspended
✅ No overlapping gig
✅ Within city limits
✅ Spots available

Cannot Apply If:
❌ Incomplete profile
❌ Low reliability (<60)
❌ Suspended/banned
❌ Already applied
❌ Gig in past
❌ No spots left
```

### **Check-in Rules:**
```javascript
Can Check-in If:
✅ Application confirmed
✅ Within reporting time window
✅ GPS within 50m of venue
✅ Not already checked in
✅ Device verified

Cannot Check-in If:
❌ Too early (>30 min before)
❌ Too late (>30 min after)
❌ Wrong location
❌ Already checked in
❌ Gig cancelled
```

### **Payment Release Rules:**
```javascript
Payment Released If:
✅ Checked in successfully
✅ Checked out successfully
✅ Worked minimum hours
✅ Rating >= 3 stars
✅ Admin verified

Payment Withheld If:
❌ No-show
❌ Early departure (>30 min)
❌ Poor rating (<3 stars)
❌ Misconduct reported
❌ Pending investigation
```

### **Withdrawal Rules:**
```javascript
Can Withdraw If:
✅ Balance >= ₹500
✅ KYC verified
✅ No pending disputes
✅ Account active
✅ Not exceeded daily limit

Cannot Withdraw If:
❌ Balance < ₹500
❌ KYC pending
❌ Account suspended
❌ Pending investigation
❌ Daily limit reached
```

---

## 🚨 AUTOMATED ACTIONS

### **Automatic Suspensions:**
```javascript
Trigger Suspension If:
- 3+ no-shows in 30 days → 30-day suspension
- Reliability < 30 → 15-day probation
- 5+ late arrivals in 7 days → 7-day suspension
- Fraud detected → permanent ban
- GPS spoofing detected → 90-day suspension
```

### **Automatic League Adjustments:**
```javascript
Daily Calculation:
- Recalculate GigScore
- Update league based on score
- Apply league benefits/restrictions
- Notify student of changes
```

### **Automatic Refunds:**
```javascript
Refund Escrow If:
- Student no-show
- Gig cancelled by admin
- Student suspended before gig
- Force majeure event
```

---

## 📈 ANALYTICS & REPORTING

### **Real-time Metrics:**
```javascript
- Active gigs count
- Total students online
- Check-ins today
- Payments pending
- Fraud attempts blocked
- Average reliability score
- League distribution
```

### **Financial Reports:**
```javascript
- Total payments made
- Escrow balance
- Pending withdrawals
- Revenue by city
- Top earning students
- Payment success rate
```

### **Performance Reports:**
```javascript
- Gig completion rate
- Average rating
- No-show percentage
- Late arrival rate
- League progression
- Streak statistics
```

---

## 🛠️ TECH STACK (FREE & OPEN SOURCE)

### **Backend:**
- Node.js + Express.js
- PostgreSQL (self-hosted or Supabase free tier)
- Prisma ORM
- JWT for auth

### **Security:**
- bcrypt for hashing
- helmet.js for headers
- express-rate-limit
- express-validator

### **Monitoring:**
- Winston for logging
- Morgan for HTTP logs
- Custom audit logger

### **Deployment:**
- Railway free tier ($5 credit)
- Render free tier
- Self-hosted VPS (DigitalOcean $4/mo)

---

## 📋 IMPLEMENTATION CHECKLIST

### **Phase 1: Core Security** (Day 1)
- [ ] Enhanced auth with device fingerprinting
- [ ] Rate limiting on all endpoints
- [ ] Input validation middleware
- [ ] Audit logging system
- [ ] Error handling & monitoring

### **Phase 2: Financial System** (Day 2-3)
- [ ] Escrow payment logic
- [ ] Wallet management
- [ ] Withdrawal approval workflow
- [ ] Transaction logging
- [ ] Refund automation

### **Phase 3: Attendance System** (Day 4)
- [ ] GPS verification
- [ ] Check-in/check-out logic
- [ ] Time tracking
- [ ] Penalty calculation
- [ ] Photo verification

### **Phase 4: Scoring Engine** (Day 5)
- [ ] GigScore calculation
- [ ] Reliability score tracking
- [ ] League assignment logic
- [ ] Automatic demotion/promotion
- [ ] Streak tracking

### **Phase 5: Fraud Prevention** (Day 6)
- [ ] GPS spoofing detection
- [ ] Duplicate account prevention
- [ ] Anomaly detection
- [ ] Automatic suspension logic
- [ ] Blacklist system

### **Phase 6: Admin Tools** (Day 7)
- [ ] Manual overrides
- [ ] Dispute resolution
- [ ] Analytics dashboard
- [ ] Bulk operations
- [ ] Reporting system

---

## 🚀 READY TO BUILD

**This architecture ensures:**
- ✅ Money is protected
- ✅ Time rules are enforced
- ✅ Trust hierarchy is preserved
- ✅ Abuse is prevented
- ✅ Everything is logged

**All using free, open-source tools with no vendor lock-in.**

**Shall I start implementing this production-grade backend?** 🔥
