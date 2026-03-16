# ⚡ Synergy RK | Full-Stack Booking System

A streamlined, automated booking platform designed for efficiency. This project features a live-tracking dashboard and a robust Python backend to handle scheduling and database management.

## 🌐 Live Deployment
* **Main Website:** [https://synergyrk.vercel.app](https://synergyrk.vercel.app)
* **Backend API Status:** [https://synergyrk.onrender.com/api/stats](https://synergyrk.onrender.com/api/stats)

## ✨ Key Features
- **Real-time Status:** A dynamic status indicator showing if the booking engine is online.
- **Automated Scheduling:** Handles client bookings via a clean, responsive UI.
- **RESTful API:** A Flask-based backend managing data flow and database persistence.
- **Zero-Friction UI:** Built with modern CSS and vanilla JavaScript for speed.

## 🛠️ Technical Architecture
- **Frontend:** HTML5, CSS3, JavaScript (Hosted on **Vercel**)
- **Backend:** Python 3.x, Flask, Flask-CORS (Hosted on **Render**)
- **Database:** SQLite (Local persistent storage)
- **Deployment:** GitHub-integrated CI/CD pipeline

## 📁 Repository Structure
```text
├── app.py              # Flask Backend Server
├── index.html          # Frontend User Interface
├── requirements.txt    # Python dependencies
├── reset_db.py         # Database initialization utility
├── check_db.py         # Database diagnostic tool
└── logo.png            # Brand assets
