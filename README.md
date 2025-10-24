# 📧 Email Reply Generator

An **AI-powered Email Reply Generator** built using **Spring Boot** and **React (Vite)** that automatically generates professional, friendly, or casual replies based on the input email content.  
The system is powered by **Google's Gemini API**, enabling smart, context-aware, and human-like responses.  
It also includes a **Chrome Extension** for seamless access directly from your browser.

---

## 🚀 Tech Stack

### 🖥️ Backend (Spring Boot)
- **Spring Boot** — backend framework for building REST APIs
- **Maven** — for dependency management and build automation
- **Spring WebClient** — used to call the Gemini API securely
- **Jackson (ObjectMapper)** — for JSON parsing and response extraction
- **Gemini API (Google)** — the core AI model that generates intelligent, contextually relevant replies

### 💻 Frontend (React + Vite)
- **React (Vite)** — modern, fast development environment
- **Material UI (MUI)** — responsive and elegant UI components
- **Axios** — handles API requests and integrates frontend with backend seamlessly

### 🌐 Chrome Extension
- Built using **React** and **Manifest V3**
- Allows users to generate AI replies directly in Gmail or any email platform
- Integrates the same Gemini-powered backend for instant results

---

## 🧠 Key Features

- 🤖 **AI-powered replies** using Gemini API
- 💬 **Tone customization** — choose between *Professional*, *Friendly*, or *Casual*
- ⚡ **Real-time generation** — get results instantly
- 🧩 **Chrome Extension** — one-click email reply generation
- 🧱 **Clean UI** built with Material UI
- 🔐 **Secure key handling** using `.env` and ignored property files

---

## 🔑 Gemini API Integration (Core Feature)

The heart of this project lies in the **Gemini API** — a state-of-the-art generative AI by Google.  
It powers the backend logic that takes the input email content and produces a **human-like, context-aware, and tone-specific** reply.

**Why Gemini API?**
- Provides **high-quality natural language generation**
- Supports **custom prompts** and **tone control**
- Offers **fast response times** for real-time applications

---

## 📸 Project Screenshots

### 🖼️ Web Application Interface
![Web App Screenshot](images/website_ss.png)

### 🧩 Chrome Extension Interface
![Extension Screenshot](images/extension.png)
![Extension Screenshot](images/extension_ss.png)

---

## ⚙️ How to Run

### 1️⃣ Backend (Spring Boot)
```bash
cd email-writer-sb
mvn spring-boot:run
```

### 2️⃣ Frontend (React(Vite))
```bash
cd email-writer-react
npm install
npm run dev
