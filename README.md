# 🩺 Medical Chat Assistant
<img width="1366" height="768" alt="Screenshot (9)" src="https://github.com/user-attachments/assets/faaedf60-f732-43f7-8d86-202560a9af9c" />
<img width="1366" height="768" alt="Screenshot (8)" src="https://github.com/user-attachments/assets/0c9d7744-60b5-4325-9078-12a836e96cca" />
<img width="1366" height="768" alt="Screenshot (6)" src="https://github.com/user-attachments/assets/770080b4-e113-4fae-9973-eefb6c1d9bef" />


<div align="center">

![Medical Chat Assistant](https://img.shields.io/badge/AI-Medical%20Assistant-blue)

![React](https://img.shields.io/badge/Frontend-React-61DAFB)

![Node.js](https://img.shields.io/badge/Backend-Node.js-339933)

![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248)

![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-orange)

A Full Stack AI-powered Medical Chat Assistant built using React, Node.js, Express, MongoDB, and Google Gemini API.

</div>

---

# 📖 Table of Contents

- Overview
- Features
- Tech Stack
- Project Structure
- Installation
- Environment Variables
- Running the Project
- API Endpoints
- Database Schema
- AI Workflow
- Security
- Future Scope
- Screenshots
- License

---

# 📌 Overview

Medical Chat Assistant is an intelligent healthcare chatbot that allows users to interact with an AI assistant for medical guidance.

The system can:

- Understand symptoms
- Suggest possible illnesses
- Provide healthcare advice
- Save chat history
- Maintain patient profile
- Generate medical reports
- Provide medicine information
- Work on Desktop and Mobile

**Note:** This application is built only for educational purposes and should not replace professional medical advice.

---

# 🚀 Features

## 👤 Authentication

- User Registration
- Secure Login
- JWT Authentication
- Forgot Password
- Protected Routes
- Logout

---

## 🤖 AI Medical Chat

- AI Conversation
- Symptom Checker
- Disease Prediction
- Medicine Information
- Health Tips
- Follow-up Questions
- Context Aware Chat

---

## 📋 Patient Dashboard

- User Profile
- Chat History
- Medical Records
- Previous Reports
- Health Statistics

---

## 👨‍⚕️ Admin Dashboard

- Manage Users
- Monitor Chats
- Analytics Dashboard
- AI Usage Statistics

---

## 📊 Reports

- Chat Reports
- Symptom Reports
- Download PDF
- Medical Summary

---

# 💻 Tech Stack

## Frontend

- React.js
- TypeScript
- Tailwind CSS
- React Router DOM
- Axios
- Vite

---

## Backend

- Node.js
- Express.js
- REST API
- JWT
- bcrypt
- Multer

---

## Database

- MongoDB Atlas
- Mongoose

---

## AI Integration

- Google Gemini API

---

## Deployment

Frontend

- Vercel

Backend

- Render

Database

- MongoDB Atlas

---

# 📁 Project Structure

```text
medical-chat-assistant/

│
├── client/
│   ├── public/
│   ├── src/
│   │
│   ├── assets/
│   ├── components/
│   ├── layouts/
│   ├── pages/
│   ├── services/
│   ├── hooks/
│   ├── utils/
│   ├── App.jsx
│   └── main.jsx
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── app.js
│   └── server.js
│
├── package.json
├── README.md
└── .env
```

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/medical-chat-assistant.git
```

Move inside project

```bash
cd medical-chat-assistant
```

Install frontend

```bash
cd client
npm install
```

Install backend

```bash
cd ../server
npm install
```

---

# 🔑 Environment Variables

Create a `.env` file inside the **server** folder.

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_secret_key

GEMINI_API_KEY=your_google_gemini_api_key
```

---

# ▶ Running Project

## Start Backend

```bash
cd server
npm run dev
```

---

## Start Frontend

```bash
cd client
npm run dev
```

---

Open browser

```
http://localhost:5173
```

---

# 🌐 API Endpoints

## Authentication

### Register

```
POST /api/auth/register
```

### Login

```
POST /api/auth/login
```

### Logout

```
POST /api/auth/logout
```

---

## User

### Get Profile

```
GET /api/user/profile
```

### Update Profile

```
PUT /api/user/profile
```

---

## AI Chat

### Chat

```
POST /api/chat
```

### Chat History

```
GET /api/chat/history
```

### Delete Chat

```
DELETE /api/chat/:id
```

---

# 🗄 Database Collections

Users

```text
_id
name
email
password
age
gender
createdAt
```

Chats

```text
_id
userId
question
response
timestamp
```

Reports

```text
_id
userId
symptoms
prediction
recommendation
date
```

---

# 🤖 AI Workflow

```
User enters symptoms

        │

        ▼

Frontend sends request

        │

        ▼

Backend API

        │

        ▼

Gemini AI

        │

        ▼

Medical Response Generated

        │

        ▼

Store Chat in MongoDB

        │

        ▼

Display Response
```

---

# 🔒 Security

- JWT Authentication
- Password Hashing
- Protected APIs
- Input Validation
- Secure Environment Variables
- Rate Limiting
- HTTPS Ready

---

# 📱 Responsive Design

Works on

- Desktop
- Laptop
- Tablet
- Mobile

---

# 📸 Screenshots

- Login Page
- Register Page
- Dashboard
- AI Chat
- Medical History
- Profile
- Reports
- Admin Dashboard

---

# 🚀 Future Enhancements

- Voice Assistant
- OCR Prescription Scanner
- Appointment Booking
- Doctor Consultation
- Medicine Reminder
- Blood Report Analysis
- AI Health Monitoring
- Emergency SOS
- Wearable Device Integration
- Multi-language Support

---

# 📚 Learning Outcomes

This project demonstrates

- Full Stack Development
- REST API
- Authentication
- MongoDB
- React
- Express
- Node.js
- AI Integration
- Google Gemini API
- Responsive Design

---

# ⚠ Disclaimer

This Medical Chat Assistant is created for educational and learning purposes only.

The AI-generated responses should not be considered professional medical advice.

Always consult a licensed healthcare professional before taking any medical decisions.

---

# 🤝 Contribution

Contributions are welcome.

1. Fork the Repository
2. Create a New Branch
3. Commit Changes
4. Push Branch
5. Create Pull Request

---

# 📄 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

**Your Name**

Bachelor of Computer Applications (BCA)

Full Stack Developer

AI Enthusiast

Medical Chat Assistant Project

---

<div align="center">

### ⭐ If you like this project, don't forget to Star the Repository ⭐

Made with ❤️ using React, Node.js, MongoDB and Google Gemini AI.

</div>
