# 🛍️ MUSTI E-COMMERCE PLATFORM

A complete full-stack e-commerce solution built with Node.js, Express, Prisma, PostgreSQL, and vanilla JavaScript.

## 🌟 Features

### For Customers
- User registration and authentication
- Browse products with images
- Add products to shopping cart
- Persistent cart (localStorage)
- Complete checkout process
- Order history tracking

### For Admin (Store Owner)
- Admin dashboard with statistics
- Add/Edit/Delete products independently
- Image upload (Cloudinary + local fallback)
- Order management with status updates
- View revenue and sales data
- No developer needed for daily operations

## 🏗️ Tech Stack

**Backend:**
- Node.js + Express
- PostgreSQL (Neon)
- Prisma ORM
- JWT Authentication
- Multer + Cloudinary (image upload)
- bcrypt (password hashing)

**Frontend:**
- HTML5
- CSS3 (Responsive)
- Vanilla JavaScript (ES6)
- localStorage for cart persistence

## 📋 Prerequisites

- Node.js (v16 or higher)
- PostgreSQL database (Neon free tier recommended)
- Cloudinary account (optional, for cloud image hosting)

## 🚀 Quick Start

### 1. Clone and Install

```bash
cd backend
npm install
```

### 2. Configure Environment

Create `backend/.env` file:

```env
DATABASE_URL="postgresql://user:pass@host/dbname"
JWT_SECRET="musti_ecommerce_secret_key_2024"
CLOUDINARY_CLOUD_NAME="your_cloud_name"
CLOUDINARY_API_KEY="your_api_key"
CLOUDINARY_API_SECRET="your_api_secret"
PORT=5000
```

### 3. Setup Database

```bash
cd backend
npx prisma generate
npx prisma migrate dev --name init
npm run seed
```

### 4. Start Server

```bash
npm run dev
```

### 5. Open Frontend

Open `musti/login.html` in your browser.

## 🔑 Default Admin Credentials

- **Email:** admin@musti.com
- **Password:** admin123

## 📁 Project Structure

```
musti-ecommerce/
├── backend/
│   ├── src/
│   │   ├── config/          # Database & Cloudinary config
│   │   ├── routes/          # API routes
│   │   ├── middleware/      # Auth & upload middleware
│   │   ├── utils/           # Seed scripts
│   │   └── index.js         # Express server
│   ├── prisma/
│   │   └── schema.prisma    # Database schema
│   └── uploads/             # Local image storage
└── musti/
    ├── *.html               # Frontend pages
    ├── styles.css           # Main styles
    └── js/                  # JavaScript modules
```

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user

### Products
- `GET /api/products` - List all products
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Create product (admin)
- `PUT /api/products/:id` - Update product (admin)
- `DELETE /api/products/:id` - Delete product (admin)

### Cart
- `GET /api/cart/:userId/items` - Get cart items
- `POST /api/cart/:userId/items` - Add to cart
- `PUT /api/cart/:userId/items/:productId` - Update quantity
- `DELETE /api/cart/:userId/items/:productId` - Remove item
- `DELETE /api/cart/:userId/clear` - Clear cart

### Checkout
- `POST /api/checkout/orders` - Create order
- `GET /api/checkout/:userId/orders` - Order history
- `GET /api/checkout/orders/:orderId` - Order details

### Admin
- `GET /api/admin/stats` - Dashboard statistics
- `GET /api/admin/orders` - All orders
- `PUT /api/admin/orders/:id/status` - Update order status

## 🎨 Frontend Pages

- `login.html` - User login
- `register.html` - User registration
- `shopPage.html` - Product browsing
- `cartPage.html` - Shopping cart
- `checkout.html` - Order checkout
- `admin.html` - Admin dashboard
- `aboutPage.html` - About page

## 🔒 Security Features

- JWT token authentication
- Password hashing with bcrypt
- Protected admin routes
- CORS enabled
- Input validation

## 📦 Deployment

### Backend (Render/Railway)
1. Push code to GitHub
2. Connect repository to Render/Railway
3. Add environment variables
4. Deploy

### Frontend (Netlify/Vercel)
1. Upload `musti` folder
2. Update `API_URL` in JS files to production backend URL
3. Deploy

## 🐛 Troubleshooting

See `SETUP_GUIDE.md` for detailed troubleshooting steps.

## 📝 License

MIT License - Free to use for personal and commercial projects.

## 👨‍💻 Author

Built for Musti E-commerce Platform

---

**Ready to launch your online store! 🚀**
