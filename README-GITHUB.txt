039 PHOTOS — GITHUB PAGES FRONTEND

FILES
- index.html: existing website UI, retained from the supplied frontend archive.
- config.js: backend URL setting.
- reset.html: static password-reset page for GitHub Pages.

BEFORE PUBLISHING
1. Open config.js.
2. Replace https://PASTE-YOUR-TAB-BACKEND-URL-HERE with the public HTTPS URL of your Flask backend on the Samsung Tab A9. Do not add a trailing slash.
3. Upload these files to the root of your GitHub Pages repository.

IMPORTANT
- Do not upload app.py, databases, media, backups, tokens, or passwords to GitHub.
- The Flask backend must be updated with the matching CORS and cookie settings from the separate backend package.
- Cross-site login uses secure cookies. Some browsers/privacy settings block third-party cookies; this must be tested on your target phones before launch.
- GitHub Pages is public static hosting. It does not run Python/Flask.
