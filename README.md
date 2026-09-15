<div align="center">

<img src="https://img.shields.io/badge/FluxHub-Streaming%20Platform-blueviolet?style=for-the-badge&logo=netflix&logoColor=white" alt="FluxHub" />

# FluxHub

**The next-generation movie streaming platform — watch together, chat together.**

[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=flat-square&logo=next.js)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

[Features](#-features) · [Getting Started](#-getting-started) · [Tech Stack](#-tech-stack) · [Roadmap](#-roadmap) · [Contributing](#-contributing)

</div>

---

## 🎬 About FluxHub

FluxHub is a modern, feature-rich movie streaming platform built for the social age. Stream thousands of movies and shows in stunning quality — then kick it up a notch with **Watch Parties**: invite friends, sync your playback, and chat live while you watch. Whether you're across the room or across the world, FluxHub makes it feel like you're on the same couch.

---

## ✨ Features

### 🎥 Streaming
- **HD / 4K Streaming** — Adaptive bitrate streaming for smooth playback on any connection
- **Vast Library** — Browse thousands of movies, series, and originals by genre, mood, or trending
- **Smart Search** — AI-powered search and personalized recommendations
- **Continue Watching** — Pick up exactly where you left off, on any device

### 🎉 Watch Party
- **Synchronized Playback** — Everyone plays, pauses, and seeks in perfect sync — no lag, no spoilers
- **Private Rooms** — Create an invite-only room and share a link with friends
- **Real-time Reactions** — Emoji reactions overlay the player for shared emotional moments
- **Host Controls** — The party host controls playback; guests can request control

### 💬 Live Chat
- **In-Player Chat** — Chat sidebar that stays in sync with the video timestamp
- **Threaded Reactions** — Reply to specific moments in the movie
- **Rich Messages** — GIFs, emojis, stickers, and spoiler-tag support
- **DMs & Friend System** — Connect with fellow cinephiles, follow friends, and message privately

### 👤 User Experience
- **Profiles & Avatars** — Multiple user profiles per account with custom avatars
- **Watchlists** — Save movies and shows to watch later
- **Ratings & Reviews** — Rate and review titles; see what your friends think
- **Parental Controls** — PIN-protected content ratings per profile

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** `>= 18.x`
- **npm**, **yarn**, **pnpm**, or **bun**

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/fluxhub.git
cd fluxhub

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env.local
# → Fill in your API keys and config values in .env.local

# 4. Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see FluxHub in action.

### Environment Variables

| Variable | Description | Required |
|---|---|---|
| `NEXT_PUBLIC_APP_URL` | Public base URL of the app | ✅ |
| `DATABASE_URL` | PostgreSQL connection string | ✅ |
| `NEXTAUTH_SECRET` | Secret for NextAuth.js sessions | ✅ |
| `NEXTAUTH_URL` | Canonical URL for auth callbacks | ✅ |
| `STREAMING_CDN_URL` | CDN endpoint for video delivery | ✅ |
| `PUSHER_APP_ID` | Pusher app ID (for real-time chat) | ✅ |
| `PUSHER_KEY` | Pusher public key | ✅ |
| `PUSHER_SECRET` | Pusher secret key | ✅ |
| `PUSHER_CLUSTER` | Pusher cluster region | ✅ |
| `TMDB_API_KEY` | The Movie Database API key | ✅ |
| `UPLOADTHING_SECRET` | UploadThing secret (for avatars) | optional |

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | [Next.js 15](https://nextjs.org) (App Router) |
| **Language** | TypeScript |
| **Styling** | Tailwind CSS + shadcn/ui |
| **Database** | PostgreSQL via [Prisma ORM](https://prisma.io) |
| **Auth** | [NextAuth.js](https://next-auth.js.org) |
| **Real-time** | [Pusher](https://pusher.com) / WebSockets |
| **Video Player** | HLS.js + custom controls |
| **State Management** | Zustand |
| **Deployment** | [Vercel](https://vercel.com) |

---

## 🗂 Project Structure

```
fluxhub/
├── app/                    # Next.js App Router pages & layouts
│   ├── (auth)/             # Sign in / Sign up flows
│   ├── (main)/             # Authenticated app shell
│   │   ├── browse/         # Movie browsing & discovery
│   │   ├── watch/[id]/     # Video player page
│   │   └── party/[roomId]/ # Watch Party room
│   └── api/                # Route handlers (REST + WebSocket)
├── components/             # Reusable UI components
│   ├── player/             # Video player + controls
│   ├── chat/               # Chat sidebar & messages
│   └── party/              # Watch Party UI
├── lib/                    # Utilities, helpers, constants
├── prisma/                 # Database schema & migrations
├── public/                 # Static assets
└── types/                  # Shared TypeScript types
```

---

## 🗺 Roadmap

- [x] Project scaffolding & design system
- [ ] Authentication (email + OAuth)
- [ ] Movie browsing & TMDB integration
- [ ] Video player with HLS adaptive streaming
- [ ] Watch Party room creation & sync engine
- [ ] Real-time chat & reactions
- [ ] Friend system & DMs
- [ ] Watchlists, ratings & reviews
- [ ] Mobile-responsive design
- [ ] Native mobile apps (React Native)

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place. Any contributions you make are **greatly appreciated**.

1. Fork the repository
2. Create your feature branch (`git checkout -b feat/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feat/amazing-feature`)
5. Open a Pull Request

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for our code of conduct and detailed contribution guidelines.

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.

---

<div align="center">

Made with ❤️ by the FluxHub Team

⭐ **Star this repo if you find it helpful!** ⭐

</div>
