# Insurance Monday Angebotsplattform · Konfigurator 2.0

Partner-Version des Leistungskonfigurators für **Insurance Monday**:
Podcast-Formate zuerst, danach die drei Magazin-Leistungen des
Kooperationspartners VersicherungsTech Magazin (Mediadaten 2026). Design im
Cover-Blue-Look des Podcasts (#18387f, #4b6fbe, Weiß) mit Skyline-Hero und
Studio-Layer (GSAP, three.js).

## Zusammenspiel mit dem VTM-Repo

**Leistungen, Preise und Detailtexte werden nicht hier gepflegt.** Single
Source of Truth ist `catalog.json` im Repo `VTM-Angebotsplattform`. Nach einer
Änderung dort ausführen:

```bash
# im VTM-Repo-Root, IM-Repo liegt daneben:
node scripts/sync-catalog.mjs ../inmo-angebotsplattform
```

Das Skript aktualisiert in beiden Seiten den JS-Katalog
(`CATALOG:BEGIN/END`), die statisch vorgerenderten Karten in den
`config-grid`-Containern und die Detailblöcke (`leistung-details`). Die
Reihenfolge der Gruppen bestimmt `data-catalog-order` am `<body>`
(hier: `podcast,vtm`).

## Leistungen

- **Podcast · Insurance Monday**: Quartalssponsoring 30.000 € pro Quartal,
  Podcast-Episode 3.500 €, Pre-Roll-Paket 2.500 € (3 Episoden).
- **Magazin-Leistungen · VersicherungsTech Magazin**: Themenkampagne 9.000 €
  einmalig, Führungskräfte-Kommunikation 1.500 € pro Monat je Führungskraft
  (Führungskräfte × Monate), Themenpartnerschaft 36.000 € pro Jahr.

Alle Preise netto zuzüglich gesetzlicher Umsatzsteuer. Jahresprogramme,
Presets und Staffelrabatte gibt es seit Version 2.0 nicht mehr.

## Aufbau der Seite

Hero (Skyline, Podcast-Formate direkt übernehmbar) → Kooperation (Podcast
trifft Fachmagazin) → Konfigurator (Podcast, dann Magazin-Leistungen,
Sticky-Zusammenfassung) → Reichweite (Bento) → Magazin-Leistungen im Detail
(drei Karten plus Leistungsumfang aus den Mediadaten) → FAQ → Anfrage.

## Formular

Gleiche Formspree-ID wie VTM (`https://formspree.io/f/mzdnvzqq`), Payload mit
`quelle: "Insurance Monday"`, Betreff-Prefix `[IM Angebotsplattform]`,
mailto-Fallback an info@insurancemonday.de. Persistenz der Auswahl über
`localStorage` (`im-konfigurator-v2`).

## Branding und Medien

Podcast-Cover (`assets/im-cover.jpg`) als Bildmarke in Navigation, Footer,
Favicon, Koop-Sektion und Kontakt-Panel, OG-Bild `assets/og-image.jpg`.
VTM-Icon (`assets/vtm-logo-color.png`) markiert den Kooperationspartner.
Hero-Video (`assets/hero-loop.webm`/`.mp4`), Skyline (`hero-master.webp`)
und Motive liegen lokal; `assets/vendor/` enthält gsap, ScrollTrigger und
three.js.

## Deployment

Vorschau: GitHub Pages (Branch `main`, Root) unter
maxhemp.github.io/inmo-angebotsplattform, mit `noindex`. Zum Livegang:
Custom Domain `angebote.insurancemonday.de` eintragen (DNS: CNAME `angebote`
→ `maxhemp.github.io`), „Enforce HTTPS" aktivieren und das
`robots`-`noindex`-Meta in `index.html` entfernen.
