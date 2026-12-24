# RKS Media Monitor — Paketë 100% e plotë (pa nevojë për npm install)

Ky arkiv është **plotësisht i pavarur (standalone)**. Të gjitha libraritë e serverit (përfshirë Express) janë të integruara brenda skedarit `app.js`, ndërsa faqja është e ndërtuar gati brenda dosjes `dist/`.

**Nuk ka nevojë për `npm install`, `Run NPM Install`, apo komanda në Terminal!**

## Si ta ngarkosh në cPanel (3 hapa)

1. Hyr në **cPanel → File Manager** dhe shko te dosja e aplikacionit (p.sh. `/home/PERDORUESI/rks-media-monitor`).
2. Ngarko `rks-media-monitor-cpanel.zip` dhe kliko me të djathtën → **Extract**.
   Sigurohu që direkt brenda dosjes të jenë `app.js`, `package.json` dhe `dist/`.
3. Hyr në **cPanel → Setup Node.js App**:
   - **Node.js version**: `18.x`, `20.x` ose `22.x`
   - **Application mode**: `Production`
   - **Application root**: `rks-media-monitor` *(ose rruga e saktë ku ndodhet `app.js`)*
   - **Application URL**: domaini ose nëndomaini juaj
   - **Application startup file**: `app.js`
   - Kliko **Create** (ose **Save** → **Restart**).
   - **NUK ke nevojë të klikosh "Run NPM Install"** — aplikacioni punon menjëherë!

## Përmbajtja e arkivit
- `app.js` — serveri i plotë standalone CommonJS (pa asnjë varësi të jashtme, me lajmet live, treguesit BQK/ASK, proxy-n e fotografive dhe stream-in real-time)
- `dist/` — faqja e ndërtuar gati për shfletues (React + Tailwind + fontet PDF)
- `package.json` — konfigurimi minimal për njohje nga cPanel (pa paketa për instalim)
- `.htaccess` — rregullat Apache për rrugëtimin SPA
- `source/` — kopja e plotë e kodit burimor (për arkiv ose modifikime të mëvonshme)
