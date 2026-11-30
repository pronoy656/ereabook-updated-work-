<div align="center">

# 🎓 Fixpair

**Find and book consultants, join real-time audio/video calls with live transcription, and pay per minute.**

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss)](https://tailwindcss.com)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-realtime-010101?logo=socket.io)](https://socket.io)
[![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-black?logo=vercel)](https://ereabook-updated-work.vercel.app)

### 🌐 [Live Demo](https://ereabook-updated-work.vercel.app)

![Fixpair hero](https://image.thum.io/get/width/1200/https://ereabook-updated-work.vercel.app/)

</div>

---

## ✨ Features

- 👥 **Three roles, one platform** — dedicated experiences for Customers, Consultants, and Admins
- 🔍 **Expert discovery & booking** — browse consultant profiles and book consultations with per-minute pricing
- 📞 **Real-time audio/video calls** — live consultations powered by the Agora RTC SDK
- 📝 **Live transcription & reports** — calls are transcribed live; consultants deliver summarized reports after each session
- 📊 **Consultant workspace** — requests, availability, earnings tracking, and report management
- 🛡️ **Admin dashboard** — users, payments, reports, live session monitoring, support tickets, and platform charts
- 🔐 **Full authentication** — sign in, email verification, password reset, JWT sessions
- 🔔 **Push notifications** — Firebase Cloud Messaging for booking and session updates
- 🌍 **Multilingual UI** — locale-based routing with next-intl
- ⚡ **Real-time updates** — Socket.IO keeps bookings, calls, and notifications in sync

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, Turbopack), React 19, TypeScript |
| Styling | Tailwind CSS v4, shadcn/ui, Radix UI |
| Real-time | Socket.IO, Agora RTC SDK |
| API & Auth | Axios (REST), JWT, Firebase (auth & push notifications) |
| i18n | next-intl |
| Charts | Recharts |
| Testing | Playwright (E2E) |
| Deployment | Vercel, GitHub Actions CI/CD |

## 🚀 Getting Started

```bash
# clone the repository
git clone https://github.com/pronoy656/ereabook-updated-work-.git
cd ereabook-updated-work-

# install dependencies
npm install

# configure environment variables
cp .env.example .env.local

# run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

Required environment variables (see `.env.example`):

- `NEXT_PUBLIC_API_URL` — backend API base URL
- `NEXT_PUBLIC_AGORA_APP_ID` — Agora app ID for audio/video calls
- `NEXT_PUBLIC_FIREBASE_*` — Firebase keys for auth and push notifications

| Script | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run test:e2e` | Run Playwright E2E tests |

## 📁 Project Structure

```
src/
├── app/
│   ├── experts/             # expert discovery & profiles
│   ├── call/                # live audio/video call page
│   └── [locale]/
│       ├── (auth)/          # sign in, verify, password reset
│       ├── (consultant)/    # consultant workspace
│       └── (admin)/         # admin dashboard
├── components/              # reusable UI components
├── context/                 # React context providers
├── hooks/                   # custom hooks
├── i18n/                    # next-intl setup
├── lib/                     # API clients & utilities
├── types/                   # TypeScript types
└── middleware.ts            # route protection
```

## 👨‍💻 Author

**Pronoy Pal** — Frontend Developer
GitHub: [@pronoy656](https://github.com/pronoy656)
