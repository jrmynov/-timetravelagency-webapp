# ⏳ TimeTravel Agency & Chronos AI

![Build Status](https://img.shields.io/badge/build-passing-success)
![Security](https://img.shields.io/badge/security-Serverless%20Proxy-blueviolet)
![Stack](https://img.shields.io/badge/stack-React%20%7C%20Vite%20%7C%20Netlify-blue)

**TimeTravel Agency** is an immersive luxury travel interface featuring **Chronos**, a context-aware AI Concierge powered by **Google Gemini 1.5 Flash**.

> **Live Demo:** https://virginiepierreolivierjerome.lovable.app/

## ⚡ Key Technical Highlights

This project goes beyond a simple API integration by implementing a **Secure Serverless Architecture** to protect sensitive credentials.

### 🛡️ Security: The Serverless Proxy Pattern
Instead of exposing the Google Gemini API Key in the frontend client code (a critical security vulnerability known as *Key Leaking*), this application utilizes **Netlify Functions** as a secure middleware.

**Architecture Flow:**
1.  **Client (React):** Captures user input and sends a `POST` request to the internal endpoint `/.netlify/functions/chat`.
2.  **Serverless Backend (Netlify):**
    * Intercepts the request securely server-side.
    * Injects the `GEMINI_API_KEY` from protected Environment Variables.
    * Forwards the authenticated request to Google's Generative Language API.
    * Sanitizes and returns the response to the frontend.

## 🛠️ Technology Stack

* **Frontend Core:** React 18, TypeScript, Vite
* **UI/UX:** Tailwind CSS (Responsive Design), Framer Motion (Orchestrated Animations), Lucide React (Iconography)
* **AI Engine:** Google Gemini 1.5 Flash (via `@google/generative-ai` SDK)
* **Infrastructure:** Netlify Edge Functions (Node.js runtime)

## 📂 Project Structure

A clean separation of concerns between the Client UI and the Serverless Logic.

```bash
├── netlify/
│   └── functions/
│       └── chat.js      # 🔐 SECURE BACKEND: Handles API authentication & Gemini communication
├── src/
│   ├── components/
│   │   ├── Chatbot.tsx  # 💬 FRONTEND UI: Connects to the local serverless function via fetch()
│   │   └── ...
├── package.json         # Dependencies management
└── vite.config.ts       # Build configuration

🚀 Local Development Setup

To replicate the serverless environment locally, follow these steps:
1. Prerequisites

    Node.js & npm installed.

    A Google Cloud Project with Gemini API access.

2. Installation
Bash

# Clone the repository
git clone [https://github.com/jrmynov/-timetravelagency-webapp]

# Install dependencies
npm install

3. Environment Configuration

Create a .env file in the root directory to store your API key locally:
Extrait de code

GEMINI_API_KEY=keyAPIvalue

4. Running the Project

Since the project uses serverless functions, standard npm run dev might not proxy the backend correctly without the Netlify CLI.
Bash

# Install Netlify CLI globally (optional but recommended)
npm install -g netlify-cli

# Run with Netlify Dev (simulates the cloud environment)
netlify dev

🎯 Features

    Context-Aware AI: Chronos is prompt-engineered to know specific travel packages (Paris 1889, Florence 1504, Cretaceous) and pricing.

    Dynamic UI: The chat interface handles loading states, error boundaries, and auto-scrolling.

    Responsive: Fully optimized for mobile and desktop viewports.

    Secure Deployment: Deployed via Netlify with CI/CD pipeline from GitHub.

Author: Jérôme Rompteau - Groupe VJPO