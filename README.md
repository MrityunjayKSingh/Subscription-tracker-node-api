# Subscription Tracker API

A modern, secure REST API for managing and tracking subscriptions. Built with Express.js, MongoDB, and equipped with advanced security features like rate limiting, bot detection, and email notifications.

## 📋 Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Environment Setup](#environment-setup)
- [Running the Application](#running-the-application)
- [API Endpoints](#api-endpoints)
- [Authentication](#authentication)
- [Security Features](#security-features)
- [Database Models](#database-models)
- [Configuration](#configuration)
- [Development](#development)

## 🎯 Overview

Subscription Tracker API is a backend service designed to help users manage their subscriptions efficiently. Users can create accounts, add subscriptions with various details, track renewal dates, and receive email reminders. The API includes built-in protection against abuse through rate limiting and bot detection.

## 🛠 Tech Stack

- **Runtime**: Node.js (ES Modules)
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs
- **Security**: Arcjet (bot detection, rate limiting, DDoS protection)
- **Email**: Nodemailer
- **Workflows**: Upstash Workflow (for scheduled reminders)
- **Development**: Nodemon, ESLint

## ✨ Features

- **User Authentication**: Sign up, sign in, and sign out functionality
- **Subscription Management**: Create, read, update, and delete subscriptions
- **Subscription Tracking**: Track renewal dates and auto-expire subscriptions
- **Email Notifications**: Receive reminders before subscription renewals
- **Security Features**:
  - JWT-based authentication
  - Rate limiting (5 requests per 10 seconds)
  - Bot detection and blocking
  - DDoS protection via Arcjet Shield
  - Password hashing with bcryptjs
- **Flexible Subscription Categories**: Sports, News, Entertainment, Lifestyle, Technology, Finance, Politics, Other
- **Multi-Currency Support**: USD, EUR, GBP
- **Multiple Renewal Frequencies**: Daily, Weekly, Monthly, Yearly

## 📁 Project Structure

```
subscription-tracker-api/
├── config/                 # Configuration files
│   ├── arcjet.js          # Arcjet security configuration
│   ├── env.js             # Environment variables
│   ├── nodemailer.js      # Email service configuration
│   └── upstash.js         # Workflow service configuration
├── controllers/           # Business logic
│   ├── auth.controller.js
│   ├── subscription.controller.js
│   ├── user.controller.js
│   └── workflow.controller.js
├── database/             # Database connection
│   └── mongodb.js
├── middlewares/          # Custom middleware
│   ├── arcjet.middleware.js
│   ├── auth.middleware.js
│   └── error.middleware.js
├── models/               # Mongoose schemas
│   ├── subscription.model.js
│   └── user.model.js
├── routes/               # API route definitions
│   ├── auth.routes.js
│   ├── subscription.routes.js
│   ├── user.routes.js
│   └── workflow.routes.js
├── utils/                # Utility functions
│   ├── email-template.js
│   └── send-email.js
├── app.js                # Express app setup
├── package.json          # Dependencies
├── eslint.config.js      # Linting configuration
└── .env.development.local # Environment variables (local)
```

## 📦 Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd subscription-tracker-api
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

## 🔧 Environment Setup

Create a `.env.development.local` file in the root directory with the following variables:

```env
# Server Configuration
PORT=5000
NODE_ENV=development
SERVER_URL=http://localhost:5000

# Database
DB_URI=mongodb://localhost:27017/subscription-tracker

# JWT Configuration
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRES_IN=7d

# Arcjet Security
ARCJET_ENV=development
ARCJET_KEY=your_arcjet_key_here

# Upstash Workflow
QSTASH_TOKEN=your_qstash_token_here
QSTASH_URL=your_qstash_url_here

# Email Configuration
EMAIL_PASSWORD=your_email_password_here
```

**Note**: Ensure MongoDB is running locally or update `DB_URI` with your MongoDB connection string.

## 🚀 Running the Application

### Development Mode
Start the development server with auto-reload:
```bash
npm run dev
```

### Production Mode
Start the server:
```bash
npm start
```

The server will be running at `http://localhost:5000`

## 📡 API Endpoints

### Authentication Routes (`/api/v1/auth`)
- `POST /sign-up` - Create a new user account
- `POST /sign-in` - Sign in with email and password
- `POST /sign-out` - Sign out user

### User Routes (`/api/v1/users`)
- `GET /` - Get all users
- `GET /:id` - Get user details (requires auth)
- `POST /` - Create new user (stub)
- `PUT /:id` - Update user (stub)
- `DELETE /:id` - Delete user (stub)

### Subscription Routes (`/api/v1/subscriptions`)
- `GET /` - Get all subscriptions (stub)
- `GET /:id` - Get subscription details (stub)
- `POST /` - Create subscription (requires auth)
- `PUT /:id` - Update subscription (stub)
- `DELETE /:id` - Delete subscription (stub)
- `GET /user/:id` - Get user's subscriptions (requires auth)
- `PUT /:id/cancel` - Cancel subscription (stub)
- `GET /upcoming-renewals` - Get upcoming renewals (stub)

### Workflow Routes (`/api/v1/workflows`)
- `POST /subscription/reminder` - Send subscription reminders

## 🔐 Authentication

The API uses JWT (JSON Web Tokens) for authentication:

1. **Sign Up**: User registers with name, email, and password
2. **Sign In**: User receives a JWT token valid for 7 days
3. **Protected Routes**: Include token in Authorization header:
   ```
   Authorization: Bearer <your_jwt_token>
   ```

## 🛡️ Security Features

### Arcjet Protection
- **Shield Mode**: DDoS protection and general attack prevention
- **Bot Detection**: Blocks malicious bots (allows search engines)
- **Rate Limiting**: 
  - Capacity: 10 requests per bucket
  - Refill rate: 5 tokens per 10 seconds
  - Applied per IP address

### Password Security
- Passwords hashed with bcryptjs (salt rounds: 10)
- Validation: minimum 6 characters

### Data Validation
- Email format validation
- User name: 2-50 characters
- Subscription price: must be > 0
- Date validations (start date in past, renewal after start)

## 💾 Database Models

### User Model
```javascript
{
  name: String (2-50 chars),
  email: String (unique, lowercase),
  password: String (hashed, min 6 chars),
  timestamps: {
    createdAt: Date,
    updatedAt: Date
  }
}
```

### Subscription Model
```javascript
{
  name: String (2-100 chars),
  price: Number (min: 0),
  currency: String (USD, EUR, GBP),
  frequency: String (daily, weekly, monthly, yearly),
  category: String (sports, news, entertainment, lifestyle, technology, finance, politics, other),
  paymentMethod: String,
  status: String (active, cancelled, expired),
  startDate: Date (must be past),
  renewalDate: Date (auto-calculated if missing),
  user: ObjectId (reference to User),
  timestamps: {
    createdAt: Date,
    updatedAt: Date
  }
}
```

### Auto-calculated Fields
- **Renewal Date**: Auto-calculated based on start date and frequency if not provided
- **Status**: Auto-updated to "expired" if renewal date has passed

## ⚙️ Configuration

### Arcjet Configuration
Rate limiting and bot detection are configured in `config/arcjet.js`:
- IP-based rate limiting
- Live mode for production protection
- Search engine bot allowlist

### Database Connection
MongoDB connection is handled in `database/mongodb.js` with Mongoose.

### Email Service
Nodemailer is configured in `config/nodemailer.js` for sending subscription reminders.

## 👨‍💻 Development

### Available Scripts
- `npm run dev` - Start development server with hot reload
- `npm start` - Start production server
- `npm run lint` - Run ESLint (configured via `eslint.config.js`)

### Dependencies Overview
- **express**: Web framework
- **mongoose**: MongoDB ODM
- **jsonwebtoken**: JWT generation and verification
- **bcryptjs**: Password hashing
- **@arcjet/node**: Security middleware
- **nodemailer**: Email sending
- **@upstash/workflow**: Serverless workflow orchestration
- **dayjs**: Date manipulation
- **dotenv**: Environment variable management

## 📝 Notes

- Several subscription endpoints are currently stubs (placeholder implementations)
- The workflow reminder system uses Upstash for scheduled email notifications
- The API validates all input and provides descriptive error messages
- Transaction support is implemented for critical operations (e.g., user creation)

## 🤝 Contributing

When contributing:
1. Follow the existing code structure
2. Ensure all routes have proper error handling
3. Include validation for input data
4. Use middleware for cross-cutting concerns
5. Run linter before committing

---

**Project Name**: SubDub  
**Version**: 0.0.0  
**License**: Private
