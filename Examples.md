# Examples

This section provides practical examples of PyPositron applications, from simple utilities to more complex desktop apps.

## Basic Examples

### Hello World

The simplest PyPositron application.

**main_app.py:**
```python
import py_positron as main

main.openUI("views/index.html", None, 600, 400, "Hello World")
# App starts automatically - no need for main.start()
```

**views/index.html:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Hello World</title>
    <style>
        py { display: none; }
        body { 
            font-family: Arial, sans-serif; 
            text-align: center; 
            padding: 50px; 
        }
    </style>
</head>
<body>
    <h1>Hello from PyPositron!</h1>
    <p>This is my first desktop app.</p>
</body>
</html>
```

### Button Click Counter

A simple counter that increments when you click a button.

**views/index.html:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Counter App</title>
    <style>
        py { display: none; }
        body { 
            font-family: Arial, sans-serif; 
            text-align: center; 
            padding: 50px; 
        }
        button {
            font-size: 18px;
            padding: 10px 20px;
            margin: 10px;
        }
        #counter {
            font-size: 24px;
            font-weight: bold;
            color: #2c3e50;
        }
    </style>
</head>
<body>
    <h1>Click Counter</h1>
    <div id="counter">0</div>
    <button id="increment">+</button>
    <button id="decrement">-</button>
    <button id="reset">Reset</button>
    
    <py>
    count = 0
    counter_display = document.getElementById('counter')
    
    def update_display():
        counter_display.innerText = str(count)
    
    def increment():
        global count
        count += 1
        update_display()
    
    def decrement():
        global count
        count -= 1
        update_display()
    
    def reset():
        global count
        count = 0
        update_display()
    
    document.getElementById('increment').addEventListener('click', increment)
    document.getElementById('decrement').addEventListener('click', decrement)
    document.getElementById('reset').addEventListener('click', reset)
    </py>
</body>
</html>
```

## Intermediate Examples

### Todo List Application

A functional todo list with add, complete, and delete functionality.

**views/index.html:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Todo List</title>
    <style>
        py { display: none; }
        body { 
            font-family: Arial, sans-serif; 
            max-width: 600px; 
            margin: 0 auto; 
            padding: 20px; 
        }
        .input-container {
            display: flex;
            margin-bottom: 20px;
        }
        #todo-input {
            flex: 1;
            padding: 10px;
            font-size: 16px;
            border: 1px solid #ddd;
            border-radius: 4px 0 0 4px;
        }
        #add-btn {
            padding: 10px 20px;
            background: #3498db;
            color: white;
            border: none;
            border-radius: 0 4px 4px 0;
            cursor: pointer;
        }
        .todo-item {
            display: flex;
            align-items: center;
            padding: 10px;
            border: 1px solid #eee;
            margin-bottom: 5px;
            border-radius: 4px;
        }
        .todo-item.completed {
            opacity: 0.6;
            text-decoration: line-through;
        }
        .todo-text {
            flex: 1;
            margin: 0 10px;
        }
        .delete-btn {
            background: #e74c3c;
            color: white;
            border: none;
            padding: 5px 10px;
            border-radius: 3px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>My Todo List</h1>
    
    <div class="input-container">
        <input type="text" id="todo-input" placeholder="Enter a new todo...">
        <button id="add-btn">Add</button>
    </div>
    
    <div id="todo-list"></div>
    
    <py>
    import json
    
    todos = []
    todo_counter = 0
    
    def render_todos():
        todo_list = document.getElementById('todo-list')
        html = ""
        
        for todo in todos:
            completed_class = "completed" if todo['completed'] else ""
            checked = "checked" if todo['completed'] else ""
            
            html += f'''
            <div class="todo-item {completed_class}" data-id="{todo['id']}">
                <input type="checkbox" {checked} onchange="toggle_todo({todo['id']})">
                <span class="todo-text">{todo['text']}</span>
                <button class="delete-btn" onclick="delete_todo({todo['id']})">Delete</button>
            </div>
            '''
        
        todo_list.innerHTML = html
    
    def add_todo():
        global todo_counter
        todo_input = document.getElementById('todo-input')
        text = todo_input.value.strip()
        
        if text:
            todo_counter += 1
            todos.append({
                'id': todo_counter,
                'text': text,
                'completed': False
            })
            todo_input.value = ""
            render_todos()
    
    def toggle_todo(todo_id):
        for todo in todos:
            if todo['id'] == todo_id:
                todo['completed'] = not todo['completed']
                break
        render_todos()
    
    def delete_todo(todo_id):
        global todos
        todos = [todo for todo in todos if todo['id'] != todo_id]
        render_todos()
    
    # Event listeners
    document.getElementById('add-btn').addEventListener('click', add_todo)
    
    def handle_enter(event):
        if event.key == 'Enter':
            add_todo()
    
    document.getElementById('todo-input').addEventListener('keypress', handle_enter)
    
    # Make functions global for HTML onclick
    window.toggle_todo = toggle_todo
    window.delete_todo = delete_todo
    
    # Initial render
    render_todos()
    </py>
</body>
</html>
```

### File Explorer

A simple file browser that displays directory contents.

**main_app.py:**
```python
import py_positron as main
import os

def get_directory_contents(path):
    """Return directory contents as a list of dictionaries"""
    try:
        items = []
        for item in os.listdir(path):
            item_path = os.path.join(path, item)
            is_dir = os.path.isdir(item_path)
            items.append({
                'name': item,
                'path': item_path,
                'is_directory': is_dir,
                'size': os.path.getsize(item_path) if not is_dir else 0
            })
        return sorted(items, key=lambda x: (not x['is_directory'], x['name'].lower()))
    except PermissionError:
        return []

def get_parent_directory(path):
    """Get parent directory path"""
    return os.path.dirname(path)

main.openUI("views/index.html", [get_directory_contents, get_parent_directory], 800, 600, "File Explorer")
# App starts automatically
```

**views/index.html:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>File Explorer</title>
    <style>
        py { display: none; }
        body { 
            font-family: Arial, sans-serif; 
            margin: 0; 
            padding: 20px; 
        }
        .toolbar {
            display: flex;
            align-items: center;
            margin-bottom: 20px;
            padding: 10px;
            background: #f5f5f5;
            border-radius: 4px;
        }
        #current-path {
            flex: 1;
            margin: 0 10px;
            font-family: monospace;
        }
        button {
            padding: 8px 15px;
            background: #3498db;
            color: white;
            border: none;
            border-radius: 3px;
            cursor: pointer;
            margin: 0 2px;
        }
        button:hover {
            background: #2980b9;
        }
        .file-list {
            border: 1px solid #ddd;
            border-radius: 4px;
        }
        .file-item {
            display: flex;
            align-items: center;
            padding: 10px;
            border-bottom: 1px solid #eee;
            cursor: pointer;
        }
        .file-item:hover {
            background: #f9f9f9;
        }
        .file-item:last-child {
            border-bottom: none;
        }
        .file-icon {
            margin-right: 10px;
            font-size: 18px;
        }
        .file-name {
            flex: 1;
        }
        .file-size {
            color: #666;
            font-size: 12px;
        }
    </style>
</head>
<body>
    <div class="toolbar">
        <button id="back-btn">Back</button>
        <button id="home-btn">Home</button>
        <div id="current-path"></div>
    </div>
    
    <div class="file-list" id="file-list"></div>
    
    <py>
    import os
    
    current_path = os.path.expanduser("~")  # Start at home directory
    
    def format_size(size):
        """Format file size in human readable format"""
        for unit in ['B', 'KB', 'MB', 'GB']:
            if size < 1024.0:
                return f"{size:.1f} {unit}"
            size /= 1024.0
        return f"{size:.1f} TB"
    
    def update_display():
        # Update current path display
        document.getElementById('current-path').innerText = current_path
        
        # Get directory contents
        try:
            contents = window.pywebview.api.get_directory_contents(current_path)
            render_file_list(contents)
        except Exception as e:
            document.alert(f"Error reading directory: {e}")
    
    def render_file_list(items):
        file_list = document.getElementById('file-list')
        html = ""
        
        for item in items:
            icon = "📁" if item['is_directory'] else "📄"
            size_text = "" if item['is_directory'] else format_size(item['size'])
            
            html += f'''
            <div class="file-item" data-path="{item['path']}" data-is-dir="{item['is_directory']}">
                <span class="file-icon">{icon}</span>
                <span class="file-name">{item['name']}</span>
                <span class="file-size">{size_text}</span>
            </div>
            '''
        
        file_list.innerHTML = html
        
        # Add click listeners to file items
        for item in file_list.children:
            item.addEventListener('click', handle_file_click)
    
    def handle_file_click(event):
        global current_path
        item = event.currentTarget
        path = item.getAttribute('data-path')
        is_dir = item.getAttribute('data-is-dir') == 'True'
        
        if is_dir:
            current_path = path
            update_display()
        else:
            document.alert(f"File: {path}")
    
    def go_back():
        global current_path
        parent = window.pywebview.api.get_parent_directory(current_path)
        if parent != current_path:  # Prevent going above root
            current_path = parent
            update_display()
    
    def go_home():
        global current_path
        current_path = os.path.expanduser("~")
        update_display()
    
    # Event listeners
    document.getElementById('back-btn').addEventListener('click', go_back)
    document.getElementById('home-btn').addEventListener('click', go_home)
    
    # Initial load
    update_display()
    </py>
</body>
</html>
```

## Advanced Examples

### Weather App with API Integration

A weather application that fetches data from an external API.

**main_app.py:**
```python
import py_positron as main
import requests
import json

def get_weather(city):
    """Fetch weather data for a city"""
    try:
        # Using OpenWeatherMap API (requires API key)
        api_key = "your_api_key_here"  # Replace with your API key
        url = f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric"
        
        response = requests.get(url)
        if response.status_code == 200:
            return response.json()
        else:
            return {"error": "City not found"}
    except Exception as e:
        return {"error": str(e)}

def get_forecast(city):
    """Fetch 5-day forecast for a city"""
    try:
        api_key = "your_api_key_here"  # Replace with your API key
        url = f"http://api.openweathermap.org/data/2.5/forecast?q={city}&appid={api_key}&units=metric"
        
        response = requests.get(url)
        if response.status_code == 200:
            return response.json()
        else:
            return {"error": "City not found"}
    except Exception as e:
        return {"error": str(e)}

main.openUI("views/index.html", [get_weather, get_forecast], 900, 700, "Weather App")
# App starts automatically
```

### Database Application

A simple note-taking app with SQLite database.

**main_app.py:**
```python
import py_positron as main
import sqlite3
import datetime
import os

# Initialize database
def init_db():
    conn = sqlite3.connect('notes.db')
    cursor = conn.cursor()
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS notes (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL,
            content TEXT NOT NULL,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
            updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )
    ''')
    conn.commit()
    conn.close()

def save_note(title, content):
    """Save a new note to the database"""
    conn = sqlite3.connect('notes.db')
    cursor = conn.cursor()
    cursor.execute(
        'INSERT INTO notes (title, content) VALUES (?, ?)',
        (title, content)
    )
    conn.commit()
    conn.close()
    return True

def get_all_notes():
    """Get all notes from the database"""
    conn = sqlite3.connect('notes.db')
    cursor = conn.cursor()
    cursor.execute('SELECT * FROM notes ORDER BY updated_at DESC')
    notes = cursor.fetchall()
    conn.close()
    
    # Convert to list of dictionaries
    return [
        {
            'id': note[0],
            'title': note[1],
            'content': note[2],
            'created_at': note[3],
            'updated_at': note[4]
        }
        for note in notes
    ]

def delete_note(note_id):
    """Delete a note from the database"""
    conn = sqlite3.connect('notes.db')
    cursor = conn.cursor()
    cursor.execute('DELETE FROM notes WHERE id = ?', (note_id,))
    conn.commit()
    conn.close()
    return True

def update_note(note_id, title, content):
    """Update an existing note"""
    conn = sqlite3.connect('notes.db')
    cursor = conn.cursor()
    cursor.execute(
        'UPDATE notes SET title = ?, content = ?, updated_at = CURRENT_TIMESTAMP WHERE id = ?',
        (title, content, note_id)
    )
    conn.commit()
    conn.close()
    return True

# Initialize database on startup
init_db()

main.openUI("views/index.html", [save_note, get_all_notes, delete_note, update_note], 1000, 700, "Notes App")
# App starts automatically
```

## Tips for Building PyPositron Apps

### 1. Error Handling

Always handle errors gracefully:

```html
<py>
try:
    # Your code here
    result = some_function()
except Exception as e:
    document.alert(f"Error: {e}")
    print(f"Error details: {e}")
</py>
```

### 2. Async Operations

For long-running operations, consider threading:

```python
import threading

def long_running_task():
    # Your long task here
    pass

def start_task():
    thread = threading.Thread(target=long_running_task)
    thread.daemon = True
    thread.start()
```

### 3. State Management

For complex apps, organize your state:

```html
<py>
class AppState:
    def __init__(self):
        self.data = {}
        self.ui_state = {}
    
    def update_data(self, key, value):
        self.data[key] = value
        self.render()
    
    def render(self):
        # Update UI based on state
        pass

app_state = AppState()
</py>
```

### 4. Performance

- Cache DOM elements
- Minimize HTML updates
- Use efficient data structures

### 5. Security

- Sanitize user input
- Validate data before processing
- Be careful with innerHTML

These examples should give you a solid foundation for building your own PyPositron applications!
