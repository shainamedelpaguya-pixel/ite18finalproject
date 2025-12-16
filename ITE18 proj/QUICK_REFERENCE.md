# ⚡ Quick Reference - Vehicle Rental System
## Last-Minute Study Sheet

---

## 🎯 Project in 30 Seconds
**What:** Vehicle rental management system with 3 user roles  
**Stack:** Laravel 12 (Backend) + Next.js 16 (Frontend) + SQLite (Database)  
**Auth:** Token-based (Laravel Sanctum)

---

## 👥 User Roles (3 Types)

| Role | Can Do | Cannot Do |
|------|--------|-----------|
| **Renter** | Request rentals, View own rentals, Pay, Cancel | Approve rentals, See others' rentals, Reports |
| **Staff** | Approve/reject rentals, Manage vehicles, View all rentals | Create staff, Access reports |
| **Manager** | Everything + Reports + Create staff | Nothing (full access) |

---

## 🔄 Rental Workflow

```
Renter Request → Pending → Staff Approves → Approved → Payment → Rented → Returned
                                    ↓
                                 Rejected
```

**Statuses:** `pending` → `approved` → `paid` → `rented` → `returned`  
**OR:** `pending` → `rejected`  
**OR:** `pending`/`approved` → `cancelled`

---

## 🗄️ Database Tables (6 Main)

1. **users** - Authentication (email, password, role)
2. **renters** - Renter profiles (linked to users by email)
3. **employees** - Staff/Manager profiles
4. **vehicles** - Vehicle inventory (type, model, price, status)
5. **rentals** - Rental transactions (renter, vehicle, dates, cost, status)
6. **payments** - Payment records (linked to rentals)

---

## 🔐 Authentication Flow

1. User registers/logs in → Gets token
2. Token stored in localStorage
3. Token sent in header: `Authorization: Bearer {token}`
4. Middleware checks token → Allows/denies access

---

## 🛡️ Security Features

- ✅ Password hashing (bcrypt)
- ✅ Token-based auth (no sessions)
- ✅ Role-based access control (middleware)
- ✅ Input validation
- ✅ SQL injection protection (Eloquent ORM)

---

## 📡 Key API Endpoints

**Auth:**
- `POST /api/register` - Register (renters only)
- `POST /api/login` - Login
- `POST /api/logout` - Logout

**Rentals:**
- `POST /api/rentals/request` - Request rental (renter)
- `POST /api/rentals/{id}/approve` - Approve (staff/manager)
- `POST /api/rentals/{id}/reject` - Reject (staff/manager)
- `POST /api/rentals/{id}/pay` - Make payment (renter)

**Vehicles:**
- `GET /api/vehicles` - List all (all users)
- `POST /api/vehicles` - Create (staff/manager)

**Reports (Manager only):**
- `GET /api/reports/revenue` - Revenue report
- `GET /api/reports/usage` - Usage stats

---

## 💰 Cost Calculation

```php
days = (end_date - start_date) + 1
total_cost = vehicle.price_per_day × days
```

---

## 🚫 Double-Booking Prevention

Before approval, system checks:
- Date overlaps with existing rentals
- Only checks: `pending`, `approved`, `paid`, `rented` statuses
- If conflict → Approval denied

---

## 🏗️ Architecture

```
Frontend (Next.js :3000) ←→ API (Laravel :8000) ←→ Database (SQLite)
```

**Communication:** HTTP/JSON requests

---

## 🎨 Frontend Pages

- `/auth` - Login/Register
- `/renter` - Renter dashboard
- `/staff` - Staff dashboard
- `/manager` - Manager dashboard
- `/vehicles` - Vehicle management
- `/profile` - User profile

---

## 🔑 Key Concepts

1. **Sanctum:** Token-based authentication library
2. **Eloquent:** Laravel's ORM (Object-Relational Mapping)
3. **Middleware:** Code that runs before controller (auth check, role check)
4. **RESTful API:** Standard HTTP methods (GET, POST, PUT, DELETE)
5. **Foreign Keys:** Database relationships (rentals → vehicles, rentals → renters)

---

## ❓ Common Questions & Answers

**Q: How does authentication work?**  
A: Token-based. User logs in, gets token, token sent in header for all requests.

**Q: How do you prevent double-booking?**  
A: Check date overlaps before approval. If vehicle has conflicting rental, deny approval.

**Q: What happens when rental is approved?**  
A: Status → 'approved', Vehicle status → 'reserved', Renter can pay.

**Q: How is cost calculated?**  
A: Automatically: (days × price_per_day)

**Q: Can renters see others' rentals?**  
A: No, only their own. Staff/Manager see all.

**Q: What database?**  
A: SQLite (easy dev setup), can switch to MySQL/PostgreSQL.

---

## 🚀 Run Commands

```bash
# Backend
php artisan migrate      # Setup database
php artisan serve        # Start server (port 8000)

# Frontend
cd frontend
npm run dev             # Start dev server (port 3000)
```

---

## 📊 Rental Status Flow

```
pending → approved → paid → rented → returned
   ↓         ↓
rejected  cancelled
```

---

## 🎯 Presentation Structure

1. **Introduction** (30s) - What is it?
2. **Architecture** (1min) - How it works
3. **Demo** (2min) - Show key features
4. **Security** (30s) - How it's secure
5. **Q&A** - Answer questions

---

**Remember:** You built this! Be confident! 💪

---

*Quick reference for presentation day*
