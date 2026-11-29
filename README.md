# matte-j.se

Officiell webbplats för artisten, rapparen och konstnären **Matt€ J** (STHLM Inkasso / Gökbot). Statisk ensidig applikation byggd utan ramverk eller byggsteg, hostad på Cloudflare Pages.

**Live:** [https://matte-j.se](https://matte-j.se)

---

## Översikt & Sektioner

* **Navigation:** Responsiv meny för mobil och desktop med ankarlänkar till sidans sektioner.
* **Aktuellt (`#news`):** Nyhetsflöde med datumstämplade inlägg (utställningar, DJ-mixar via SoundCloud-embeds, vinylreleaser och loopande `.webm`-video).
* **Om Matt€ J (`#about`):** Biografi samt inbäddade YouTube-klipp (*Gatuslang avsnitt 115* och musikvideon *Fläk Ut*).
* **Diskografi (`#diskografi`):** Kronologisk katalog från 2000 till idag över soloreleaser och grupprojekt (*Illdåd*, *STHLM Inkasso*, *Onda & Matte J*, *Jansonligan*, *Djupast i Världen* m.fl.) med direktlänkar till Spotify, SoundCloud och Discogs.
* **Konst (`#galleri`):** Horisontellt karusellgalleri för *Toktarotserien* som drivs av scroll-positionen (GSAP ScrollTrigger) samt manuella `Prev`/`Next`-knappar.
* **Kontakt (`#kontakt`):** Kontaktformulär kopplat till Formspree med inbyggt honeypot-fält (`_gotcha`) mot spam.
* **Sidfot (`#links`):** Länkkatalog för musikplattformar, sociala medier och samarbeten (*Galleri Gröna Gumman*, *Mirimal Projects*, *Studio Matiam*).

---

## Teknikstack

* **Markup & Stil:** Semantisk HTML5 (`lang="sv-SE"`) och ren CSS (`/assets/css/style.css`).
* **Animationer:** [GSAP 3.12.5](https://gsap.com/) + `ScrollTrigger` via CDN (parallax-effekter på bakgrunder, fade-in på kort och pinned seamless loop-galleri).
* **SEO & Strukturerad data:** Open Graph, Twitter Cards, canonical-taggar samt `Schema.org` JSON-LD (`@type: "MusicGroup"`).
* **Formulär:** [Formspree](https://formspree.io/) (`POST`).
* **Analys:** Google Analytics 4 (`gtag.js`).
* **Hosting & DNS:** GitHub (`miriambensafiddine/matte-j`) + Cloudflare Pages.

---

## Upphovsrätt & Design

* **Design & Utveckling:** Miriam Bensafiddine / Studio Matiam

* **Innehåll & Verk:** © 2026 MATT€ J. Alla rättigheter förbehållna.
  
---
  
## Filstruktur

```text
/
├── index.html              # Huvudsida med struktur, JSON-LD och GSAP-logik
├── site.webmanifest        # Web App Manifest för favicons/ikoner
├── README.md               # Projektdokumentation
└── assets/
    ├── css/
    │   └── style.css       # Stilmallar och layout
    ├── img/
    │   ├── cropped/        # Målningar ur Toktarotserien (01.png – 12.png)
    │   └── ...             # Omslag, logotyper, favicons och OG-bilder (.webp/.png/.ico)
    └── mov/
        └── vissa_bw_short.webm
---

