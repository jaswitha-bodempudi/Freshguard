# 🌿 FreshGuard
### AI-Based Food Expiry & Waste Management System

FreshGuard is an independently developed AI-powered web application designed to help users manage food inventory, track expiry dates, estimate food freshness, and reduce unnecessary food waste.

## 🌐 Live Demo

[Launch FreshGuard](https://freshguard-1-05on.onrender.com)

## 🎯 Project Objectives

- Reduce unnecessary household food waste.
- Improve food inventory management.
- Track food expiry dates and receive expiry warnings.
- Encourage sustainable food consumption.
- Simplify food identification using artificial intelligence.

## ✨ Key Features

### 🤖 AI Food Recognition
Identifies food items from uploaded images using the Google Gemini API.

### 🍎 Food Freshness Prediction
Uses a ResNet50-based deep learning model to estimate visual food freshness.

### 📷 Expiry Date Scanner
Extracts expiry dates from food packaging using Tesseract OCR.

### 📦 Smart Food Inventory
Organizes food items into expiry-based categories:
- Fresh
- Use Soon
- Expiring Soon
- Expired

### 📊 Food Waste Analytics
Provides insights into food consumption, wastage, spending, and inventory value.

### 🍳 Recipe Recommendations
Suggests recipes based on available food ingredients.

### 🛒 Smart Shopping List
Helps users organize and plan food purchases.

### 🔐 User Authentication
Supports user registration, login, and personalized food management.

### 📜 Food History
Tracks food consumption and wastage history.

## 🛠️ Technology Stack

| Category | Technologies |
|----------|-------------|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| Database | SQLite |
| Food Recognition | Google Gemini API |
| Deep Learning | PyTorch, Torchvision, ResNet50 |
| OCR | Tesseract OCR |
| Authentication | Flask-Login |
| Deployment | Docker, Gunicorn, Render |
| Version Control | Git, GitHub |

## ⚙️ Application Workflow

1. Register or log in to the application.
2. Add food items manually or identify them using AI.
3. Scan expiry dates using OCR.
4. Track food inventory and expiry status.
5. Explore recipe recommendations.
6. Monitor food consumption and waste analytics.
7. Plan purchases using the smart shopping list.

## 🚀 Local Installation

Clone the repository:

```bash
git clone https://github.com/jaswitha-bodempudi/Freshguard.git
cd Freshguard
```

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

Install Tesseract OCR on your operating system.

Obtain a Gemini API key from Google AI Studio:

https://aistudio.google.com/apikey

Configure GEMINI_API_KEY as an environment variable.

Run the application:

```bash
python main.py
```

Open the local application:

http://127.0.0.1:5000

## ☁️ Deployment

FreshGuard is containerized using Docker and deployed on Render.

Live application:
https://freshguard-1-05on.onrender.com

## ⚠️ Limitations

- AI food recognition may occasionally produce incorrect results.
- Visual freshness predictions do not guarantee food safety.
- OCR accuracy depends on image quality.
- Gemini API usage is subject to API quotas.
- Uploaded images used for recognition are sent to Google Gemini.
- Free hosting may experience cold starts.
- SQLite data may reset during redeployment or service restarts.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Full-stack web development
- Artificial intelligence integration
- Deep learning model integration
- REST API integration
- Optical character recognition
- Database management
- Debugging and troubleshooting
- Docker containerization
- Cloud deployment
- Git and GitHub version control

## 👩‍💻 About the Project

FreshGuard is an independent personal project developed to explore how artificial intelligence and web technologies can address everyday food management and sustainability challenges.

## 🔗 Project Links

- [Live Website](https://freshguard-1-05on.onrender.com)
- [GitHub Repository](https://github.com/jaswitha-bodempudi/Freshguard)

---

🌱 Manage Food Smarter. Waste Less. Live Sustainably.
