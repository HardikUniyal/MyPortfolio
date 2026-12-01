# 🚀 MyPortfolio — Personal Developer Portfolio

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)

A full-stack personal developer portfolio built with **Python**, **Flask**, and **SQLite** to showcase full-stack and application security projects while handling recruiter inquiries with instant notifications.

🌐 **Live Demo:** [hardikuniyal-portfolio.onrender.com](https://hardikuniyal-portfolio.onrender.com)

---

## ✨ Key Features

- **Project & Skill Showcase:** Clean, responsive interface highlighting full-stack web apps and cybersecurity projects.
- **Database-Backed Contact Form:** Stores incoming inquiries in SQLite via SQLAlchemy ORM with a **60-second cooldown** to prevent spam and duplicate submissions.
- **Real-Time Telegram Alerts:** Integrates with the **Telegram Bot API** to send instant message notifications whenever a visitor submits the contact form.
- **Protected Admin Dashboard:** Session-authenticated admin routes (`/login` & `/admin`) for securely viewing and managing submitted leads.

---

## 🛠️ Tech Stack

| Layer                      | Technologies                            |
| :------------------------- | :-------------------------------------- |
| **Backend**                | Python, Flask, SQLAlchemy ORM, Gunicorn |
| **Database**               | SQLite                                  |
| **Frontend**               | HTML5, CSS3, JavaScript                 |
| **Integrations & Hosting** | Telegram Bot API, Render                |

---

## ⚙️ Local Setup

1. **Clone the repository:**

   ```bash
   git clone [https://github.com/HardikUniyal/MyPortfolio.git](https://github.com/HardikUniyal/MyPortfolio.git)
   cd MyPortfolio
   ```

2. **Create and activate a virtual environment:**

   ```bash
   python -m venv venv
   # Windows:
   .\venv\Scripts\activate
   # macOS / Linux:
   source venv/bin/activate
   ```

3. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   Create a `.env` file in the root directory and add your keys:

   ```env
   SECRET_KEY=your_flask_secret_key
   ADMIN_USERNAME=your_admin_username
   ADMIN_PASSWORD=your_admin_password
   TELEGRAM_BOT_TOKEN=your_telegram_bot_token
   TELEGRAM_CHAT_ID=your_telegram_chat_id
   ```

5. **Run the application:**
   ```bash
   python app.py
   ```
   Open `http://127.0.0.1:5000` in your browser.
