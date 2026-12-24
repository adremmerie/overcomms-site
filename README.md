# overcomms-site

The Overcomms website (overcomms.com). One static page: `public/index.html`.

- Hosting: Cloudflare (Workers static assets, free plan). Every push to `main` redeploys.
- Waitlist: Brevo sign-up form. Paste the form's address into `WAITLIST_ACTION` near the end of `public/index.html`; while it is empty the form runs in preview mode and sends nothing.
- No build step. Edit the HTML, push, done.
