# SXCCE Virtual Assistant — Project Presentation

## 1. Elevator Pitch

**SXCCE Virtual Assistant** is an AI-powered smart campus assistant built for **St. Xavier's Catholic College of Engineering (SXCCE), Chunkankadai, Nagercoil**. It gives students, parents, and visitors instant, verified answers to repetitive campus queries — academics, exams, facilities, events, admissions, and navigation — in **English, Tamil, or Tanglish**, with optional **voice input**. It also acts as a campus notice board and feedback channel, reducing the burden on college staff and improving student experience.

---

## 2. Problem Statement

Educational institutions like SXCCE receive hundreds of repetitive queries every day:

- "When do semester exams begin?"
- "How do I apply for a bonafide certificate?"
- "What events are happening this week?"
- "How do I reach the Central Library from the main gate?"

Handling these manually is **time-consuming** for staff and **frustrating** for students who need quick answers. Existing generic chatbots often **hallucinate** or give outdated information, and campus-specific details are rarely available online in a conversational format.

---

## 3. Solution Overview

SXCCE Virtual Assistant is a **web-first AI assistant** that:

1. **Answers campus questions instantly** using a large language model grounded in verified college data.
2. **Pulls from official sources** — the college website (sxcce.edu.in / sxcce.org), admin-curated Q&A, and published notices.
3. **Supports voice interaction** for accessibility and mobile convenience.
4. **Publishes campus notices** via an admin dashboard with push notifications.
5. **Collects structured feedback** from authenticated students.
6. **Works as a Progressive Web App (PWA)** so it can be installed on phones like a native app.

---

## 4. Key Features

### For Students / Visitors
- **Smart Chat** — Ask anything about campus life and get contextual answers.
- **Voice Input** — Tap the mic, speak in Tamil/English/Tanglish, and get a response.
- **Multilingual Replies** — The assistant replies in the same language the user asks.
- **Notice Bell** — Real-time notice alerts with unread badges.
- **PWA Install** — Add to home screen for quick access.

### For Admins
- **Admin Dashboard** — Overview of notices, feedback, and curated answers.
- **Notice Management** — Create, edit, pin, and publish categorized notices (general, academic, event, exam).
- **Curated Answers** — Manage Q&A pairs that the AI should prioritize to reduce hallucination.
- **Knowledge Base Crawler** — Scrape the official college website and store indexed content for better answers.
- **Feedback Review** — View student feedback submissions.
- **Push Notifications** — Send Firebase Cloud Messaging notifications when a notice is published.

---

## 5. Technology Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, TanStack Start, TanStack Router, TypeScript, Tailwind CSS v4, shadcn/ui |
| AI / LLM | AI Gateway (Google Gemini models via OpenAI-compatible SDK) |
| Speech-to-Text | OpenAI GPT-4o-mini-transcribe, browser WAV recorder |
| Backend | TanStack Start server functions, Cloudflare Workers-compatible edge runtime |
| Database | Cloud (Postgres) |
| Auth | Supabase Auth — Email OTP + Google OAuth, restricted to `firstname.rollno@sxcce.edu.in` |
| Caching | In-memory TTL LRU cache for hot answers and notices |
| Web Scraping | Firecrawl V2|
| Push Notifications | Firebase Cloud Messaging (PWA service worker) |
---

## 6. System Architecture

```
User (Browser / PWA)
    │
    ▼
TanStack Start App (React 19 + Vite 7)
    │
    ├──► /api/chat  ───────────► LLM (AI Gateway)
    │       │                      ▲
    │       ▼                      │
    │  Curated Answers  ────────────┤
    │  Site Knowledge (FTS) ──────┤
    │  Recent Notices  ─────────────┤
    │
    ├──► /auth  ───────────────► Supabase Auth (email / Google)
    │
    ├──► /admin/*  ──────────────► Admin role guard (has_role)
    │
    ├──► /feedback  ─────────────► Authenticated student feedback
    │
    └──► /notices  ──────────────► Public notice feed

Database (Postgres / Cloud)
    ├── messages          — chat history (session-scoped)
    ├── profiles          — auto-extracted from SXCCE email
    ├── user_roles        — admin / student roles
    ├── notices           — campus announcements
    ├── assistant_answers — curated Q&A for grounding
    ├── site_knowledge    — scraped website pages with full-text search
    ├── feedback          — student feedback submissions
    ├── push_subscriptions— FCM tokens
    └── app_settings      — admin configuration
```

---

## 7. Grounding & Hallucination Control

The assistant is explicitly instructed to **not invent facts**. It grounds answers using three sources in priority order:

1. **Admin-Curated Answers** — stored in `assistant_answers`, treated as authoritative.
2. **Official Website Excerpts** — scraped from `sxcce.edu.in` / `sxcce.org` and matched via full-text search.
3. **Published Notices** — latest official announcements.

If a real-time detail (e.g., today's exact timetable, personal marks, seat availability) is not found in these sources, the assistant **clearly states it doesn't know** and directs the user to the college office or website.

---

## 8. Security & Privacy

- **Role-Based Access Control** — Admin actions are protected by the `has_role()` function and RLS policies.
- **Email Format Validation** — Only `firstname.rollno@sxcce.edu.in` emails are allowed. First name and roll number are auto-extracted.
- **Row Level Security (RLS)** — Every user-facing table has strict policies; `messages` is server-only.
- **Server-Side Identity Enforcement** — Feedback identity fields are overwritten by a database trigger from the authenticated user's profile, preventing spoofing.
- **Environment Secrets** — API keys, service accounts, and database credentials are stored in Cloud secrets, never in code.
- **No Anonymous Data Breach** — Public read access is limited to notices, assistant answers, and site knowledge; no personal data is exposed.

---

## 9. Innovation Highlights

- **Voice-first interaction** for regional language users who prefer speaking over typing.
- **Anti-hallucination grounding** combining admin-curated knowledge, official website scraping, and notices.
- **Progressive Web App** with push notifications, making it feel like a native campus app.
- **Auto-profile creation** from email format reduces friction and ensures accurate identity capture.
- **Admin-curated + AI hybrid** — the AI is supervised by college admins, not a black box.

---

## 10. Real-World Impact

- **Reduces staff workload** by automating repetitive queries.
- **Improves student experience** with 24/7 instant answers.
- **Increases awareness** of campus notices and events via push notifications.
- **Collects actionable feedback** through an authenticated, structured channel.
- **Scales to other departments** — the same architecture can be reused for any college or institution.

---

## 11. Future Enhancements

- Integration with the college's academic timetable / ERP system for live schedules.
- WhatsApp chatbot bridge for wider reach.
- AI-powered placement and career guidance module.
- Offline mode for basic campus info.
- Multi-campus deployment for other institutions.

---

## 12. Summary

SXCCE Virtual Assistant is a **production-ready, secure, AI-powered campus companion** that combines modern web technologies, retrieval-augmented generation, multilingual voice support, and a PWA experience to deliver accurate, instant campus assistance for St. Xavier's Catholic College of Engineering.

