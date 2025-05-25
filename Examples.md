# Examples

This section provides practical examples of PyPositron applications, from simple utilities to more complex desktop apps.

## Basic Examples

### Hello World

The simplest PyPositron application.

**main_app.py:**
```python
import py_positron as main

main.openUI("views/index.html", None, 600, 400, "Hello World")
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

### Real-Time Data Monitor with Background Processing

A system monitor app that runs background tasks while the UI remains responsive.

**main_app.py:**
```python
import py_positron as main
import threading
import time
import psutil
import queue
import json
from datetime import datetime

# Global queue for thread-safe communication
data_queue = queue.Queue()
stop_event = threading.Event()

def get_system_stats():
    """Get current system statistics"""
    try:
        stats = {
            'timestamp': datetime.now().strftime('%H:%M:%S'),
            'cpu_percent': psutil.cpu_percent(interval=1),
            'memory_percent': psutil.virtual_memory().percent,
            'disk_percent': psutil.disk_usage('/').percent,
            'processes': len(psutil.pids()),
            'network_sent': psutil.net_io_counters().bytes_sent,
            'network_recv': psutil.net_io_counters().bytes_recv
        }
        return stats
    except Exception as e:
        return {'error': str(e)}

def start_monitoring():
    """Start background monitoring thread"""
    if not hasattr(start_monitoring, 'started'):
        start_monitoring.started = True
        monitor_thread = threading.Thread(target=background_monitor, daemon=True)
        monitor_thread.start()
        return "Monitoring started"
    return "Already monitoring"

def stop_monitoring():
    """Stop background monitoring"""
    stop_event.set()
    start_monitoring.started = False
    return "Monitoring stopped"

def get_latest_data():
    """Get the latest data from the queue"""
    try:
        # Get all available data (most recent)
        latest = None
        while not data_queue.empty():
            latest = data_queue.get_nowait()
        return latest
    except queue.Empty:
        return None

def background_monitor():
    """Background thread that continuously collects system data"""
    print("Background monitoring started...")
    
    while not stop_event.is_set():
        try:
            # Collect system stats
            stats = get_system_stats()
            
            # Add to queue (keep only latest 10 items)
            if data_queue.qsize() > 10:
                try:
                    data_queue.get_nowait()  # Remove oldest
                except queue.Empty:
                    pass
            
            data_queue.put(stats)
            
            # Simulate other background work
            time.sleep(2)  # Update every 2 seconds
            
        except Exception as e:
            print(f"Error in background monitor: {e}")
            time.sleep(5)  # Wait longer on error
    
    print("Background monitoring stopped.")

def run_heavy_computation():
    """Simulate a heavy computation in the background"""
    def compute():
        print("Starting heavy computation...")
        result = 0
        for i in range(10000000):  # Simulate heavy work
            result += i ** 2
            if i % 1000000 == 0:
                print(f"Progress: {i/10000000*100:.1f}%")
        print(f"Heavy computation completed. Result: {result}")
        return result
    
    # Run in background thread
    thread = threading.Thread(target=compute, daemon=True)
    thread.start()
    return "Heavy computation started in background"

# Expose functions to the UI
functions = [
    get_system_stats, 
    start_monitoring, 
    stop_monitoring, 
    get_latest_data,
    run_heavy_computation
]

# Start with autostart=False for manual control
window = main.openUI("views/index.html", functions, 1000, 800, "System Monitor", autostart=False)

# Start background monitoring immediately
start_monitoring()

# Now start the UI
main.start()

# Cleanup when app closes
stop_monitoring()
```

**views/index.html:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>System Monitor</title>
    <style>
        py { display: none; }
        body { 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
            margin: 0; 
            padding: 20px; 
            background: #f5f5f5;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        .header {
            text-align: center;
            margin-bottom: 30px;
            color: #2c3e50;
        }
        .controls {
            text-align: center;
            margin-bottom: 30px;
        }
        button {
            padding: 10px 20px;
            margin: 0 10px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
        }
        .start-btn { background: #27ae60; color: white; }
        .stop-btn { background: #e74c3c; color: white; }
        .compute-btn { background: #f39c12; color: white; }
        .manual-btn { background: #3498db; color: white; }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        .stat-card {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            text-align: center;
        }
        .stat-title {
            font-size: 14px;
            color: #7f8c8d;
            margin-bottom: 10px;
        }
        .stat-value {
            font-size: 24px;
            font-weight: bold;
            color: #2c3e50;
        }
        .progress-bar {
            width: 100%;
            height: 10px;
            background: #ecf0f1;
            border-radius: 5px;
            margin-top: 10px;
            overflow: hidden;
        }
        .progress-fill {
            height: 100%;
            background: #3498db;
            transition: width 0.3s ease;
        }
        .log {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            max-height: 300px;
            overflow-y: auto;
        }
        .log-entry {
            padding: 5px 0;
            border-bottom: 1px solid #ecf0f1;
            font-family: monospace;
            font-size: 12px;
        }
        .status {
            text-align: center;
            margin: 10px 0;
            padding: 10px;
            border-radius: 5px;
        }
        .status.running {
            background: #d5f4e6;
            color: #27ae60;
        }
        .status.stopped {
            background: #fadbd8;
            color: #e74c3c;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🖥️ Real-Time System Monitor</h1>
            <p>Demonstrates multithreading with background data collection</p>
        </div>
        
        <div class="controls">
            <button class="start-btn" onclick="start_monitoring()">Start Monitoring</button>
            <button class="stop-btn" onclick="stop_monitoring()">Stop Monitoring</button>
            <button class="compute-btn" onclick="run_computation()">Heavy Computation</button>
            <button class="manual-btn" onclick="manual_update()">Manual Update</button>
        </div>
        
        <div id="status" class="status running">🟢 Monitoring Active</div>
        
        <div class="stats-grid" id="stats-grid">
            <div class="stat-card">
                <div class="stat-title">CPU Usage</div>
                <div class="stat-value" id="cpu-value">--%</div>
                <div class="progress-bar">
                    <div class="progress-fill" id="cpu-progress" style="width: 0%"></div>
                </div>
            </div>
            
            <div class="stat-card">
                <div class="stat-title">Memory Usage</div>
                <div class="stat-value" id="memory-value">--%</div>
                <div class="progress-bar">
                    <div class="progress-fill" id="memory-progress" style="width: 0%"></div>
                </div>
            </div>
            
            <div class="stat-card">
                <div class="stat-title">Disk Usage</div>
                <div class="stat-value" id="disk-value">--%</div>
                <div class="progress-bar">
                    <div class="progress-fill" id="disk-progress" style="width: 0%"></div>
                </div>
            </div>
            
            <div class="stat-card">
                <div class="stat-title">Active Processes</div>
                <div class="stat-value" id="processes-value">--</div>
            </div>
        </div>
        
        <div class="log">
            <h3>Activity Log</h3>
            <div id="log-entries"></div>
        </div>
    </div>

    <py>
    import json
    from datetime import datetime
    
    # Auto-update interval (in milliseconds)
    update_interval = 2000
    is_monitoring = True
    log_entries = []
    
    def add_log_entry(message, type="info"):
        timestamp = datetime.now().strftime('%H:%M:%S')
        log_entries.append(f"[{timestamp}] {message}")
        
        # Keep only last 20 entries
        if len(log_entries) > 20:
            log_entries.pop(0)
        
        # Update log display
        log_container = document.getElementById('log-entries')
        html = ""
        for entry in reversed(log_entries):  # Show newest first
            html += f'<div class="log-entry">{entry}</div>'
        log_container.innerHTML = html
    
    def update_stat_card(stat_name, value, is_percentage=False):
        """Update a stat card with new value"""
        value_elem = document.getElementById(f'{stat_name}-value')
        progress_elem = document.getElementById(f'{stat_name}-progress')
        
        if is_percentage:
            value_elem.innerText = f"{value:.1f}%"
            if progress_elem:
                progress_elem.style.width = f"{value}%"
                # Color coding for progress bars
                if value > 80:
                    progress_elem.style.background = "#e74c3c"
                elif value > 60:
                    progress_elem.style.background = "#f39c12"
                else:
                    progress_elem.style.background = "#27ae60"
        else:
            value_elem.innerText = str(value)
    
    def update_display():
        """Fetch and display latest system data"""
        try:
            # Get latest data from background thread
            data = window.pywebview.api.get_latest_data()
            
            if data and 'error' not in data:
                # Update stat cards
                update_stat_card('cpu', data['cpu_percent'], True)
                update_stat_card('memory', data['memory_percent'], True)
                update_stat_card('disk', data['disk_percent'], True)
                update_stat_card('processes', data['processes'], False)
                
                # Add log entry for successful update
                add_log_entry(f"Updated: CPU {data['cpu_percent']:.1f}%, Memory {data['memory_percent']:.1f}%")
            
        except Exception as e:
            add_log_entry(f"Error updating display: {e}", "error")
    
    def start_monitoring():
        """Start the monitoring system"""
        global is_monitoring
        try:
            result = window.pywebview.api.start_monitoring()
            is_monitoring = True
            
            status_elem = document.getElementById('status')
            status_elem.className = "status running"
            status_elem.innerText = "🟢 Monitoring Active"
            
            add_log_entry("Monitoring started")
            
        except Exception as e:
            add_log_entry(f"Error starting monitoring: {e}", "error")
    
    def stop_monitoring():
        """Stop the monitoring system"""
        global is_monitoring
        try:
            result = window.pywebview.api.stop_monitoring()
            is_monitoring = False
            
            status_elem = document.getElementById('status')
            status_elem.className = "status stopped"
            status_elem.innerText = "🔴 Monitoring Stopped"
            
            add_log_entry("Monitoring stopped")
            
        except Exception as e:
            add_log_entry(f"Error stopping monitoring: {e}", "error")
    
    def run_computation():
        """Start heavy computation in background"""
        try:
            result = window.pywebview.api.run_heavy_computation()
            add_log_entry("Started heavy computation in background")
        except Exception as e:
            add_log_entry(f"Error starting computation: {e}", "error")
    
    def manual_update():
        """Manually trigger a stats update"""
        try:
            stats = window.pywebview.api.get_system_stats()
            if 'error' not in stats:
                update_stat_card('cpu', stats['cpu_percent'], True)
                update_stat_card('memory', stats['memory_percent'], True)
                update_stat_card('disk', stats['disk_percent'], True)
                update_stat_card('processes', stats['processes'], False)
                add_log_entry("Manual update completed")
            else:
                add_log_entry(f"Error in manual update: {stats['error']}", "error")
        except Exception as e:
            add_log_entry(f"Error in manual update: {e}", "error")
    
    # Auto-update loop
    def auto_update():
        if is_monitoring:
            update_display()
        
        # Schedule next update
        setTimeout(auto_update, update_interval)
    
    # Make functions global for HTML onclick
    window.start_monitoring = start_monitoring
    window.stop_monitoring = stop_monitoring
    window.run_computation = run_computation
    window.manual_update = manual_update
    
    # Start auto-updating
    add_log_entry("System monitor initialized")
    setTimeout(auto_update, 1000)  # Start after 1 second
    </py>
</body>
</html>
```

**Key Features of this Multithreading Example:**

1. **Background Data Collection**: Continuously monitors system stats in a separate thread
2. **Thread-Safe Communication**: Uses `queue.Queue()` for safe data exchange between threads
3. **Non-Blocking UI**: Heavy operations run in background without freezing the interface
4. **Real-Time Updates**: UI automatically refreshes with latest data every 2 seconds
5. **Manual Control**: Users can start/stop monitoring and trigger manual updates
6. **Resource Management**: Proper cleanup with thread stopping mechanisms

**Requirements:**
```bash
pip install psutil
```

This example demonstrates how to:
- Run background tasks while keeping the UI responsive
- Use thread-safe communication patterns
- Handle real-time data updates
- Manage thread lifecycle properly
- Perform heavy computations without blocking the UI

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
