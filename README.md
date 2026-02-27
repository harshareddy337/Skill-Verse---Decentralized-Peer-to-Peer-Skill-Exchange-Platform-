# Skill Verse - Decentralized Peer-to-Peer Skill Exchange Platform

A full-stack web application that enables users to exchange skills through real-time video sessions, instant messaging, and Algorand blockchain-based peer-to-peer trading with digital credentials.

🚀 **Live Demo**: [skill-verse.onrender.com](https://skill-verse.onrender.com) <!-- Update with your actual link -->

---

## ✨ Features

- 🎥 **Real-time Video Sessions** — Live skill sessions powered by LiveKit (WebRTC)
- 💬 **Instant Messaging** — Real-time chat using Socket.IO
- 🔗 **Blockchain Integration** — Algorand-based peer-to-peer skill trading with ASA creation
- 🔐 **JWT Authentication** — Secure login with role-based access control (Student / Admin)
- 🏅 **Digital Credentials** — Blockchain-verified certificates for completed sessions
- 📊 **Admin Dashboard** — Full control over users, sessions, and platform analytics
- 📱 **Responsive Design** — Works on all device sizes

---

## 🛠️ Tech Stack

### Frontend
- React 19, Material-UI, React Router 7
- Axios, Formik + Yup, Socket.IO Client

### Backend
- Node.js, Express.js, MongoDB
- Socket.IO, LiveKit SDK, JWT
- Algorand SDK (algosdk), REST APIs

---

## 📁 Project Structure

```
skill-verse/
├── frontend/          # React frontend application
│   └── README.md      # Frontend setup instructions
├── backend/           # Node.js + Express backend
│   └── README.md      # Backend setup instructions
└── README.md          # You are here
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js v18+
- MongoDB
- LiveKit account (for video)
- Algorand Testnet access

### 1. Clone the repository
```bash
git clone https://github.com/harshareddy337/Skill-Verse.git
cd Skill-Verse
```

### 2. Setup Backend
```bash
cd backend
npm install
cp .env.example .env   # Fill in your environment variables
npm run dev
```

### 3. Setup Frontend
```bash
cd frontend
npm install
# Create .env file with REACT_APP_API_URL=http://localhost:5000/api
npm start
```

### 4. Open in browser
```
http://localhost:3000
```

---

## 📡 API Overview

The backend exposes 12+ REST API modules:

| Module | Endpoints |
|---|---|
| Auth | `/api/auth/signup`, `/api/auth/signin` |
| Users | `/api/users/*` |
| Sessions | `/api/sessions/*` |
| Video | `/api/video/*` |
| Messages | `/api/messages/*` |
| Feedback | `/api/feedback/*` |
| Credentials | `/api/credentials/*` |
| Algorand | `/api/algorand/*` |
| Admin | `/api/admin/*` |

---

## 🔗 Blockchain (Algorand)

- Peer-to-peer ALGO transactions for skill trading
- Algorand Standard Asset (ASA) creation for digital credentials
- Testnet and Mainnet support via algonode.cloud

---

## 👨‍💻 Author

**Pullagurala Harshavardhan Reddy**
- GitHub: [@harshareddy337](https://github.com/harshareddy337)
- LinkedIn: [harshavardhan-reddy-770815281](https://www.linkedin.com/in/harshavardhan-reddy-770815281/)

---

## 📄 License

This project is licensed under the MIT License.
