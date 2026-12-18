# Grano AI

Grano AI is an early-stage medication reminder and caregiver support application built with Next.js. It is designed to help caregivers manage patients and scheduled medicines, with voice-call results and call logs as part of the planned workflow.

> **Project status:** Alpha. Authentication and the core data models are implemented, but the caregiver dashboard and automated call-reminder workflow are still under development.

## What it does

The current repository provides:

- User registration and login
- Password hashing and JWT-based sessions
- HTTP-only authentication cookies
- Authenticated user lookup and logout
- Zod-based registration validation
- MongoDB connection handling through Mongoose
- Data models for caregivers, patients, medicines, and call records
- Responsive login and registration screens
- A warm cream, orange-accented interface based on the included Cursor design specification

The intended domain workflow is:

1. A caregiver creates an account.
2. The caregiver adds a patient and that patient's phone number.
3. Medicines are configured with a dose, appearance, schedule, and instructions.
4. An automated call checks whether the patient took the medicine.
5. The result, confidence, transcript, and call details are stored for review.

## What it uses

### Application

- **Next.js 16** - App Router pages and API routes
- **React 19** - Interactive UI components
- **Tailwind CSS 4** - Utility-first styling
- **JavaScript** - Application implementation

### Authentication and data

- **MongoDB** - Persistent application data
- **Mongoose** - Schemas and database access
- **bcryptjs** - Password hashing
- **jsonwebtoken** - JWT session tokens
- **Zod** - Input schema validation

The repository also includes models for an external voice/call workflow:

- `Patient` - Caregiver-owned patient profile
- `Medicine` - Patient-specific medicine and reminder schedule
- `CallLog` - Scheduled call outcome, confidence, transcript, and VAPI call reference

## API routes

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Create a user, hash the password, and create a session |
| `POST` | `/api/auth/login` | Validate credentials and set the session cookie |
| `GET` | `/api/auth/me` | Return the currently authenticated user |
| `POST` | `/api/auth/logout` | Clear the authentication cookie |

## Project structure

```text
app/
  (auth)/              Login and registration pages
  api/auth/            Authentication API routes
  globals.css          Global Tailwind styles
  layout.js            Root application layout
  page.js              Current home page

lib/
  api.client.js        Shared browser/API client
  auth.js              Password, JWT, and current-user helpers
  db.js                MongoDB connection cache
  validation.js        Zod validation schemas

models/
  CallLog.js           Voice-call and medicine-taking records
  Medicine.js          Patient medication schedules
  Patient.js           Patient/care recipient profiles
  User.js              Caregiver accounts

design.md              Cursor-inspired UI design specification
```

## Getting started

### Prerequisites

- Node.js 20 or newer
- npm
- A MongoDB database

### Installation

```bash
npm install
```

Create `.env.local` in the project root:

```env
MONGODB_URI=mongodb://127.0.0.1:27017/grano-ai
JWT_SECRET=replace-with-a-long-random-secret
NEXT_PUBLIC_API_URL=
```

`NEXT_PUBLIC_API_URL` is optional for same-origin API requests.

### Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

The registration and login pages are available at:

- [http://localhost:3000/register](http://localhost:3000/register)
- [http://localhost:3000/login](http://localhost:3000/login)

## Available scripts

```bash
npm run dev    # Start the development server
npm run build  # Create a production build
npm run start  # Start the production server
npm run lint   # Run ESLint
```

## Security notes

- Passwords are hashed with bcrypt before storage.
- Session JWTs are stored in HTTP-only cookies.
- Cookies use `Secure` in production and `SameSite=Lax`.
- JWT and MongoDB values should remain in server-side environment variables.
- Do not commit `.env.local` or real credentials.
