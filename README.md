# Flask Todo API

This is a simple Flask-based API for managing a list of todos.

## Endpoints

### GET /todos
- **Description**: Retrieve the list of todos.
- **Response**: JSON array of todos.

### POST /todos
- **Description**: Add a new todo to the list.
- **Request Body**: JSON object with a `todo` field.
- **Response**: Confirmation message.

### DELETE /todos/<todo_id>
- **Description**: Delete a todo by its index.
- **Response**: Confirmation message and the deleted todo.

## Requirements

- Python 3.9
- Flask==2.3.2

## Running Locally

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run the application:
   ```bash
   python app.py
   ```

## Docker

### Build the Docker Image
```bash
docker build -t flask-todo-api .
```

### Run the Docker Container
```bash
docker run -p 5000:5000 flask-todo-api
```