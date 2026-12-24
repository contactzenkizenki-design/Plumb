PLUMB — OFFLINE-FIRST PLUMBING BUSINESS APP

The main application is index.html. It is hosted over HTTPS on Vercel and can be installed from a supported mobile or desktop browser using Install app / Add to Home Screen.

OFFLINE USE
- Open the app online once and sign in.
- PLUMB stores working records in IndexedDB on that device.
- Quotes, invoices, receipts, customers, materials/services, expenses and reports remain available offline.
- Changes sync to the connected Supabase account when the device reconnects.
- Email, WhatsApp sharing, password reset and cloud sync require an internet connection.
- Export a backup regularly. Clearing browser data can remove local-only records that have not synced.

INSTALL
On Android, open the hosted PLUMB website in Chrome, use the browser menu, and choose Install app or Add to Home screen. The service worker caches the app shell and required interface assets so the app can reopen offline after its first successful online load.

UPDATES
The hosted version is updated by deploying a new version of the app. When a user next opens PLUMB while online, the newest app shell is fetched and replaces the cached version. Their locally stored business records are kept separately from the app files.

DATA & SECURITY
Each signed-in account can access only its own records through Supabase row-level security. The browser uses a public publishable key; never place a Supabase service-role or secret key in the HTML. Keep backups because local browser storage is device-specific.

PLUMB is a browser-based installable web app, not a signed Android APK or iOS App Store package.
