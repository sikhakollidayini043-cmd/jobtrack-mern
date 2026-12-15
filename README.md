# JobTrack – Job Application Tracker

## Project Description

JobTrack is a MERN Stack web application designed to help users organize and track their job applications in one place. Users can add new job opportunities, update application details, manage application statuses, search applications, and filter them based on their current status.

## Features

- Add new job applications.
- View all saved job applications in a table.
- Edit existing application details.
- Delete job application records.
- Search applications by company name or job role.
- Filter applications by application status.
- View dashboard statistics for:
  - Total Applications
  - Applied
  - Interview
  - Selected
- Display application details such as company name, job role, location, applied date, and status.

## Technologies Used

| Technology | Purpose |
|---|---|
| MongoDB | Database |
| Express.js | Backend API framework |
| React.js | Frontend user interface |
| Node.js | JavaScript runtime |
| CSS | Frontend styling |

## Application Architecture

JobTrack follows the MERN Stack architecture.

```text
React Frontend
      |
      | HTTP Requests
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
│
├── client/
│   └── React Frontend
│
└── server/
    ├── config/
    ├── controllers/
    ├── middleware/
    ├── models/
    ├── routes/
    └── server.js
```

## Setup and Installation

### Prerequisites

Install the following software:

- Node.js and npm
- MongoDB Community Server
- Visual Studio Code
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/sikhakollidayini043-cmd/jobtrack-mern.git
```

Open the project folder containing the `client` and `server` directories.

### 2. Backend Setup

Open the terminal and execute:

```bash
cd server
npm install
```

Create a `.env` file inside the server folder and add:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/jobtrack
```

Make sure MongoDB is running on your computer.

Start the backend server:

```bash
npm run dev
```

### 3. Frontend Setup

Open a new terminal and navigate to the client folder from the project root:

```bash
cd client
npm install
npm run dev
```

Open the local URL displayed in the terminal in your browser. It is commonly:

```text
http://localhost:5173
```

## Screenshots

### 1. JobTrack Application Dashboard

![JobTrack Dashboard](Job%20Track%20Application%20Page.png)

### 2. Adding the First Application

![Adding Application 1](Adding%20the%20Application1.png)

### 3. Adding the Second Application

![Adding Application 2](Adding%20the%20Application2.png)

### 4. Adding the Third Application

![Adding Application 3](Adding%20the%20Application3.png)

### 5. Adding the Fourth Application

![Adding Application 4](Adding%20the%20Application4.png)

## AI Development Experience – How Code0 Was Used

Code0 was used as an AI development assistant during the development of the JobTrack project. It helped in understanding project requirements, planning the application structure, generating and improving code, and resolving development issues.

### Specific Tasks Where Code0 Was Used

1. **Project Setup:** Assisted in planning the MERN Stack project structure and frontend/backend configuration.
2. **Frontend Development:** Helped create and style the dashboard, application table, forms, and user interface.
3. **Backend Development:** Assisted in designing Express.js APIs and connecting application operations with MongoDB.
4. **Debugging:** Helped identify and resolve configuration, setup, and runtime errors.
5. **Documentation:** Assisted in preparing project documentation and installation instructions.

The generated suggestions were reviewed and tested during development.

## Future Enhancements

- User authentication and individual user accounts.
- Interview and follow-up reminders.
- Export application records to CSV or PDF.
- Improved dashboard analytics.
