# Express Auth Email Backend Template

## Overview

A minimal, production-minded Express backend template that implements user authentication with email verification. It provides secure user registration (verification tokens sent by email), bcrypt-hashed passwords, JWT-based login and protected routes, and a simple MongoDB/Mongoose data model. Designed for rapid prototyping and easy extension—swap the email adapter, add roles/permissions, or plug into a frontend with minimal changes.

Includes:

- Email verification flow (register → verify token → activate account)
- Login issuing JWT access tokens (configurable expiry)
- Password hashing with bcrypt and optional password-reset token support
- Environment-driven config (MONGO_URI, JWT_SECRET)

### Key features

- User registration with email verification
- Login with JWT access tokens
- Password hashing (bcrypt)
- Token-based protected routes

### Quick start

1. Install dependencies: npm install
2. Create a .env file (MONGO_URI, JWT_SECRET)
3. Start in dev: npm run dev

### Typical endpoints

- POST /auth/register
- POST /auth/login

### Intended use

Serve as a starter backend for apps that need secure user authentication and email-based account verification, easily extended for additional user management and business logic.

## Dependencies

- Express
- MongoDB/Mongoose
- Dotenv
- Morgan
- Cors
- jwtwebtoken
- bcrypt

## Dev Dependencies

- Nodemon

# Generate random key

- openssl rand -hex 32 (on the terminal)
