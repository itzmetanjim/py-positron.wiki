# Getting Started

This guide helps you install PyPositron, scaffold a new project, and run your first app.

## Prerequisites

- Python 3.9 or later  
- `pip` (Python package installer)  
- (Optional) Git for cloning the repository  

## Installation

```bash
pip install py-positron
```

Verify installation:

```bash
positron --version
```

## Create a New Project

```bash
positron create
```

Options:

- `-d, --directory` : target folder (default: current)  
- `-n, --name` : project name (default: `demo_project`)  
- `--no-venv` : skip virtual environment creation  

Enter the new directory:

```bash
cd demo_project
```

## Virtual Environment

Create or activate the built-in venv:

```bash
positron venv
```

## Install Dependencies

Inside your project:

```bash
positron install requests
# or
positron pip flask sqlalchemy
```

## Run Your App

```bash
positron start
```

Your default browser window or native window will open with the example UI.

---

Next:  
- [Quick Start](Quick-Start.md)  
- [Building Your First App](Building-Your-First-App.md)  