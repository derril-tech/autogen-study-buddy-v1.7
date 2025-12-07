# 🎓 AutoGen StudyBuddy
**Powered by AutoGen Multi-Agent AI + OpenAI**

🌐 **[View Live Application](https://autogen-study-buddy.vercel.app/)**

> **Transform how you learn. Enter any topic, upload your study materials, and watch AI agents collaborate to build personalized learning plans and adaptive quizzes—in seconds.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB.svg)](https://react.dev/)
[![AutoGen](https://img.shields.io/badge/AutoGen-Multi_Agent-purple.svg)](https://microsoft.github.io/autogen/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)
[![Vercel](https://img.shields.io/badge/Frontend-Vercel-black.svg)](https://vercel.com/)

---

## ✨ What It Does

AutoGen StudyBuddy is an intelligent learning platform that uses **Microsoft AutoGen's multi-agent orchestration** combined with **OpenAI GPT-4.1** to:

1. **Research Your Topic** — Automatically fetches relevant papers from arXiv with intelligent caching
2. **Process Your Documents** — Extracts key topics and learning points from uploaded PDFs using AI
3. **Build Learning Plans** — Creates progressive, structured study paths with prerequisites and durations
4. **Generate Adaptive Quizzes** — Produces educational questions that test understanding, not memorization

All in a beautiful, single-page interface with **real-time agent collaboration visualization**.

---

## 🎯 Core Features

### 🤖 **Multi-Agent AI System**
- **4 Specialized Agents** — Research, Notes, Planner, and Quiz agents working in harmony
- **Real OpenAI Integration** — GPT-4.1-mini for intelligent, contextual responses
- **arXiv Research** — Automatic fetching and analysis of academic papers
- **Agent Visualization** — Watch agents collaborate in real-time with animated status indicators

### 📊 **Smart Learning Experience**
- **Progressive Learning Plans** — 4-6 step plans that build from basics to mastery
- **Adaptive Quizzes** — 5-7 questions with progressive difficulty and detailed explanations
- **Document Analysis** — AI extracts topics and key points from your PDFs
- **Session History** — Track your learning progress across multiple sessions

### 🎨 **Modern UI/UX (2025 Standards)**
- **Single-Page Architecture** — Smooth state-driven transitions, no page reloads
- **Dark/Light Mode** — Beautiful themes with system preference support
- **Mobile-First** — Responsive design with 44px+ touch targets (WCAG compliant)
- **Real-time Typing** — Animated AI responses with agent indicators
- **Video Backgrounds** — Dynamic hero section with theme-aware videos

### 📱 **Full Feature Set**
| Feature | Description |
|---------|-------------|
| 🔍 **arXiv Search** | Automatic research paper discovery and analysis |
| 📄 **PDF Upload** | Upload and process your study materials |
| 📚 **Learning Plans** | Progressive study paths with prerequisites |
| 🎯 **Interactive Quiz** | Multiple-choice with detailed explanations |
| ⌨️ **Keyboard Shortcuts** | Cmd+K command palette for power users |
| 🎤 **Voice Input** | Speak your questions (Web Speech API) |
| 🎉 **Confetti Celebration** | Delightful quiz completion animation |
| 📥 **Export Options** | Download as Markdown, JSON, or PDF |
| 💾 **Session Persistence** | Supabase-powered session history |
| 🔄 **Real-time Updates** | Redis-powered job queue with polling |
| 📱 **Mobile Navigation** | Bottom nav bar with safe area support |
| 🌙 **Theme Toggle** | Instant dark/light mode switching |

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React 19.2 with App Router |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Utility-first styling |
| **shadcn/ui** | Beautiful component library |
| **next-themes** | Dark/Light mode theming |
| **Lucide Icons** | Modern icon set |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API |
| **AutoGen** | Multi-agent AI orchestration |
| **OpenAI GPT-4.1** | Intelligent analysis |
| **PyMuPDF** | PDF text extraction |
| **Pydantic v2** | Data validation |

### **Data & Cache** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL persistence |
| **Upstash Redis** | Job queue & caching |

### **External APIs** 🔌
| API | Purpose |
|-----|---------|
| **arXiv** | Academic paper search |
| **OpenAI** | GPT-4.1-mini for AI responses |

### **Deployment** 🚀
| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting |
| **Railway** | Backend API (railpack builder) |

---

## 🔄 How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                    USER INPUT                               │
│           Topic + PDF Documents (optional)                  │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                 AUTOGEN MULTI-AGENT WORKFLOW                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Research   │  │    Notes     │  │   Planner    │      │
│  │    Agent     │──│    Agent     │──│    Agent     │      │
│  │   (arXiv)    │  │   (OpenAI)   │  │   (OpenAI)   │      │
│  └──────────────┘  └──────────────┘  └──────┬───────┘      │
│                                             │               │
│                                    ┌────────▼────────┐      │
│                                    │      Quiz       │      │
│                                    │     Agent       │      │
│                                    │    (OpenAI)     │      │
│                                    └────────┬────────┘      │
└─────────────────────────────────────────────┼───────────────┘
                                              │
                                              ▼
┌─────────────────────────────────────────────────────────────┐
│                       OUTPUT                                │
│  • Personalized Summary (AI-generated welcome)              │
│  • Learning Plan (4-6 progressive steps)                    │
│  • Quiz Questions (5-7 with explanations)                   │
│  • Source References (arXiv papers + documents)             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📖 User Guide

### Getting Started

1. **Choose Your Topic** — Enter what you want to learn (e.g., "Machine Learning", "Quantum Computing")
2. **Upload Materials** — Optionally add your PDFs for personalized content
3. **Select Mode** — Choose "Learn" for study plans or include "quiz" in your query for testing
4. **Watch the Magic** — See all 4 agents collaborate in real-time
5. **Explore Results** — Review your personalized learning path or take the interactive quiz

### Understanding Your Results

| Section | What It Shows |
|---------|---------------|
| **Welcome Message** | AI-generated summary of your personalized learning journey |
| **Learning Plan** | 4-6 progressive steps with durations, prerequisites, and descriptions |
| **Sources** | arXiv papers and document references used by the agents |
| **Quiz Questions** | Multiple-choice with progressive difficulty (easy → challenging) |
| **Explanations** | Detailed explanations that teach, not just verify answers |

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `⌘/Ctrl + K` | Open command palette |
| `⌘/Ctrl + D` | Toggle dark/light mode |
| `⌘/Ctrl + Enter` | Submit input |
| `Escape` | Close modals |

### Pro Tips

- **Be specific** with your topic for better, more focused results
- **Upload PDFs** to get personalized content based on your materials
- **Use voice input** 🎤 for hands-free interaction
- **Try quiz mode** by including "quiz me" or "test" in your query
- **Export your results** as Markdown for future reference

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** — Clean, paper-inspired interface with warm beige tones
- 🌙 **Dark Mode** — Deep blue-black with glowing blue accents (default)
- 🖥️ **System** — Follows your OS preference automatically

### Design System
- **Brand Colors** — Study Blue (#6f96ba), Paper Beige (#f4e0c3), Research Navy (#103567)
- **Typography** — Inter font with optimized line heights and letter spacing
- **Animations** — Smooth transitions, pulse effects, typing animations, confetti celebrations
- **Shadows** — Custom card shadows and glow effects for depth

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Analysis Time | ~5-15 seconds |
| Frontend Bundle | < 100 kB (gzipped) |
| Lighthouse Score | 90+ |
| Mobile Ready | ✅ 92% mobile score |
| Touch Targets | ✅ 44px+ (WCAG 2.1) |
| Safe Area Support | ✅ iPhone notch/home bar |

---

## 🛡️ Security

- ✅ No document data stored permanently (ephemeral processing)
- ✅ API rate limiting via Redis
- ✅ CORS protection for API endpoints
- ✅ Environment variables for all secrets
- ✅ Supabase `service_role` never exposed to client
- ✅ RPC functions prevent schema exposure
- ✅ Input validation with Pydantic on all endpoints
- ✅ PDF validation before processing

---

## 👨‍💻 Creator

**Derril Filemon**

[![GitHub](https://img.shields.io/badge/GitHub-derril--tech-181717.svg?logo=github)](https://github.com/derril-tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2.svg?logo=linkedin)](https://linkedin.com/in/derril-filemon-a31715319)

This project demonstrates proficiency in:

| Area | Technologies & Skills |
|------|----------------------|
| 🤖 **AI/ML Integration** | AutoGen multi-agent workflows, OpenAI GPT-4.1, prompt engineering |
| ⚛️ **Modern React** | Next.js 16, React 19.2, App Router, Server Components, TypeScript |
| 🐍 **Python Backend** | FastAPI, async/await, Pydantic v2, PDF processing |
| 🎨 **UI/UX Design** | Responsive design, animations, WCAG accessibility, design systems |
| 💾 **Database Architecture** | PostgreSQL, Redis caching, RPC patterns, schema security |
| ☁️ **Cloud Deployment** | Supabase, Railway (railpack), Vercel, monorepo structure |
| 🔧 **DevOps & Testing** | Environment management, API testing, CI/CD pipelines |

---

## 🙏 Acknowledgments

- **[Microsoft AutoGen](https://microsoft.github.io/autogen/)** — Multi-agent orchestration framework
- **[OpenAI](https://openai.com/)** — GPT-4.1 API for intelligent responses
- **[arXiv](https://arxiv.org/)** — Open access academic paper repository
- **[Supabase](https://supabase.com/)** — PostgreSQL database & authentication
- **[Upstash](https://upstash.com/)** — Serverless Redis for caching
- **[Railway](https://railway.app/)** — Backend deployment platform
- **[Vercel](https://vercel.com/)** — Frontend hosting & deployment
- **[shadcn/ui](https://ui.shadcn.com/)** — Beautiful, accessible components

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

[🌐 Live Demo](https://autogen-study-buddy.vercel.app/) 
---

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
