# ✅ MUSTI E-COMMERCE - TESTING CHECKLIST

## Pre-Testing Setup

- [ ] Backend server running on http://localhost:5000
- [ ] Database connected and migrated
- [ ] Admin user seeded (admin@musti.com / admin123)
- [ ] Frontend opened in browser

---

## 1. Authentication Testing

### User Registration
- [ ] Open `register.html`
- [ ] Fill in name, email, password
- [ ] Click Register
- [ ] Should redirect to shop page
- [ ] Token stored in localStorage

### User Login
- [ ] Open `login.html`
- [ ] Enter email and password
- [ ] Click Login
- [ ] Should redirect to shop page
- [ ] User data stored in localStorage

### Admin Login
- [ ] Login with admin@musti.com / admin123
- [ ] Should see "Admin" link in navigation
- [ ] Can access admin.html

### Logout
- [ ] Click Logout button
- [ ] Should clear localStorage
- [ ] Should redirect to login page

---

## 2. Product Browsing (Customer)

### Shop Page
- [ ] Products display in grid layout
- [ ] Product images load correctly
- [ ] Product names and prices visible
- [ ] "Add to Cart" buttons work
- [ ] Cart count updates in navigation

### Product Display
- [ ] All products from database shown
- [ ] Placeholder image for products without images
- [ ] Responsive layout on mobile

---

## 3. Shopping Cart Testing

### Add to Cart
- [ ] Click "Add to Cart" on product
- [ ] Alert shows "Product added to cart"
- [ ] Cart count increases in navbar
- [ ] Cart persists after page refresh

### Cart Page
- [ ] Navigate to cartPage.html
- [ ] All cart items display
- [ ] Quantity controls work (+/-)
- [ ] Remove button deletes items
- [ ] Total calculates correctly
- [ ] Empty cart shows message

### Cart Persistence
- [ ] Add items to cart
- [ ] Close browser
- [ ] Reopen and login
- [ ] Cart items still present

---

## 4. Checkout Process

### Checkout Form
- [ ] Click "Proceed to Checkout" from cart
- [ ] Form displays all required fields
- [ ] Name, email, phone, address inputs work
- [ ] Payment method dropdown works

### Order Creation
- [ ] Fill in all checkout fields
- [ ] Click "Place Order"
- [ ] Success message appears
- [ ] Cart clears after order
- [ ] Redirects to shop page

### Order Validation
- [ ] Try submitting empty form (should fail)
- [ ] Try with invalid email (should fail)
- [ ] Try with empty cart (should fail)

---

## 5. Admin Dashboard Testing

### Dashboard Access
- [ ] Login as admin
- [ ] Navigate to admin.html
- [ ] Dashboard loads without errors
- [ ] Statistics display correctly

### Dashboard Statistics
- [ ] Total Products count accurate
- [ ] Total Orders count accurate
- [ ] Total Users count accurate
- [ ] Total Revenue calculated correctly

### Add Product
- [ ] Fill in product name
- [ ] Add description
- [ ] Set price
- [ ] Set stock quantity
- [ ] Upload image file
- [ ] Click "Add Product"
- [ ] Success message appears
- [ ] Product appears in product list
- [ ] Product visible on shop page

### Image Upload
- [ ] Upload JPG image (should work)
- [ ] Upload PNG image (should work)
- [ ] Upload large file >5MB (should fail)
- [ ] Upload non-image file (should fail)
- [ ] Image displays correctly after upload

### Delete Product
- [ ] Click delete on a product
- [ ] Confirmation dialog appears
- [ ] Confirm deletion
- [ ] Product removed from list
- [ ] Product removed from shop page

### Order Management
- [ ] Recent orders display
- [ ] Order details visible (customer, total, status)
- [ ] Status dropdown works
- [ ] Change order status
- [ ] Status updates successfully

---

## 6. API Endpoint Testing

### Test with Browser Console or Postman

**Authentication:**
```javascript
// Register
fetch('http://localhost:5000/api/auth/register', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({name: 'Test', email: 'test@test.com', password: 'test123'})
})

// Login
fetch('http://localhost:5000/api/auth/login', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({email: 'admin@musti.com', password: 'admin123'})
})
```

**Products:**
```javascript
// Get all products
fetch('http://localhost:5000/api/products')
```

**Admin Stats:**
```javascript
// Get stats (requires admin token)
fetch('http://localhost:5000/api/admin/stats', {
  headers: {'Authorization': 'Bearer YOUR_TOKEN'}
})
```

---

## 7. Error Handling Testing

### Network Errors
- [ ] Stop backend server
- [ ] Try to login (should show error)
- [ ] Try to load products (should handle gracefully)
- [ ] Start server again (should work)

### Invalid Credentials
- [ ] Try login with wrong password
- [ ] Should show "Invalid credentials" error
- [ ] Try login with non-existent email
- [ ] Should show error message

### Unauthorized Access
- [ ] Logout
- [ ] Try to access admin.html directly
- [ ] Should redirect to shop or show error
- [ ] Try API calls without token
- [ ] Should return 401 error

---

## 8. Responsive Design Testing

### Desktop (1920x1080)
- [ ] Navigation displays correctly
- [ ] Product grid shows 4-5 columns
- [ ] Forms are centered and readable
- [ ] Admin dashboard layout proper

### Tablet (768x1024)
- [ ] Navigation adapts
- [ ] Product grid shows 2-3 columns
- [ ] Forms remain usable
- [ ] Cart page readable

### Mobile (375x667)
- [ ] Navigation works (consider hamburger menu)
- [ ] Product grid shows 1-2 columns
- [ ] Forms stack vertically
- [ ] Buttons are touch-friendly

---

## 9. Browser Compatibility

- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)

---

## 10. Security Testing

### Authentication
- [ ] JWT token expires correctly
- [ ] Expired token redirects to login
- [ ] Password is hashed (check database)
- [ ] Admin routes protected

### Input Validation
- [ ] SQL injection attempts blocked
- [ ] XSS attempts sanitized
- [ ] File upload validates file types
- [ ] Price inputs accept only numbers

---

## 11. Performance Testing

### Load Time
- [ ] Shop page loads in <2 seconds
- [ ] Images load progressively
- [ ] API responses <500ms
- [ ] No console errors

### Cart Performance
- [ ] Adding 10+ items works smoothly
- [ ] Cart calculations instant
- [ ] localStorage doesn't exceed limits

---

## 12. Database Testing

### Data Integrity
- [ ] Orders link to correct users
- [ ] Order items reference correct products
- [ ] Cart items unique per user/product
- [ ] Cascading deletes work (delete order → order items deleted)

### Queries
- [ ] Products fetch quickly
- [ ] Order history loads fast
- [ ] Admin stats calculate correctly

---

## Common Issues & Solutions

### Issue: Products don't load
**Solution:** Check backend is running, verify API_URL in JS files

### Issue: Images don't display
**Solution:** Check Cloudinary config, verify uploads folder exists

### Issue: Cart doesn't persist
**Solution:** Check localStorage is enabled, verify browser settings

### Issue: Admin can't add products
**Solution:** Verify admin role in database, check JWT token

### Issue: CORS errors
**Solution:** Verify CORS enabled in backend index.js

---

## Final Verification

- [ ] Complete user flow: Register → Browse → Add to Cart → Checkout
- [ ] Complete admin flow: Login → Add Product → Manage Orders
- [ ] No console errors in browser
- [ ] No server errors in terminal
- [ ] All features working as expected

---

**Testing Complete! Ready for Production 🚀**
