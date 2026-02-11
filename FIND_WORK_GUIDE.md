# 💼 FINDING WORK (GIGS)

## ✅ WHERE IS THE WORK?

The "Work" (available gigs) is located on your **Student Dashboard**.

### **📍 Navigate Here:**
1. Open URL: `http://localhost:5173/dashboard`
   - (Or click "Dashboard" in the navigation bar)

2. Look for the section **"Available Gigs"**
   - This list shows all gigs you can apply for.
   - Gigs are filtered by your city.
   - Gigs are "Locked" if your league is too low.

### **🔍 HOW TO GET WORK**

1. **Complete Profile:** You must complete your profile first (City & College).
2. **Check League:** Ensure your league meets the specific gig requirement (Bronze, Silver, Gold).
3. **Click on a Gig:** View details about venue, pay, and time.
4. **Click "Apply Now":** If eligible, you can apply instantly.

### **👨‍💻 CODE LOCATION**

The logic for displaying work is in:
`src/pages/student/Dashboard.jsx`

```javascript
/* src/pages/student/Dashboard.jsx */

// ...
<h2 className="font-bold">Available Gigs</h2>
{gigs.map(gig => (
    <GigCard
        key={gig.id}
        gig={gig}
        locked={!canStudentApplyToGig(user, gig)}
    />
))}
// ...
```

The data comes from the backend API:
`GET http://localhost:5000/api/gigs?status=open`

### **❌ NOT SEEING ANY WORK?**

If the list is empty:
1. **Database might be empty:** Run `node seed.js` in backend.
2. **Filter Check:** Gigs are filtered by your City ID.
   - Ensure your profile city matches the gig city.
3. **Status Check:** Only 'open' gigs are shown.

---

**Ready to start working? Go to your Dashboard!** 🚀
