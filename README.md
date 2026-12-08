# Expense Management SaaS - Backend (Node.js)

Stack: Node.js, Express, Prisma (SQLite), JWT, multer.

## Run it
```
npm install
npx prisma migrate dev --name init
npm run dev
```
Open http://localhost:3000 - you should see {"message":"Expense app is running"}.

Change JWT_SECRET in `.env` before using this for anything real.

## Modules
- Module 1 (auth/tenants): src/routes/auth.js, users.js, categories.js
- Module 2 (expenses/approvals): src/routes/expenses.js
- Module 3 (reports): src/routes/budgets.js, reports.js

## API
Auth (no token needed for the first two)
- POST /api/auth/register-company   { companyName, name, email, password }
- POST /api/auth/login              { email, password }
- GET  /api/auth/me

Users and categories
- POST /api/users                   (admin) { name, email, password, role, managerId }
- GET  /api/users                   (admin, manager)
- GET  /api/categories
- POST /api/categories              (admin) { name }

Expenses (send header: Authorization: Bearer <token>)
- POST   /api/expenses              form-data: amount, date, categoryId, note, submit, receipt (file)
- GET    /api/expenses              ?status=submitted&mine=true
- GET    /api/expenses/pending      (manager, admin) approval queue
- GET    /api/expenses/:id
- GET    /api/expenses/:id/receipt
- PATCH  /api/expenses/:id          edit own draft/rejected expense
- POST   /api/expenses/:id/submit
- POST   /api/expenses/:id/review   (manager, admin) { decision: "approved"|"rejected", comment }
- POST   /api/expenses/:id/reimburse (admin)
- DELETE /api/expenses/:id          own drafts only

Budgets and reports (admin)
- POST /api/budgets                 { categoryId, month: "2026-10", limitAmount }
- GET  /api/budgets?month=2026-10
- GET  /api/reports/summary?month=2026-10
- GET  /api/reports/budget-utilization?month=2026-10

## Quick test with curl
```
# 1. Register a company (returns a token)
curl -X POST http://localhost:3000/api/auth/register-company \
  -H "Content-Type: application/json" \
  -d '{"companyName":"Acme","name":"Asha","email":"asha@acme.com","password":"password123"}'

# 2. Use the token
curl http://localhost:3000/api/categories -H "Authorization: Bearer YOUR_TOKEN"
```
