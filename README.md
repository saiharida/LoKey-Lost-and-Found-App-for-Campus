# LoKey — Campus Lost & Found Management System

A MERN-stack web app where students, faculty and staff of a campus can report lost and found items, get automatic match suggestions, and claim items through a verification flow. Admins moderate the platform, handle flagged posts and users, and chase up found items that have not been handed over.

## Tech stack
- **Frontend:** React 18 (Vite), React Router, Axios
- **Backend:** Node.js, Express, MongoDB (Mongoose)
- **Auth:** bcryptjs password hashing, JWT, email OTP password reset
- **Image storage:** Multer (in-memory) → Cloudinary
- **Email:** Nodemailer (Gmail or any SMTP service)

## Current status

### Implemented
**Accounts & auth**
- Registration restricted to campus email addresses (`@mgits.ac.in`) with a role (student / faculty / staff) and phone number
- Login with bcrypt + JWT; separate admin login
- Forgot / reset password via emailed OTP
- Suspended users are blocked from the system

**Reporting**
- Report lost or found items (title, description, category, location, date, contact info) with optional image upload (Cloudinary, 12 MB limit, images only)
- Dashboard with item listing and lost/found filtering
- Item detail / edit page; users can view, edit and delete their own reports
- Profile page showing user details and "my reports" / "my claims"

**Matching**
- Rule-based match score (0–100) between lost and found items: category (35), location (25), keyword similarity (25), date proximity (15)
- "Potential matches" modal on an item (threshold: score ≥ 35)
- Users are notified when a likely match is posted

**Claims & verification**
- Claim an item; the finder asks a verification question, the claimant answers, and the finder verifies or rejects the claim
- In-app notification bell (claims, matches, admin alerts) with mark-as-read / mark-all-as-read, plus email notifications

**Flagging & moderation**
- Any user can flag a fake/malicious post and can report another user (reason category + description)
- A post with 3+ flags becomes eligible for admin removal; removal adds a strike to the author, and 3 strikes automatically suspends the account

**Admin module**
- All reports view (date, title, description, location, reporter name/email/designation)
- Flagged reports view with flag counts, remove-with-penalty, and user suspension
- User management (total strikes, flag / suspend users)
- User-submitted user reports: review, resolve or dismiss with notes and action taken
- Overdue view: found items still active after 3+ days, with an "Alert All" email broadcast
- Admins can post lost/found reports themselves (e.g. an item handed to the librarian)
- Delete a general report without penalty

### Not done yet / known limitations
- **AI image generation** (Stable Diffusion text-to-image for lost items without a photo) is not wired up — only a commented-out `STABILITY_API_KEY` placeholder exists
- **"Alert All" currently sends only to a hard-coded test address** (`lokey-testing@mgits.ac.in`) in `adminController.js`; it needs to query all users in the college domain before real use
- The JWT middleware falls back to a default secret if `JWT_SECRET` is unset — always set it
- No automated tests
- Limited client-side form validation beyond required fields

## Project structure
```
client/                 React app (Vite)
  src/pages/            Dashboard, ReportItem, Profile, Login, Register,
                        ForgotPassword, AdminLogin, AdminDashboard
  src/components/       Navbar, NotificationBell, MatchesModal, FlagUserModal,
                        PrivateRoute, AdminRoute
  src/context/          AuthContext
server/
  models/               User, Item, Report, Notification
  controllers/          auth, item, user, notification, report, admin
  routes/               one router per controller
  middleware/           authMiddleware (protect, requireAdmin), upload (multer)
  services/             cloudStorageService, notificationService
  utils/                matcher (scoring), sendEmail
```

## Setup

### Prerequisites
Node.js 18+, a MongoDB instance (local or Atlas), and optionally Cloudinary and Gmail/SMTP credentials for image upload and email.

### 1. Backend
```bash
cd server
npm install
cp .env.example .env
npm run dev
```
Runs on http://localhost:5000. Check `GET /api/health` returns `{"status":"ok"}`.

Environment variables (`server/.env`):

| Variable | Purpose |
|---|---|
| `PORT` | Server port (default 5000) |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Long random secret for signing tokens |
| `JWT_EXPIRES_IN` | Token lifetime (default `7d`) |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Image uploads |
| `EMAIL_SERVICE`, `EMAIL_USER`, `EMAIL_PASS` | Email (OTP, notifications, admin alerts); emails are skipped if unset |

> `.env.example` currently lists only the first four variables — add the Cloudinary and email ones to your `.env`.

### 2. Frontend
```bash
cd client
npm install
npm run dev
```
Opens on http://localhost:5173; `/api/*` is proxied to the backend (see `vite.config.js`).

## API overview
| Area | Endpoints |
|---|---|
| Auth (`/api/auth`) | `POST register`, `login`, `admin-login`, `forgot-password`, `reset-password` |
| Items (`/api/items`) | `GET /`, `POST /`, `GET /mine`, `GET /claims`, `GET/PUT/DELETE /:id`, `GET /:id/matches`, `POST /:id/claim`, `ask-question`, `answer-question`, `verify-claim`, `reject-claim` |
| Users (`/api/users`) | `GET/PUT /profile` |
| Notifications (`/api/notifications`) | `GET /`, `PATCH /read-all`, `PATCH /:id/read` |
| Reports (`/api/reports`) | `POST /` (any user), `GET /` and `PUT /:reportId/resolve` (admin) |
| Admin (`/api/admin`, admin only unless noted) | `GET users`, `PUT users/:userId/flag`, `GET reports`, `GET reports/flagged`, `DELETE reports/:itemId`, `DELETE reports/general/:itemId`, `GET overdue-items`, `POST alert-all`, `POST create-report`; `POST items/:itemId/flag` (any logged-in user) |

## Roadmap
1. Implement opt-in AI image generation for lost reports without a photo
2. Make "Alert All" send to every registered campus user
3. Add automated tests and stronger form validation
4. Deployment (hosting, production env config)
