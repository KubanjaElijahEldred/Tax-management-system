# Tax Management System

A comprehensive tax management system with receipt generation capabilities built with Node.js, MongoDB, React, and Java.

## Features

- 📊 Tax Filing Management
- 💰 Payment Tracking
- 📄 Automated Receipt Generation (PDF)
- 👥 User Authentication & Authorization
- 📈 Tax Analytics Dashboard
- 🔒 Secure Data Storage
- 📧 Email Notifications

## Technology Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **Frontend**: React, TailwindCSS, Lucide Icons
- **Receipt Generation**: PDFKit (Node.js) + Java PDF Generator
- **Authentication**: JWT

## Prerequisites

- Node.js (v16 or higher)
- MongoDB (v5 or higher)
- Java JDK 11 or higher (for Java-based PDF generation)
- npm or yarn

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm run install-all
   ```

3. Set up environment variables:
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and add your configuration

4. Start MongoDB:
   ```bash
   mongod
   ```

5. Run the application:
   ```bash
   # Development mode (backend + frontend)
   npm run dev:full

   # Backend only
   npm run dev

   # Frontend only
   npm run client
   ```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get user profile

### Tax Returns
- `GET /api/tax-returns` - Get all tax returns
- `POST /api/tax-returns` - Create tax return
- `GET /api/tax-returns/:id` - Get single tax return
- `PUT /api/tax-returns/:id` - Update tax return
- `DELETE /api/tax-returns/:id` - Delete tax return

### Payments
- `GET /api/payments` - Get all payments
- `POST /api/payments` - Create payment
- `GET /api/payments/:id/receipt` - Generate receipt

### Analytics
- `GET /api/analytics/summary` - Get tax summary
- `GET /api/analytics/yearly` - Get yearly analytics

## Project Structure

```
tax-management-system/
├── server/
│   ├── config/         # Configuration files
│   ├── models/         # MongoDB models
│   ├── routes/         # API routes
│   ├── controllers/    # Route controllers
│   ├── middleware/     # Custom middleware
│   ├── utils/          # Utility functions
│   └── server.js       # Entry point
├── client/             # React frontend
│   ├── src/
│   │   ├── components/ # React components
│   │   ├── pages/      # Page components
│   │   ├── services/   # API services
│   │   ├── context/    # React context
│   │   └── utils/      # Utility functions
├── java-receipt-generator/ # Java PDF generator
└── package.json

```

## Default Users

- Email: admin@tax.com
- Password: admin123

## License

ISC
