# codeprep-challenge-1758685939327-sampson-full-stack

# Coding Challenge

## Problem Description
Bryce, for this Full Stack position, you will be tasked with building a simple web application that allows users to manage a list of tasks. This challenge is designed for a junior level developer, and it will test your skills in both front-end and back-end development.

## Requirements
1. Create a RESTful API using Python (Flask) that allows the following operations on tasks:
   - Create a new task
   - Retrieve a list of tasks
   - Update a task by ID
   - Delete a task by ID

2. Build a front-end application using React that:
   - Displays the list of tasks
   - Allows users to add a new task
   - Allows users to update and delete existing tasks

3. Ensure the front-end and back-end communicate effectively.

## Technical Specifications  
- Back-end: Python with Flask
- Front-end: React
- Use JSON for data interchange.
- Ensure your application is responsive and user-friendly.

## Starter Files

### File 1: app.py
```python
from flask import Flask, jsonify, request

app = Flask(__name__)

tasks = []

@app.route('/tasks', methods=['GET'])
def get_tasks():
    return jsonify(tasks)

@app.route('/tasks', methods=['POST'])
def add_task():
    task = request.json
    tasks.append(task)
    return jsonify(task), 201

@app.route('/tasks/<int:task_id>', methods=['PUT'])
def update_task(task_id):
    task = next((t for t in tasks if t['id'] == task_id), None)
    if task is None:
        return jsonify({'error': 'Task not found'}), 404
    task.update(request.json)
    return jsonify(task)

@app.route('/tasks/<int:task_id>', methods=['DELETE'])
def delete_task(task_id):
    global tasks
    tasks = [t for t in tasks if t['id'] != task_id]
    return '', 204

if __name__ == '__main__':
    app.run(debug=True)
```

### File 2: App.js  
```javascript
import React, { useState, useEffect } from 'react';

function App() {
    const [tasks, setTasks] = useState([]);
    const [task, setTask] = useState({ id: '', name: '' });

    useEffect(() => {
        fetch('/tasks')
            .then(response => response.json())
            .then(data => setTasks(data));
    }, []);

    const handleAddTask = () => {
        fetch('/tasks', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(task),
        }).then(() => {
            setTasks([...tasks, task]);
            setTask({ id: '', name: '' });
        });
    };

    const handleDeleteTask = (id) => {
        fetch(`/tasks/${id}`, { method: 'DELETE' })
            .then(() => setTasks(tasks.filter(t => t.id !== id)));
    };

    return (
        <div>
            <h1>Task Manager</h1>
            <input
                type="text"
                value={task.name}
                onChange={e => setTask({ ...task, name: e.target.value })}
            />
            <button onClick={handleAddTask}>Add Task</button>
            <ul>
                {tasks.map(t => (
                    <li key={t.id}>
                        {t.name} <button onClick={() => handleDeleteTask(t.id)}>Delete</button>
                    </li>
                ))}
            </ul>
        </div>
    );
}

export default App;
```

### File 3: package.json (if applicable)
```json
{
  "name": "task-manager",
  "version": "1.0.0",
  "main": "index.js",
  "dependencies": {
    "react": "^17.0.2",
    "react-dom": "^17.0.2",
    "react-scripts": "4.0.3"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "eslintConfig": {
    "extends": [
      "react-app",
      "react-app/jest"
    ]
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  }
}
```

## Sample Data (if applicable)
```json
[
    { "id": 1, "name": "Task 1" },
    { "id": 2, "name": "Task 2" }
]
```

## Evaluation Criteria
1. Code functionality and correctness
2. Code structure and organization
3. Quality of the API and front-end interaction
4. User experience and UI design

## Submission Instructions
Please submit your completed project as a ZIP file containing all the source code. Make sure to include instructions on how to run your application. The project should be runnable without any additional configuration.