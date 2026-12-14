# JobTrack – Job Application Tracker

A small MERN-stack application for recording and tracking job applications.

## Problem and solution
Job seekers often lose track of the companies they apply to, the roles, dates and interview outcomes. JobTrack keeps those details in one searchable dashboard.

## Features
- Create, view, update and delete job applications (CRUD).
- Track status: Applied, Interview, Selected or Rejected.
- Search by company or role and filter by status.
- Dashboard cards show total applications and status counts.
- Server-side validation, centralized error responses and MongoDB persistence.
- Responsive React interface.

## Technology
- MongoDB, Mongoose
- Node.js, Express.js
- React, Vite
- Axios, plain CSS

## Architecture
`React (Vite) → Axios → Express REST API → Mongoose → MongoDB`

Backend structure:
- `src/models` – Mongoose schema
- `src/routes` – API routes
- `src/controllers` – request handlers
- `src/middleware` – validation/error handling
- `src/config` – database connection

Frontend structure:
- `src/components` – reusable form and application list
- `src/services` – API client
- `src/App.jsx` – page state and workflows

## Prerequisites
- Node.js 18+ and npm
- MongoDB local installation or a MongoDB Atlas connection string

## Setup

### 1. Backend
```bash
cd server
npm install
```
Copy `.env.example` to `.env` and set `MONGO_URI`. For a local MongoDB server:
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/jobtrack
CLIENT_URL=http://localhost:5173
```
Start the API:
```bash
npm run dev
```
The API runs at `http://localhost:5000`. Health check: `GET /api/health`.

### 2. Frontend
Open a second terminal:
```bash
cd client
npm install
npm run dev
```
Open the Vite URL shown in the terminal (normally `http://localhost:5173`).

The frontend expects the API at `http://localhost:5000/api` by default. To override it, create `client/.env`:
```env
VITE_API_URL=http://localhost:5000/api
```

## API endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/applications` | List applications; optional `?status=Applied&search=Java` |
| GET | `/api/applications/:id` | Get one application |
| POST | `/api/applications` | Create an application |
| PUT | `/api/applications/:id` | Update an application |
| DELETE | `/api/applications/:id` | Delete an application |
| GET | `/api/health` | API health check |

Example request body:
```json
{
  "company": "Example Technologies",
  "role": "Java Developer",
  "location": "Hyderabad",
  "appliedDate": "2026-12-11",
  "status": "Applied",
  "notes": "Applied through company careers page"
}
```

## Testing checklist
After starting MongoDB, backend and frontend, verify:
1. Dashboard loads with an empty state.
2. Add an application with valid company and role.
3. Search for the company and filter by status.
4. Edit the role/status and confirm the list refreshes.
5. Delete an application and confirm it disappears.
6. Try submitting empty company/role fields; the API should return HTTP 400.
7. Stop MongoDB and confirm the UI displays an API/database error rather than crashing.

Backend validation tests can be run with `cd server && npm test`.

## Known limitations
- This demonstration does not include authentication or multi-user access.
- It is intended for local development; production deployment requires secure environment variables, HTTPS, rate limiting and an authenticated user model.
- No email notifications or calendar integration are included.

## 📸 Screenshots

Here are the screenshots of the JobTrack application after running the project.

## Screenshots

### JobTrack Dashboard

![JobTrack dashboard](screenshots/01-jobtrack-dashboard.png)

### One application added

![One application added](screenshots/02-one-application-added.png)

### Two applications added

![Two applications](screenshots/03-two-applications.png)

### Three applications added

![Three applications](screenshots/04-three-applications.png)

### Four applications added

![Four applications](screenshots/05-four-applications.png)

## AI development experience – Code0
The assignment specifically requires use of the Code0 VS Code extension. Install it from:
https://marketplace.visualstudio.com/items?itemName=frigga.code0

**Important:** Do not claim Code0 activities that you have not actually performed. Use Code0 in VS Code, record the real prompts/results, and replace the checklist below with your own verified notes.

Suggested 5 activities to perform and document:
1. **Understand the codebase:** Ask Code0 to explain the React → Express → MongoDB request flow. Independently verify the explanation by tracing `client/src/services/api.js`, `server/src/routes/applicationRoutes.js` and the controller.
2. **Build a UI component:** Ask Code0 to review or help improve the application form's controlled inputs and validation. Independently test required fields and date/status values in the browser.
3. **Create/review an API:** Ask Code0 to review the CRUD endpoints and HTTP status codes. Independently test GET, POST, PUT and DELETE using the app or an API client.
4. **Database integration/debugging:** Ask Code0 to explain the Mongoose schema and help diagnose a database connection issue. Independently verify that a created record persists after restarting the server.
5. **Testing/refactoring:** Ask Code0 to suggest edge cases and review error handling. Independently run `npm test` and manually test invalid IDs, missing fields and database-unavailable behavior.

For each activity, save: the actual prompt, what Code0 suggested, what you accepted/rejected, how you independently verified it, and the outcome. Add dates and screenshots if requested by the evaluator.

## GitHub submission
Create a **public** repository named `jobtrack-mern`, then from this project folder:
```bash
git init
git add .
git commit -m "Build JobTrack MERN application"
git branch -M main
git remote add origin https://github.com/sikhakollidayini043-cmd/jobtrack-mern.git
git push -u origin main
