# ⚡ TaskFlow — Flask CRUD App with CI/CD on AWS EC2

A simple Task Management web application built with Python Flask, deployed on AWS EC2, with a GitHub Actions CI/CD pipeline.

---

## 🛠️ Tech Stack

| Layer      | Tool                  |
|------------|-----------------------|
| Backend    | Python + Flask        |
| Database   | SQLite + SQLAlchemy   |
| Frontend   | HTML + CSS            |
| Server     | AWS EC2 (Ubuntu, t2.micro) |
| CI/CD      | GitHub Actions        |

---

## ✨ Features

- Add new tasks
- Mark tasks as complete / incomplete
- Delete tasks
- Persistent storage with SQLite
- Deployed on AWS EC2 (free tier)

---

## 📁 Project Structure
```
taskflow/
├── app.py                        # Flask app with CRUD routes
├── requirements.txt              # Python dependencies
├── templates/
│   └── index.html                # Frontend UI
└── .github/
    └── workflows/
        └── deploy.yml            # GitHub Actions CI/CD pipeline
```

---

## 🚀 Run Locally
```bash
git clone https://github.com/anujapawar09/taskflow.git
cd taskflow
pip install -r requirements.txt
python app.py
```
Visit `http://localhost:5000`

---

## ☁️ AWS Deployment

- Launched **EC2 t2.micro** instance (Ubuntu 22.04, free tier)
- Configured **Security Groups** (port 22 for SSH, port 5000 for HTTP)
- SSH'd into instance, installed dependencies, and ran the Flask app
- App accessible at `http://<ec2-public-ip>:5000`

---

## 🔄 CI/CD Pipeline (GitHub Actions)

On every push to `main` branch:
1. GitHub Actions triggers the workflow
2. Connects to EC2 via SSH
3. Pulls latest code
4. Restarts the application automatically

> Pipeline defined in `.github/workflows/deploy.yml`

---

## 📌 Author

**Anuja Pawar**  
[LinkedIn](https://linkedin.com/in/anujapawar9) | [GitHub](https://github.com/anujapawar09)
```

---

Once you save this, your full file structure before pushing will be:
```
taskflow/
├── app.py
├── requirements.txt
├── README.md                  ← new
├── .gitignore
└── templates/
    └── index.html
