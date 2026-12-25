# KOY PIPS SCALPER PRO — EA Manager V1.00

A responsive Supabase-backed admin dashboard for **monitoring only**. It manages licenses and displays MT5 telemetry. It does not execute, modify, or close trades.

## Included
- Admin email/password login through Supabase Auth
- Admin-only license creation, activation and revocation
- One-time ingest token generation (only its SHA-256 hash is stored)
- Supabase Edge Function to validate license/token and receive telemetry
- Overview, account monitoring and activity history
- Mobile responsive UI
- MT5 monitoring integration example

## 1. Create Supabase project
1. Open https://supabase.com/dashboard and create/open your project.
2. Open **SQL Editor** and run all of `sql/schema.sql`.
3. Open **Authentication → Users → Add user** and create your admin email/password.
4. Copy that user's UUID.
5. Run this SQL, replacing the UUID:
   `insert into public.admin_users(user_id) values ('YOUR-AUTH-USER-UUID');`

## 2. Deploy the Edge Function
Install Supabase CLI on a computer, or use a trusted cloud development environment. From this project folder:
```bash
supabase login
supabase link --project-ref YOUR_PROJECT_REF
supabase functions deploy ingest
```
The hosted function uses Supabase's server-side `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` environment variables. Do not place the service-role key in website code or GitHub.

## 3. Configure and run website
```bash
npm install
cp .env.example .env
```
Set values in `.env`:
```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY
```
Then:
```bash
npm run dev
npm run build
```
Deploy the project to Vercel:
- Import the GitHub repository in Vercel.
- Framework preset: Vite.
- Build command: `npm run build`
- Output directory: `dist`
- Add the two `VITE_` environment variables in Vercel Project Settings → Environment Variables.
- Redeploy.

The anon/publishable key is intended for frontend use with RLS enabled. Never use the `service_role` key in frontend code.

## 4. Create a license
1. Sign into the dashboard with the admin account.
2. Choose **License manager → Create license**.
3. Optionally set MT5 login, broker and expiry.
4. Copy the generated license key and ingest token. The token is displayed only once.

## 5. Connect an MT5 EA for monitoring
1. Open the EA source in MetaEditor and merge the functions from `mt5/KOY_Monitor_Integration.mq5`.
2. Set the license key, ingest token and your Supabase function URL in EA inputs.
3. In MT5, open **Tools → Options → Expert Advisors**.
4. Enable **Allow WebRequest for listed URL** and add your project domain:
   `https://YOUR_PROJECT_REF.supabase.co`
5. Compile and attach your EA to a chart.
6. Confirm that new activity appears in the dashboard.

If the EA already has `OnTimer()` or `OnDeinit()`, merge the calls into existing functions; do not create duplicate event handlers.

## Security notes
- Enable MFA for the Supabase admin account.
- Use a unique ingest token for each license and keep it private.
- The Edge Function validates license status, expiry, optional account binding and token hash.
- Admin data access is restricted by RLS and the `admin_users` table.
- Do not share screenshots containing license tokens or account credentials.
- Rotate/revoke a license if its token is exposed.
- Consider rate limiting and retention policies before public production use.

## Current limitations
- The dashboard considers a license online if its latest RUNNING heartbeat is under 90 seconds old.
- It reports account-level balance/equity/profit and chart symbol/timeframe only.
- The integration sample is a module to merge into an existing EA, not a full trading EA.
- Profit is the MT5 account's current floating profit value (`ACCOUNT_PROFIT`), not a verified closed-trade statement.
