# 🚀 DEPLOYMENT GUIDE - MUSTI E-COMMERCE

## Backend Deployment (Render.com - Free Tier)

### Step 1: Prepare Backend for Deployment

1. Ensure your code is on GitHub
2. Make sure `.gitignore` excludes `node_modules`, `.env`, and `uploads/`

### Step 2: Deploy to Render

1. Go to https://render.com and sign up
2. Click "New +" → "Web Service"
3. Connect your GitHub repository
4. Configure:
   - **Name:** musti-ecommerce-backend
   - **Environment:** Node
   - **Build Command:** `npm install && npx prisma generate && npx prisma migrate deploy`
   - **Start Command:** `npm start`
   - **Instance Type:** Free

### Step 3: Add Environment Variables

In Render dashboard, add these environment variables:

```
DATABASE_URL=your_neon_postgresql_url
JWT_SECRET=musti_ecommerce_secret_key_2024
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
PORT=5000
```

### Step 4: Deploy and Seed

1. Click "Create Web Service"
2. Wait for deployment to complete
3. Open Shell in Render dashboard and run:
   ```bash
   npm run seed
   ```

Your backend will be live at: `https://musti-ecommerce-backend.onrender.com`

---

## Frontend Deployment (Netlify - Free Tier)

### Step 1: Update API URLs

Before deploying, update the `API_URL` in all frontend JS files:

**Files to update:**
- `musti/js/auth.js`
- `musti/js/products.js`
- `musti/js/cart.js`
- `musti/js/admin.js`

Change from:
```javascript
const API_URL = 'http://localhost:5000/api';
```

To:
```javascript
const API_URL = 'https://your-backend-url.onrender.com/api';
```

### Step 2: Deploy to Netlify

1. Go to https://netlify.com and sign up
2. Drag and drop the `musti` folder to Netlify
3. Your site will be live at: `https://your-site-name.netlify.app`

**Alternative: Deploy via Git**
1. Push `musti` folder to GitHub
2. Connect repository to Netlify
3. Set publish directory to `musti`
4. Deploy

---

## Alternative Deployment Options

### Backend Alternatives

**Railway.app:**
- Similar to Render
- Connect GitHub repo
- Add environment variables
- Deploy

**Heroku:**
- Create new app
- Add PostgreSQL addon
- Set environment variables
- Deploy via Git

### Frontend Alternatives

**Vercel:**
- Import GitHub repository
- Set root directory to `musti`
- Deploy

**GitHub Pages:**
- Push to GitHub
- Enable GitHub Pages
- Set source to `musti` folder

---

## Post-Deployment Checklist

✅ Backend is accessible at deployed URL
✅ Database is connected and seeded
✅ Admin login works (admin@musti.com / admin123)
✅ Frontend can fetch products from backend
✅ CORS is properly configured
✅ Image uploads work
✅ Cart and checkout function correctly

---

## Environment-Specific Configuration

### Development
```javascript
const API_URL = 'http://localhost:5000/api';
```

### Production
```javascript
const API_URL = 'https://your-backend.onrender.com/api';
```

**Pro Tip:** Use environment detection:
```javascript
const API_URL = window.location.hostname === 'localhost' 
  ? 'http://localhost:5000/api'
  : 'https://your-backend.onrender.com/api';
```

---

## Troubleshooting Deployment

### Backend Issues

**Build fails:**
- Check Node.js version (use v18+)
- Verify all dependencies in package.json
- Check Prisma schema syntax

**Database connection fails:**
- Verify DATABASE_URL is correct
- Ensure Neon database allows external connections
- Check SSL mode is enabled

**Seed fails:**
- Run seed manually in Render shell
- Check admin user doesn't already exist

### Frontend Issues

**API calls fail:**
- Verify API_URL points to deployed backend
- Check CORS is enabled in backend
- Inspect browser console for errors

**Images don't load:**
- Check Cloudinary credentials
- Verify image URLs are absolute paths
- Test local fallback works

---

## Monitoring & Maintenance

### Backend Monitoring
- Check Render logs for errors
- Monitor database usage in Neon dashboard
- Set up uptime monitoring (UptimeRobot)

### Frontend Monitoring
- Check Netlify analytics
- Monitor browser console errors
- Test on multiple devices

---

## Scaling Considerations

### When to Upgrade

**Backend:**
- Free tier sleeps after inactivity
- Upgrade to paid tier for 24/7 uptime
- Consider dedicated database for high traffic

**Frontend:**
- Netlify free tier is generous
- Upgrade for custom domains and analytics

**Database:**
- Neon free tier: 0.5GB storage
- Upgrade when approaching limit
- Consider connection pooling for high traffic

---

**Your Musti E-commerce platform is now live! 🎉**
