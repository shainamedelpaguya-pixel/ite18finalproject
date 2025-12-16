# 🎓 Project Reviewer - Vehicle Rental Management System
## Study Guide for Presentation

---

## 📋 Table of Contents
1. [Project Overview](#project-overview)
2. [Technology Stack](#technology-stack)
3. [System Architecture](#system-architecture)
4. [Database Structure](#database-structure)
5. [User Roles & Permissions](#user-roles--permissions)
6. [Authentication Flow](#authentication-flow)
7. [Key Features](#key-features)
8. [API Endpoints](#api-endpoints)
9. [Frontend Structure](#frontend-structure)
10. [Important Concepts](#important-concepts)
11. [Common Presentation Questions](#common-presentation-questions)

---

## 🎯 Project Overview

**Project Name:** Vehicle Rental Management System

**Purpose:** A web-based application for managing vehicle rentals with different user roles (Renters, Staff, Managers)

**Type:** Full-stack web application

**Key Functionality:**
- Vehicle inventory management
- Rental request and approval workflow
- Payment processing
- User role-based access control
- Reports and analytics

---

## 💻 Technology Stack

### Backend
- **Framework:** Laravel 12 (PHP 8.2+)
- **Authentication:** Laravel Sanctum (Token-based)
- **Database:** SQLite (can be switched to MySQL/PostgreSQL)
- **ORM:** Eloquent ORM

### Frontend
- **Framework:** Next.js 16
- **UI Library:** React 19
- **Styling:** Tailwind CSS v4
- **HTTP Client:** Axios

### Development Tools
- **Package Manager:** Composer (PHP), npm (Node.js)
- **Build Tool:** Vite
- **Version Control:** Git

---

## 🏗️ System Architecture

### Architecture Pattern
**Separated Frontend-Backend (API-based)**

```
┌─────────────────┐         HTTP/JSON         ┌─────────────────┐
│                 │ ◄─────────────────────────► │                 │
│  Next.js        │      (REST API)            │  Laravel        │
│  Frontend       │                            │  Backend        │
│  (Port 3000)    │                            │  (Port 8000)    │
└─────────────────┘                            └─────────────────┘
                                                       │
                                                       ▼
                                                ┌──────────────┐
                                                │   SQLite     │
                                                │   Database   │
                                                └──────────────┘
```

### Communication Flow
1. Frontend makes HTTP requests to Laravel API
2. Laravel processes requests, validates data
3. Database operations via Eloquent ORM
4. JSON responses sent back to frontend
5. Frontend updates UI based on responses

---

## 🗄️ Database Structure

### Main Tables

#### 1. **users** (Authentication)
- `id` - Primary key
- `name` - User's full name
- `email` - Unique email (used for login)
- `password` - Hashed password
- `role` - User role (renter/staff/manager)
- `profile_picture` - Optional profile image URL
- `created_at`, `updated_at` - Timestamps

#### 2. **renters** (Renter Profile)
- `renter_id` - Primary key
- `full_name` - Renter's name
- `email` - Unique email (links to users.email)
- `phone` - Contact number
- `username` - Login username
- `password_hash` - Encrypted password
- `created_at` - Registration date

#### 3. **employees** (Staff/Manager Profile)
- `employee_id` - Primary key
- `full_name` - Employee name
- `position` - Job position
- `role` - 'staff' or 'manager'
- `username` - Login username
- `password_hash` - Encrypted password
- `last_login` - Last login timestamp
- `created_at`, `updated_at` - Timestamps

#### 4. **vehicles** (Vehicle Inventory)
- `vehicle_id` - Primary key
- `type` - Vehicle type (e.g., "Sedan", "SUV")
- `model` - Vehicle model name
- `plate_number` - Unique license plate
- `price_per_day` - Rental price
- `status` - Current status (available/reserved/rented/maintenance)
- `image_url` - Vehicle image URL
- `created_at`, `updated_at` - Timestamps

#### 5. **rentals** (Rental Transactions)
- `rental_id` - Primary key
- `renter_id` - Foreign key → renters
- `vehicle_id` - Foreign key → vehicles
- `approved_by_id` - Foreign key → employees (who approved)
- `start_date` - Rental start date
- `end_date` - Rental end date
- `total_cost` - Calculated total cost
- `status` - Rental status (pending/approved/rejected/paid/rented/returned/cancelled)
- `created_at`, `updated_at` - Timestamps

#### 6. **payments** (Payment Records)
- `payment_id` - Primary key
- `rental_id` - Foreign key → rentals
- `amount` - Payment amount
- `payment_date` - When payment was made
- `payment_method` - Payment method used
- `status` - Payment status
- `created_at`, `updated_at` - Timestamps

### Relationships
```
users (email) ←→ renters (email) [One-to-One]
users (email) ←→ employees (username) [One-to-One via email]

renters → rentals (One-to-Many)
vehicles → rentals (One-to-Many)
employees → rentals (One-to-Many as approver)
rentals → payments (One-to-Many)
```

---

## 👥 User Roles & Permissions

### 1. **Renter**
**Can:**
- Register account (public registration)
- View available vehicles
- Request rentals
- View own rentals
- Cancel own pending/approved rentals
- Make payments for approved rentals
- Manage own profile

**Cannot:**
- Approve/reject rentals
- View other renters' rentals
- Manage vehicles
- Access reports

### 2. **Staff**
**Can:**
- View all rentals
- Approve/reject rental requests
- Mark vehicles as returned
- View all vehicles
- Manage vehicles (CRUD operations)
- View all renters

**Cannot:**
- Create staff accounts
- Access reports
- Delete renters

### 3. **Manager**
**Can:**
- Everything Staff can do
- Create staff/manager accounts
- Access all reports (revenue, usage, active rentals, history)
- Clear report history
- Full CRUD on all resources
- Manage employees

**Special Privileges:**
- Full system access
- Financial reports
- User management

---

## 🔐 Authentication Flow

### Registration Flow (Renters Only)
```
1. User fills registration form (name, email, password)
2. Frontend sends POST /api/register
3. Backend validates data
4. Creates User record in 'users' table
5. Creates Renter record in 'renters' table (linked by email)
6. Returns user data + authentication token
7. Frontend stores token in localStorage
8. User is logged in automatically
```

### Login Flow
```
1. User enters email + password
2. Frontend sends POST /api/login
3. Backend checks credentials against 'users' table
4. If valid, creates Sanctum token
5. Returns user data + token
6. Frontend stores token
7. Token sent in Authorization header for all subsequent requests
```

### Token-Based Authentication
- **Token Type:** Laravel Sanctum Personal Access Token
- **Storage:** Frontend stores in localStorage
- **Header Format:** `Authorization: Bearer {token}`
- **Middleware:** `auth:sanctum` on protected routes

### Role-Based Access Control
- **Middleware:** `RoleMiddleware`
- **Usage:** `middleware('role:staff,manager')`
- **Checks:** User's role from `users.role` column
- **Response:** 403 Forbidden if role doesn't match

---

## ⭐ Key Features

### 1. **Rental Workflow**
```
Renter Request → Pending → Staff/Manager Approval → Approved → Payment → Rented → Returned
                                    ↓
                                 Rejected
                                    ↓
                                 Cancelled (by renter)
```

**Status Flow:**
- `pending` - Renter requested, awaiting approval
- `approved` - Staff/Manager approved
- `rejected` - Staff/Manager rejected
- `paid` - Payment received
- `rented` - Vehicle currently rented
- `returned` - Vehicle returned
- `cancelled` - Renter cancelled

### 2. **Vehicle Availability Check**
- Prevents double-booking
- Checks date overlaps before approval
- Updates vehicle status automatically:
  - `available` → `reserved` (when approved)
  - `reserved` → `available` (when cancelled/returned)

### 3. **Automatic Cost Calculation**
```php
days = (end_date - start_date) + 1
total_cost = vehicle.price_per_day × days
```

### 4. **Payment Processing**
- Renters can pay for approved rentals
- Payment records linked to rentals
- Tracks payment method and status

### 5. **Reports (Manager Only)**
- **Revenue Report:** Total income from rentals
- **Usage Report:** Vehicle utilization statistics
- **Active Rentals:** Currently active rentals
- **History:** Past rental records

### 6. **Profile Management**
- Upload profile pictures
- Update personal information
- Change password
- View profile details

---

## 🌐 API Endpoints

### Authentication
```
POST   /api/register          - Register new renter (public)
POST   /api/login             - Login user (public)
POST   /api/logout            - Logout (protected)
GET    /api/user              - Get current user (protected)
```

### Vehicles
```
GET    /api/vehicles          - List all vehicles (all authenticated)
GET    /api/vehicles/{id}     - Get vehicle details (all authenticated)
POST   /api/vehicles          - Create vehicle (staff/manager)
PUT    /api/vehicles/{id}     - Update vehicle (staff/manager)
DELETE /api/vehicles/{id}     - Delete vehicle (staff/manager)
PATCH  /api/vehicles/{id}/status - Update vehicle status (staff/manager)
```

### Rentals
```
GET    /api/rentals           - List rentals (filtered by role)
GET    /api/rentals/{id}      - Get rental details
POST   /api/rentals           - Create rental (manual)
POST   /api/rentals/request   - Request rental (renter)
POST   /api/rentals/{id}/approve   - Approve rental (staff/manager)
POST   /api/rentals/{id}/reject    - Reject rental (staff/manager)
POST   /api/rentals/{id}/cancel    - Cancel rental (renter)
POST   /api/rentals/{id}/return    - Mark returned (staff/manager)
PUT    /api/rentals/{id}      - Update rental
DELETE /api/rentals/{id}      - Delete rental
```

### Payments
```
GET    /api/payments          - List payments (manager)
POST   /api/rentals/{id}/pay  - Make payment (renter)
```

### Reports (Manager Only)
```
GET    /api/reports/revenue   - Revenue report
GET    /api/reports/usage     - Usage statistics
GET    /api/reports/active    - Active rentals
GET    /api/reports/history   - Rental history
DELETE /api/reports/history/clear - Clear history
```

### Profile
```
GET    /api/profile           - Get profile
PUT    /api/profile           - Update profile
PUT    /api/profile/password  - Change password
POST   /api/profile/picture   - Upload profile picture
DELETE /api/profile/picture   - Delete profile picture
```

### Staff Management (Manager Only)
```
POST   /api/staff/create      - Create staff/manager account
```

---

## 🎨 Frontend Structure

### Pages (Next.js App Router)
```
/app
  ├── page.js              - Home/redirect page
  ├── auth/page.js         - Login/Register page
  ├── manager/page.js      - Manager dashboard
  ├── staff/page.js        - Staff dashboard
  ├── renter/page.js       - Renter dashboard
  ├── vehicles/page.js     - Vehicle management
  ├── users/page.js        - User management
  └── profile/page.js      - Profile management
```

### Components
```
/components
  ├── DashboardLayout.js   - Main layout wrapper
  └── Notification.js      - Toast notifications
```

### Libraries
```
/lib
  ├── api.js               - API client (Axios configuration)
  └── auth.js              - Authentication helpers
```

### Middleware
```
/middleware.js             - Route protection (redirects to /auth if not logged in)
```

### Key Frontend Features
- **Route Protection:** Middleware checks authentication
- **Role-Based UI:** Different dashboards per role
- **API Integration:** Axios for HTTP requests
- **State Management:** React hooks (useState, useEffect)
- **Styling:** Tailwind CSS utility classes

---

## 💡 Important Concepts

### 1. **Laravel Sanctum**
- Token-based authentication
- Personal access tokens
- Stateless authentication
- Token stored in `personal_access_tokens` table

### 2. **Eloquent Relationships**
```php
// One-to-Many
Vehicle::hasMany(Rentals::class)
Renter::hasMany(Rentals::class)

// Many-to-One (Belongs To)
Rentals::belongsTo(Vehicle::class)
Rentals::belongsTo(Renter::class)
```

### 3. **Middleware Chain**
```
Request → RoleMiddleware → AuthMiddleware → Controller
```

### 4. **Database Transactions**
- Used in registration to ensure both User and Renter are created
- If one fails, both are rolled back

### 5. **Date Conflict Detection**
```php
// Checks if dates overlap
whereBetween('start_date', [$start, $end])
orWhereBetween('end_date', [$start, $end])
orWhere(function($q) {
    $q->where('start_date', '<=', $start)
      ->where('end_date', '>=', $end);
})
```

### 6. **File Upload**
- Vehicle images stored in `storage/app/public/vehicles/`
- Accessible via `/storage/vehicles/{filename}`
- Requires `php artisan storage:link`

### 7. **CORS & API Configuration**
- Laravel API serves JSON responses
- Frontend runs on different port (3000)
- CORS configured for cross-origin requests

---

## ❓ Common Presentation Questions

### Q1: What is the main purpose of this project?
**A:** A vehicle rental management system that allows renters to book vehicles, staff to manage rentals, and managers to oversee operations and generate reports.

### Q2: How does authentication work?
**A:** Uses Laravel Sanctum for token-based authentication. Users login with email/password, receive a token, and include it in the Authorization header for all protected API requests.

### Q3: How do you prevent double-booking of vehicles?
**A:** Before approving a rental, the system checks for date overlaps with existing approved/pending/rented rentals for that vehicle. If conflict exists, approval is denied.

### Q4: What are the different user roles?
**A:** Three roles:
- **Renter:** Can request rentals, view own rentals, make payments
- **Staff:** Can approve/reject rentals, manage vehicles, view all rentals
- **Manager:** Full access including reports, staff creation, and all staff privileges

### Q5: How is the rental cost calculated?
**A:** Automatically calculated: `(end_date - start_date + 1) × vehicle.price_per_day`

### Q6: What happens when a rental is approved?
**A:** 
1. Rental status changes to 'approved'
2. Vehicle status changes to 'reserved'
3. `approved_by_id` is set to the staff/manager who approved
4. Renter can now make payment

### Q7: How does the frontend communicate with backend?
**A:** Next.js frontend makes HTTP requests (GET, POST, PUT, DELETE) to Laravel API endpoints. Data is sent/received as JSON. Authentication token is included in headers.

### Q8: What database are you using?
**A:** SQLite for development (easy setup, no server needed). Can be easily switched to MySQL or PostgreSQL by changing `.env` configuration.

### Q9: How do you handle file uploads?
**A:** Vehicle images are uploaded via POST request, stored in `storage/app/public/vehicles/`, and served through a symbolic link at `/storage/vehicles/{filename}`.

### Q10: What technologies did you use and why?
**A:** 
- **Laravel:** Robust PHP framework with built-in features (auth, ORM, validation)
- **Next.js:** Modern React framework with server-side rendering capabilities
- **Tailwind CSS:** Utility-first CSS for rapid UI development
- **SQLite:** Lightweight database perfect for development

### Q11: How do you ensure data security?
**A:**
- Passwords are hashed using bcrypt
- Token-based authentication (no session storage)
- Role-based access control (middleware)
- Input validation on all endpoints
- SQL injection protection via Eloquent ORM

### Q12: What are the rental statuses and their meanings?
**A:**
- `pending` - Awaiting staff approval
- `approved` - Approved, awaiting payment
- `rejected` - Rejected by staff
- `paid` - Payment received
- `rented` - Currently being used
- `returned` - Vehicle returned
- `cancelled` - Cancelled by renter

### Q13: Can renters see other renters' rentals?
**A:** No. Renters can only see their own rentals. Staff and managers can see all rentals.

### Q14: How do you test the application?
**A:** 
- Manual testing through the UI
- API testing using tools like Postman
- Database seeding for test data
- Laravel's built-in testing framework (PHPUnit)

### Q15: What are the main challenges you faced?
**A:** (Be ready to discuss)
- Date conflict detection logic
- Role-based access control implementation
- Frontend-backend communication
- File upload handling
- State management in React

---

## 🚀 Quick Start Commands

### Backend
```bash
composer install          # Install PHP dependencies
php artisan migrate       # Run database migrations
php artisan db:seed      # Seed sample data
php artisan serve         # Start Laravel server (port 8000)
```

### Frontend
```bash
cd frontend
npm install               # Install Node dependencies
npm run dev              # Start Next.js dev server (port 3000)
```

### Both (Development)
```bash
composer run dev          # Start Laravel + queue + logs
# In another terminal:
cd frontend && npm run dev
```

---

## 📝 Key Points to Remember

1. **Three-tier architecture:** Frontend (Next.js) → API (Laravel) → Database (SQLite)
2. **Token-based auth:** Sanctum tokens, stored in localStorage
3. **Role-based access:** Middleware checks user role before allowing access
4. **Rental workflow:** Request → Approve → Pay → Rent → Return
5. **Automatic calculations:** Cost and date conflicts handled automatically
6. **Separation of concerns:** Frontend handles UI, backend handles business logic
7. **RESTful API:** Standard HTTP methods (GET, POST, PUT, DELETE)
8. **Database relationships:** Foreign keys maintain data integrity

---

## 🎯 Presentation Tips

1. **Start with overview:** What the system does
2. **Show architecture diagram:** Explain frontend-backend separation
3. **Demo key features:** Login, request rental, approve rental
4. **Explain security:** Authentication, authorization, validation
5. **Discuss challenges:** What was difficult and how you solved it
6. **Future improvements:** What you would add next

---

**Good luck with your presentation! 🎉**

---

*Last Updated: December 2024*
