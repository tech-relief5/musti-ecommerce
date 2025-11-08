# 🚀 MUSTI E-COMMERCE - COMPLETE SETUP GUIDE

## ⚠️ BEFORE YOU START

You need to configure your database connection. Follow these steps:

### 1. Get PostgreSQL Database (Neon - Free Tier)

1. Go to https://neon.tech
2. Sign up for a free account
3. Create a new project
4. Copy your connection string (looks like: `postgresql://username:password@ep-xxx.region.aws.neon.tech/dbname?sslmode=require`)

### 2. Get Cloudinary Account (Optional - for image hosting)

1. Go to https://cloudinary.com
2. Sign up for free account
3. Get your credentials from dashboard:
   - Cloud Name
   - API Key
   - API Secret

### 3. Configure Backend Environment

1. Navigate to `backend` folder
2. Open `.env` file
3. Replace the DATABASE_URL with your Neon connection string:
   ```
   DATABASE_URL="postgresql://your-username:your-password@your-host.neon.tech/your-dbname?sslmode=require"
   ```
4. (Optional) Add Cloudinary credentials if you have them
5. Keep JWT_SECRET and PORT as is

### 4. Initialize Database

Open terminal in `backend` folder and run:

```bash
# Generate Prisma Client
npx prisma generate

# Create database tables
npx prisma migrate dev --name init

# Seed admin user
npm run seed
```

### 5. Start Backend Server

```bash
npm run dev
```

Server should start on http://localhost:5000

### 6. Open Frontend

1. Navigate to `musti` folder
2. Open `login.html` in your browser
3. Login with admin credentials:
   - Email: admin@musti.com
   - Password: admin123

## 🎯 QUICK START (If you already have database)

```bash
cd backend
npm install
npx prisma generate
npx prisma migrate dev --name init
npm run seed
npm run dev
```

Then open `musti/login.html` in browser.

## 📝 DEFAULT CREDENTIALS

**Admin Account:**
- Email: admin@musti.com
- Password: admin123

## 🔧 TROUBLESHOOTING

### Database Connection Error
- Verify your DATABASE_URL is correct
- Check if Neon database is active
- Ensure connection string includes `?sslmode=require`

### Prisma Migration Fails
Try: `npx prisma db push` instead of migrate

### Image Upload Not Working
- Images will save locally to `backend/uploads` folder
- Cloudinary is optional - local storage works as fallback

### CORS Errors
- Make sure backend is running on port 5000
- Check frontend is accessing http://localhost:5000

## 📱 TESTING THE PLATFORM

1. **Register New User**: Go to register.html
2. **Browse Products**: Login and view shopPage.html
3. **Admin Panel**: Login as admin, go to admin.html
4. **Add Products**: Use admin panel to add products with images
5. **Shopping**: Add products to cart, proceed to checkout
6. **Orders**: View orders in admin dashboard

## 🌐 API ENDPOINTS

Base URL: http://localhost:5000/api

- POST /auth/register
- POST /auth/login
- GET /products
- POST /products (admin)
- GET /cart/:userId/items
- POST /checkout/orders
- GET /admin/stats (admin)

## 📦 DEPLOYMENT READY

Backend can be deployed to:
- Render.com
- Railway.app
- Heroku

Frontend can be deployed to:
- Netlify
- Vercel
- GitHub Pages

Remember to update API_URL in frontend JS files when deploying!
