# Video Streaming Platform

A full-stack, YouTube-inspired video streaming application — React 18 frontend backed by an Express.js proxy server. Built to demonstrate real-world frontend engineering patterns: performance-conscious data fetching, scalable state management, and clean separation between client and API layers.

**[Live Demo →](https://youtube-frontend-2vfj.onrender.com/)**

---

## Highlights

- **Debounced search with Redux cache** — Typing in the search bar is debounced before hitting the autocomplete endpoint, then results are cached in Redux so repeated queries return instantly with zero network calls.
- **Recursive comments** — `VideoComments` renders itself to handle arbitrarily nested reply threads in a single component.
- **Live chat with bounded queue** — Chat messages are pushed into a Redux slice that caps the visible history, preventing unbounded growth during long sessions.
- **Express proxy for autocomplete** — The Google search-suggest endpoint isn't CORS-friendly from the browser, so a thin Express service proxies it. Keeps the frontend free of CORS hacks and centralizes outbound search traffic.
- **Responsive UI** — Mobile-first Tailwind layout with collapsible sidebar and adaptive video grid.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, React Router 6, Redux Toolkit, Tailwind CSS |
| Backend | Node.js, Express.js, CORS, dotenv |
| External APIs | YouTube Data API v3, Google Suggest Queries |
| Hosting | Render |

## Engineering Decisions

- **Redux Toolkit over Context API** — RTK was chosen for predictable state transitions, devtools support, and the slice pattern's separation of concerns once the app grew to four slices (search, sidebar, video list, chat).
- **Proxy only what you must** — The YouTube Data API supports CORS and is called directly from the browser; only Google's autocomplete endpoint needs proxying. The backend stays minimal — one route, ~25 lines.
- **Polling-style live chat** — The chat feed is driven by a `setInterval` that dispatches synthetic messages, simulating the cadence of a live stream. The transport is isolated in the component, so swapping in WebSockets later is a one-file change.
- **Bounded chat history** — `chatSlice` trims the array on every insert to keep the DOM small and the scroll container responsive.

## Repository Layout

```
.
├── src/                       # React frontend
│   ├── components/
│   │   ├── Navbar, SideBar, MainContainer, Body
│   │   ├── VideoList, VideoCard, WatchPage
│   │   ├── VideoComments        (recursive)
│   │   └── LiveChat, ChatMessage
│   └── utils/
│       ├── store.js             # Redux store
│       ├── searchSlice.js       # Search-result cache
│       ├── chatSlice.js         # Bounded chat queue
│       ├── sideBarSlice.js
│       └── videoListSlice.js
├── backend/                   # Express proxy server
│   ├── index.js                 # /search/:query → google suggest
│   └── package.json
├── public/
└── package.json               # Frontend
```

## Running Locally

**1. Backend (search proxy)**

```bash
cd backend
npm install
npm start                  # listens on PORT (default 8080)
```

**2. Frontend**

In a separate terminal, from the repo root:

```bash
npm install
npm start                  # CRA dev server on :3000
```

**3. Environment variables**

Frontend (`.env` in repo root):

```
REACT_APP_YOUTUBE_APIKEY=<your-youtube-data-api-v3-key>
REACT_APP_BACKEND_URL=http://localhost:8080
```

Backend uses `PORT` (optional, defaults to 8080).

## What I'd Build Next

- Migrate live chat from simulated polling to WebSockets with presence indicators
- Infinite scroll on the home feed using `IntersectionObserver`
- Persist the search cache to `localStorage` with TTL eviction
- Move the YouTube Data API call behind the backend so the API key never ships to the client
- Unit tests for the recursive comment renderer and the debounced search hook
