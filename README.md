# nextgen-techservices.com

Statische Website (HTML/CSS/JS, kein Build). Hosting: Cloudflare Pages, Projekt `nextgen-techservices-website` (Git-Anbindung). Jeder Push auf `main` geht live. Build: `mkdir dist && cp *.html _headers dist/ && cp -r fonts dist/`, Ausgabe `dist`.

- Schrift Inter lokal unter `fonts/` (kein Google-Fonts-Abruf)
- Keine Cookies, kein Cookie-Banner
- Kontaktformular: eigener Dienst auf VPS1 (`https://forms.nextgen-techservices.com/api/contact?site=techservices`, Repo vertical-thoron-website, `deploy/contact-form`), Empfänger kontakt@nextgen-techservices.com (weitergeleitet an contact@)
- Sicherheits-Header (CSP, HSTS u. a.) in `_headers`

## Änderungen und Livegang

**`main` ist live.** Cloudflare Pages veröffentlicht jeden Stand auf `main` nach ein bis drei Minuten auf nextgen-techservices.com. Deshalb gilt seit 17.12.2026:

1. Nie direkt auf `main` pushen und nie automatisch mergen. Der Merge-Bot der Organisation (NextGen Equity Bot) lässt dieses Repo seit 17.12.2026 aus (`MANUAL_MERGE_REPOS` in `ops/automerge/automerge.py`, Repo mass-mail-infra), und der Auto-Merge von GitHub ist ausgeschaltet. Beides bleibt so.
2. Änderungen kommen auf den Branch `dev`, direkt oder über einen eigenen Branch, der nach `dev` gemergt wird.
3. Vorschau prüfen: https://dev.nextgen-techservices.com (nur mit dem Microsoft-Login von NextGen). Cloudflare baut `dev` nach jedem Push neu. Auch die `pages.dev`-Adressen des Projekts liegen hinter diesem Login (Cloudflare Access, nur Konten @nextgen-equity.com).
4. `dev` wird erst nach ausdrücklicher Freigabe durch einen Menschen aus dem Team per Pull Request nach `main` gemergt.
5. `dev` ist ein dauerhafter Branch und wird nach einem Merge nicht gelöscht („Automatically delete head branches“ ist in den Repo-Einstellungen aus).
6. Keine weiteren Deploy-Dienste (zum Beispiel Vercel) an dieses Repo anbinden. Sie würden Vorschauen außerhalb des Logins veröffentlichen.

Wer mergen möchte, bekommt vorher diesen Hinweis: „Ein Merge auf `main` ist nach ein bis drei Minuten öffentlich online.“ Das gilt für Menschen und für KI-Agenten (siehe `CLAUDE.md` und `AGENTS.md`).

Das Kontaktformular der Vorschau nur bewusst testen.
