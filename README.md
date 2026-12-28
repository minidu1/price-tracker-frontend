# Price Tracker

Checking a product page every day for a price drop is tedious.
This app checks daily and emails you when it reaches your target price.

![Dashboard](screenshots/dashboard.png)
![price history](./screenshots/detail1.png)
![price history](./screenshots/detail2.png)


## Features
- Sign up and log in (JWT in an httpOnly cookie)
- Track a product by link and target price
- Price history chart for each product
- Daily price check with email alerts

## Tech stack
- Frontend: React, Vite, Recharts
- Backend: Node.js, Express, Prisma, PostgreSQL (Supabase)
- Scraping and jobs: Puppeteer, node-cron, Resend

## Run locally
```bash
npm install
npm run dev
```
The backend must also be running.

## Known limitations
- Not deployed yet
- On Resend's free plan, alerts only go to the developer's email
- No refresh tokens: login expires after 7 days