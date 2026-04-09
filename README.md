# 🌊 EchoStream

![Python Version](https://img.shields.io/badge/python-3.9%2B-blue)
![Flask Version](https://img.shields.io/badge/flask-3.0%2B-lightgrey)

> **EchoStream** is a full-featured microblogging platform and social network built with Python and Flask. It allows users to share posts, follow others, and discover content through a personalized feed and powerful full-text search.

[//]: # (## 📸 Project Look)

[//]: # ()
[//]: # (| Main Feed | User Profile |)

[//]: # (| :---: | :---: |)

[//]: # (| <img src="https://via.placeholder.com/400x250.png?text=Feed+Screenshot" alt="Main Feed" width="400"/> | <img src="https://via.placeholder.com/400x250.png?text=Profile+Screenshot" alt="User Profile" width="400"/> |)


## 🛠️ Technology Stack

* **Backend:** Python, Flask, Flask-WTF (Forms)
* **Database:** SQLite (Development) / SQLAlchemy ORM
* **Search Engine:** Elasticsearch
* **Frontend:** HTML5, Jinja2, Bootstrap, Flask-Moment (Time formatting)
* **Tools:** Flask-Babel (Translations), Flask-Migrate, Pytest


## ✨ Features

* **User Authentication & Security:** Secure login, registration, and session management using `Flask-Login` and hashed passwords.
* **Follower System:** Follow and unfollow other users.
* **Personalized Timeline:** The home page dynamically generates a feed of posts exclusively from the users you follow.
* **Full-Text Search:** High-performance, scalable search functionality powered by **Elasticsearch**.
* **Internationalization (i18n):** Fully configured for multi-language support (currently English and Ukrainian) using `Flask-Babel`.
* **Responsive UI:** Clean, mobile-friendly interface built with Bootstrap.
* **Database Migrations:** Seamless database updates using `Flask-Migrate` (Alembic).
* **Robust Testing:** Integrated unit tests to ensure application stability.

---

## 🚀 Installation & Local Setup (5 mins)

Follow these steps to get a local copy up and running.

### 1. Prerequisites
* [Python 3.9+](https://www.python.org/downloads/)
* [Git](https://git-scm.com/)
* [Elasticsearch](https://www.elastic.co/downloads/elasticsearch)
(Run locally or via Docker — example below uses Docker)

### 2. Clone the repository
```bash
git clone https://github.com/ftryt/EchoStream.git
cd echostream
```

### 3. Create and activate a virtual environment
Windows:
```bash
python -m venv venv
venv\Scripts\activate
```
Linux/macOS:
```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install dependencies
```bash
pip install -r requirements.txt
```

### 5. Initialize the Database
Apply the existing migrations to create your database tables:

```bash
flask db upgrade
```

### 6. Run Elasticsearch
Can be done with docker command:
```bash
docker run --name elasticsearch \
           -d --rm -p 9200:9200 \
           --memory=2GB \
           -e discovery.type=single-node \
           -e xpack.security.enabled=false \
           -t docker.elastic.co/elasticsearch/elasticsearch:8.11.1
```

Ensure your Elasticsearch service is running on localhost:9200 
(or update your .env file with the correct URL).

### 7. Start the Development Server
```bash
flask run
```
The application will now be running at http://127.0.0.1:5000/.

## 🌍 Translations (Ukrainian)

To update or compile new translations, use the following Flask-Babel commands:
```bash
# Extract new text to translate
flask translate update

# Compile translations so the app can use them
flask translate compile
```

## 🧪 Running Tests

To execute the test suite and ensure everything is working correctly:
```bash
python tests.py
```