# KELVIN AI — fresh starter

A mobile-first installable PWA starter for daily tasks and separate personal/business KES transaction books.

## Current release
- Responsive dashboard
- Task list
- Personal and business income/expense ledgers
- KES balances and recent activity
- Basic built-in summaries
- Browser speech output (voice availability depends on device)
- JSON and CSV exports
- PWA manifest and service worker

## Important limitations
This starter stores information in the current browser on the current device. It does not yet provide account sign-in, cloud sync, live OpenAI responses, WhatsApp, email, SMS, phone calls, or M-Pesa integration. Do not use it as the only record of important financial information. Export backups regularly.

## Publish from a phone using GitHub Pages
1. Extract this ZIP on a computer, or use a file manager that can extract ZIPs on Android.
2. On GitHub, create a **new public repository** named `kelvin-ai`.
3. Upload the contents of this folder (the files themselves, not the ZIP) to the repository root.
4. Open repository **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. The website address will appear in that Pages section.
7. Open that address in Chrome on Android. Tap the three-dot menu → **Add to Home screen** or **Install app**.

## Next engineering stage
Connect Supabase Auth and database tables with Row Level Security before enabling cloud storage. Keep service-role keys and OpenAI API keys on a server-side function; never put secret keys in browser code.
