# PrepWise — AI Mock Interview Platform

[![CI](https://github.com/KaramtotPavan/PrepWise-Mock-AI-Interview-Application-/actions/workflows/ci.yml/badge.svg)](https://github.com/KaramtotPavan/PrepWise-Mock-AI-Interview-Application-/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

**Live Demo:** [prep-wise-mock-ai-interview-applica.vercel.app](https://prep-wise-mock-ai-interview-applica.vercel.app)

PrepWise is a full-stack AI-powered mock interview platform that simulates realistic technical and behavioral interviews with real-time voice interaction and structured post-interview feedback.

---

## Features

- **Real-Time Voice Interviews:** Powered by **VAPI.ai** (`@vapi-ai/web`) for natural, conversational interview sessions.
- **Tailored Question Generation:** Uses **Google Gemini** via the Vercel AI SDK (`@ai-sdk/google`) to generate role-, level-, and tech-stack-specific interview questions.
- **Structured Feedback & Scoring:** Evaluates candidate responses with category scores, strengths, and areas for improvement.
- **Authentication & Isolated Storage:** Secure email/password authentication and session-cookie handling using **Firebase Auth** and **Firebase Admin / Firestore**.
- **Automated CI/CD:** GitHub Actions workflow (`lint` + `tsc --noEmit`) and automated deployments on **Vercel**.

---

## Tech Stack

- **Frontend:** Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, shadcn/ui, React Hook Form, Zod
- **AI & Voice:** Google Gemini (`@ai-sdk/google`, `ai`), VAPI.ai (`@vapi-ai/web`)
- **Backend & Auth:** Next.js Server Actions & Route Handlers, Firebase Authentication, Cloud Firestore (`firebase-admin`)
- **Tooling & Deployment:** ESLint, TypeScript, GitHub Actions, Vercel

---

## My Contributions & Team

Built collaboratively with [@Priyanshu0707](https://github.com/Priyanshu0707). My primary focus areas include:

- **Authentication & Data Isolation:** Firebase Auth session-cookie flows and Firestore data storage via `firebase-admin`.
- **AI Voice & Generation Pipeline:** Integration of `@vapi-ai/web` interview sessions and the `/api/vapi/generate` Gemini question-generation endpoint.
- **Production Hardening & CI/CD:** Environment-based Firebase client/admin configuration, lazy Admin SDK initialization, TypeScript/ESLint resolution, GitHub Actions CI (`ci.yml`), and Vercel deployment.

---

## Local Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/KaramtotPavan/PrepWise-Mock-AI-Interview-Application-.git
   cd PrepWise-Mock-AI-Interview-Application-
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Copy `.env.example` to `.env.local` and fill in your credentials:
   ```bash
   cp .env.example .env.local
   ```

4. **Run the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.
