# E-commerce-webshop
E-Commerce website with payment processing system
E-Commerce Backend – Production Ready

A secure, scalable REST API for an e-commerce platform built with Node.js, Express, MongoDB, and Stripe. Features JWT authentication, role-based access, product management, order processing with Stripe Checkout, and webhook handling.

Features

· User registration/login with JWT
· Role-based authorization (customer/admin)
· Full product CRUD with search, filtering, sorting, pagination
· Order creation integrated with Stripe Checkout
· Stripe webhook for payment status updates
· Security: Helmet, CORS, rate limiting, input validation
· Comprehensive error handling
· Unit & integration tests with Jest + Supertest

Prerequisites

· Node.js ≥ 18
· MongoDB (local or Atlas)
· Stripe account (test keys for development)

Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/your-username/ecommerce-backend.git
   cd ecommerce-backend
   ```
2. Install dependencies
   ```bash
   npm install
   ```
3. Set up environment variables
   ```bash
   cp .env.example .env
   ```
   Fill in your MONGODB_URI, JWT_SECRET, STRIPE_SECRET_KEY, and STRIPE_WEBHOOK_SECRET.
4. Run the app
   ```bash
   # Development (with nodemon)
   npm run dev
   
   # Production
   npm start
   ```
5. Run tests
   ```bash
   npm test
   ```
   Tests use an in-memory MongoDB database; no external setup required.

API Endpoints

Auth

· POST /api/v1/auth/register – Register a new user
· POST /api/v1/auth/login – Login and receive JWT
· GET  /api/v1/auth/profile – Get current user (protected)

Products

· GET    /api/v1/products – List products (supports search, category, page, limit, sort)
· GET    /api/v1/products/:id – Get single product
· POST   /api/v1/products – Create product (admin)
· PUT    /api/v1/products/:id – Update product (admin)
· DELETE /api/v1/products/:id – Delete product (admin)

Orders

· POST /api/v1/orders – Create order, returns Stripe payment URL (protected)
· GET  /api/v1/orders – Get user's orders (protected)

Webhook

· POST /api/v1/webhook – Stripe webhook endpoint (raw body)

Deployment to Production

1. Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/your-username/ecommerce-backend.git
git push -u origin main
```

2. Deploy to a Cloud Platform (e.g., Render, Railway, Heroku)

· Create a new Web Service.
· Set the build command: npm install
· Set the start command: npm start
· Add all environment variables from .env in the platform's dashboard.
· For Stripe webhooks, set the webhook URL to https://your-domain.com/api/v1/webhook in your Stripe dashboard.
· Ensure MongoDB is accessible (Atlas is a great choice).

3. GitHub Actions (Optional CI/CD)

You can add a .github/workflows/test.yml to run tests on every push:

```yaml
name: Run Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
      - run: npm ci
      - run: npm test
```

Architectural Decisions

1. Separation of Concerns (Layered Architecture)

· Models: Database schemas and business logic (password hashing, order number generation).
· Controllers: Handle request/response and delegate to services.
· Services: Isolate third-party integrations (Stripe) for testability and maintainability.
· Middleware: Cross-cutting concerns (auth, error handling, rate limiting).
· Config: Environment-specific setup.

This structure makes the codebase easier to extend, test, and debug.

2. Security First

· Helmet sets secure HTTP headers.
· CORS restricts origin domains in production.
· Rate limiting prevents brute force and DDoS.
· JWT with strong secret and expiry.
· Password hashing with bcrypt (12 salt rounds).
· Input validation via express-validator on every route.
· Payload size limits (10kb) prevent body-parser attacks.

3. Database Design

· MongoDB with Mongoose for flexible document structure suited for product catalogs.
· Indexes on frequently queried fields (email, category, text search) to boost performance.
· select: false on sensitive fields (password) to avoid accidental leaks.
· Virtuals for computed properties (discount percentage) without storing redundant data.

4. Payment Integration

· Stripe Checkout handles PCI compliance, reducing security burden.
· Webhooks process asynchronous payment confirmation, updating order status and inventory.
· Payment service abstraction allows easy swap of payment providers in the future.

5. Testing

· Jest + Supertest for API-level integration tests.
· mongodb-memory-server provides a disposable test database, ensuring tests are isolated and repeatable.
· Tests cover positive and negative scenarios, authentication, and role authorization.

6. Environment-Driven Configuration

· All secrets and environment-specific variables are stored in .env, never committed.
· The app can run in different modes (development, test, production) with appropriate logging and DB connections.

7. Logging & Monitoring

· Morgan for HTTP request logging (combined format in production).
· A /health endpoint for uptime monitoring.
· Centralized error handler provides consistent error responses.

Production Checklist

· Set strong JWT_SECRET (long random string)
· Replace Stripe test keys with live keys
· Enable HTTPS on your domain
· Configure Stripe webhook endpoint with production URL
· Set NODE_ENV=production
· Use MongoDB Atlas with proper security settings (IP whitelist, strong password)
· Monitor logs with a service like Papertrail or Sentry
· Regularly update dependencies

---

That's it! Your production-ready e-commerce backend is ready to scale. For any questions, feel free to open an issue on GitHub.
