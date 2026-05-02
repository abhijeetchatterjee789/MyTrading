# StockSense India 🇮🇳
### AI-Powered Stock Market Intelligence Platform with Upstox Integration

---

## What This Platform Does
- **Pre-market AI analysis** of Indian stocks (Nifty 500) with entry, SL & target
- **Fundamental + Technical + News + Candlestick** analysis combined
- **Live portfolio sync** from your Upstox account — automatic P&L tracking
- **Capital allocation advice** — intraday / swing / long-term splits
- **Price alerts** and risk management rules

---

## Project Structure
```
stocksense/
├── frontend/
│   └── index.html          ← Complete platform UI
├── backend/
│   ├── server.js           ← Node.js + Express + Upstox API
│   ├── package.json
│   └── .env.example        ← Copy to .env and fill your keys
├── render.yaml             ← One-click Render.com deployment
└── README.md
```

---

## Option A: Use Right Now (Standalone, No Backend)
1. Open `frontend/index.html` directly in any browser
2. All features work except live Upstox sync
3. Add stocks manually in the Portfolio tab
4. All data saves to your browser's localStorage

---

## Option B: Full Deployment on Render.com (FREE — with live Upstox sync)

### Step 1: Get Upstox API Keys
1. Go to https://developer.upstox.com
2. Login with your Upstox account
3. Click "My Apps" → "Create New App"
4. App name: StockSense India
5. Redirect URL: `https://stocksense-india.onrender.com/auth/callback`
   *(Replace with your actual Render URL after Step 3)*
6. Copy your **API Key** and **API Secret**

### Step 2: Push to GitHub
```bash
# In the stocksense folder:
git init
git add .
git commit -m "Initial StockSense India setup"
# Create a new repo on github.com (can be private)
git remote add origin https://github.com/YOUR_USERNAME/stocksense-india.git
git push -u origin main
```

### Step 3: Deploy on Render.com
1. Go to https://render.com → Sign up (free)
2. Click "New +" → "Web Service"
3. Connect your GitHub repo
4. Settings:
   - **Root Directory**: `backend`
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
   - **Region**: Singapore (closest to India)
5. Add Environment Variables:
   ```
   UPSTOX_API_KEY     = your_api_key_here
   UPSTOX_API_SECRET  = your_api_secret_here
   REDIRECT_URI       = https://YOUR-APP-NAME.onrender.com/auth/callback
   NODE_ENV           = production
   PORT               = 3000
   ```
6. Click "Create Web Service"
7. Your URL: `https://stocksense-india.onrender.com` ✅

### Step 4: Update Redirect URI in Upstox
1. Go back to developer.upstox.com → My Apps
2. Edit your app
3. Update Redirect URL to your actual Render URL
4. Save

### Step 5: Connect Upstox
1. Open your Render URL in browser
2. Click "Connect Upstox" button
3. Login with your Upstox credentials
4. Done! Your portfolio syncs automatically ✅

---

## Option C: Run Locally
```bash
cd backend
cp .env.example .env
# Edit .env with your Upstox API keys

npm install
node server.js
# Open: http://localhost:3000
```

---

## Daily Usage
- Open your Render URL every morning **before 9:00 AM IST**
- Click "⚡ Analyse" to run pre-market AI screening
- Go to "AI Picks" tab for today's recommendations
- Click "🔄 Sync from Upstox" to refresh live portfolio
- Check "🔔 Alerts" for price triggers and capital advice

---

## Important Notes
- Upstox access tokens expire daily — the platform uses OAuth so you re-authenticate once per day
- For intraday: always set stop loss before taking position
- AI picks are based on curated data — always do your own research (DYOR)
- Never invest more than you can afford to lose

---

## Support
Built with ❤️ for Indian retail investors.
For issues: check Upstox API docs at https://upstox.com/developer/api-documentation/