# NexusPay Frontend: Secure International Payment Platform

A React and TypeScript web app that connects to the NexusPay API to simulate international payment processing. It was built as a final year team project for the INSY3D module at Varsity College Pretoria, and it shows how customers, staff and admins would use a secure payment system.

## Team

Musa Ntuli (team lead), Dean Gibson, Fortune Mabona and Matthew Pieterse.

<!-- Add a short "My contribution" section here after checking the commit history, listing only the parts you personally built. -->

<!-- Add two or three screenshots here: the login page, the new payment wizard and the staff queue. -->

## What it demonstrates

* Frontend authentication with JWT and session persistence
* A multi step payment creation and verification flow
* Clear role separation between customer, staff and admin
* A responsive, easy to use interface

## Main features

### Authentication

| Feature | Description |
| --- | --- |
| JWT login | Log in with email, account number and password |
| Session persistence | Keeps the user logged in through localStorage |
| Protected routes | Only reachable with a valid token |
| Auto logout | Logs out when the token expires or the API fails |
| Input validation | Zod schemas and DOMPurify guard against malformed and XSS style input |

### Payment management

| Step | Description |
| --- | --- |
| 1. Create draft | Enter payment details: amount, currency and purpose |
| 2. Add beneficiary | Select or add the recipient |
| 3. Submit for verification | The customer sends the payment for staff approval |
| 4. Staff review | Staff approve or reject pending payments |
| 5. Completion | The payment is marked completed after the simulated SWIFT step |

### Role dashboards

* **Customers** create, track and view payments.
* **Staff** view pending, verified and SWIFT submitted payments.
* **Admins** monitor all transactions and manage staff.

### PDF receipts

* Branded receipts with transaction details, dates and security tags
* Generated in the browser with jsPDF, ready to download or print

## Tech stack

| Category | Tools |
| --- | --- |
| Framework | React 19, TypeScript 5.8, Vite 7 |
| UI | Material UI v7, Framer Motion, Emotion |
| State management | Redux Toolkit 2.9, React Query 5 |
| Routing | React Router v7 |
| Validation | Zod, DOMPurify |
| PDF | jsPDF |

## Getting started

### Prerequisites

* Node.js 18 or later (LTS)
* npm or yarn
* The NexusPay API running locally (see the `node-API` folder or the API repository)

### 1. Install

```bash
cd nexuspay
npm install
```

### 2. Configure the environment

```bash
cp .env.example .env
```

Edit `.env`. HTTPS is recommended and matches the backend SSL setup described in `node-API/SETUP_SSL_DEV.md`:

```env
# HTTPS API (recommended for development)
VITE_API_BASE_URL=https://localhost:5118/api/v1

# HTTP API (only if you are not using SSL)
# VITE_API_BASE_URL=http://localhost:5118/api/v1

VITE_MOCK_API=false
```

If you use HTTPS, generate and trust the development certificates in the backend first. Otherwise the browser shows `ERR_CERT_AUTHORITY_INVALID`.

### 3. Run the development server

```bash
npm run dev
```

Then open `http://localhost:5173`.

### 4. Build for production

```bash
npm run build
npm run preview
```

## Navigation overview

| Route | Role | Description |
| --- | --- | --- |
| `/login` | Customer | Log in with credentials |
| `/register` | Customer | Register a new user |
| `/staff-login` | Staff | Staff login (no OTP in this version) |
| `/admin-login` | Admin | Admin login (no OTP in this version) |
| `/dashboard` | All | Role based dashboards |
| `/payments` | Customer | Payment history |
| `/payments/new` | Customer | New payment wizard |
| `/staff` | Staff | Pending, verified and SWIFT queues |
| `/admin` | Admin | Staff management dashboard |
| `/beneficiaries` | Customer | Manage saved recipients |
| `/profile` | All | Update personal information |

## How it works

**Authentication.** Login creates a JWT that is stored in localStorage. On refresh, an `AuthProvider` validates the token through `/auth/me`. Expired tokens log the user out and redirect to the login page.

**Payments.**

```
Draft → Pending → Verified → Submitted to SWIFT (simulated) → Completed
```

Customers see their progress visually, and staff control verification.

**PDF receipts.** jsPDF renders receipts with timestamps and transaction IDs.

## Design

* Material UI components for a clean, professional interface
* Responsive layout for desktop, tablet and mobile
* Light and dark mode, with the choice stored in localStorage
* Toasts, modals and loading states for every action

## Folder structure

```
nexuspay/
├── src/
│   ├── app/              # App layout and routing
│   ├── pages/            # Page components
│   ├── components/       # Reusable UI elements
│   ├── lib/              # API clients and utilities
│   ├── store/            # Redux slices
│   ├── theme.ts          # Material UI theme
│   ├── main.tsx          # Entry point
│   └── App.tsx           # Root component
└── public/               # Static assets
```

## Security overview

| Principle | Implementation |
| --- | --- |
| Authentication | JWT with refresh handling |
| Transport security | HTTPS, with TLS 1.3 on the API connection |
| Data validation | Client side schema validation with Zod |
| Input protection | DOMPurify and Material UI field controls |
| Error handling | Global error boundaries and toasts |
| Access control | Role based protected routes |

## Development test accounts

These accounts come from the backend seed and are for local testing only. Never reuse these passwords anywhere real.

```
Customer: test@nexuspay.dev   / TestPass123!
Staff:    staff@nexuspay.dev  / StaffPass123!
Admin:    admin@nexuspay.dev  / AdminPass123!
```

## Known limitations

* This is a student project and a simulation. No real payments are processed.
* The JWT is kept in localStorage for simplicity. For a production system, httpOnly cookies would be safer against XSS.
* Staff and admin logins do not use one time passwords in this version.
* It has not been through an independent security audit.

## Deployment

The app can be hosted on Vercel, Netlify or any static host. Set `VITE_API_BASE_URL` to the live API endpoint before building.
