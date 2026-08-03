# Insurance Monday Angebotsplattform

Partner-Version des VTM-Leistungskonfigurators für **Insurance Monday**
– identische Leistungen und Preise, helles Design in den IM-Markenfarben (#18387f, #4b6fbe, Weiß),
Podcast-Leistungen zuerst.

## Zusammenspiel mit dem VTM-Repo

**Leistungen und Preise werden nicht hier gepflegt.** Single Source of
Truth ist `catalog.json` im Repo `VTM-Angebotsplattform`. Nach einer
Preis- oder Leistungsänderung dort ausführen:

```bash
# im VTM-Repo-Root, IM-Repo liegt daneben:
node scripts/sync-catalog.mjs ../im-angebotsplattform
```

Das Skript aktualisiert in beiden Seiten den JS-Katalog und die
statisch vorgerenderten Karten. Die Reihenfolge der Gruppen bestimmt
das `data-catalog-order`-Attribut am `<body>` jeder Seite
(hier: `podcast,reichweite,content,anfrage`).

## Unterschiede zur VTM-Seite

- **Design**: helles Theme in den Markenfarben #18387f/#4b6fbe/Weiß (CSS-Waveform im Hero,
  Equalizer-Animation) als Override-Layer am Ende des `<style>`-Blocks –
  Basis-System und Funktionalität sind identisch mit der VTM-Seite.
- **Reihenfolge**: Podcast & Audio zuerst, dann Magazin-Leistungen.
- **Formular**: gleiche Formspree-ID wie VTM (Postfach info@), aber
  mit `quelle: "Insurance Monday"` im Payload und Betreff-Prefix
  `[IM Angebotsplattform]`.
- **Branding**: echtes Podcast-Cover (`assets/im-cover.jpg`) als
  Bildmarke in Navigation, Footer, Favicon, Koop-Sektion und
  Kontakt-Panel sowie als OG-Vorschaubild (`assets/og-image.jpg`,
  Cover auf Blau-Verlauf). Der VTM-Icon (`assets/vtm-logo-color.png`)
  markiert den Kooperationspartner in Koop-Sektion und Footer-Link.
  Alle Varianten sind als optimierte **Data-URIs** direkt in
  `index.html` eingebettet (keine externen Bild-Requests); bei einem
  Logo-Update die Originale in `assets/` ersetzen und die Base64-Werte
  neu erzeugen (Nav/Koop 144 px, Favicon 64 px, VTM-Kachel auf Weiß).

## Deployment

GitHub Pages (Branch `main`, Root), Custom Domain
`angebote.insurancemonday.de` (siehe `CNAME`), DNS: CNAME-Record
`angebote` → `maxhemp.github.io`, danach „Enforce HTTPS" aktivieren.

## Medien

Hero-Video-Loop und Motive laden lokal aus `assets/` mit CDN-Fallback.
Der Workflow `.github/workflows/fetch-assets.yml` lädt die generierten
Dateien einmalig vom Higgsfield-CDN (manuell über den
„Run workflow"-Button starten).

## Studio-Layer (Scrollytelling & 3D)

`assets/vendor/` enthält gsap.min.js, ScrollTrigger.min.js sowie
three.module.min.js + three.core.min.js (lokal gevendort, kein CDN).
GSAP treibt Scroll-Progress, Hero-Parallax, Wort-Reveals der
Headlines, Karten-Stack-Dimmen und Kennzahlen-Count-ups; three.js
rendert ein subtiles Punktewellen-Feld im Hero (nur Desktop ≥1024px,
pausiert außerhalb des Viewports). Alles respektiert
prefers-reduced-motion und degradiert ohne JavaScript vollständig.
