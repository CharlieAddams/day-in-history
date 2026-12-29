DAYBOOK — EXTENDED WEBSITE PACKAGE

WHAT'S NEW
- Publishing forms for articles and photographs are placed in a narrow side panel.
- The article feed occupies most of the page width.
- The blog sorts articles by publication date, newest first.
- Home page shows the three newest articles.
- Added a Supabase-ready data layer and database/storage setup script.
- Cookie preferences are granular: essential, analytics and advertising.
- The AdSense script is only injected after advertising consent and only when a publisher ID is configured.

RUN LOCALLY
Open index.html, or preferably serve the folder with VS Code Live Server.

LOCAL DEMO MODE
With empty Supabase settings in config.js, articles and photos are stored in localStorage in the current browser. They are NOT shared with other visitors or devices. Browser storage can be cleared by the user.

ENABLE SHARED PUBLISHING
1. Create a Supabase project at https://supabase.com/.
2. Open the SQL Editor and run schema.sql.
3. In config.js, set supabaseUrl and supabaseAnonKey using the project's Project URL and anon/public key.
4. Configure Supabase Auth and create an editor account before publishing this site publicly.
5. The supplied SQL makes public reading available and restricts article insert/delete and photo upload to authenticated users.
6. For production, add an editor login page and ensure the authenticated Supabase session is used by the app. The demo frontend deliberately does not pretend that a public visitor is an authenticated administrator.
7. For photo uploads, configure Supabase Storage policies and wire the upload flow to the authenticated session. The included schema creates the bucket and policies; this starter front end currently keeps photo upload in local demo mode rather than silently exposing an unauthenticated upload endpoint.

SECURITY
- Never put a Supabase service_role key in browser code.
- The anon/public key is designed for browser use only when Row Level Security policies are correctly configured.
- The current starter package does not include an editor login screen. Add Supabase Auth before enabling public shared editing.
- Do not use the project as a production CMS until editor authentication, upload workflow, backups and access policies have been tested.

COOKIES & ADS
- Consent choices are stored in this browser.
- Analytics loader placeholder is in app.js. Add your analytics provider only in the consent-gated section.
- AdSense requires publisher approval and your own client ID. Add it to config.js after approval. This package does not guarantee AdSense approval or legal compliance; publish an accurate privacy/cookie policy and review local requirements before launch.

HISTORY
- Wikipedia On this day REST endpoint supplies historical highlights and links to the relevant articles.
- Quotes rotate daily from a small sample list; verify quote attributions before commercial use.
