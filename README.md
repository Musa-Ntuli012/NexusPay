# NexusPay: Secure International Payment Platform

NexusPay is a full stack simulation of how a bank handles secure international payments. Customers create and track payments, staff verify them, and admins monitor everything. It was built as a final year team project for the INSY3D module at Varsity College Pretoria. No real money moves: the SWIFT step is simulated.

## Team

Musa Ntuli (team lead), Dean Gibson, Fortune Mabona and Matthew Pieterse.

<!-- Add a short "My contribution" section here after checking the commit history, listing only the parts you personally built. -->

<!-- Add two or three screenshots here: the login page, the new payment wizard and the staff queue. -->

## How the project is organised

| Folder | What it is | Details |
| --- | --- | --- |
| `nexuspay/` | React and TypeScript frontend | [Frontend README](./nexuspay/README.md) |
| `node-API/` | Node.js and TypeScript backend API | [API README](./node-API/README.md) |

```
Browser → nexuspay (React frontend) → HTTPS → node-API (Node.js backend) → MongoDB
```

## What it does

* Customers register, log in, create payment drafts, add beneficiaries and submit payments for verification.
* Staff review pending payments and approve or reject them. Approved payments move to a simulated SWIFT submission.
* Admins monitor all transactions and manage staff.
* Every change is written to a hash chained audit log, so tampering is detectable.
* Customers can download branded PDF receipts.

```
Draft → Pending Verification → Verified → Submitted to SWIFT (simulated) → Completed
```

## Security highlights

| Area | Implementation |
| --- | --- |
| Transport security | TLS 1.3 between the frontend and the API |
| Passwords | Argon2id hashing |
| Sensitive data | AES 256 GCM envelope encryption for beneficiary details |
| Authentication | JWT access tokens (15 minutes) and refresh tokens (7 days) |
| Access control | Role based: customer, staff and admin, enforced on the API and in the frontend routes |
| Input protection | Zod validation and DOMPurify on the frontend, validation schemas and rate limiting on the API |
| Audit trail | Hash chained log of every payment event |

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Material UI, Redux Toolkit, React Query, Zod, jsPDF |
| Backend | Node.js, TypeScript, Prisma |
| Database | MongoDB |
| Security | TLS 1.3, Argon2id, AES 256 GCM, JWT |
| Packaging | Docker (API) |

## Quick start

Run the API first, then the frontend. Each README has the full steps and troubleshooting.

**1. Start the API** (see the [API README](./node-API/README.md) for details):

```bash
cd node-API
npm install
cp env.example .env       # set your secrets and the MongoDB connection string
npm run ssl:generate      # development certificates, see SETUP_SSL_DEV.md
npx prisma generate
npx prisma db push
npm run db:seed           # creates the admin account
npm run dev               # https://localhost:5118
```

**2. Start the frontend** (see the [Frontend README](./nexuspay/README.md) for details):

```bash
cd nexuspay
npm install
cp .env.example .env      # point VITE_API_BASE_URL at the API
npm run dev               # http://localhost:5173
```

## Development test accounts

These accounts come from the database seed and are for local testing only. Never reuse these passwords anywhere real.

```
Customer: test@nexuspay.dev   / TestPass123!
Staff:    staff@nexuspay.dev  / StaffPass123!
Admin:    admin@nexuspay.dev  / AdminPass123!
```

## Known limitations

* This is a student project and a simulation. No real payments are processed.
* Development uses self signed certificates.
* The frontend keeps the JWT in localStorage for simplicity. A production system would use httpOnly cookies.
* Staff and admin logins do not use one time passwords in this version.
* It has not been through an independent security audit or penetration test.
