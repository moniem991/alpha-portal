ALPHA ADVISORS PORTAL - installable app package

1. HOST IT (free, ~5 minutes) - it must be served over https
   Netlify: go to app.netlify.com/drop and drag this whole folder onto the page.
   (Or GitHub Pages / Vercel: upload the folder contents to the site root.)

2. INSTALL IT
   Windows / Mac: open the site in Chrome or Edge > click the Install icon in the address bar.
   Android: Chrome > menu > Install app.
   iPhone / iPad: Safari > Share > Add to Home Screen.

3. SHARE DATA BETWEEN PARTNERS
   Without setup, each device keeps its own data. To sync everyone:
   create a free Firebase project (Firestore + Anonymous sign-in), then paste its
   web config JSON in the app under "Online Cloud Sync". Do this on every device.

Notes
- The first visit needs internet (Tailwind and fonts load from CDNs); after that the app opens offline.
- To release an update, change the version in sw.js (alpha-portal-v1 > v2) and re-upload.
