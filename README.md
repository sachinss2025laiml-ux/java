# AI/ML Developer Portfolio & Admin Dashboard

A full-stack, production-ready AI/ML Developer Portfolio Website with a secure Admin Dashboard built with **React.js**, **Tailwind CSS**, **Node.js**, **Express.js**, **MongoDB Atlas**, **JWT**, and **bcrypt**.

---

## Features

### Public Portfolio (`/`)
- **Hero Section**: Dynamic headline, animated cycling AI/ML roles, live portfolio metrics terminal card, availability badge, resume download, and GitHub/LinkedIn links.
- **About Me**: Narrative bio, key impact metrics, and AI/ML focus areas (LLMs & Agents, Computer Vision, MLOps).
- **Technical Skills**: Category-filterable skills grid with proficiency bars and years of experience.
- **AI/ML Projects**: Category-filterable showcase with status tags, featured badges, benchmark metrics, tech stack chips, GitHub/Live Demo links, and an interactive architecture modal.
- **Education & Experience**: Separate Industry Experience and Academic Education cards with dates, metrics/GPA, and thesis/achievement bullet points.
- **Certifications**: Verified credentials with issue date, credential ID, skills, and verification URLs.
- **Resume Download**: Direct PDF resume download served by Express (`/api/profile/resume`), with an out-of-the-box sample PDF generated during seeding until you upload your own.
- **Contact Form**: Validated contact form saved directly to MongoDB (`POST /api/contact`).

### Secure Admin Dashboard (`/admin`)
- **JWT + bcrypt Authentication**: Protected admin routes (`/api/auth/login`, `/api/auth/me`, `/api/auth/password`) with salted bcrypt password hashing. Zero credentials are stored or exposed in frontend code.
- **Sidebar Navigation**: Overview, Profile & Resume, AI/ML Projects, Technical Skills, Education & Experience, Certifications, Contact Messages, and Security.
- **Live Synchronization**: Every add, edit, delete, or profile/resume update in the Admin Dashboard is persisted in MongoDB Atlas and immediately reflects on the public portfolio.

---

## Tech Stack

- **Frontend**: React 18, Vite, Tailwind CSS, React Router v6, Axios, Lucide Icons
- **Backend**: Node.js, Express.js, Mongoose, JWT (`jsonwebtoken`), `bcryptjs`, `express-validator`, `multer`, `helmet`, `cors`, `express-rate-limit`
- **Database**: MongoDB Atlas

---

## Project Structure

```text
PORTFOLIO/
├── backend/
│   ├── src/
│   │   ├── config/db.js              # MongoDB Atlas connection
│   │   ├── controllers/crudFactory.js
│   │   ├── middleware/               # JWT auth, validation, multer PDF upload, errors
│   │   ├── models/                   # Admin, Profile, Project, Skill, Certification, Education, ContactMessage
│   │   ├── routes/                   # REST API routes
│   │   ├── seed/seedData.js          # Idempotent DB & admin seeder
│   │   ├── utils/generateSamplePdf.js
│   │   ├── app.js
│   │   └── server.js
│   ├── tests/api.test.js             # Automated API integration tests
│   ├── .env.example
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── api/client.js
│   │   ├── components/
│   │   ├── context/AuthContext.jsx
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── index.css
│   ├── .env.example
│   └── package.json
└── README.md
```

---

## MongoDB Atlas & Environment Setup

### 1. Create a MongoDB Atlas Cluster
1. Sign in to [MongoDB Atlas](https://www.mongodb.com/atlas) and create a free M0 cluster.
2. Under **Database Access**, create a database user with read/write permissions.
3. Under **Network Access**, allow your IP address (or `0.0.0.0/0` for development).
4. Copy your SRV connection string (`mongodb+srv://...`).

### 2. Configure Backend Environment Variables
Copy `backend/.env.example` to `backend/.env` and update the values:

```bash
cd backend
cp .env.example .env
```

Edit `backend/.env`:
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/aiml_portfolio?retryWrites=true&w=majority
JWT_SECRET=your_long_random_secret_key_at_least_32_characters
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
ADMIN_NAME=Portfolio Admin
ADMIN_EMAIL=your-admin@example.com
ADMIN_PASSWORD=YourStrongAdminPassword!123
```

### 3. Configure Frontend Environment Variables
Copy `frontend/.env.example` to `frontend/.env`:

```bash
cd ../frontend
cp .env.example .env
```

`frontend/.env`:
```env
VITE_API_URL=http://localhost:5000/api
```

---

## Installation & Running Locally

### 1. Install Dependencies
```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

> **Windows PowerShell Note**: If PowerShell blocks `npm.ps1` due to execution policy, use `npm.cmd` (e.g., `npm.cmd install`, `npm.cmd run dev`).

### 2. Seed Initial Admin & Portfolio Data
Run the seed script once after configuring `backend/.env`:
```bash
cd backend
npm run seed
```
This creates your Admin account (using `ADMIN_EMAIL` and `ADMIN_PASSWORD` from `backend/.env`) and populates initial AI/ML portfolio entries into MongoDB if collections are empty.

### 3. Start Backend & Frontend
Open two terminals:

**Terminal 1 (Backend API):**
```bash
cd backend
npm run dev
```
The API server starts at `http://localhost:5000`.

**Terminal 2 (Frontend React App):**
```bash
cd frontend
npm run dev
```
The React app starts at `http://localhost:5173`.

- Public Portfolio: `http://localhost:5173`
- Admin Login: `http://localhost:5173/admin/login`

---

## Running Automated API Tests

The backend test suite verifies authentication, bcrypt hashing, JWT protection, profile & PDF resume uploads, full CRUD for Projects, Skills, Certifications, Education/Experience, Contact form submissions, and Dashboard summary:

```bash
cd backend
npm test
```

---

## REST API Endpoints Summary

| Resource | Public Endpoints | Protected Admin Endpoints (JWT Required) |
|---|---|---|
| **Auth** | `POST /api/auth/login` | `GET /api/auth/me`, `PUT /api/auth/password` |
| **Portfolio** | `GET /api/portfolio` | — |
| **Profile & Resume** | `GET /api/profile`, `GET /api/profile/resume` | `PUT /api/profile`, `POST /api/profile/resume` |
| **Projects** | `GET /api/projects`, `GET /api/projects/:id` | `POST /api/projects`, `PUT /api/projects/:id`, `DELETE /api/projects/:id` |
| **Skills** | `GET /api/skills`, `GET /api/skills/:id` | `POST /api/skills`, `PUT /api/skills/:id`, `DELETE /api/skills/:id` |
| **Certifications** | `GET /api/certifications`, `GET /api/certifications/:id` | `POST /api/certifications`, `PUT /api/certifications/:id`, `DELETE /api/certifications/:id` |
| **Education & Experience** | `GET /api/education`, `GET /api/education/:id` | `POST /api/education`, `PUT /api/education/:id`, `DELETE /api/education/:id` |
| **Contact Messages** | `POST /api/contact` | `GET /api/contact`, `PATCH /api/contact/:id/read`, `DELETE /api/contact/:id` |
| **Dashboard** | — | `GET /api/dashboard/summary` |
