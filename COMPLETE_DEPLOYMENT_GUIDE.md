# 🚀 QuickSend - Complete Deployment Guide

## 📋 **DEPLOYMENT OPTIONS**

### **Option 1: Full Stack on Vercel (Recommended)**
- Frontend + Backend on same Vercel project
- Simpler setup and management
- Single domain for both

### **Option 2: Separate Platforms**
- **Frontend**: Vercel, Netlify, or Cloudflare Pages
- **Backend**: Vercel, Railway, Render, or Heroku
- More flexibility and scaling options

---

## 🏗️ **ARCHITECTURE OVERVIEW**

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │    Backend      │    │   Database      │
│   (React)       │◄──►│   (Node.js)     │◄──►│   (MongoDB)     │
│   Port: 3000    │    │   Port: 5000    │    │   Atlas Cloud   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
    ┌─────────┐            ┌─────────┐            ┌─────────┐
    │ Vercel  │            │ Vercel  │            │ MongoDB │
    │Netlify  │            │Railway  │            │ Atlas   │
    │Cloudflare│           │ Render  │            │         │
    └─────────┘            └─────────┘            └─────────┘
```

---

## 📁 **PROJECT STRUCTURE**

```
quicksend/
├── frontend/                 # React Frontend
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── vite.config.ts
│   └── vercel.json
├── backend/                  # Node.js Backend
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── middleware/
│   ├── server.js
│   ├── package.json
│   └── vercel.json
├── shared/                   # Shared types/utils
└── docs/
```

---

# 🎯 **OPTION 1: FULL STACK ON VERCEL**

## **Step 1: Prepare Project Structure**

```bash
# Current structure (everything in root)
quicksend/
├── src/              # Frontend
├── models/           # Backend
├── routes/           # Backend
├── server.js         # Backend
└── package.json      # Combined
```

## **Step 2: Environment Variables**

Create `.env` in root:
```env
# Database
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/quicksend

# JWT
JWT_SECRET=your-super-secret-jwt-key-here
JWT_EXPIRES_IN=7d

# Encryption (32-char hex)
ENCRYPTION_KEY=your-32-character-hex-encryption-key

# Redis
REDIS_URL=redis://localhost:6379

# Stripe
STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret

# System Email
SYSTEM_EMAIL_HOST=smtp.gmail.com
SYSTEM_EMAIL_PORT=587
SYSTEM_EMAIL_USER=your-system-email@gmail.com
SYSTEM_EMAIL_PASS=your-app-password

# Frontend
VITE_API_BASE_URL=/api
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key

# Environment
NODE_ENV=production
```

## **Step 3: Update vercel.json**

```json
{
  "version": 2,
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/static-build",
      "config": {
        "distDir": "dist"
      }
    },
    {
      "src": "server.js",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/api/(.*)",
      "dest": "/server.js"
    },
    {
      "src": "/(.*)",
      "dest": "/dist/$1"
    }
  ],
  "env": {
    "NODE_ENV": "production"
  },
  "functions": {
    "server.js": {
      "maxDuration": 30
    }
  }
}
```

## **Step 4: Update package.json**

```json
{
  "name": "quicksend-fullstack",
  "version": "1.0.0",
  "scripts": {
    "dev": "concurrently \"npm run dev:backend\" \"npm run dev:frontend\"",
    "dev:frontend": "vite",
    "dev:backend": "nodemon server.js",
    "build": "vite build",
    "start": "node server.js",
    "vercel-build": "npm run build"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^8.0.3",
    "react": "^18.2.0",
    "vite": "^5.0.0"
  },
  "devDependencies": {
    "concurrently": "^8.2.2",
    "nodemon": "^3.0.2"
  }
}
```

## **Step 5: Deploy to Vercel**

```bash
# Install Vercel CLI
npm i -g vercel

# Login
vercel login

# Deploy
vercel --prod

# Set environment variables
vercel env add MONGODB_URI
vercel env add JWT_SECRET
# ... add all environment variables
```

---

# 🎯 **OPTION 2: SEPARATE PLATFORMS**

## **Frontend Deployment**

### **Frontend Structure**
```
frontend/
├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── contexts/
│   ├── types/
│   └── utils/
├── public/
├── package.json
├── vite.config.ts
├── tailwind.config.js
├── tsconfig.json
└── vercel.json
```

### **Frontend package.json**
```json
{
  "name": "quicksend-frontend",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.8.0",
    "axios": "^1.6.0",
    "react-hook-form": "^7.48.0",
    "@hookform/resolvers": "^3.3.0",
    "yup": "^1.4.0",
    "react-hot-toast": "^2.4.0",
    "lucide-react": "^0.294.0",
    "recharts": "^2.8.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0",
    "@vitejs/plugin-react": "^4.2.0",
    "typescript": "^5.0.0",
    "vite": "^5.0.0",
    "tailwindcss": "^3.3.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0"
  }
}
```

### **Frontend .env**
```env
VITE_API_BASE_URL=https://your-backend-domain.com/api
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key
VITE_APP_NAME=QuickSend
```

### **Deploy Frontend to Vercel**
```bash
cd frontend
vercel --prod
```

### **Deploy Frontend to Netlify**
```bash
cd frontend
npm run build
# Upload dist/ folder to Netlify
# Or connect GitHub repo
```

## **Backend Deployment**

### **Backend Structure**
```
backend/
├── models/
├── routes/
├── services/
├── middleware/
├── server.js
├── package.json
└── vercel.json
```

### **Backend package.json**
```json
{
  "name": "quicksend-backend",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "build": "echo 'Build complete'"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^8.0.3",
    "bcryptjs": "^2.4.3",
    "jsonwebtoken": "^9.0.2",
    "nodemailer": "^6.9.7",
    "stripe": "^14.9.0",
    "cors": "^2.8.5",
    "helmet": "^7.1.0",
    "express-rate-limit": "^7.1.5",
    "express-validator": "^7.0.1",
    "multer": "^1.4.5",
    "bull": "^4.12.2",
    "redis": "^4.6.11",
    "dotenv": "^16.3.1",
    "compression": "^1.7.4",
    "morgan": "^1.10.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.2"
  }
}
```

### **Backend .env**
```env
# Database
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/quicksend

# JWT
JWT_SECRET=your-super-secret-jwt-key-here
JWT_EXPIRES_IN=7d

# Encryption
ENCRYPTION_KEY=your-32-character-hex-encryption-key

# Redis
REDIS_URL=redis://localhost:6379

# Stripe
STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret

# Email
SYSTEM_EMAIL_HOST=smtp.gmail.com
SYSTEM_EMAIL_PORT=587
SYSTEM_EMAIL_USER=your-system-email@gmail.com
SYSTEM_EMAIL_PASS=your-app-password

# CORS
FRONTEND_URL=https://your-frontend-domain.com

# Environment
NODE_ENV=production
PORT=5000
```

### **Deploy Backend to Vercel**
```bash
cd backend
vercel --prod
```

### **Deploy Backend to Railway**
```bash
cd backend
# Install Railway CLI
npm install -g @railway/cli

# Login and deploy
railway login
railway init
railway up
```

### **Deploy Backend to Render**
```bash
# Connect GitHub repo to Render
# Set environment variables in dashboard
# Auto-deploy on git push
```

---

# 🗄️ **DATABASE SETUP**

## **MongoDB Atlas Setup**

### **Step 1: Create Account**
1. Go to [MongoDB Atlas](https://cloud.mongodb.com/)
2. Create free account
3. Create new project: "QuickSend"

### **Step 2: Create Cluster**
1. Choose "Build a Database"
2. Select "M0 Sandbox" (Free)
3. Choose cloud provider and region
4. Name cluster: "quicksend-cluster"

### **Step 3: Configure Access**
1. **Database Access**:
   - Create database user
   - Username: `quicksend-user`
   - Password: Generate secure password
   - Role: `Atlas admin`

2. **Network Access**:
   - Add IP Address: `0.0.0.0/0` (Allow from anywhere)
   - Or add specific IPs for production

### **Step 4: Get Connection String**
```
mongodb+srv://quicksend-user:<password>@quicksend-cluster.xxxxx.mongodb.net/quicksend?retryWrites=true&w=majority
```

## **Redis Setup**

### **Option 1: Redis Cloud (Recommended)**
1. Go to [Redis Cloud](https://redis.com/try-free/)
2. Create free account (30MB free)
3. Create database
4. Get connection URL: `redis://username:password@host:port`

### **Option 2: Upstash Redis**
1. Go to [Upstash](https://upstash.com/)
2. Create Redis database
3. Get REST URL for serverless

---

# 💳 **STRIPE SETUP**

## **Step 1: Create Stripe Account**
1. Go to [Stripe](https://stripe.com/)
2. Create account
3. Complete business verification

## **Step 2: Get API Keys**
1. Go to Developers > API Keys
2. Copy:
   - **Publishable key**: `pk_test_...` (frontend)
   - **Secret key**: `sk_test_...` (backend)

## **Step 3: Create Products**
```bash
# Free Plan
curl https://api.stripe.com/v1/products \
  -u sk_test_your_key: \
  -d name="Free Plan" \
  -d description="500 emails/month"

# Growth Plan  
curl https://api.stripe.com/v1/products \
  -u sk_test_your_key: \
  -d name="Growth Plan" \
  -d description="10,000 emails/month"

# Agency Plan
curl https://api.stripe.com/v1/products \
  -u sk_test_your_key: \
  -d name="Agency Plan" \
  -d description="50,000 emails/month"
```

## **Step 4: Create Prices**
```bash
# Growth Plan - $29/month
curl https://api.stripe.com/v1/prices \
  -u sk_test_your_key: \
  -d product=prod_xxxxx \
  -d unit_amount=2900 \
  -d currency=usd \
  -d "recurring[interval]=month"

# Agency Plan - $99/month  
curl https://api.stripe.com/v1/prices \
  -u sk_test_your_key: \
  -d product=prod_xxxxx \
  -d unit_amount=9900 \
  -d currency=usd \
  -d "recurring[interval]=month"
```

---

# 📧 **SMTP SETUP GUIDE**

## **Gmail SMTP (Development)**

### **Step 1: Enable 2FA**
1. Go to Google Account settings
2. Security > 2-Step Verification
3. Turn on 2FA

### **Step 2: Generate App Password**
1. Security > App passwords
2. Select app: "Mail"
3. Select device: "Other" → "QuickSend"
4. Copy 16-character password

### **Step 3: SMTP Settings**
```env
SYSTEM_EMAIL_HOST=smtp.gmail.com
SYSTEM_EMAIL_PORT=587
SYSTEM_EMAIL_USER=your-email@gmail.com
SYSTEM_EMAIL_PASS=your-16-char-app-password
```

## **SendGrid SMTP (Production)**

### **Step 1: Create Account**
1. Go to [SendGrid](https://sendgrid.com/)
2. Create free account (100 emails/day)
3. Verify email address

### **Step 2: Create API Key**
1. Settings > API Keys
2. Create API Key
3. Choose "Full Access"
4. Copy API key

### **Step 3: Domain Authentication**
1. Settings > Sender Authentication
2. Authenticate Domain
3. Add DNS records to your domain
4. Verify authentication

### **Step 4: SMTP Settings**
```env
SYSTEM_EMAIL_HOST=smtp.sendgrid.net
SYSTEM_EMAIL_PORT=587
SYSTEM_EMAIL_USER=apikey
SYSTEM_EMAIL_PASS=your-sendgrid-api-key
```

---

# 🚀 **DEPLOYMENT STEPS**

## **Prerequisites**
- [ ] Node.js 18+ installed
- [ ] Git installed
- [ ] MongoDB Atlas account
- [ ] Redis account
- [ ] Stripe account
- [ ] SMTP provider account

## **Local Development**

### **Step 1: Clone and Setup**
```bash
# Clone repository
git clone https://github.com/yourusername/quicksend.git
cd quicksend

# Install dependencies
npm install

# Create environment file
cp .env.example .env
# Fill in your environment variables
```

### **Step 2: Start Development**
```bash
# Start both frontend and backend
npm run dev

# Or start separately
npm run dev:frontend  # http://localhost:5173
npm run dev:backend   # http://localhost:5000
```

## **Production Deployment**

### **Step 1: Environment Variables**
Set these in your deployment platform:

**Required Variables:**
```env
MONGODB_URI=mongodb+srv://...
JWT_SECRET=your-secret-key
ENCRYPTION_KEY=32-char-hex-key
REDIS_URL=redis://...
STRIPE_SECRET_KEY=sk_live_...
SYSTEM_EMAIL_HOST=smtp.sendgrid.net
SYSTEM_EMAIL_PORT=587
SYSTEM_EMAIL_USER=apikey
SYSTEM_EMAIL_PASS=your-api-key
FRONTEND_URL=https://your-domain.com
NODE_ENV=production
```

### **Step 2: Deploy Backend**
```bash
# Vercel
cd backend
vercel --prod

# Railway
railway up

# Render
git push origin main
```

### **Step 3: Deploy Frontend**
```bash
# Update API URL in frontend/.env
VITE_API_BASE_URL=https://your-backend-domain.com/api

# Deploy
cd frontend
vercel --prod
```

### **Step 4: Configure CORS**
Update backend CORS settings:
```js
app.use(cors({
  origin: [
    'https://your-frontend-domain.com',
    'http://localhost:5173' // for development
  ],
  credentials: true
}));
```

---

# ✅ **TESTING CHECKLIST**

## **Local Testing**
- [ ] Backend starts without errors
- [ ] Frontend connects to backend
- [ ] User registration works
- [ ] Login/logout works
- [ ] SMTP connection test passes
- [ ] Email sending works
- [ ] Database operations work
- [ ] File uploads work

## **Production Testing**
- [ ] All environment variables set
- [ ] Database connection works
- [ ] Redis connection works
- [ ] SMTP sending works
- [ ] Stripe webhooks work
- [ ] CORS configured correctly
- [ ] SSL certificates valid
- [ ] Performance acceptable

---

# 🔧 **TROUBLESHOOTING**

## **Common Issues**

### **CORS Errors**
```js
// Add to backend server.js
app.use(cors({
  origin: process.env.FRONTEND_URL,
  credentials: true
}));
```

### **Environment Variables Not Loading**
```bash
# Check if .env file exists
ls -la .env

# Verify variables are set
echo $MONGODB_URI
```

### **Database Connection Failed**
```js
// Check MongoDB URI format
mongodb+srv://username:password@cluster.mongodb.net/database

// Verify IP whitelist in MongoDB Atlas
// Add 0.0.0.0/0 for testing
```

### **SMTP Authentication Failed**
```bash
# Gmail: Use app password, not regular password
# SendGrid: Use 'apikey' as username
# Check firewall/port blocking
```

### **Vercel Function Timeout**
```json
// vercel.json
{
  "functions": {
    "server.js": {
      "maxDuration": 30
    }
  }
}
```

---

# 📞 **SUPPORT RESOURCES**

- **Vercel Docs**: https://vercel.com/docs
- **MongoDB Atlas**: https://docs.atlas.mongodb.com/
- **Stripe Docs**: https://stripe.com/docs
- **SendGrid Docs**: https://docs.sendgrid.com/
- **Railway Docs**: https://docs.railway.app/
- **Render Docs**: https://render.com/docs

---

# 🎉 **POST-DEPLOYMENT**

After successful deployment:

1. **Monitor Performance**
   - Set up error tracking (Sentry)
   - Monitor API response times
   - Track email delivery rates

2. **Security**
   - Enable rate limiting
   - Set up SSL certificates
   - Configure firewall rules

3. **Scaling**
   - Monitor resource usage
   - Set up auto-scaling
   - Optimize database queries

4. **Backup**
   - Set up database backups
   - Document recovery procedures
   - Test backup restoration

Your QuickSend application is now ready for production! 🚀