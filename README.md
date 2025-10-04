# 🎮 Dodge The Blocks — Python Web Game

Welcome to **Dodge The Blocks**, a simple but fun **browser game** built with **Python (Flask)**, **HTML5 Canvas**, and **Docker**.  
Move your green square with arrow keys and **dodge the falling red blocks** as long as you can! 🚀  

![Game Preview](https://i.imgur.com/9uMvvsk.gif)

---

## 🧠 Features

- 🟢 Built with **Flask** (Python backend)
- 🟥 Dynamic **JavaScript Canvas** game
- 🐳 Runs completely inside **Docker**
- ⚙️ One command deployment with **Docker Compose**
- 🌐 Play from any device in your browser

---

## 🧩 Project Structure

python_game/
│
├── app.py # Flask app (Python backend)
├── requirements.txt # Python dependencies
├── Dockerfile # Docker build instructions
├── docker-compose.yml # Docker Compose setup
└── templates/
└── index.html # Game frontend (HTML + JS)

---

## ⚙️ Setup & Run

### 🐍 1. Clone the repo
```bash
git clone git@gitlab.com:bakhtiyar-ismayil/compose-project.git

cd python_game

sudo docker-compose up -d --build

http://<your-server-ip>:5000
```
