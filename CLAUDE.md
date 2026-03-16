# Portfolio – Eliška Soukupová
## Technická dokumentace pro Claude Code

---

## Přehled projektu

Jednoduchý **single-page HTML portfolio web** pro UX/UI designérku. Žádný build systém, žádné závislosti — čistý HTML + CSS + vanilla JS v jednom souboru `index.html`.

**Cíl webu:** Prezentace 3 případových studií pro akademické a firemní hiring committee. Důraz na systémové myšlení, ne estetiku.

**Cílová pozice:** ICS MU (Institute of Computer Science, Masaryk University) — komplexní informační systémy.

---

## Struktura souborů

```
portfolio/
├── index.html          ← JEDINÝ soubor, vše je uvnitř
├── img/
│   ├── evolveum-preview.png    ← screenshot projektu 1 (přidat)
│   ├── icz-preview.png         ← screenshot projektu 2 (přidat)
│   └── medtrack-preview.png    ← screenshot projektu 3 (přidat)
└── CLAUDE.md           ← tento soubor
```

> **Důležité:** Celý web žije v `index.html`. CSS je v `<style>` tagu, JS v `<script>` tagu na konci. Nerozděluj do separátních souborů, pokud o to není explicitně požádáno.

---

## Design systém

### Barvy (CSS custom properties)

```css
--navy: #0D1B2A          /* hlavní pozadí */
--navy-mid: #1A2E42      /* pozadí karet, about sekce */
--navy-light: #243B55    /* pozadí image oblasti */
--pink: #E8407A          /* primární akcent, CTA, labely */
--pink-light: #F472A0    /* hover stav pro pink */
--pink-muted: #F4C0D1    /* focus texty, podnadpisy */
--cream: #F5F0E8         /* primární text na tmavém pozadí */
--text-muted: #8FA3B8    /* sekundární text, popisky */
--border: rgba(245,240,232,0.12)       /* jemné orámování */
--border-strong: rgba(245,240,232,0.25) /* zvýrazněné orámování */
```

### Typografie

| Font | Použití | Váha |
|------|---------|------|
| DM Serif Display | Velká nadpisy (hero, sekce), italic akcenty | 400 regular + italic |
| DM Mono | Labely, metadata, tagy, kód | 400, 500 |
| Instrument Sans | Běžný text, body, navigace | 400, 500, 600 |

**Pravidla:**
- Velké nadpisy: `font-family: 'DM Serif Display'` + `<em>` pro pink italic
- Malé labely a metadata: `font-family: 'DM Mono'` + `letter-spacing: 0.08em+`
- Body text: `Instrument Sans` + `line-height: 1.8–1.9`

### Spacing

- Sekce padding: `120px 60px` (desktop) → `80px 24px` (mobil <900px)
- Karty padding: `56px 48px`
- `max-width: 1100px` pro hlavní content

---

## Architektura stránky

### Sekce (v pořadí)

```
1. <nav>           — fixní navigace
2. <section.hero>  — hero s jménem a bio
3. <section#work>  — 3 případové studie
4. <section#about> — o mně + skills + timeline
5. <section#contact> — kontaktní sekce
6. <footer>        — copyright
```

### Navigace
- Fixní, `backdrop-filter: blur(12px)`, průhledné navy pozadí
- Logo `.nav-logo` vlevo (pink, DM Mono, uppercase)
- Links vpravo: Projekty → #work, O mně → #about, Kontakt → #contact
- JS aktivní stav: mění barvu linku podle aktuální sekce při scrollu

---

## Případové studie — struktura

Každá případová studie (`<article class="case-study">`) má tuto strukturu:

```html
<article class="case-study reveal" id="csN">

  <!-- LEVÁ polovina: text -->
  <div class="case-study-content">
    <div>
      <div class="cs-meta">
        <span class="cs-number">0N</span>
        <span class="cs-tag">Kategorie</span>
      </div>
      <h2 class="cs-title">Název projektu</h2>
      <p class="cs-company">Role · Období · Typ</p>
      <p class="cs-focus">Klíčové oblasti</p>
      <div class="cs-body">
        <p>Text...</p>
      </div>
    </div>
    <a href="#csN" class="cs-read-more" onclick="toggleDetail('csN')">
      <span id="csN-link-text">Číst celou studii</span> ↓
    </a>
  </div>

  <!-- PRAVÁ polovina: obrázek -->
  <div class="cs-image-area">
    <!-- MOŽNOST A: placeholder (default) -->
    <div class="cs-image-placeholder">
      <svg>...</svg>
      <span>Vložte screenshot projektu</span>
    </div>

    <!-- MOŽNOST B: reálný obrázek (odkomentovat) -->
    <!-- <img src="img/projekt-preview.png" alt="Popis"> -->
  </div>

  <!-- ROZBALITELNÝ DETAIL (skrytý, toggle via JS) -->
  <div class="cs-detail" id="csN-detail">
    <div class="cs-detail-grid">
      <div class="cs-detail-block">
        <h4>Kontext & výzva</h4>
        <p>...</p>
      </div>
      <div class="cs-detail-block">
        <h4>Přístup & rozhodnutí</h4>
        <p>...</p>
      </div>
      <div class="cs-detail-block">
        <h4>Reflexe</h4>
        <p>...</p>
      </div>
    </div>
  </div>

</article>
```

### Layout pravidla pro případové studie
- Layout: `grid-template-columns: 1fr 1fr`
- Liché studie: text vlevo, obrázek vpravo
- Sudé studie: obrázek vlevo, text vpravo (via `direction: rtl` na `.case-study:nth-child(even)`)
- Na mobilu (<900px): jednosloupcové, obrázek pod textem

---

## Jak přidat obrázky do případových studií

### Krok 1: Připrav obrázek
- Formát: JPG nebo WebP (PNG je příliš velké)
- Doporučené rozměry: **1200 × 900px** nebo větší, poměr ~4:3
- Pojmenuj soubor popisně: `evolveum-mapping-simulation.jpg`
- Ulož do složky `img/`

### Krok 2: Odkomentuj img tag v HTML

Najdi placeholder pro daný projekt:
```html
<!-- <img src="img/evolveum-preview.png" alt="MidPoint Mapping Simulation"> -->
```

Odkomentuj a uprav cestu:
```html
<img src="img/evolveum-mapping-simulation.jpg" alt="MidPoint Mapping Simulation">
```

### Krok 3: Skryj placeholder
Smaž nebo skryj `<div class="cs-image-placeholder">` — obrázek ho automaticky překryje přes `position: absolute; inset: 0`.

### Projektové ID a doporučené názvy souborů

| ID | Projekt | Doporučený název |
|----|---------|-----------------|
| cs1 | Evolveum — MidPoint | `evolveum-preview.jpg` |
| cs2 | ICZ — Nemocniční IS | `icz-preview.jpg` |
| cs3 | MedTrack | `medtrack-preview.jpg` |

---

## JavaScript funkce

### `toggleDetail(id)`
Rozbalí/skryje detailní panel případové studie.

```javascript
toggleDetail('cs1')  // rozbalí studii 1
toggleDetail('cs2')  // rozbalí studii 2, zavře ostatní
```

**Chování:**
- Vždy zavře všechny ostatní studie před otevřením nové
- Změní text odkazu: "Číst celou studii" ↔ "Zavřít"
- Scrolluje na začátek studie po otevření (300ms delay)

### Scroll reveal (`.reveal`)
Elementy s třídou `.reveal` se zobrazí s fade-in animací při vsršení do viewportu. Staggered delay 80ms mezi elementy ve stejném viewportu.

### Aktivní navigace
Event listener na `scroll` — zvýrazní aktivní sekci v navigaci změnou barvy linku z `--text-muted` na `--cream`.

---

## Responsivita

Breakpoint: **900px**

```css
@media (max-width: 900px) {
  nav: padding 16px 24px
  section: padding 80px 24px
  .case-study: grid-template-columns: 1fr (jednosloupcové)
  .case-study:nth-child(even): direction: ltr (reset alternating)
  .cs-image-area: min-height: 260px
  .about-grid: grid-template-columns: 1fr
  .cs-detail-grid: grid-template-columns: 1fr
}
```

---

## Časté úpravy

### Změna textu v hero sekci
```html
<!-- Jméno -->
<h1 class="hero-name">Eliška<br><em>Soukupová</em></h1>

<!-- Podtitulek -->
<p class="hero-subtitle">Systémové myšlení<br>v komplexním designu</p>

<!-- Bio text -->
<p class="hero-bio">...</p>
```

### Přidání nové případové studie (4. projekt)
1. Zkopíruj blok `<article class="case-study">` v `#work` sekci
2. Změň `id="cs3"` → `id="cs4"`, všechny reference na `cs4`
3. Aktualizuj `cs-number` na `04`
4. Vyplň obsah
5. Přidej obrázek do `img/`

### Změna primární barvy (pink → jná barva)
Stačí změnit `--pink` a `--pink-light` v `:root`. Vše ostatní se aktualizuje automaticky.

### Přidání dalšího jazyka
Aktuálně: čeština. Pro anglickou verzi doporučuji duplikovat soubor jako `index-en.html` a přidat language toggle do navigace.

---

## Kontaktní informace (aktualizovat dle potřeby)

```
Email:   eliska.soukupova.job@gmail.com
Telefon: +420 731 893 227
Město:   Brno, CZ
LinkedIn: (přidat odkaz)
Behance:  (přidat odkaz)
```

Najdeš je v sekci `#contact` a `<footer>`.

---

## Fonty — fallback

Pokud Google Fonts selže (offline, GDPR blokace), použijí se systémové fonty:
- Serif: `Georgia, 'Times New Roman', serif`
- Mono: `'Courier New', Courier, monospace`
- Sans: `system-ui, -apple-system, sans-serif`

Pro GDPR-compliant verzi (bez Google Fonts) stáhni fonty z [Google Fonts](https://fonts.google.com/) a hostuj lokálně v `fonts/`.

---

## Deployment

Web je **čistý statický HTML** — žádný build, žádný server.

**GitHub Pages:**
```bash
git init
git add .
git commit -m "Initial portfolio"
git remote add origin https://github.com/username/portfolio.git
git push -u origin main
# → Settings → Pages → Deploy from main branch
```

**Netlify / Vercel:**
Stačí drag & drop složky na netlify.com/drop

**Vlastní hosting:**
Nahraj `index.html` + `img/` složku přes FTP.

---

## Co NEDĚLAT

- ❌ Nerozděluj CSS do separátního souboru (zbytečná komplexita pro single-page web)
- ❌ Nepřidávej JavaScript frameworky (React, Vue) — není potřeba
- ❌ Neměň `direction: rtl` hack na `.case-study:nth-child(even)` bez testování — alternating layout závisí na něm
- ❌ Neodstraňuj `position: relative; z-index: 1` z `.hero-inner` — hero má pseudo-elementy s absolutní pozicí

---

*Dokumentace generována: 2025 | Verze portfolia: 1.0*
