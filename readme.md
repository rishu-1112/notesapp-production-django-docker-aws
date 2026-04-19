![Docker](https://img.shields.io/badge/Docker-Containerized-blue?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2-orange?logo=amazon-aws&logoColor=white)
![Django](https://img.shields.io/badge/Django-Backend-green?logo=django&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue?logo=mysql&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Reverse%20Proxy-green?logo=nginx&logoColor=white)
![Gunicorn](https://img.shields.io/badge/Gunicorn-WSGI-lightgrey)
![Status](https://img.shields.io/badge/Status-Production--Ready-success)

# 📝 Django Notes App (Production Deployment with Docker + AWS)

A full-stack **Django Notes Application** containerized using **Docker**, deployed on **AWS EC2**, and configured with **MySQL, Gunicorn, and Nginx**.

This project demonstrates **real-world DevOps practices**, including multi-container architecture, service orchestration, and production-ready deployment.

---

## 📸 Screenshots

### 🖥️ Application UI

![notes-app](screenshots/notes-app-first-view.png)

![notes-making](screenshots/writing-note.png)

![notes-added](screenshots/note-added.png)

### ⚙️ SSH SHELL

![my-cmd](screenshots/login-to-ec2.png)

### ☁️ AWS Deployment

![EC2-running](screenshots/running-ec2.png)

---

## 🏗️ Architecture

```
Client (Browser)
       ↓
   Nginx (Reverse Proxy)
       ↓
 Gunicorn (WSGI Server)
       ↓
   Django App
       ↓
   MySQL Database
```

---

## 🧰 Tech Stack

* **Backend:** Django, Gunicorn
* **Database:** MySQL (utf8mb4 configured)
* **Web Server:** Nginx
* **Containerization:** Docker, Docker Compose
* **Cloud:** AWS EC2 (Amazon Linux 2023)
* **Database Driver:** PyMySQL
* **Security:** Modern MySQL auth + cryptography

---

## ⚙️ Key Features

✔ Multi-container Docker setup
✔ Automatic DB readiness handling
✔ Gunicorn production server
✔ Nginx reverse proxy
✔ Emoji support (utf8mb4 fix)
✔ Health checks for services
✔ Production-ready deployment

---

## 🐳 Docker Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/LondheShubham153/django-notes-app.git
cd django-notes-app
```

---

### 2️⃣ Create `.env`

```env
DB_NAME=test_db
DB_USER=root
DB_PASSWORD=root
DB_HOST=db
DB_PORT=3306
```

---

### 3️⃣ Run Containers

```bash
docker-compose up --build
```

---

## 🛠️ Custom Changes & Fixes (Important)

### 🔹 1. Added `entrypoint.sh`

Handles DB readiness before starting Django:

```bash
#!/bin/sh

echo "Waiting for DB..."

while ! python -c "import socket; s=socket.socket(); s.connect(('db',3306))" 2>/dev/null; do
  sleep 1
done

echo "DB ready!"

python manage.py migrate --noinput

exec gunicorn notesapp.wsgi:application --bind 0.0.0.0:8000
```

---

### 🔹 2. Switched to PyMySQL

```python
# notesapp/__init__.py
import pymysql
pymysql.install_as_MySQLdb()
```

---

### 🔹 3. Fixed MySQL Emoji Issue

Configured:

```yaml
command: --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci
```

---

### 🔹 4. Updated Django DB Settings

```python
'OPTIONS': {
    'charset': 'utf8mb4',
}
```

---

### 🔹 5. Added Required Packages

```txt
PyMySQL
cryptography
```

---

## ☁️ AWS Deployment Steps

1. Launch EC2 (Amazon Linux 2023)
2. Install Docker & Docker Compose
3. Clone repository
4. Open ports:

   * 80 (HTTP)
   * 8000 (App testing)
5. Run:

```bash
docker-compose up -d
```

---

## 🧪 Debugging Journey (Real Issues Solved)

| Issue                     | Solution                    |
| ------------------------- | --------------------------- |
| `entrypoint.sh not found` | Fixed build context         |
| `nc not found`            | Used Python socket check    |
| `mysql-devel not found`   | Replaced with mariadb-devel |
| `pip upgrade error`       | Used virtual environment    |
| `MySQLdb error`           | Switched to PyMySQL         |
| `cryptography required`   | Added dependency            |
| `emoji not saving`        | Enabled utf8mb4             |

---

## 📁 Project Structure

```
django-notes-app/
│
├── nginx/
│   └── default.conf
├── notesapp/
├── api/
├── Dockerfile
├── docker-compose.yml
├── entrypoint.sh
├── requirements.txt
└── manage.py
```

---

## 📌 Future Improvements

* 🔐 HTTPS with SSL (Certbot)
* 🚀 CI/CD Pipeline (GitHub Actions)
* 📊 Monitoring (Prometheus + Grafana)
* 🔁 Auto-scaling with Kubernetes

---

## 👩‍💻 Author

**Risu Kumari**
B.Tech CSE | Full Stack Developer | DevOps Enthusiast

GitHub: https://github.com/rishu-1112

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and share it!

---
