# Postmark Studio

Single-page email campaign composer (static HTML/CSS/JS, no build step).

## Host on GitHub Pages

1. Create a new GitHub repo and push these files to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/postmark-studio.git
   git push -u origin main
   ```
2. In the repo go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
3. The included workflow (`.github/workflows/pages.yml`) deploys on every push.
   Your site will be live at `https://<your-username>.github.io/postmark-studio/`.

(Alternative without Actions: Source = "Deploy from a branch", branch `main`, folder `/ (root)`.)

## Important: demo mode

GitHub Pages serves static files only, so there is no server to send mail.
By default the page runs in **demo mode**: sending is simulated, drafts are not saved, and "Send test email" shows a notice.

To enable real test emails, deploy a backend that exposes `POST /api/send-test`
(JSON: `to, subject, fromName, fromEmail, replyTo, html, text`; reply `{ "ok": true }` or `{ "ok": false, "error": "..." }`)
over **HTTPS**, enable CORS for your Pages origin, then set in `index.html`:

```js
var API_BASE='https://api.yourdomain.com';
```

Never put SMTP or ESP API keys in this repo or in the page. Keep them on the backend.
