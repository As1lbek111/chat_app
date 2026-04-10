# vibe. — Chat App v2

Real-time chat: React + Node.js + Socket.io + SQLite.

---

## Run locally

```bash
# Terminal 1 — backend
cd server
npm install
npm run dev        # → http://localhost:3001

# Terminal 2 — frontend  
cd client
npm install
npm run dev        # → http://localhost:5173
```

---

## Deploy: Railway (server) + Vercel (client)

### Step 1 — Deploy server to Railway

1. Push the whole `chat-app` folder to a GitHub repo
2. Go to railway.app → New Project → Deploy from GitHub
3. Select your repo — set Root Directory to `server`
4. Go to Variables tab and add:

   JWT_SECRET   = any long random string e.g. xK9mP2qL7vR4nW
   CLIENT_URL   = (leave blank for now, fill after Vercel step)
   PORT         = 3001

5. Deploy. Copy your Railway URL: https://your-app.railway.app

### Step 2 — Deploy client to Vercel

1. vercel.com → New Project → same GitHub repo
2. Set Root Directory to `client`, Framework = Vite
3. Add Environment Variable:

   VITE_SERVER_URL = https://your-app.railway.app   (your Railway URL)

4. Deploy. Copy your Vercel URL: https://your-app.vercel.app

### Step 3 — Connect back

1. Railway → your server → Variables
2. Set CLIENT_URL = https://your-app.vercel.app
3. Railway redeploys automatically. Done.

---

## Environment variables

Server (Railway):
  JWT_SECRET   - long random secret for JWT signing (required)
  CLIENT_URL   - your Vercel URL, no trailing slash (required)
  PORT         - defaults to 3001

Client (Vercel):
  VITE_SERVER_URL - your Railway URL, no trailing slash (required)
