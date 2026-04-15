# SignSpeak - AI-Powered Sign Language Learning Platform

> Breaking barriers in sign language education with real-time gesture recognition, intelligent feedback, and structured learning.

---

## What is SignSpeak?

**SignSpeak** empowers learners to master sign language through an intelligent, full-stack platform featuring:
-  **Live Gesture Recognition** — Real-time hand tracking with instant feedback
-  **Structured Courses** — Video and image-based lessons organized by skill level
-  **AI-Powered Coaching** — Machine learning models providing personalized guidance
-  **Universal Accessibility** — Built for inclusivity with modern design principles

Perfect for beginners learning ASL or ISL, and anyone passionate about accessible communication.

---

##  Key Features

| Feature | Description |
|---------|-------------|
| **Multi-Method Auth** | Local login + Google & GitHub OAuth |
| **Modular Courses** | Structured chapters with video & image lessons |
| **Real-Time Practice** | Finger spelling feedback with confidence scoring |
| **Progress Dashboard** | Track completion, achievements, and learning stats |
| **Admin Panel** | Manage courses, upload media, oversee community |
| **Community Reviews** | Users rate and discuss courses |
| **Smart UI** | Responsive design with light/dark mode support |

---

## System Architecture
```mermaid
graph TD
    A[User Browser] --> B[React + Vite Frontend]

    B --> C1[Static Sign to Text Model]
    C1 --> C2[Text to Speech Engine]
    C2 --> H1[Real-Time Translation Output]

    B --> D1[MediaPipe Hand Landmarks]
    D1 --> D2[Geometry Based Feedback Engine]
    D2 --> H2[Confidence Score + Real-Time Correction]

    B --> E1["LSTM Dynamic Gesture Model - Learning Module"]
    E1 --> H3[Word-Level Prediction Experimental]

    B --> F[Express Backend API]
    F --> G[MongoDB]
    F --> I[Cloudinary]
```

---

## Tech Stack

###  Frontend
- **React 18** — Component-based UI framework
- **Vite** — Lightning-fast build tool
- **Tailwind CSS + Radix UI** — Styling and component library
- **React Webcam** — Camera integration
- **MediaPipe Vision** — Hand landmark detection
- **TensorFlow.js** — Browser-based ML inference

###  Backend
- **Node.js + Express** — Server runtime and API framework
- **MongoDB + Mongoose** — NoSQL database and ODM
- **JWT + Passport.js** — Secure authentication (OAuth2 support)
- **Cloudinary** — Media storage and CDN
- **Multer** — File upload handling

###  Machine Learning
- **MediaPipe Hand Landmarker** — Real-time 3D hand tracking
- **Custom LSTM Model** — TensorFlow/Keras for common sign words
- **Geometric Recognition Engine** — Angle-based letter detection
- **Python Microservices** — Dedicated ML service instances

### DevOps & Tools
- **Nodemon** — Auto-reload during development
- **dotenv** — Environment configuration
- **concurrently** — Multi-process management

---

## Feature Status

### Completed & Ready
1. **User Authentication** — Local + OAuth (Google, GitHub)
2. **Course Management** — Full CRUD with sections & lessons
3. **Live Translation** — Real-time sign→text→speech conversion
4. **Practice Mode** — Interactive finger spelling with instant feedback
5. **Learning Analytics** — Enrollment & completion tracking
6. **Admin Dashboard** — Course & media management
7. **Community Feedback** — Rating & review system
8. **Responsive Design** — Cross-platform UI with dark mode

### In Progress
- **Improved Word Recognition** — Enhanced LSTM model (port 5003)
- **Advanced Analytics** — Detailed performance insights & gamification

---

##  Getting Started

### Prerequisites
- **Node.js** 18+
- **Python** 3.11
- **MongoDB** (local or cloud)
- **Cloudinary** account (free tier available)

### Installation & Launch

Open 3 terminals and run these commands:

**Terminal 1 — Frontend**
```bash
cd frontend
npm install
npm run dev
```

**Terminal 2 — Backend**
```bash
cd backend
npm install
npm run dev
```

**Terminal 3 — AI Model Server**
```bash
py -3.11 -m venv venv311
.\venv311\Scripts\activate
pip install numpy tensorflow
python backend/ai/common_words_server.py
```

### Access the App
Open your browser and navigate to **http://localhost:3000**

---

## Project Structure
```
SignSpeak/
├── frontend/          # React + Vite application
│   └── src/
│       ├── components/    # Reusable UI components
│       ├── pages/         # Page routes
│       └── contexts/      # Auth & state management
├── backend/           # Express API server
│   ├── src/
│   │   ├── routes/        # API endpoints
│   │   ├── controllers/   # Business logic
│   │   ├── models/        # Database schemas
│   │   └── middleware/    # Auth & validation
│   └── ai/            # Python ML services
└── README.md
```

---





</div>
