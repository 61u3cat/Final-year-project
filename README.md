# SkillUp

SkillUp is a web-based one-to-one learning platform that connects students with expert instructors for topic-specific video sessions.

Unlike course-based learning platforms, SkillUp allows a student to select a subject, choose an instructor, schedule a session, and receive focused help for a particular question or topic. Each session is limited to one hour.

This repository contains the documentation for the project submitted in fulfillment of the B.Sc. degree in Computer Science and Engineering at the International Islamic University Chittagong (IIUC).

## Project Report

The complete final-year project report is available here:

- [SkillUp Final-Year Project Report (PDF)](./SkillUp%5BNew%5D%5B3%5D.pdf)

## Key Features

### Students

- Register and log in securely
- Search instructors by subject, hourly fee, and rating
- View instructor profiles, subject expertise, and reviews
- Schedule one-hour learning sessions
- Join video sessions and share screens
- Pay for completed bookings
- Receive notifications for session updates
- Rate instructors and submit feedback

### Instructors

- Register and submit an instructor application
- Create a profile with subject expertise and hourly rates
- Manage session requests
- Accept or reject student bookings
- Conduct one-to-one video sessions
- View earnings based on completed sessions

### Administrators

- Review and approve instructor applications
- Manage registered students and instructors
- Monitor session requests and payments
- Provide user support
- Review platform activity and reports

## Technology Stack

### Frontend

- React
- React Router DOM
- Tailwind CSS
- SweetAlert2
- Lottie React
- Day.js
- Font Awesome

### Backend

- Node.js
- Express.js
- PostgreSQL
- Sequelize CLI
- CryptoJS

### Integrations

- ZEGOCLOUD for real-time audio and video communication
- SSLCOMMERZ for secure payment processing

## Database

PostgreSQL is used as the primary relational database. The project report describes tables for users, instructors, experts, courses, sessions, and payments.

## Project Goals

- Connect students with suitable experts for immediate, topic-specific help
- Give students the freedom to select an instructor instead of purchasing a full course
- Provide instructors with opportunities to share knowledge and earn from their expertise
- Maintain teaching quality through ratings, reviews, and instructor approval
- Securely handle session payments and instructor compensation

## System Scope

The project covers two main areas:

1. **Web application module** - handles student, instructor, and learning-session workflows.
2. **Admin module** - manages users, instructor approvals, sessions, payments, and support.

## Testing

The project report covers the following testing areas:

- Unit testing
- Functionality testing
- User registration and login testing
- Session scheduling and booking testing
- Payment testing
- Cross-site scripting (XSS) testing
- Database testing
- Error-handling testing
- Documentation review

## Future Work

- Develop Android and iOS applications
- Add real-time examinations and quizzes
- Organize topic-based bootcamps with expert instructors
- Expand the platform for use in additional countries

## Authors

- Muhammad Abdullah Tuhin - C183047
- Tasin Tausif Mobin - C183056
- Md. Shahriar Rashid - C183067

## Supervisor

Md. Mahiuddin

Associate Professor, Department of Computer Science and Engineering
International Islamic University Chittagong

## Institution

Department of Computer Science and Engineering

International Islamic University Chittagong
Chittagong, Bangladesh
