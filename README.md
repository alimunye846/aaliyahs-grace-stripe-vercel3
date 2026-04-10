# Aaliyah's Grace – Stripe Checkout Vercel Package

## What this includes
- React + Vite frontend
- Vercel serverless API for Stripe Checkout Sessions
- Success and cancel pages
- Included public assets
- GBP pricing

## Before deploying
Add these environment variables in Vercel:
- STRIPE_SECRET_KEY
- PUBLIC_BASE_URL

## Deploy
1. Unzip the folder.
2. Upload it to GitHub or import it into Vercel.
3. In Vercel project settings, add:
   - STRIPE_SECRET_KEY = your Stripe live secret key
   - PUBLIC_BASE_URL = your deployed site URL
4. Deploy.

## Local development
- npm install
- npm run dev

## Notes
- This is a real dynamic cart checkout setup.
- It does not use fixed Stripe Payment Links.
