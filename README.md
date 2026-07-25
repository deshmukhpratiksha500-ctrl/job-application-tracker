# Job Application Tracker (React)

## Overview
A React + Vite application designed to help users track their job applications through various status columns. It leverages React components and hooks for state management, with application data persisted locally using localStorage.

## Features
*   **Application Tracking:** Track job applications across different status columns (e.g., Applied, Interviewing, Offer, Rejected).
*   **Persistence:** Application data is saved and loaded from localStorage, ensuring data remains available across browser sessions.
*   **User Interface:** Built with React components for a dynamic and responsive user experience.

## Tech Stack

*   ![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=white)
*   ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
*   ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
*   ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

## Setup

1.  **Clone the repository:**

    ```bash
    git clone [repository-url]
    cd job-application-tracker
    ```

2.  **Install dependencies:**

    ```bash
    npm install
    ```

3.  **Run the development server:**

    ```bash
    npm run dev
    ```

    This will start the application, typically accessible at `http://localhost:5173`.

## Usage

*   Add new job applications using the provided form.
*   Move applications between status columns to update their status.
*   All application data is automatically saved to and loaded from your browser's localStorage.

## Project Structure

```
job-application-tracker/
├── public/
├── src/
│   ├── components/
│   │   ├── ApplicationForm.jsx
│   │   └── StatusColumn.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
├── .gitignore
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## Interview Questions

1.  How did you approach managing the state of job applications across different columns in React, particularly concerning derived state and updating localStorage?
2.  Explain the purpose of `vite.config.js` in this project and how Vite contributes to the development workflow compared to other build tools.
3.  Describe a potential challenge you might encounter when scaling this application to include more complex features (e.g., filtering, sorting, user authentication) and how you would begin to address it.
