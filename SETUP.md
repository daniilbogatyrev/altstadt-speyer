# FeWo Altstadt Speyer – Website

Statische Website (`site/`), ausgeliefert über einen Cloudflare-Worker (Static Assets). Gebucht wird ausschließlich auf Booking.com: Die Website verweist mit Links dorthin. Es gibt keinen Kalender, keine Formulare, keine Cookies.
Kosten: Hosting kostenlos, Domain ca. 5–10 € im Jahr.

## Lokal starten
```
npm install
npm run dev             # http://localhost:8787
```

## Seite bearbeiten
Die Quelle ist `src/index.html` (deutsche Vorlage mit `data-i18n`-Attributen), die Texte stehen in `site/js/i18n.js` (DE/EN/FR/IT).
`python3 tools/build-lang.py` erzeugt daraus `site/index.html`, `site/en/`, `site/fr/`, `site/it/`, `sitemap.xml`, `robots.txt` und `img/og.jpg`.
**Nie** die erzeugten Dateien in `site/` von Hand ändern, sie werden überschrieben.
Rechtstexte: `legal/legal.json` pflegen, dann `python3 tools/build-legal.py` (Impressum und Datenschutz, DE und EN).

## Veröffentlichen
`npm run deploy` (Cloudflare-Zugang: `CLOUDFLARE_API_TOKEN` in `.env`).
Adresse und Indexier-Schalter stehen in `tools/seo.json`: Beim Livegang `site_url` auf die echte Domain setzen und `indexable` auf `true`, neu bauen (`build-lang.py`) und deployen. Dazu die Domain in `wrangler.jsonc` unter `routes` eintragen.

## Logo und Fotos
- `python3 tools/build-logo.py` erzeugt aus `logo/image.png` die freigestellten Logos und Favicons.
- `tools/build-images.sh` erzeugt die Fotos (Quelle: `images/`).

## Bewertungen
Note, Anzahl, Google-Link und Gästezitate stehen in `site/js/reviews-config.js`. Die Award-Bilder entstehen mit `tools/build-awards.sh` aus den Screenshots in `reviews/`.

## Frühere Varianten (Git-Tags)
- `mit-smoobu`: Fassung mit Smoobu-Buchungswidget
- `OHNESMoobu` / `archiv-kostenlos`: Fassung mit eigenem Buchungssystem (Worker, Admin, Stripe, Resend)
