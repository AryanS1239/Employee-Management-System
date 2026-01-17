# Employee Management System (EMS)

A full-stack web application designed to streamline HR operations. Built with the MERN stack, it handles employee attendance, leave management, and payroll processing.

## 🚀 Key Features

- **Role-Based Access:** Separate dashboards for HR and Employees.
- **Attendance Tracking:** Real-time check-in/check-out logging.
- **Leave Management:** Digital leave application and approval workflow.
- **Payroll System:** Automated salary breakdown and processing.

## 🛠️ Tech Stack

- **Frontend:** React.js, Tailwind CSS, Redux
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Auth:** JWT (JSON Web Tokens)

## 💻 Setup Instructions

1.  **Install Dependencies:**

    ```bash
    # Install Server dependencies
    cd server
    npm install

    # Install Client dependencies
    cd ../client
    npm install
    ```

2.  **Environment Setup:**
    Create a `.env` file in the `server` folder and add your MongoDB URI and JWT Secret.

3.  **Run Locally:**

    ```bash
    # Terminal 1 (Backend)
    cd server
    npm run server

    # Terminal 2 (Frontend)
    cd client
    npm run dev
    ```
