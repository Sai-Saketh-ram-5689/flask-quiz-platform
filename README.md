# 🧠 Quiz App  

A full-featured **Flask-based Quiz Application** built for both teachers and students.  
It allows teachers to create quizzes and manage questions, while students can take quizzes with a timer, view scores, and check leaderboards.

---

## ✨ Features
- 👨‍🏫 **Teacher Mode**
  - Create quizzes with duration.
  - Add, edit, and manage questions.
  - View leaderboard for student scores.
- 🧑‍🎓 **Student Mode**
  - Register, log in, and take quizzes.
  - One-attempt per quiz (tracked in the database).
  - View leaderboard after submission.
- 🧩 **Core Highlights**
  - Responsive UI with **Bootstrap + minimal CSS**.
  - jQuery-based **form validation** & timers.
  - Lightweight **SQLite** database using Flask-SQLAlchemy.
  - Clean structure: `/templates` for HTML, `/static` for CSS/JS.

---

## 🖼️ Screenshots

### 🏠 Homepage
![Homepage](screenshots/homepage.png)

### 🧾 Register Page
![Register](screenshots/register.png)

### 🔐 Login Page
![Login](screenshots/login.png)

### 🧮 Dashboard (Student View)
![Dashboard](screenshots/dashboard_student.png)

### 🧑‍🏫 Dashboard (Teacher View)
![Dashboard Teacher](screenshots/dashboard_teacher.png)

### 🕒 Quiz Page (With Timer)
![Quiz Page](screenshots/quiz_page.png)

### 🏆 Leaderboard
![Leaderboard](screenshots/leaderboard.png)

---

## ⚙️ Prerequisites
- **Python 3.8+**
- Works on **Windows / Linux / macOS**

---

## 🧩 Installation

Clone the repository:
```bash
git clone https://github.com/Sai-Saketh-ram-5689/flask-quiz-platform.git
cd flask-quiz-platform
```

Create a virtual environment and install the dependencies:
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Configure it. Copy `.env.example` to `.env` and set `SECRET_KEY` (generate one with
`python -c "import secrets; print(secrets.token_hex(32))"`). Without it, the app uses a random key on each
start, so everyone is logged out when it restarts. `DATABASE_URL` defaults to a local SQLite file, and
`FLASK_DEBUG=1` turns on the debugger for local development only.

Run it:
```bash
python app.py
```

The app creates its tables on first start and serves on http://127.0.0.1:5000. For production, use
`gunicorn app:app` with `SECRET_KEY` set.
