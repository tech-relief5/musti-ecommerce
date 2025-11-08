# ⚡ QUICK START - 5 MINUTES TO LAUNCH

## Step 1: Get Database (2 minutes)

1. Go to **https://neon.tech**
2. Click "Sign Up" (use GitHub for fastest signup)
3. Create new project → Copy connection string
4. It looks like: `postgresql://user:pass@ep-xxx.region.aws.neon.tech/dbname?sslmode=require`

## Step 2: Configure (1 minute)

1. Open `backend/.env`
2. Paste your connection string:
   ```
   DATABASE_URL="your_connection_string_here"
   ```
3. Save file

## Step 3: Setup Backend (2 minutes)

Open terminal in `backend` folder:

```bash
npm install
npx prisma generate
npx prisma migrate dev --name init
npm run seed
npm run dev
```

You should see: `🚀 Server running on http://localhost:5000`

## Step 4: Open Frontend (30 seconds)

1. Open `musti/login.html` in your browser
2. Login with:
   - Email: **admin@musti.com**
   - Password: **admin123**

## ✅ You're Done!

Now you can:
- Browse products on shop page
- Add products via admin panel
- Test the complete shopping flow

---

## Troubleshooting

**"Cannot connect to database"**
→ Check your DATABASE_URL in .env file

**"Prisma migrate failed"**
→ Try: `npx prisma db push` instead

**"Port 5000 already in use"**
→ Change PORT in .env to 5001

**"Module not found"**
→ Run `npm install` again

---

## Next Steps

1. **Add Your First Product:**
   - Go to admin.html
   - Fill in product form
   - Upload an image
   - Click "Add Product"

2. **Test Shopping:**
   - Logout and register new user
   - Browse shop page
   - Add items to cart
   - Complete checkout

3. **Customize:**
   - Update colors in `musti/styles.css`
   - Change logo in navbar
   - Add your branding

4. **Deploy:**
   - See `DEPLOYMENT_GUIDE.md` for production deployment

---

**Need Help?** Check `SETUP_GUIDE.md` for detailed instructions.
