# ⚡ Vertex IDE

### AI-Powered Cloud Development Environment

**Vertex IDE** is a full-stack, AI-powered cloud development environment designed to make coding smarter, faster, and more collaborative. Built using a production-style **Microservices Architecture**, it combines an online code editor, agentic AI workflows, real-time communication, and cloud-native infrastructure into a unified developer platform.

Unlike traditional AI chat wrappers, Vertex IDE uses **LangGraph-powered AI agents** to understand project context, work across multiple files, and perform intelligent code generation and refactoring.

---

## 🚀 Features

- **💻 Cloud-Based Code Editor** – Create, organize, and edit multi-file projects directly from your browser.
- **🤖 Agentic AI Coding** – LangGraph-powered agents for context-aware code generation, analysis, and refactoring.
- **🏗️ Microservices Architecture** – Modular backend with API Gateway and independently managed services.
- **🔄 Real-Time Collaboration** – Socket.IO-powered bidirectional communication and live event streaming.
- **⚡ Redis Caching** – Fast session management, rate limiting, and inter-service caching.
- **🔐 Secure Authentication** – JWT / Firebase Authentication for secure user access.
- **💳 Subscription & Billing** – Razorpay integration for subscription plans and payment processing.
- **🐳 Dockerized Infrastructure** – Containerized services with Docker and Docker Compose.
- **☁️ Cloud Deployment** – Frontend hosted on Vercel and backend services deployed using Google Cloud Run.

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite, Tailwind CSS |
| Backend | Node.js, Express.js |
| Architecture | Microservices, API Gateway |
| AI Integration | LangGraph, LLM APIs |
| Database | MongoDB Atlas |
| Caching | Redis, Upstash |
| Real-Time | Socket.IO |
| Authentication | JWT, Firebase Auth |
| Payments | Razorpay |
| Containerization | Docker, Docker Compose |
| Frontend Deployment | Vercel |
| Backend Deployment | Google Cloud Run |

---

## 🏗️ System Architecture

```text
                  ┌──────────────────────┐
                  │      Frontend        │
                  │   React + Vite       │
                  │   Deployed on Vercel │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │     API Gateway      │
                  │   Express + Socket.IO│
                  └──────────┬───────────┘
                             │
             ┌───────────────┼────────────────┐
             ▼               ▼                ▼
      ┌────────────┐  ┌────────────┐  ┌────────────┐
      │ AI Service │  │ Project    │  │ Billing    │
      │ LangGraph  │  │ Service    │  │ Service    │
      └──────┬─────┘  └──────┬─────┘  └──────┬─────┘
             │               │                │
             └───────────────┼────────────────┘
                             ▼
                  ┌──────────────────────┐
                  │ Shared Infrastructure│
                  │ MongoDB + Redis       │
                  └──────────────────────┘
```

---

## 📂 Project Structure

```text
Vertex-IDE/
│
├── frontend/                  # React + Vite frontend
│   ├── src/
│   ├── public/
│   └── package.json
│
└── backend/
    │
    ├── gateway/                # API Gateway & Socket.IO
    │
    ├── services/
    │   ├── ai-service/         # AI & LangGraph workflows
    │   ├── project-service/    # Project management
    │   └── billing-service/    # Razorpay integration
    │
    ├── shared/                 # Shared utilities & middleware
    │
    ├── docker-compose.yml      # Container orchestration
    └── package.json
```

---

## ⚙️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Vertex-IDE.git

cd Vertex-IDE
```

### 2. Install Frontend Dependencies

```bash
cd frontend
npm install
```

### 3. Install Backend Dependencies

```bash
cd ../backend
npm install
```

### 4. Configure Environment Variables

Create `.env` files according to your frontend and backend service configurations.

Example:

```env
# Database
MONGODB_URI=your_mongodb_connection_string

# Redis
REDIS_URL=your_redis_url

# Authentication
JWT_SECRET=your_jwt_secret
FIREBASE_PROJECT_ID=your_firebase_project_id

# AI Integration
LLM_API_KEY=your_llm_api_key

# Payments
RAZORPAY_KEY_ID=your_razorpay_key
RAZORPAY_KEY_SECRET=your_razorpay_secret

# Server
PORT=5000
```

**Important:** Never commit your `.env` files or expose secret API keys publicly.

### 5. Run with Docker Compose

From the backend directory:

```bash
docker compose up --build
```

To stop the containers:

```bash
docker compose down
```

### 6. Run Frontend

```bash
cd frontend
npm run dev
```

Open your browser at:

```text
http://localhost:5173
```

---

## ☁️ Deployment

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend / Microservices | Google Cloud Run |
| Database | MongoDB Atlas |
| Redis | Upstash |
| Containerization | Docker |

---

## 🔮 Future Improvements

- [ ] Advanced AI-powered code completion.
- [ ] Integrated terminal and code execution environment.
- [ ] Real-time collaborative editing.
- [ ] GitHub integration and repository management.
- [ ] AI debugging and automated error fixing.
- [ ] Multiple programming language support.
- [ ] Advanced subscription and usage analytics.
- [ ] Workspace templates and project sharing.

---

## 🎯 Project Vision

The vision behind **Vertex IDE** is to build more than just an online code editor. It aims to create an intelligent development environment where AI agents, cloud infrastructure, and developer workflows work together seamlessly.

By combining agentic AI, microservices, and real-time communication, Vertex IDE explores the future of AI-assisted software development.

---

## 👨‍💻 Author

**Ayan Ahmed Siddique**

- GitHub: [@Ayan16662](https://github.com/Ayan16662)

---

⭐ If you find Vertex IDE interesting, consider giving this repository a star!

**Built with ❤️ for developers, by developers.**
