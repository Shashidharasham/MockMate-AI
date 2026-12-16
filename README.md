# MockMate AI

### Don't Practice Questions. Practice Interviews.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Gemini AI](https://img.shields.io/badge/Gemini_AI-4285F4?style=for-the-badge&logo=google&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white)
![Status](https://img.shields.io/badge/Status-Functional_MVP-success?style=for-the-badge)

---

## Project Overview

MockMate AI is an intelligent, interactive, full-stack mock interview preparation platform designed to help students, fresh graduates, professionals, and job seekers enhance their interview skills and career readiness.

The platform combines animated virtual interviewers, voice-based conversations, adaptive questioning, AI-assisted answer evaluation, and structured performance analytics to deliver an engaging interview practice experience.

Unlike traditional interview preparation platforms that depend on static question banks, MockMate AI provides an interactive environment where candidates can respond to questions, receive personalized feedback, identify knowledge gaps, and continuously improve their interview performance.

The application supports technical interviews, coding assessments, project-based interviews, HR interviews, and comprehensive mock interview sessions.

---

## Table of Contents

- Project Overview
- Problem Statement
- Project Objectives
- Key Features
- AI Interviewer Personas
- Interview Modes
- Supported Career Roles
- Technology Stack
- System Architecture
- Project Structure
- Installation and Setup
- Gemini AI Integration
- Demo Accounts
- Application Workflow
- Interview Evaluation System
- Performance Analytics
- REST API Documentation
- Database Management
- Subscription Plans
- Admin Dashboard
- Testing and Validation
- Security Features
- Current Limitations
- Future Enhancements
- Skills Demonstrated
- Business Applications
- Conclusion

---

## Problem Statement

Many students and job seekers struggle to perform effectively in interviews despite possessing relevant academic knowledge and technical skills.

Traditional interview preparation methods often lack realistic conversation, personalized feedback, adaptive follow-up questions, and measurable performance insights.

MockMate AI addresses these challenges by providing an accessible virtual interview environment that enables candidates to practice independently, improve communication skills, identify knowledge gaps, and build interview confidence.

---

## Project Objectives

- Develop an interactive full-stack mock interview platform.
- Simulate technical, behavioral, coding, and project-based interviews.
- Provide animated virtual interviewers.
- Enable voice-based and text-based communication.
- Implement adaptive questioning and answer evaluation.
- Generate structured interview performance reports.
- Identify candidate strengths and improvement areas.
- Track historical interview performance.
- Provide personalized career preparation.
- Demonstrate practical AI integration and full-stack development.

---

## Key Features

| Feature | Description |
|---|---|
| AI Interviewer | Optional Gemini-powered answer evaluation |
| Animated Characters | Three interactive virtual interviewer personas |
| Voice Recognition | Convert spoken answers into text |
| Text-to-Speech | Generate interviewer voice responses |
| Adaptive Questioning | Generate follow-up questions based on answers |
| Multiple Interview Modes | Technical, Coding, Project, HR and Full Mock |
| Interview Transcript | Review interview questions and responses |
| Performance Reports | Generate structured scores and feedback |
| Interview History | Access previous interview sessions |
| Progress Tracking | Monitor performance improvements |
| Authentication | User registration and login |
| Email Verification | Simulated email verification system |
| Candidate Profile | Manage career details and technical skills |
| Subscription System | Free and simulated premium membership |
| Admin Dashboard | Monitor users and platform configurations |
| Responsive Design | Modern interface for different screen sizes |

---

## AI Interviewer Personas

MockMate AI provides three selectable animated interviewer personalities to create a more engaging interview experience.

### Aoi — Anime Girl

A friendly, anime-inspired virtual interviewer designed to provide a comfortable and interactive practice experience.

Features:

- Animated facial expressions
- Speaking animations
- Listening states
- Eye blinking
- Interview feedback reactions

### Ren — Anime Boy

A professional anime-inspired interviewer suitable for technical, project, and behavioral interview sessions.

Features:

- Professional appearance
- Animated expressions
- Speaking and listening animations
- Interactive interview feedback

### Nexus — Executive Robot

A futuristic robotic interviewer designed to provide a modern, technology-focused interview environment.

Features:

- Futuristic robotic design
- Glowing visual elements
- Animated speaking states
- Interactive feedback
- Technology-focused appearance

---

## Interview Modes

### 1. Technical Interview

Evaluates a candidate's technical knowledge, conceptual understanding, and ability to explain practical applications.

Supported topics include:

- Python
- SQL
- Pandas
- NumPy-related concepts
- Data Analysis
- Machine Learning
- Web Development
- Object-Oriented Programming
- General Programming

### 2. Coding Interview

Focuses on programming knowledge, logical thinking, algorithm explanations, and problem-solving skills.

Candidates can submit code and explanations for text-based evaluation.

Features:

- Python programming questions
- Coding problem analysis
- Algorithm explanation
- Code submission
- Structured feedback

Note: Automated Python code execution is planned as a future enhancement.

### 3. Project Interview

Evaluates a candidate's understanding of academic, personal, and professional projects.

Interview coverage includes:

- Project objectives
- Technologies used
- Project architecture
- Data processing
- Implementation challenges
- Business applications
- Project improvements
- GitHub portfolio discussions

### 4. HR Interview

Focuses on behavioral, communication, and situational interview questions.

Topics include:

- Self-introduction
- Career objectives
- Strengths and weaknesses
- Leadership
- Teamwork
- Problem-solving
- Workplace challenges
- Career motivation

### 5. Full Mock Interview

Combines multiple interview categories into a comprehensive interview practice session.

The interview may include:

- Technical questions
- HR questions
- Project discussions
- Practical problem-solving
- Career-related questions
- Final performance evaluation

---

## Supported Career Roles

MockMate AI supports interview preparation for multiple career paths.

| Career Role | Interview Focus |
|---|---|
| Data Analyst | Data interpretation, SQL, Python and analytics |
| Business Analyst | Business requirements and analytical thinking |
| Python Developer | Python programming and problem-solving |
| Machine Learning Intern | Machine learning fundamentals |
| Web Developer | Frontend and backend development |
| Software Developer | Programming and software engineering |
| General / Fresher | Technical fundamentals and HR preparation |

---

## Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | User interface design and animations |
| JavaScript | Interactive application functionality |
| SVG | Animated interviewer characters |
| Web Speech API | Voice recognition and speech synthesis |
| Fetch API | Backend communication |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | Server-side application development |
| Native HTTP Server | HTTP request handling |
| REST API | Client-server communication |
| Node.js Crypto | Password hashing and session management |
| JSON | Persistent local data storage |

### Artificial Intelligence

| Technology | Purpose |
|---|---|
| Google Gemini API | Optional AI-assisted answer evaluation |
| Rule-Based Evaluation | Local answer scoring |
| Concept Matching | Identification of expected concepts |
| Adaptive Templates | Follow-up question generation |
| Speech Recognition | Voice-to-text conversion |
| Speech Synthesis | Text-to-voice conversion |

### Development Tools

- Visual Studio Code
- Git
- GitHub
- npm
- Chrome Developer Tools
- Google AI Studio

---

## System Architecture

```mermaid
flowchart TD

A[Candidate] --> B[MockMate AI Website]

B --> C[Animated Interviewer]
B --> D[Voice Recognition]
B --> E[Interview Setup]

C --> F[Interview Engine]
D --> F
E --> F

F --> G[Node.js Backend]

G --> H[Gemini AI API]
G --> I[Rule-Based Evaluation]
G --> J[JSON Database]

H --> K[Answer Evaluation]
I --> K

K --> L[Adaptive Follow-Up Questions]
K --> M[Performance Reports]

L --> F

M --> N[Interview History]
M --> O[Progress Dashboard]

N --> J
O --> J
```

The architecture separates the frontend interface, backend services, AI evaluation, authentication, and data persistence.

The frontend handles user interaction and speech functionality, while the backend processes interview sessions, evaluates answers, manages user accounts, and generates performance reports.

---

## Project Structure

```text
MockMate-AI/
│
├── public/
│   ├── index.html
│   ├── style.css
│   └── app.js
│
├── data/
│   └── db.json
│
├── server.js
├── package.json
├── .env.example
├── .gitignore
└── README.md
```

### File Description

| File | Description |
|---|---|
| index.html | Main application structure |
| style.css | Responsive design and animations |
| app.js | Frontend functionality and API communication |
| server.js | Backend server and interview processing |
| db.json | Automatically generated local database |
| package.json | Project configuration and execution scripts |
| .env.example | Environment variable configuration template |
| .gitignore | Prevents sensitive local files from being uploaded |
| README.md | Complete project documentation |

---

## Installation and Setup

### Prerequisites

Ensure the following software is installed:

- Node.js 22 or newer recommended
- npm
- Visual Studio Code
- Google Chrome or Microsoft Edge
- Git (optional)
- Gemini API key (optional)

### Step 1 — Download the Repository

Download the project ZIP file or clone the repository using GitHub's clone URL.

Extract the project folder and open it in Visual Studio Code.

### Step 2 — Open the Terminal

Open the integrated terminal inside Visual Studio Code.

Ensure that the terminal is located in the folder containing `package.json`.

### Step 3 — Start the Application

```bash
npm start
```

The application uses native Node.js functionality and does not require third-party npm runtime dependencies.

Alternatively:

```bash
npm run dev
```

### Step 4 — Launch the Website

Open the following URL in your browser:

```text
http://localhost:3000
```

The MockMate AI application will now be accessible locally.

---

## Gemini AI Integration

Google Gemini integration enables AI-assisted interview answer evaluation.

### Obtain an API Key

Visit Google AI Studio:

https://aistudio.google.com/apikey

Create an API key using your Google account.

### Configure Environment Variables

Create a `.env` file in the root project directory.

```env
PORT=3000
GEMINI_API_KEY=your_api_key_here
GEMINI_MODEL=gemini-2.5-flash
```

Use a Gemini model available to your API account.

Restart the application:

```bash
npm start
```

### Without an API Key

The application can operate without a Gemini API key using its built-in rule-based answer evaluation engine.

This allows users to practice interviews and generate performance reports without requiring an external AI service.

### API Security

- API credentials are configured on the server.
- API keys should never be exposed in frontend JavaScript.
- Do not upload the `.env` file to GitHub.
- API usage limits and charges depend on the provider account.

---

## Demo Accounts

### Candidate Account

| Credential | Value |
|---|---|
| Email | demo@mockmate.ai |
| Password | demo123 |
| Role | Candidate |

### Administrator Account

| Credential | Value |
|---|---|
| Email | admin@mockmate.ai |
| Password | admin123 |
| Role | Administrator |

These accounts are provided exclusively for local development and demonstration purposes.

---

## Application Workflow

```mermaid
flowchart TD

A[Landing Page] --> B[Login or Registration]
B --> C[Email Verification]
C --> D[Candidate Dashboard]

D --> E[Interview Setup]

E --> F[Select Interviewer]
F --> G[Select Interview Mode]
G --> H[Select Career Role]
H --> I[Select Topic and Difficulty]

I --> J[Start Interview]

J --> K[Interviewer Question]
K --> L[Candidate Voice or Text Answer]
L --> M[Answer Evaluation]

M --> N{More Questions?}

N -->|Yes| K
N -->|No| O[Final Performance Report]

O --> P[Interview History]
P --> Q[Progress Tracking]
```

The candidate begins by registering or signing into the platform, configures an interview according to career preferences, and participates in an interactive interview session.

After completion, the system generates a performance report and stores the session in the candidate's interview history.

---

## Interview Evaluation System

The evaluation engine analyzes candidate responses using optional Gemini AI integration or local rule-based concept matching.

The evaluation process includes:

- Expected concept identification
- Answer relevance
- Technical correctness indicators
- Missing concept identification
- Response completeness
- Follow-up question generation
- Personalized improvement feedback

### Answer Scoring

Each submitted answer receives a score between 1 and 10.

The overall percentage is calculated using the following formula:

```text
Overall Score = Average Answer Score × 10
```

### Performance Classification

| Score Range | Performance Classification |
|---|---|
| 80% – 100% | Strong Performance |
| 60% – 79% | Developing Readiness |
| Below 60% | More Practice Recommended |

The evaluation results are intended for educational practice and should not be treated as validated hiring decisions.

---

## Performance Analytics

The performance reporting system helps candidates understand their interview readiness and identify areas requiring additional practice.

### Key Performance Indicators

- Overall Interview Score
- Number of Questions Answered
- Interview Duration
- Detected Technical Concepts
- Missing Concepts
- Candidate Strengths
- Improvement Areas
- Historical Interview Scores

### Performance Reports

Each completed interview generates a structured report containing:

- Overall performance percentage
- Practice performance verdict
- Answer evaluation results
- Strength identification
- Knowledge gaps
- Improvement recommendations
- Interview session summary

### Progress Tracking

The interview history enables candidates to compare previous sessions, monitor score improvements, and identify topics that require additional revision.

---

## REST API Documentation

The backend provides REST API endpoints for authentication, interview management, reporting, subscription demonstrations, and administration.

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/auth/signup | Register a new candidate |
| POST | /api/auth/login | Authenticate user |
| POST | /api/auth/logout | End authenticated session |
| GET | /api/me | Retrieve current user |
| GET | /api/auth/mail | Retrieve simulated verification emails |
| POST | /api/auth/verify-email | Verify user email |
| POST | /api/profile | Update candidate profile |

### Interview APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/interview/start | Start an interview session |
| POST | /api/interview/turn | Evaluate candidate response |
| POST | /api/interview/complete | Complete interview and generate report |
| GET | /api/interview/history | Retrieve interview history |

### Subscription and Administration APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/subscription/demo | Simulate premium membership activation |
| GET | /api/admin/stats | Retrieve administrator statistics |
| POST | /api/admin/config | Update platform configuration |

### System API

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/heartbeat | Monitor backend availability |

Protected API endpoints require an authenticated user session.

---

## Database Management

The application uses a local JSON-based database for persistent storage.

The database is automatically created when the application starts for the first time.

### Database Components

| Entity | Purpose |
|---|---|
| Users | Store registered candidate and administrator accounts |
| Profiles | Store candidate career information |
| Interviews | Store interview session details |
| Answers | Store candidate responses |
| Evaluations | Store answer scores and feedback |
| Reports | Store final interview performance reports |
| Sessions | Manage authenticated sessions |
| Subscriptions | Store membership information |
| Emails | Store simulated verification emails |
| Configuration | Manage platform settings |

### Data Persistence

The local database preserves interview records and user information between server restarts.

Future versions can integrate PostgreSQL, MySQL, MongoDB, or another managed database for improved scalability.

---

## Subscription Plans

MockMate AI includes a subscription demonstration system with configurable free and premium membership options.

| Plan | Price | Description |
|---|---|---|
| Free Trial | ₹0 | 2 interview starts within 7 days |
| Monthly Pro | ₹199/month | Simulated premium membership |
| Annual Pass | ₹499/year | Simulated annual membership |

The subscription system demonstrates membership management and configurable pricing.

Real payment processing and automatic subscription expiry are not implemented in the current version.

---

## Admin Dashboard

The administrator dashboard provides centralized platform management capabilities.

### Administrative Features

- View registered users
- Monitor interview activity
- Review user account status
- Manage trial limitations
- Modify subscription pricing
- Monitor platform statistics
- Update application configuration

Administrative functionality is restricted to authorized administrator accounts.

---

## User Interface and Design

MockMate AI features a modern, responsive interface inspired by professional AI-powered applications.

### Design Highlights

- Premium dark-themed interface
- Animated virtual interviewers
- Modern dashboard layout
- Interactive navigation
- Responsive components
- Smooth CSS animations
- Interview configuration interface
- Live interview workspace
- Performance reporting interface
- Subscription management interface

The interface is designed to provide a focused and engaging interview practice experience.

---

## Testing and Validation

The application can be tested using the following scenarios:

| Test Scenario | Expected Result |
|---|---|
| Application Startup | Website loads successfully |
| User Registration | New account is created |
| User Login | Valid credentials authenticate successfully |
| Email Verification | Simulated verification updates account status |
| Interviewer Selection | Selected avatar is displayed |
| Interview Configuration | Interview starts with selected settings |
| Voice Input | Supported browser converts speech into text |
| Text Input | Candidate can submit typed answers |
| Answer Evaluation | Feedback and score are generated |
| Interview Completion | Performance report is created |
| Interview History | Completed sessions are displayed |
| Subscription Demonstration | Premium status is updated |
| Admin Login | Administrative dashboard is accessible |
| Data Persistence | Saved records remain after server restart |

Browser compatibility and external AI integration should be tested in the target deployment environment.

---

## Security Features

MockMate AI incorporates foundational security mechanisms for local development.

### Implemented Security Measures

- Password hashing using Node.js crypto and scrypt
- Random password salts
- Session-based authentication
- Protected backend routes
- Role-based administrative access
- Server-side API key configuration
- Escaped rendering of user-provided text
- Environment variable management

Additional production security measures such as HTTPS, rate limiting, session expiry, CSRF protection, robust validation, and production database security are recommended before public deployment.

---

## Current Limitations

MockMate AI is currently a functional local-development MVP.

- Coding submissions are evaluated as text rather than executed.
- Email verification uses a simulated mailbox.
- Password recovery is not implemented.
- Subscription activation is simulated.
- Real Razorpay transactions are not implemented.
- Voice responses use browser speech synthesis.
- Speech recognition depends on browser compatibility.
- The built-in interview question bank is limited.
- Local JSON storage is not intended for large-scale production workloads.
- Performance scores are practice indicators rather than validated hiring assessments.

These limitations provide opportunities for future development and platform enhancement.

---

## Future Enhancements

- Real-time conversational AI interviews
- Advanced natural language processing
- Gemini text-to-speech integration
- Secure Python coding execution environment
- Automated coding test cases
- Resume-based question generation
- Resume ATS analysis
- Job description-based interview preparation
- Advanced candidate competency analytics
- Downloadable PDF performance reports
- Multilingual interview support
- Real email verification and password recovery
- Razorpay payment gateway integration
- PostgreSQL or MySQL database integration
- Cloud deployment
- Mobile application development
- Company-specific interview preparation
- Expanded technical question bank
- Personalized interview preparation roadmaps
- Automated testing and CI/CD pipelines

---

## Skills Demonstrated

This project demonstrates practical knowledge across multiple technical domains.

### Frontend Development

- HTML5
- CSS3
- JavaScript
- Responsive web design
- UI/UX design
- SVG animations
- Browser API integration

### Backend Development

- Node.js
- REST API development
- Server-side programming
- Authentication
- Session management
- Data persistence

### Artificial Intelligence

- Generative AI integration
- Prompt-based answer evaluation
- Rule-based evaluation
- Concept identification
- Adaptive questioning

### Data Analytics

- Performance measurement
- KPI identification
- Score calculation
- Historical performance analysis
- Structured reporting
- Data-driven feedback

### Software Development

- Full-stack application architecture
- Git and GitHub
- Debugging
- Software testing
- Technical documentation
- Environment configuration

---

## Business Applications

MockMate AI can serve as a foundation for interview preparation solutions across various industries and institutions.

Potential applications include:

- College placement preparation
- Career development platforms
- Recruitment training
- Technical interview coaching
- Corporate employee development
- Online education platforms
- Coding interview preparation
- Student skill development
- Professional communication training
- Job readiness assessment

The application demonstrates how artificial intelligence, web technologies, and performance analytics can be combined to address practical career development challenges.

---

## Contributing

Contributions, suggestions, and improvements are welcome.

To contribute:

1. Fork the repository.
2. Create a new feature branch.
3. Implement the proposed improvements.
4. Test the application locally.
5. Commit the changes.
6. Submit a pull request.

Ensure that API keys, passwords, personal interview data, and local database files are not included in commits.

---

## Conclusion

MockMate AI is an interactive full-stack interview preparation platform that combines artificial intelligence, animated virtual interviewers, voice interaction, adaptive questioning, and performance analytics.

The project provides a practical solution for improving interview preparation, technical knowledge, communication, problem-solving, and career readiness.

It demonstrates the integration of modern frontend technologies, backend development, REST APIs, AI-assisted evaluation, authentication, and data-driven performance reporting within a unified application.

MockMate AI serves as a strong portfolio project and a foundation for developing a scalable AI-powered career development platform.

---

## Project Developed With

![VS Code](https://img.shields.io/badge/Visual_Studio_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Google AI](https://img.shields.io/badge/Google_AI-4285F4?style=for-the-badge&logo=google&logoColor=white)

---

## Support

If you find this project useful, consider giving the repository a star on GitHub.

---

# MockMate AI

### Practice with Purpose. Improve with Feedback. Build Interview Confidence.

**Artificial Intelligence | Full-Stack Development | Voice Technology | Performance Analytics | Career Development**
