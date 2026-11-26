# SPLASHBot Web v2

Next.js frontend for SPLASHBot, an AI assistant for macroeconomics and market questions. Version 2 adds interactive Plotly charts to chat answers and a reorganised response renderer.

## Features

- Landing page with login and registration
- Chat workspace with session sidebar, history and a chat-mode selector
- Starter and follow-up question suggestions
- PDF and image upload for additional context
- Markdown answers with tables and code highlighting
- Interactive Plotly charts rendered from chart specifications returned by the API, loaded through a small proxy route (`app/api/plotly-proxy`)
- Light and dark themes, responsive layout

## Tech stack

- Next.js 15 (App Router), React 19, TypeScript
- Tailwind CSS and shadcn/ui (Radix UI)
- Zustand stores for auth, chat sessions and UI state
- Plotly (`plotly.js-dist-min`), framer-motion, react-markdown with remark-gfm and rehype-highlight

## Structure

```
app/          pages (landing, login, register, chat) and the plotly proxy route
components/   chat UI including chat-plotly-chart and chat-response-content
hooks/        chat actions, file upload, initial questions
lib/api/      typed client for the backend
lib/store/    Zustand stores
```

## Getting started

```bash
npm install
npm run dev
```

Set `NEXT_PUBLIC_API_BASE` to the SPLASHBot API (see `backend-splashbot.app`) and `NEXT_PUBLIC_FIREBASE_API` to a Firebase web API key. Other scripts: `npm run build`, `npm run start`, `npm run lint`.
