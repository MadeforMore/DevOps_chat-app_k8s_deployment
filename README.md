# 💬 Real-Time Chat Application

A modern, scalable, and secure **real-time chat application** built using cutting-edge technologies.
Now enhanced with **Kubernetes deployment** and **new interactive chat features** — designed for developers who want a smooth real-time communication experience.

---

## 📝 Introduction

This project provides a **real-time chat experience** that’s secure, responsive, and cloud-ready.
It supports one-on-one and group messaging, media sharing, and user status updates — built for scalability and modern usability.

---

## 🚀 Project Architecture

![Architecture Diagram](https://github.com/user-attachments/assets/f845a188-8e70-42f7-8577-30af38e83053)

## 🚀 Kubernetes Architecture
<img width="970" height="379" alt="Screenshot 2025-10-07 225930" src="https://github.com/user-attachments/assets/1940cb05-01f1-4f0d-8217-b07eb43cbf02" />

---

### 🔧 Components Overview

* **Frontend (React + TailwindCSS):**
  Displays chat UI, handles inputs, and connects to backend APIs & sockets.

* **Backend (Node.js + Express + Socket.io):**
  Handles authentication, user management, and real-time WebSocket communication.

* **Database (MongoDB):**
  Stores user data, messages, and media securely.

* **Containerization (Docker):**
  Each service runs in its own container for easy deployment and scaling.

* **Orchestration (Kubernetes):**
  Kubernetes manifests manage and deploy containers efficiently in clusters.

---

## ✨ Key Features

* ⚡ **Real-Time Messaging** — Instant communication using Socket.io
* 👥 **Group Chats** — Create and join multiple chat rooms
* 🖼️ **Media Sharing** — Send and receive images & files
* 🟢 **Online Status Tracking** — See who’s active in real-time
* 🧑‍💻 **Profile Management** — Update display names and profile pictures
* 🧱 **Kubernetes Deployment** — Fully scalable, cluster-ready architecture
* 🛡️ **JWT Authentication** — Secure token-based login

---

## 🛠️ Tech Stack

| Category             | Technologies                |
| -------------------- | --------------------------- |
| **Frontend**         | React, TailwindCSS, DaisyUI |
| **Backend**          | Node.js, Express, Socket.io |
| **Database**         | MongoDB                     |
| **Authentication**   | JWT                         |
| **State Management** | Zustand                     |
| **Containerization** | Docker                      |
| **Orchestration**    | Kubernetes                  |
| **Web Server**       | Nginx                       |

---

## ⚙️ Prerequisites

* [Node.js](https://nodejs.org/) (v14 or higher)
* [Docker](https://www.docker.com/get-started)
* [Kubernetes](https://kubernetes.io/docs/setup/) or [Minikube](https://minikube.sigs.k8s.io/docs/start/)
* [Git](https://git-scm.com/downloads)

---

## 🧩 Environment Setup

In the `backend` folder, create a `.env` file:

```env
MONGODB_URI=mongodb://mongoadmin:secret@mongodb:27017/dbname?authSource=admin
JWT_SECRET=your_jwt_secret_key
PORT=5001
```

---

## 🏗️ Project Setup

### 1. Clone Repository

```bash
git clone https://github.com/iemafzalhassan/full-stack_chatApp.git
cd full-stack_chatApp
```

### 2. Create Docker Network

```bash
docker network create full-stack
```

### 3. Build & Run Containers

#### 🖥️ Frontend

```bash
cd frontend
docker build -t full-stack_frontend .
docker run -d --network=full-stack -p 5173:5173 --name frontend full-stack_frontend
```

#### ⚙️ Backend

```bash
cd backend
docker build -t full-stack_backend .
docker run -d --network=full-stack --env-file .env -p 5001:5001 --name backend full-stack_backend
```

#### 🗄️ MongoDB

```bash
docker run -d --network=full-stack -p 27017:27017 --name mongodb mongo
```

Access the app at:
🔗 **Frontend:** `http://localhost:5173`
🔗 **Backend API:** `http://localhost:5001`

---

## ☸️ Kubernetes Deployment

You can deploy the entire stack using Kubernetes manifests included in the `k8s/` folder.

```bash
kubectl apply -f k8s/
```

Verify deployments and services:

```bash
kubectl get pods
kubectl get services
```

---

## 🧱 Features Recently Added

* ✅ Kubernetes Manifests for Deployment
* ✅ Group Chat Functionality
* ✅ Media/File Sharing Support
* ✅ Online/Offline User Status
* ✅ Profile Management Updates
* ✅ Dockerized Frontend, Backend, and MongoDB

---

## 🔮 Future Plans

* [ ] **CI/CD Pipeline Integration** (GitHub Actions or Jenkins)
  Automate builds, testing, and deployments to Kubernetes clusters.
* [ ] **Push Notifications** for new messages
* [ ] **Voice & Video Calling** features
* [ ] **Chat Reactions & Emojis**

---

## 🤝 Contributing

We welcome developers and DevOps enthusiasts to contribute!

* Report bugs
* Suggest features
* Submit pull requests

If you find this project helpful, please **⭐ star this repository** to show support.

---

## 📸 Screenshots

| Login Page                          | Chat Window                       | Settings                                  |
| ----------------------------------- | --------------------------------- | ----------------------------------------- |
| ![Login](frontend/public/login.png) | ![Chat](frontend/public/chat.png) | ![Settings](frontend/public/settings.png) |

---

## 🌐 Connect

👨‍💻 **Developer:** Aryan Thite
📧 **Email:** [[thitearyan1224@gmail.com](thitearyan1224@gmail.com)]
⭐ **GitHub:** [github.com/AryanThite](https://github.com/madeformore)

---
