# 🗳️ VoteFlow — Frontend

[![Live Demo](https://img.shields.io/badge/Live%20Demo-voteflow--phi.vercel.app-brightgreen?style=for-the-badge&logo=vercel)](https://voteflow-phi.vercel.app/)
[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?style=for-the-badge&logo=vercel)](https://vercel.com/)
[![Backend on Render](https://img.shields.io/badge/Backend%20API-Render-46E3B7?style=for-the-badge&logo=render)](https://fastapi-management-system.onrender.com/docs)

A clean, responsive **Next.js + TypeScript** frontend for the **FastAPI Social Management System** — a community platform where users can register, log in, create posts, join communities, message each other, and vote on content. It is deployed independently on **Vercel** and consumes a separate **FastAPI + PostgreSQL** backend hosted on **Render**.

---

## 🌐 Live Demo

👉 **<https://voteflow-phi.vercel.app/>**

> ⚠️ **Note:** The backend runs on Render's free tier, so the first API request may take **30–60 seconds** while the server wakes up. Subsequent requests are fast.

---

## ✨ Features

- **User Authentication** — Register and log in with JWT-based auth; tokens are managed client-side across sessions
- **Community Feed** — Browse and search posts in a responsive social feed
- **Profiles and Connections** — View profiles, follow/unfollow users, and browse followers/following
- **Communities** — Discover, create, join, leave, view members, and browse community posts
- **Replies** — Create nested replies on posts
- **Direct Messaging** — Create conversations, send/read messages, and receive real-time WebSocket events
- **Notifications** — View, count, and mark notifications as read
- **My Posts** — View, edit, and delete only your own content
- **Create Posts** — Share text, image URL, video URL, and community-linked posts
- **Voting System** — Upvote posts and remove votes
- **Dark / Light Mode** — Toggle between themes with a single click
- **Responsive Layout** — Works on desktop, tablet, and mobile
- **Type-Safe Codebase** — Written in TypeScript for reliability and maintainability

---

## 🏗️ Architecture

This project is intentionally split into **two separate repositories** for independent deployment and scaling:

| Part                     | Repo                                                                                                                      | Hosted On |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------- | --------- |
| **Frontend** (this repo) | [FastAPI-Social-Management-System-Frontend](https://github.com/shravanvinayhegde/FastAPI-Social-Management-System-Frontend) | Vercel    |
| **Backend**              | [FastAPI-Management-System](https://github.com/shravanvinayhegde/FastAPI-Management-System)                               | Render    |
| **Database**             | PostgreSQL (managed by the backend)                                                                                       | Neon      |

```
Browser
  │
  ▼
Vercel ── Next.js app (TypeScript)
  │
  │  HTTPS (REST) + WebSocket
  ▼
Render ── FastAPI (Python)
  │
  ▼
Neon ──── PostgreSQL
```

---

## 🛠️ Tech Stack

| Layer           | Technology                                                                                          |
| --------------- | --------------------------------------------------------------------------------------------------- |
| **Framework**   | [Next.js](https://nextjs.org/) (App Router)                                                         |
| **Language**    | TypeScript                                                                                          |
| **Styling**     | CSS, processed with PostCSS                                                                         |
| **Hosting**     | Vercel                                                                                              |
| **Backend API** | FastAPI (Python) — [separate repo](https://github.com/shravanvinayhegde/FastAPI-Management-System)  |
| **Database**    | PostgreSQL on Neon — managed by the backend                                                         |
| **Auth**        | JWT tokens (issued by the backend, stored client-side)                                              |
| **Real-time**   | WebSocket events from the backend                                                                   |

---

## 📁 Project Structure

```
FastAPI-Social-Management-System-Frontend/
├── .github/agents/       # GitHub agent configuration
├── app/                  # Next.js App Router pages & layouts
├── lib/                  # Utility functions, API helpers, types
├── main.py               # Python entry file
├── pyproject.toml        # Python project metadata
├── .python-version       # Python version pin
├── next.config.ts        # Next.js configuration
├── next-env.d.ts         # Next.js TypeScript declarations (auto-generated)
├── tsconfig.json         # TypeScript configuration
├── postcss.config.mjs    # PostCSS configuration
├── package.json          # Dependencies & scripts
├── package-lock.json     # Locked dependency versions
├── VERCEL.md             # Vercel deployment notes
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js 18.18+](https://nodejs.org/)
- npm (a `package-lock.json` is included, so npm is the expected package manager)

### Run Locally

**1. Clone the repository:**

```bash
git clone https://github.com/shravanvinayhegde/FastAPI-Social-Management-System-Frontend.git
cd FastAPI-Social-Management-System-Frontend
```

**2. Install dependencies:**

```bash
npm install
```

**3. Set up environment variables:**

Create a `.env.local` file in the project root:

```env
NEXT_PUBLIC_API_URL=https://fastapi-management-system.onrender.com
```

To use a locally running backend instead:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

**4. Start the development server:**

```bash
npm run dev
```

The app will be available at **<http://localhost:3000>**.

### Build for Production

```bash
npm run build
npm start
```

---

## 🔗 Backend API

The frontend communicates with the following backend endpoints:

| Method                  | Endpoint                          | Description                               |
| ----------------------- | --------------------------------- | ----------------------------------------- |
| `POST`                  | `/login`                          | Log in and receive a JWT token            |
| `POST`                  | `/users/`                         | Register a new user                       |
| `GET`                   | `/posts/`                         | Fetch all posts                           |
| `POST`                  | `/posts/`                         | Create a new post                         |
| `PUT`                   | `/posts/{id}`                     | Edit your post                            |
| `DELETE`                | `/posts/{id}`                     | Delete your post                          |
| `POST`                  | `/vote/`                          | Upvote or remove a vote                   |
| `GET/POST/DELETE`       | `/users/{id}/follow*`             | Follow status and connections             |
| `GET/POST/DELETE`       | `/communities/*`                  | Community discovery and membership        |
| `GET/POST/PATCH/DELETE` | `/posts/{id}/replies*`            | Nested replies                            |
| `GET/POST/PATCH/DELETE` | `/conversations/*`, `/messages/*` | Direct messages                           |
| `GET/POST`              | `/notifications/*`                | Notifications and read state              |
| `WebSocket`             | `/ws/events?token=...`            | Real-time message and notification events |

Full interactive API docs: <https://fastapi-management-system.onrender.com/docs>

Backend repository: [FastAPI-Management-System](https://github.com/shravanvinayhegde/FastAPI-Management-System)

---

## ☁️ Deployment

This frontend is deployed on **Vercel** directly from the `main` branch. Every push triggers an automatic redeploy. See [VERCEL.md](./VERCEL.md) for deployment notes.

To deploy your own fork:

1. Fork this repository
2. Go to [vercel.com](https://vercel.com/) and import your fork
3. Add the environment variable `NEXT_PUBLIC_API_URL` pointing to your backend
4. Vercel auto-detects Next.js — no extra build configuration is needed

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push to your branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📬 Related

- 🔧 **Backend Repo:** [FastAPI-Management-System](https://github.com/shravanvinayhegde/FastAPI-Management-System)
- 📖 **API Docs (Swagger):** [fastapi-management-system.onrender.com/docs](https://fastapi-management-system.onrender.com/docs)
- 🌐 **Live Site:** [voteflow-phi.vercel.app](https://voteflow-phi.vercel.app/)
