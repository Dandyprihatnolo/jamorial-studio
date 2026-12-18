# Studio Desk — Supabase edition

Vite app with Supabase Auth and owner-scoped cloud records. Keep the existing GitHub repository and Vercel project; replace the repository files with this project version and commit to the production branch.

## 1. Supabase setup

1. Open the Supabase project dashboard.
2. In SQL Editor, run `supabase-schema.sql`.
3. In Authentication → Providers, ensure Email is enabled.
4. For a private single-admin app, create the first account through the app's **Create administrator account** button using a username and password. The app internally maps the username to a synthetic Supabase Auth email (`username@studio-desk.local`); no real email inbox is used. In Authentication → Providers → Email, turn **Confirm email** OFF before creating the account.
5. For stricter single-admin operation, turn off public signups after creating the admin account in Authentication settings. Password reset / invite flows can be added separately.

## 2. Local environment

Create `.env.local` in the project root (do not commit it):

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_REPLACE_ME
```

Then run:

```bash
npm install
npm run dev
```

## 3. Deploy to the existing Vercel project

1. Keep the same GitHub repository and Vercel project.
2. Replace the repository contents with this project version (do not delete the repository). Keep any project-specific files you intentionally need.
3. Commit and push to the same production branch (usually `main`).
4. In Vercel → Project → Settings → Environment Variables, add:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_PUBLISHABLE_KEY`
   Apply to Production (and Preview if needed).
5. Redeploy, or push a new commit to trigger deployment. Existing Vercel URL remains attached to the project.

## 4. Import existing browser data

Important: the app's previous data is in browser `localStorage`, not automatically in Supabase. Do not clear browser data.

1. Open the existing deployed app in the same browser profile that contains the old Clients/Documents data.
2. Deploy this version to the same Vercel project and URL.
3. Sign in using the username and password created in the app.
4. Open Settings → Cloud data migration → **Import this browser data to Supabase**.
5. Confirm the import. Check Clients and Documents on a second tab/device after signing in.

The migration reads `sd_clients`, `sd_docs`, `sd_services`, and `sd_settings` from that browser. Import once from the browser that contains the authoritative data. Do not run import from an empty browser.

## Security notes

- Only the Supabase publishable key belongs in the browser. Never put a Supabase secret/service-role key in Vite variables or GitHub.
- `app_records` has Row Level Security enabled. Each signed-in user can access only rows where `owner_id = auth.uid()`.
- This build uses a generic JSON payload table to preserve the current app's document structure while migrating. It is a practical first cloud version; a later normalized schema can split clients, documents, line items, payments, services and settings into separate relational tables.
