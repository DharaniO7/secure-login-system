# Secure Login System

A secure login web application built using Flask and SQLite.

## Features

- User Registration
- User Login
- Password Hashing using bcrypt
- SQL Injection Protection
- Session Management
- Logout Feature

## Technologies Used

- Python
- Flask
- SQLite
- Flask-Bcrypt
- HTML

## Project Structure

```bash
secure-login-system/
│
├── app.py
├── requirements.txt
├── users.db
│
├── templates/
│   ├── register.html
│   ├── login.html
│   └── dashboard.html
│
└── README.md
```

## Installation

Install required libraries:

```bash
pip install -r requirements.txt
```

## Run the Project

```bash
python app.py
```

Then open:

```text
http://127.0.0.1:5000
```

## Security Features

### Password Hashing
Passwords are securely stored using bcrypt hashing.

### SQL Injection Protection
Parameterized SQL queries are used to prevent SQL Injection attacks.

### Session Management
Flask sessions are used for secure login management.

## Future Improvements

- Two-Factor Authentication (2FA)
- Email Verification
- Password Reset
- Better UI Design
- Bootstrap Styling

