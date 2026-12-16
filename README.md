[![Python 3.8](https://github.com/SethSekyere/Flask/actions/workflows/main.yml/badge.svg)](https://github.com/SethSekyere/Flask/actions/workflows/main.yml)

# Flask


# Flask API – Python Web Application

## Overview

This project demonstrates how to build a lightweight web application and API using **Flask**, a Python web framework.

The application generates a random fruit and demonstrates how Flask handles HTTP requests, executes Python functions, and returns dynamic content through web routes.

## Technologies Used

- Python
- Flask
- REST API fundamentals
- HTML
- Jinja2 templating

## Project Structure

```text
flask-api/
│
├── app.py
├── templates/
│   └── index.html
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone <https://github.com/SethSekyere/Flask/tree/main>
cd flask-api
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Mac/Linux**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

Open your browser

NB:Never enable Flask debug mode in a production deployment. Its interactive debugger can expose serious security risks.



