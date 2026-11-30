# HireSpot – Job Portal & Applicant Tracking System

<div align="center">

### Find the Right Opportunity. Make the Next Move.

A modern job portal connecting talented candidates with recruiters through a simple and efficient recruitment platform.

![Project Status](https://img.shields.io/badge/Project-Academic%20Project-17324D?style=for-the-badge)
![Frontend](https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Backend](https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-D6A85F?style=for-the-badge)

[Features](#-key-features) • [Technology Stack](#-technology-stack) • [Installation](#-installation-and-setup) • [Team](#-team-members)

</div>

---

## 📌 About the Project

**HireSpot** is a full-stack Job Portal and Applicant Tracking System designed to simplify the recruitment process by connecting job seekers with recruiters on a single platform.

The platform provides separate functionalities for candidates and recruiters, making it easier to discover job opportunities, manage job postings, and handle applications.

Candidates can explore available jobs, create professional profiles, upload resumes, apply for suitable positions, and track their application progress.

Recruiters can create and manage job postings, view applicants, access candidate information, and manage recruitment activities.

HireSpot focuses on practical implementation of full-stack web development concepts, including frontend development, backend APIs, authentication, authorization, and cloud-based file storage.

## ✨ Key Features

### 👨‍💻 Candidate Module

- User registration and secure login.
- Browse available job opportunities.
- Search and filter jobs.
- View detailed job descriptions.
- Apply for jobs.
- Upload and manage resumes.
- Create and update candidate profiles.
- Manage personal information, education, skills, and experience.
- Upload and update profile pictures.
- Save jobs for future reference.
- Track submitted applications.
- View application status.

### 🏢 Recruiter Module

- Recruiter registration and login.
- Manage company profile information.
- Create and publish job postings.
- Edit existing job listings.
- Manage and close job postings.
- View all posted jobs.
- Access recruiter dashboard statistics.
- View candidates who applied for specific jobs.
- Access candidate application details.
- View candidate resumes.
- Update application stages.
- Add notes to applications.

### 🔐 Authentication & Security

- JWT-based authentication.
- Password hashing using bcryptjs.
- Role-based access control.
- Protected backend routes.
- Environment-based configuration.
- Backend validation and error handling.

### ☁️ File Management

- Cloudinary integration for cloud-based file storage.
- Resume upload and management.
- Profile picture upload and management.
- Backend file processing using Multer.

---

## 🖥️ Application Preview

The following sections are intended for screenshots of the actual HireSpot application.

**1. Landing Page**

![HireSpot Landing Page](docs/images/landing-page.png)

**2. Candidate Dashboard**

![Candidate Dashboard](docs/images/candidate-dashboard.png)

**3. Recruiter Dashboard**

![Recruiter Dashboard](docs/images/recruiter-dashboard.png)

**4. Job Listings**

![Job Listings](docs/images/job-listings.png)

**5. Application Management**

![Application Management](docs/images/application-management.png)

> Add your actual screenshots inside `docs/images/` using the filenames above. GitHub will automatically display them when the files are uploaded.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js |
| Programming Language | JavaScript (ES6+) |
| Styling | Tailwind CSS, CSS |
| Routing | React Router |
| Build Tool | Vite |
| Backend | Node.js |
| Backend Framework | Express.js |
| Authentication | JSON Web Token (JWT) |
| Password Security | bcryptjs |
| File Upload | Multer |
| Cloud Storage | Cloudinary |
| API Security | Helmet, CORS |
| API Validation | express-validator |
| API Testing | As implemented in the project |

---

## 🏗️ Project Architecture

HireSpot follows a client-server architecture.

### Architecture Overview

```mermaid
flowchart TD
    A[User] --> B[React Frontend]

    B --> C[Node.js and Express Backend]

    C --> D[Authentication and Authorization]
    C --> E[Application Logic]
    C --> F[API Routes]

    E --> G[Application Data]
    E --> H[Cloudinary]

    H --> I[Resume Storage]
    H --> J[Profile Picture Storage]

    D --> K[JWT Authentication]
```

### Main Components

**Frontend – React.js**

Responsible for the user interface, navigation, forms, dashboards, and communication with backend APIs.

**Backend – Node.js and Express.js**

Handles API requests, authentication, authorization, application logic, and file-upload operations.

**Authentication – JWT**

Manages user authentication and protects restricted routes.

**Cloudinary – Cloud Storage**

Handles resume and profile-picture storage.

---

## 📂 Project Structure

```text
HireSpot/
│
├── client/
│   ├── assets/
│   │
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── layouts/
│   │   ├── pages/
│   │   │   ├── candidate/
│   │   │   └── recruiter/
│   │   │
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── scripts/
│   ├── utils/
│   │
│   ├── server.js
│   └── package.json
│
├── docs/
│   └── images/
│
├── .gitignore
└── README.md
```

*Note: This is a simplified representation of the main project directories.*

---

## 🔄 How HireSpot Works

The application provides a straightforward recruitment workflow.

```mermaid
flowchart TD
    A[User Visits HireSpot] --> B{Choose Account Type}

    B --> C[Candidate]
    B --> D[Recruiter]

    C --> E[Register or Login]
    D --> F[Register or Login]

    E --> G[Explore Job Opportunities]
    G --> H[View Job Details]
    H --> I[Apply for Job]
    I --> J[Upload Resume]
    J --> K[Track Application]

    F --> L[Recruiter Dashboard]
    L --> M[Create Job Posting]
    M --> N[Manage Job Listings]
    N --> O[View Applicants]
    O --> P[Review Candidate Profiles]
    P --> Q[Update Application Status]
```

### Application Stages

The recruitment process supports the following application stages:

1. Applied
2. Shortlisted
3. Interview
4. Offered
5. Rejected

---

## 🔑 Installation and Setup

Follow the steps below to run HireSpot on your local machine.

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- Cloudinary account
- Visual Studio Code (recommended)

Check your Node.js and npm versions:

```bash
node --version
npm --version
```

### Step 1: Clone the Repository

```bash
git clone https://github.com/Gupta2006/HireSpot.git
```

Navigate to the project directory:

```bash
cd HireSpot
```

### Step 2: Backend Setup

Navigate to the server directory:

```bash
cd server
```

Install the required dependencies:

```bash
npm install
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the `server` directory.

Add the required configuration:

```env
PORT=5000

JWT_SECRET=your_secret_key

CLIENT_URL=http://localhost:5173

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Replace the placeholder values with your actual credentials.

**Important:** Never upload your `.env` file or expose private credentials on GitHub.

### Step 4: Start the Backend

Inside the `server` directory, run:

```bash
npm run dev
```

The backend will generally run at:

```text
http://localhost:5000
```

### Step 5: Frontend Setup

Open a new terminal and navigate to the client directory:

```bash
cd client
```

Install frontend dependencies:

```bash
npm install
```

### Step 6: Start the Frontend

```bash
npm run dev
```

Open the local URL displayed in your terminal.

Usually:

```text
http://localhost:5173
```

Your HireSpot application should now be running locally.

---

## 🔌 Backend API Overview

The backend follows a RESTful API architecture.

The following are the main API functional areas:

| Module | Functionality |
|---|---|
| Authentication | Registration and login |
| Jobs | Create, view, update and manage job postings |
| Applications | Submit and manage job applications |
| Candidate Profile | Manage candidate information |
| Recruiter Profile | Manage recruiter information |
| File Management | Resume and profile-picture uploads |

Protected endpoints use authentication and authorization middleware to restrict access based on user roles.

---

## 🧪 Testing and Development

HireSpot includes separate frontend and backend development environments.

### Frontend Commands

Run these commands inside the `client` directory.

| Command | Description |
|---|---|
| `npm install` | Install dependencies |
| `npm run dev` | Start development server |
| `npm run build` | Generate production build |
| `npm run preview` | Preview production build |
| `npm test` | Run tests, if configured |
| `npm run lint` | Run linting, if configured |

### Backend Commands

Run these commands inside the `server` directory.

| Command | Description |
|---|---|
| `npm install` | Install dependencies |
| `npm start` | Start backend server |
| `npm run dev` | Start server in development mode |
| `npm test` | Run tests, if configured |

---

## 👥 Team Members

HireSpot was developed collaboratively as a team project.

| S.No. | Team Member | GitHub Branch |
|---|---|---|
| 1 | Naman Gupta | `Naman` |
| 2 | Keshav | `Keshav` |
| 3 | Parampreet | `Parampreet` |
| 4 | Sandeep | `sandeep` |

### Collaboration

The project was developed through collaborative contributions, with team members working on different parts of the application.

**GitHub Repository:**  
[HireSpot – GitHub Repository](https://github.com/Gupta2006/HireSpot)

---

## 🚀 Future Enhancements

Potential improvements for future versions include:

- Improved job recommendation functionality.
- Enhanced job search and filtering.
- Email notifications for application updates.
- Improved recruiter analytics.
- Additional automated testing.
- Further UI and performance improvements.

---

## 🔒 Security Considerations

- Passwords are hashed before storage.
- JWT authentication protects restricted routes.
- Role-based authorization controls access.
- Sensitive credentials are maintained in environment variables.
- Cloudinary credentials are kept on the backend.
- Uploaded files are processed through backend middleware.

**Never commit `.env` files, private credentials, or sensitive user information to the repository.**

---

<div align="center">

## HireSpot

### Connecting Talent with Opportunities.

Built with dedication by **Team HireSpot**.

⭐ If you find this project interesting, consider giving the repository a star!

[GitHub Repository](https://github.com/Gupta2006/HireSpot)

</div>
