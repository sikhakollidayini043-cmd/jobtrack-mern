# JobTrack – Job Application Tracker

JobTrack is a MERN stack web application that helps users organize and track their job applications in one place. Users can add job opportunities, update application details and status, search applications, and filter them by status.

## Features

- Add new job applications.
- View all saved job applications in a table.
- Edit existing application details.
- Delete job application records.
- Search applications by company name or job role.
- Filter applications by status.
- View dashboard statistics for total applications, Applied, Interview, and Selected statuses.
- Display application details such as company, role, location, applied date, and status.

## Technologies Used

- **MongoDB** – Database
- **Express.js** – Backend API framework
- **React.js** – Frontend user interface
- **Node.js** – JavaScript runtime
- **CSS** – Styling

## Application Architecture

The application follows the MERN stack architecture:

```text
React Frontend
      |
      | HTTP requests
      v
Node.js + Express.js Backend
      |
      | Mongoose
      v
MongoDB Database
```

## Project Structure

```text
JobTrack/
├── client/          # React frontend
└── server/          # Node.js and Express backend
    ├── config/
    ├── controllers/
    ├── middleware/
    ├── models/
    ├── routes/
    └── server.js
```

## Setup and Installation

### Prerequisites

Install the following before running the project:

- Node.js and npm
- MongoDB Community Server (local MongoDB)

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd JobTrack
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with your public GitHub repository URL. If your repository contains an additional parent folder, open the `JobTrack` folder before running the commands below.

### 2. Configure and start the backend

```bash
cd server
npm install
```

Create a `.env` file inside the `server` folder and add:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/jobtrack
```

Make sure the local MongoDB service is running. Then start the backend:

```bash
npm run dev
```

### 3. Install and start the frontend

Open a **new terminal** and move to the client folder:

```bash
cd path/to/JobTrack/client
npm install
npm run dev
```

Open the local URL shown in the terminal (commonly `http://localhost:5173`) in your browser.

## Screenshots

![JobTrack Dashboard](<Job Track Application Page.png>)

![Application 1](<Adding the Application1.png>)

![Application 2](<Adding the Application2.png>)

![Application 3](<Adding the Application3.png>)

![Application 4](<Adding the Application4.png>)

## AI Development Experience – How Code0 Was Used

Code0 was used as an AI development assistant during the development of JobTrack. It helped with understanding requirements, planning the application structure, generating and improving code, and troubleshooting development issues. The generated suggestions were reviewed and tested while building the application.

### Specific tasks where Code0 was used

1. **Project setup:** Helped plan the MERN project structure and frontend/backend setup.
2. **Frontend development:** Assisted in creating and styling the dashboard, application cards, application table, and forms.
3. **Backend development:** Assisted with Express.js API structure and connecting application operations to MongoDB.
4. **Debugging:** Helped identify and resolve setup, configuration, and runtime errors.
5. **Documentation:** Assisted in preparing project documentation and setup instructions.

## Future Enhancements

- User authentication and individual user accounts.
- Reminders for interviews and follow-ups.
- Export application records to CSV or PDF.

## Author

**Sikhakolli Dayini**
