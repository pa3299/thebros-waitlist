# The Bros — Smart Waitlist & Guest Experience (Vercel Deployment)

This folder contains the complete, zero-build frontend suite for **The Bros** (Mar Mikhael & Naccache):
- **Cleaner Console** (Standard, Large Bench, Circular Booth, Combined Table)
- **Host Overrides** (Seat, Call Now, No-Show, Cancel, Add Walk-In)
- **Live Floor-Plan Map** (Cleaner Tap -> WhatsApp Preview -> Customer Pulsing-Green Map + 10:00 Countdown)
- **VIP Wallet Pass** (Apple/Google Wallet card + 100m Geofence Lock-Screen Simulator)

## Deploy to Vercel in 60 Seconds (Free, No Domain Needed)

### Option A: Via GitHub (Recommended)
1. Create a new repository on GitHub (e.g., `thebros-waitlist`).
2. Upload `index.html`, `vercel.json`, and `README.md` to the repository.
3. Go to [vercel.com](https://vercel.com) -> **Add New Project** -> select `thebros-waitlist` -> click **Deploy**.
4. Your live branded URL will be ready immediately: `https://thebros-waitlist.vercel.app`.

### Option B: Direct URL Parameters (for Tablets & Customer Links)
- Mar Mikhael Cleaner Tablet: `https://thebros-waitlist.vercel.app/?branch=marmikhael&view=cleaner`
- Naccache Cleaner Tablet: `https://thebros-waitlist.vercel.app/?branch=naccache&view=cleaner`
- Host Stand Tablet: `https://thebros-waitlist.vercel.app/?branch=naccache&view=host`
- Customer Live Map Link: `https://thebros-waitlist.vercel.app/?view=map&mode=customer&branch=naccache&table=B2&guest=Maya&size=6`
- VIP Wallet Preview: `https://thebros-waitlist.vercel.app/?view=wallet`

## Demo Mode vs. Live n8n Mode
- By default, the app opens in **Demo Mode** (runs locally with sample data so you can pitch immediately).
- Click the **Demo Mode** pill in the top-right corner to switch to **Live n8n** mode, which sends `POST` requests directly to your n8n webhooks (`https://my-automation-brain.onrender.com/webhook/bros-table-ready` and `/bros-host-action`).
