# FixItNow

**FixItNow** is a responsive, web-based micro-issue reporting platform designed to empower local communities to report, track, and resolve small-scale infrastructure and civic problems efficiently. The platform provides citizens with a simple interface to submit issues, and workers or authorities can track, manage, and update the status of each report.

---

## Table of Contents

1. [Project Overview](#project-overview)  
2. [Features](#features)  
3. [Demo Users](#demo-users)  
4. [Technologies Used](#technologies-used)  
5. [Project Structure](#project-structure)  
6. [Responsive Design](#responsive-design)  
7. [Dark Mode Support](#dark-mode-support)  
8. [Installation](#installation)  
9. [Usage](#usage)  
10. [Screenshots](#screenshots)  
11. [License](#license)  

---

## Project Overview

FixItNow allows community members to report problems such as broken streetlights, garbage collection issues, drainage blockages, and more. The platform ensures transparent tracking of issue resolution with color-coded status indicators:

- **Pending** – Report submitted but not yet addressed  
- **In Progress** – Assigned to a worker or under investigation  
- **Resolved** – Issue has been fixed  

The platform also supports **dark mode**, responsive layouts, and animated UI transitions for a modern and professional look.

---

## Features

- **User Roles**:  
  - Citizen – Submit and track issues  
  - Worker – Assigned to resolve reported issues  

- **Issue Submission Form**:  
  - Title, description, category, file attachments  
  - Role selection during registration  

- **Dashboard**:  
  - Status badges with color indicators  
  - Animated UI cards for active issues  
  - Filterable "My Reports" section  

- **Responsive Design**:  
  - Optimized for mobile, tablet, and desktop  

- **Dark Mode Toggle**:  
  - Switch between light and dark themes with a smooth transition  

- **Fixed Header & Footer**:  
  - Always accessible navigation and footer information  

- **Animated Transitions**:  
  - Fade-in hero section and hover effects for interactive elements  

## Technologies Used

- **Frontend**:  
  - HTML5  
  - Tailwind CSS (utility-first responsive framework)  
  - Font Awesome (icons for dark mode and UI)  

- **Scripting**:  
  - JavaScript (dark mode toggle & mobile menu)  

- **Tools**:  
  - Figma (UI/UX design & prototype)  

---

## Project Structure


FixItNow/
│
├─ index.html # Landing page with hero section
├─ register.html # User registration page
├─ login.html # User login page
├─ my_reports.html # User reports page
├─ citizen_dashboard.html
├─ leader_dashboard.html
├─ worker_dashboard.html
└─ README.md


---

## Responsive Design

- **Mobile-first** layout using Tailwind utility classes  
- **Flexible grid system** for hero and status sections  
- **Adaptive form sizes** for tablets and desktops  
- **Fixed header & footer** with top and bottom padding for content  

---

## Dark Mode Support

- Tailwind’s `darkMode: 'class'` configuration  
- Toggle button switches between light and dark themes  
- Persisted user preference using `localStorage`  

---

## Installation

1. Clone the repository:  

git clone https://github.com/yourusername/fixitnow.git

Navigate to the project folder:

cd fixitnow

Open index.html in your browser (no server required for static version).

Usage

Landing Page – Introduction and "Get Started" button to register

Register Page – Create account and select user role

Login Page – Access your account

My Reports Page – View submitted reports and statuses

All pages are fully responsive and include smooth animations and dark mode toggle.
## Developer
## Bernard NIYOMUGABO
## 25RP00192
## Advanced Diploma in Information Technology 
## License

This project is open-source and available under the MIT License.

FixItNow – A smart, community-driven micro-issue reporting platform that brings transparency, accountability, and ease of civic problem reporting. 

'''