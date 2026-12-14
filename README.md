#Task Management System

 Project Overview

The Task Management System is a REST API application developed using Node.js, Express.js, and MongoDB. It helps users manage their daily tasks efficiently by allowing them to create, view, update, delete, search, filter, and sort tasks.


Technologies Used

- Node.js

- Express.js

- MongoDB Atlas

- Mongoose

- Postman

- Git & GitHub

 Features

- Create new tasks

- View all tasks

- Update existing tasks

- Delete tasks

- Search tasks by title

- Filter tasks by status and priority

- Sort tasks by latest

- View task statistics

 Project Structure

text
Task-Management-System
│
├── config/
│   └── db.js
├── models/
│   └── taskModel.js
├── controllers/
├── routes/
├── middleware/
├── .env
├── .env.example
├── .gitignore
├── server.js
├── package.json
└── README.md
```

 Installation and Setup

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

2. Navigate to the project folder:

```bash
cd Task-Management-System
```

3. Install dependencies:

```bash
npm install
```

4. Create a `.env` file:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

5. Start the server:

```bash
node server.js
```

API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/tasks` | Create a task |
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/:id` | Get task by ID |
| PATCH | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |
| GET | `/api/tasks/stats` | Get task statistics |

 Filtering and Searching

Examples:

- `/api/tasks?status=Pending`
- `/api/tasks?priority=High`
- `/api/tasks?search=assignment`
- `/api/tasks?sort=latest`

 API Testing

All API endpoints can be tested using Postman.

Learning Outcomes

- Understanding REST API development

- Working with Express.js

- Connecting MongoDB Atlas

- Performing CRUD operations

- Implementing search, filtering, and sorting

- Testing APIs using Postman

 Author

Pallavi Thiruveedhi



