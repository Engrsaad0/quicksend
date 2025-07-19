# QuickSend - Email Marketing SaaS Platform

![QuickSend Logo](https://via.placeholder.com/200x80/7928CA/FFFFFF?text=QuickSend)

**QuickSend** is a comprehensive email marketing SaaS platform built for agencies and businesses to send bulk emails with high deliverability. Built with modern technologies and designed for scale.

## 🚀 Features

### 📧 Email Campaign Management
- **Bulk Email Sending** with SMTP integration
- **Campaign Scheduling** and automation
- **Email Templates** with drag-and-drop editor
- **Personalization** with merge tags
- **A/B Testing** capabilities
- **Campaign Analytics** and reporting

### 📊 Advanced Analytics
- **Real-time Tracking** (opens, clicks, bounces)
- **Deliverability Monitoring**
- **Performance Dashboards**
- **Engagement Metrics**
- **Geographic Analytics**
- **Device & Browser Tracking**

### 👥 Contact Management
- **Email List Management** with segmentation
- **CSV Import/Export** with field mapping
- **Contact Segmentation** and tagging
- **Unsubscribe Management**
- **Bounce Handling**
- **GDPR Compliance** tools

### 🔐 Enterprise Security
- **JWT Authentication** with refresh tokens
- **Role-based Access Control**
- **SMTP Credential Encryption**
- **Rate Limiting** and DDoS protection
- **Input Validation** and sanitization
- **Audit Logging**

### 💳 Billing & Plans
- **Stripe Integration** for payments
- **Multiple Pricing Tiers**
- **Usage-based Billing**
- **Invoice Management**
- **Subscription Analytics**

## 🛠️ Tech Stack

### Backend
- **Node.js** + **Express.js**
- **MongoDB** with Mongoose ODM
- **Redis** for job queues and caching
- **JWT** for authentication
- **Nodemailer** for email sending
- **Stripe** for payment processing
- **Bull Queue** for background jobs

### Frontend
- **React 18** with TypeScript
- **Tailwind CSS** for styling
- **React Hook Form** for form handling
- **React Router** for navigation
- **Recharts** for analytics visualization
- **Lucide React** for icons

### Infrastructure
- **Vercel** for deployment
- **MongoDB Atlas** for database
- **Redis Cloud** for job processing
- **Cloudinary** for file storage

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ installed
- MongoDB Atlas account
- Redis Cloud account (or local Redis)
- Stripe account for billing

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/quicksend.git
cd quicksend
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Environment Setup
Copy `.env.example` to `.env` and configure:

```env
# Database
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/quicksend

# JWT
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRES_IN=7d

# Encryption
ENCRYPTION_KEY=your-32-character-hex-key

# Redis
REDIS_URL=redis://localhost:6379

# Stripe
STRIPE_SECRET_KEY=sk_test_your_stripe_key
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret

# Email
SYSTEM_EMAIL_HOST=smtp.gmail.com
SYSTEM_EMAIL_PORT=587
SYSTEM_EMAIL_USER=your-email@gmail.com
SYSTEM_EMAIL_PASS=your-app-password

# Frontend
FRONTEND_URL=http://localhost:3000
```

### 4. Run Development Server
```bash
# Backend
npm run dev

# Frontend (in another terminal)
cd frontend
npm run dev
```

Visit `http://localhost:3000` to see the application.

## 📦 Deployment

### Deploy to Vercel
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod

# Set environment variables
vercel env add MONGODB_URI
vercel env add JWT_SECRET
# ... add all environment variables
```

### Environment Variables for Production
Set these in your Vercel dashboard:
- `MONGODB_URI` - MongoDB Atlas connection string
- `JWT_SECRET` - JWT signing secret
- `ENCRYPTION_KEY` - 32-character hex key for SMTP encryption
- `REDIS_URL` - Redis Cloud connection URL
- `STRIPE_SECRET_KEY` - Stripe secret key
- `SYSTEM_EMAIL_*` - System email configuration

## 📧 SMTP Setup

### Gmail SMTP (Development)
1. Enable 2FA on your Gmail account
2. Generate an App Password
3. Use these settings:
   - Host: `smtp.gmail.com`
   - Port: `587`
   - Username: Your Gmail address
   - Password: 16-character app password

### SendGrid (Production)
1. Create SendGrid account
2. Generate API key
3. Configure sender authentication
4. Use these settings:
   - Host: `smtp.sendgrid.net`
   - Port: `587`
   - Username: `apikey`
   - Password: Your SendGrid API key

## 🏗️ Project Structure

```
quicksend/
├── models/              # MongoDB models
│   ├── User.js
│   ├── Campaign.js
│   ├── EmailList.js
│   └── EmailEvent.js
├── routes/              # API routes
│   ├── auth.js
│   ├── campaigns.js
│   ├── emailLists.js
│   └── analytics.js
├── middleware/          # Express middleware
│   ├── auth.js
│   ├── validation.js
│   └── errorHandler.js
├── services/            # Business logic
│   ├── emailService.js
│   ├── jobQueue.js
│   └── stripeService.js
├── src/                 # Frontend source
│   ├── components/
│   ├── pages/
│   ├── services/
│   └── utils/
└── server.js           # Express server
```

## 🔧 API Documentation

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/forgot-password` - Password reset
- `GET /api/auth/me` - Get current user

### Campaigns
- `GET /api/campaigns` - List campaigns
- `POST /api/campaigns` - Create campaign
- `PUT /api/campaigns/:id` - Update campaign
- `DELETE /api/campaigns/:id` - Delete campaign
- `POST /api/campaigns/:id/send` - Send campaign

### Email Lists
- `GET /api/email-lists` - List email lists
- `POST /api/email-lists` - Create email list
- `POST /api/email-lists/:id/import` - Import contacts
- `GET /api/email-lists/:id/contacts` - Get contacts

### Analytics
- `GET /api/analytics/dashboard` - Dashboard stats
- `GET /api/analytics/campaigns/:id` - Campaign analytics
- `GET /api/analytics/events` - Email events

## 🧪 Testing

### Run Tests
```bash
npm test
```

### Test Coverage
```bash
npm run test:coverage
```

## 📊 Monitoring

### Health Check
```bash
curl https://your-app.vercel.app/health
```

### Performance Monitoring
- Monitor email delivery rates
- Track API response times
- Monitor database performance
- Track user engagement metrics

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- 📧 Email: support@quicksend.com
- 💬 Discord: [Join our community](https://discord.gg/quicksend)
- 📖 Documentation: [docs.quicksend.com](https://docs.quicksend.com)
- 🐛 Issues: [GitHub Issues](https://github.com/yourusername/quicksend/issues)

## 🙏 Acknowledgments

- Built with [Bolt.new](https://bolt.new) for rapid development
- Icons by [Lucide](https://lucide.dev)
- UI components inspired by [Tailwind UI](https://tailwindui.com)
- Email templates by [MJML](https://mjml.io)

---

**Made with ❤️ by the QuickSend Team**

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/yourusername/quicksend)