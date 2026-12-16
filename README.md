# nextgen-techservices.com

Statische Website (HTML/CSS/JS, kein Build). Hosting: Cloudflare Pages, Projekt `nextgen-techservices-website` (Git-Anbindung). Jeder Push auf `main` geht live. Build: `mkdir dist && cp *.html _headers dist/ && cp -r fonts dist/`, Ausgabe `dist`.

- Schrift Inter lokal unter `fonts/` (kein Google-Fonts-Abruf)
- Keine Cookies, kein Cookie-Banner
- Kontaktformular: eigener Dienst auf VPS1 (`https://forms.nextgen-techservices.com/api/contact?site=techservices`, Repo vertical-thoron-website, `deploy/contact-form`), Empfänger kontakt@nextgen-techservices.com (weitergeleitet an contact@)
- Sicherheits-Header (CSP, HSTS u. a.) in `_headers`
