PLUMP — OFFLINE QUOTE STUDIO

START HERE
Open index.html in a modern browser to use it immediately. Your quotes, invoices, services, business profile, payment records, expenses and notes are stored locally on that device/browser. No account or API key is required. Export backups regularly in Settings.

INSTALL / PWA OFFLINE MODE
The app itself runs offline on the device and stores each business's own actual records. On Android/iPhone, users can open index.html in a browser for direct use. For an app-like install with service-worker caching, first serve/host this folder over HTTPS (or localhost during development), open it in Chrome/Edge, and choose Install app / Add to Home Screen. Service workers are blocked on file://. Localhost is only reachable on the same device unless the seller sets up a LAN server; HTTPS hosting is the simplest buyer install route. Sending a quote as an email or WhatsApp message requires those services and internet; the app can generate/print the quote offline, and queue/prepare sharing when connectivity is available.

SELLING THROUGH SELAR
Create a digital product on Selar and upload this entire ZIP as the downloadable product. Test the buyer flow on real Android and iPhone devices, and configure a public HTTPS installation page/server if your customers are not comfortable unzipping files. A ZIP of web files is not a signed native APK/IPA and this package does not include an app-store build. Describe that the buyer receives a self-contained offline-first browser app. Buyers unzip it and open index.html, or host the folder on HTTPS to install it as a PWA. Include this README in the product download. Selar listing, pricing, checkout, tax and refund settings are configured in the seller's own Selar account; this package does not create or publish a Selar listing.

IMPORTANT
Data stays in the browser's local storage; it is not automatically synced between devices. Users should export backups and keep them safe. Clearing browser data may erase local records. The Plump helper answers from the user's local profile, price list, quotes and saved notes; it is a deterministic offline assistant, not a cloud generative AI model.
