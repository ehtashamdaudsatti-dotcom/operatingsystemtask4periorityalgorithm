# Priority Scheduling Algorithm Simulator

## Overview

This project is a web-based simulator for the **Priority Scheduling Algorithm** used in Operating Systems. It allows users to enter process information including **Process Name**, **Burst Time**, and **Priority**. The backend processes the data using the Priority Scheduling algorithm and returns the execution order, which is displayed as a Gantt Chart on the frontend.

The project is developed using **HTML, CSS, JavaScript, Node.js, and Express.js**.

---

## Features

- User-friendly interface
- Accepts multiple processes with burst time and priority
- Implements Non-Preemptive Priority Scheduling
- Automatically sorts processes according to priority
- Displays execution order using a Gantt Chart
- REST API communication between frontend and backend
- Responsive and clean user interface

---

## Technologies Used

### Frontend

- HTML5
- CSS3
- JavaScript (ES6)

### Backend

- Node.js
- Express.js
- CORS
- Dotenv

---

## Project Structure

```
PriorityProject/
│
├── backend/
│   ├── routes/
│   │   └── scheduler.js
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   └── .env
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── .gitignore
└── README.md
```

---

## How the Algorithm Works

The Priority Scheduling algorithm executes the process with the **highest priority first**. In this project, a **smaller priority number indicates a higher priority**.

### Steps

1. The user enters Process Name, Burst Time, and Priority.
2. The frontend sends the process data to the backend.
3. The backend sorts the processes based on priority.
4. Start time and end time are calculated for each process.
5. The backend returns the Gantt Chart data.
6. The frontend displays the scheduling result.

---

## Example Input

```
P1,5,2
P2,3,1
P3,7,3
```

---

## Example Output

| Process | Priority | Start Time | End Time |
|---------|----------|-----------:|---------:|
| P2 | 1 | 0 | 3 |
| P1 | 2 | 3 | 8 |
| P3 | 3 | 8 | 15 |

---

## Installation

### Clone Repository

```bash
git clone https://github.com/ehtashamdaudsatti-dotcom/operatingsystemtask4priorityschedulingalgorithm.git
```

### Navigate to Backend Folder

```bash
cd backend
```

### Install Dependencies

```bash
npm install
```

### Start the Server

```bash
node server.js
```

The backend server will run at:

```
http://localhost:5000
```

---

## Running the Frontend

1. Open the **frontend** folder.
2. Open **index.html** using the **Live Server** extension in Visual Studio Code.
3. Enter process details.
4. Click the **Simulate** button.
5. View the generated Gantt Chart.

---

## API Endpoint

### POST

```
/api/priority
```

### Request Body

```json
{
  "processes": [
    {
      "name": "P1",
      "burst": 5,
      "priority": 2
    },
    {
      "name": "P2",
      "burst": 3,
      "priority": 1
    }
  ]
}
```

### Response

```json
[
  {
    "process": "P2",
    "priority": 1,
    "start": 0,
    "end": 3
  },
  {
    "process": "P1",
    "priority": 2,
    "start": 3,
    "end": 8
  }
]
```

---

## Future Improvements

- Arrival Time support
- Preemptive Priority Scheduling
- Waiting Time calculation
- Turnaround Time calculation
- Average Waiting Time
- Average Turnaround Time
- Interactive Gantt Chart
- Process Statistics Table

---

## Learning Objectives

This project demonstrates:

- CPU Scheduling Algorithms
- Priority Scheduling Technique
- REST API Development
- Client-Server Communication
- JavaScript Fetch API
- Node.js Backend Development
- Express.js Routing

---

## Author

**Ehtasham Daud Satti**

**GitHub:**
https://github.com/ehtashamdaudsatti-dotcom

**Email:**
ehtashamdaudsatti@gmail.com

---

## License

This project is developed for educational and learning purposes as part of an Operating Systems course.
