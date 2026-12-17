# KrishiSetu — Local Farmer Market Information System (Supabase Edition)

Built from the Stitch design in `stitch_farmconnect_local_marketplace_system/code.html` using **React 18**, **TypeScript**, **Vite**, **Tailwind CSS**, **React Router**, and **Supabase** (Auth, Postgres with RLS, Storage, and Deno Edge Functions).

## Architecture Overview

- **Frontend Client**: `src/lib/supabase.ts` (`VITE_SUPABASE_URL` + `VITE_SUPABASE_PUBLISHABLE_KEY`, falling back cleanly to clearly labeled local Demo Mode when unconfigured).
- **Services**:
  - `src/services/authService.ts` — Supabase Auth (`signUp`, `signInWithPassword`, `signInWithOAuth`, `resetPasswordForEmail`, `updateUser`, session listener).
  - `src/services/productsService.ts` — `products` CRUD + `product-images` Storage upload & cleanup.
  - `src/services/inquiriesService.ts` — `inquiries` CRUD + validated transitions (`pending` → `accepted`/`rejected`, `accepted` → `completed`).
  - `src/services/savedProductsService.ts` — `saved_products` shortlist management.
  - `src/services/marketDataService.ts` — `market_prices` queries + `market-prices-sync` Edge Function trigger.
  - `src/services/aiAssistantService.ts` — `ai-market-assistant` Edge Function + `ai_feedback` persistence.
  - `src/services/voiceService.ts` — Browser `SpeechRecognition` dictation & `speechSynthesis` TTS playback (`Listen`, `Pause`, `Resume`, `Stop`).
- **Database Migrations & RLS**:
  - `supabase/migrations/202612120001_initial_schema.sql`
  - `supabase/migrations/202612120002_rls_and_storage_policies.sql`
- **Edge Functions**:
  - `supabase/functions/ai-market-assistant/index.ts`
  - `supabase/functions/market-prices-sync/index.ts`

## Setup & Deployment Guide

1. **Create a Supabase project**: Open https://supabase.com/dashboard and create a new project.
2. **Get Project URL & Publishable Key**: Go to **Project Settings → API** and copy the **Project URL** and **Publishable key** (or legacy `anon` public key).
3. **Configure Local Environment Variables**:
   ```bash
   cp .env.example .env.local
   ```
   Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` in `.env.local`. Never commit `.env.local` or put `service_role` / `AI_API_KEY` in frontend env vars.
4. **Apply Database Migrations**:
   Run `supabase/migrations/202612120001_initial_schema.sql` and `supabase/migrations/202612120002_rls_and_storage_policies.sql` in the **Supabase SQL Editor**, or via CLI:
   ```bash
   supabase link --project-ref YOUR_PROJECT_REF
   supabase db push
   ```
5. **Verify Storage Bucket**: Confirm the `product-images` bucket exists under **Storage** (created automatically by migration `202612120001_initial_schema.sql`).
6. **Deploy Edge Functions**:
   ```bash
   supabase functions deploy ai-market-assistant
   supabase functions deploy market-prices-sync
   ```
7. **Set Server-Side Secrets**:
   ```bash
   supabase secrets set AI_PROVIDER=gemini AI_MODEL=gemini-2.0-flash AI_API_KEY=your_key_here
   # Optional official market data feed:
   supabase secrets set MARKET_DATA_API_KEY=your_key MARKET_DATA_BASE_URL=https://api.example.gov/resource
   ```
8. **Run Frontend Locally**:
   ```bash
   npm install
   npm run dev
   ```
9. **Test & Verify**:
   ```bash
   npm run build
   npm run lint
   npm test
   ```
10. **Deploy Website**: Build with `npm run build` and deploy `dist/` to Vercel, Netlify, Cloudflare Pages, or any static host with `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` configured in host env settings.
