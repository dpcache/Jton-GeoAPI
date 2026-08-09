# Jton-GeoAPI 🌍📍

A high-performance, developer-first **Geolocation API Service** built with **Next.js**, **Bun**, **Better Auth**, **Prisma**, and **PostgreSQL**. Features Google OAuth authentication, API key management with rate/usage limits, and local-first geocoding/reverse-geocoding powered by a mockable **Komoot Photon** engine.

---

## ✨ Features

- ⚡ **Bun Runtime & Package Manager** — Blazing fast dependency installation and server execution.
- 🚀 **Next.js 15 (App Router)** — Modern frontend and serverless/edge-ready API routing.
- 🔒 **Better Auth (Google OAuth)** — Modern, secure session management and social login integration.
- 🗄️ **Prisma ORM & PostgreSQL** — Type-safe database queries with custom models for users, sessions, and API keys.
- 🔑 **API Key Management** — Key creation, usage tracking, and rate limiting out of the box.
- 🗺️ **Photon Geolocation API** — Clean forward and reverse geocoding API schema ready to link with self-hosted Komoot Photon instances.

---

## 🛠️ Tech Stack

| Component | Tech |
| :--- | :--- |
| **Framework** | [Next.js](https://nextjs.org/) (App Router) |
| **Runtime & PM** | [Bun](https://bun.sh/) |
| **Auth** | [Better Auth](https://www.better-auth.com/) (Google OAuth) |
| **Database** | PostgreSQL |
| **ORM** | [Prisma](https://www.prisma.io/) |
| **Geo Engine** | [Komoot Photon](https://photon.komoot.io/) (Mocked / Local) |
| **Styling** | Tailwind CSS |

---

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.
