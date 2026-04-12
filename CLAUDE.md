# Portfolio – Eliška Soukupová
## Technická dokumentace pro Claude Code

---

## REFERENČNÍ DESIGN: ljubomir.design

Toto portfolio je inspirováno webem https://www.ljubomir.design
Níže je přesný popis toho, co tento web vizuálně a technicky dělá —
Claude Code má nakódovat ekvivalent pro Elišku.

---

## VIZUÁLNÍ STYL — přesný popis

### Barvy
```css
--bg:           #111111   /* téměř černé pozadí celé stránky */
--bg-card:      #1a1a1a   /* mírně světlejší pro karty services */
--white:        #ffffff   /* veškerý text */
--white-muted:  rgba(255,255,255,0.55)  /* popisky, subtext */
--blue:         #4F6EF7   /* JEDINÝ barevný akcent — CTA button */
--border:       rgba(255,255,255,0.08)  /* jemné linky mřížky a karet */
```

### Typografie
- **Jediný font:** `Inter` (Google Fonts) — všude, žádné mixování
- Váhy: 400 regular, 500 medium, 600 semibold
- Hero nadpis: `font-size: clamp(48px, 6vw, 80px)`, `font-weight: 600`, `line-height: 1.1`
- Sekční nadpisy (Services, Work...): `font-size: clamp(40px, 5vw, 64px)`, `font-weight: 600`
- Body text: `font-size: 16px`, `font-weight: 400`, `line-height: 1.6`, barva `--white-muted`
- Navigace: `font-size: 15px`, `font-weight: 400`, barva `--white-muted`
- Malé labely (tagy): `font-size: 13px`, `letter-spacing: 0.02em`

### Pozadí — klíčový vizuální prvek
Celé pozadí má **jemnou grid mřížku** z tenkých linek:
```css
background-color: #111111;
background-image:
  linear-gradient(rgba(255,255,255,0.04) 1px, transparent 1px),
  linear-gradient(90deg, rgba(255,255,255,0.04) 1px, transparent 1px);
background-size: 80px 80px;
```
Mřížka je subtilní — sotva viditelná, ale dává hloubku.

---

## ARCHITEKTURA STRÁNKY

### Sekce v pořadí (single-page, scroll)

```
1. <nav>              — fixní navigace
2. #hero              — fullscreen hero s inline fotkou
3. #featured-work     — 3 karty projektů s metrikami
4. #services          — 2×2 grid případových studií
5. #results           — scrollující ticker s projekty
6. #faq               — FAQ accordion
7. #contact-cta       — CTA sekce
8. <footer>           — 3 sloupcový footer
```

---

## SEKCE 1: NAVIGACE

**CSS:**
- `position: fixed`, `top: 0`, `z-index: 100`
- `background: rgba(17,17,17,0.8)`, `backdrop-filter: blur(12px)`
- `border-bottom: 1px solid rgba(255,255,255,0.08)`
- padding: `20px 48px`
- Logo: bílý text, `font-weight: 500`
- Links: `rgba(255,255,255,0.55)`, hover → `white`, transition `0.2s`

```html
<nav>
  <a href="/" class="nav-logo">eliska.design</a>
  <ul class="nav-links">
    <li><a href="#work">Projekty</a></li>
    <li><a href="#about">O mně</a></li>
    <li><a href="#contact">Kontakt</a></li>
  </ul>
</nav>
```

---

## SEKCE 2: HERO

**Klíčový efekt:** Obrovský bílý text přes celou šířku stránky. Kruhová fotka designérky inline v textu (jako ljubomir.design — foto je přímo mezi slovy v nadpisu).

```html
<section id="hero">
  <div class="hero-tags">
    <span>UX/UI Design</span>
    <span>▪</span>
    <span>Design Systems</span>
    <span>▪</span>
    <span>AI-assisted UX</span>
  </div>
  <h1 class="hero-headline">
    Ahoj, jsem Eliška
    <img src="img/eliska-foto.jpg" alt="Eliška" class="hero-avatar">
    UX/UI designérka navrhující
    komplexní systémy.
  </h1>
  <div class="hero-cta">
    <a href="#contact" class="btn-primary">Napsat mi</a>
    <a href="#work" class="btn-ghost">Zobrazit projekty ↓</a>
  </div>
</section>
```

```css
#hero {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 160px 48px 80px;
  max-width: 1200px;
  margin: 0 auto;
}

.hero-tags {
  display: flex;
  gap: 12px;
  align-items: center;
  font-size: 13px;
  color: rgba(255,255,255,0.55);
  margin-bottom: 32px;
}

.hero-headline {
  font-size: clamp(48px, 6vw, 80px);
  font-weight: 600;
  line-height: 1.15;
  color: #ffffff;
  margin-bottom: 48px;
}

/* INLINE AVATAR — klíčový efekt stránky */
.hero-avatar {
  width: 72px;
  height: 72px;
  border-radius: 50%;
  object-fit: cover;
  display: inline-block;
  vertical-align: middle;
  margin: 0 16px;
  position: relative;
  top: -6px;
}

.btn-primary {
  background: #4F6EF7;
  color: white;
  padding: 14px 28px;
  border-radius: 100px;
  font-size: 15px;
  font-weight: 500;
  text-decoration: none;
  transition: opacity 0.2s;
}
.btn-primary:hover { opacity: 0.85; }

.btn-ghost {
  color: white;
  font-size: 15px;
  text-decoration: none;
  opacity: 0.7;
}
.btn-ghost:hover { opacity: 1; }

.hero-cta { display: flex; align-items: center; gap: 24px; }
```

---

## SEKCE 3: FEATURED WORK

3 karty projektů. Každá má: obrázek (aspect-ratio 16:10), tagy, název, popis, metriku na spodku oddělená linkou.

```css
.work-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 20px;
  margin-top: 48px;
}

.work-card {
  background: #1a1a1a;
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 16px;
  overflow: hidden;
  transition: border-color 0.2s, transform 0.2s;
  cursor: pointer;
}
.work-card:hover {
  border-color: rgba(255,255,255,0.2);
  transform: translateY(-3px);
}

.work-card-img {
  width: 100%;
  aspect-ratio: 16/10;
  background: #222;
  overflow: hidden;
}
.work-card-img img { width: 100%; height: 100%; object-fit: cover; }

.work-card-body { padding: 28px; }

.work-tags { display: flex; gap: 8px; margin-bottom: 16px; flex-wrap: wrap; }
.work-tag {
  font-size: 12px;
  padding: 4px 12px;
  border: 1px solid rgba(255,255,255,0.12);
  border-radius: 100px;
  color: rgba(255,255,255,0.55);
}

.work-card h3 { font-size: 22px; font-weight: 600; margin-bottom: 10px; }
.work-card p  { font-size: 14px; color: rgba(255,255,255,0.55); line-height: 1.6; }

.work-metric {
  margin-top: 24px;
  padding-top: 24px;
  border-top: 1px solid rgba(255,255,255,0.08);
}
.metric-value { font-size: 24px; font-weight: 600; color: white; }
.metric-desc  { font-size: 13px; color: rgba(255,255,255,0.5); margin-top: 4px; }
```

**3 projekty a jejich metriky:**
| Projekt | Metrika hodnota | Popis metriky |
|---------|----------------|---------------|
| Evolveum — MidPoint | Sandbox validace | Eliminuje chyby před nasazením do produkce |
| ICZ — Nemocniční IS | Developer-operable | Design System funguje bez UX přítomnosti |
| MedTrack iOS & Android | 2 platformy · 1 IA | Native fidelity s jednotnou informační architekturou |

---

## SEKCE 4: PŘÍPADOVÉ STUDIE (jako Services na ljubomir.design)

**Layout:** Sekční nadpis + podtitulek. Pod tím **2×2 grid karet** (na mobilu 1 sloupec).

Každá karta: název projektu jako velký nadpis, popis, checklist položek, odkaz "Číst studii →"

```css
.studies-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  margin-top: 48px;
}

.study-card {
  background: #161616;
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 16px;
  padding: 40px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.study-card h3 { font-size: 32px; font-weight: 600; line-height: 1.1; }
.study-card > p { font-size: 15px; color: rgba(255,255,255,0.55); line-height: 1.6; }

.study-checklist { list-style: none; display: flex; flex-direction: column; gap: 10px; }
.study-checklist li {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
  color: rgba(255,255,255,0.6);
}
.study-checklist li::before {
  content: '○';
  font-size: 16px;
  color: rgba(255,255,255,0.3);
  flex-shrink: 0;
}

.study-link {
  margin-top: auto;
  font-size: 14px;
  color: rgba(255,255,255,0.5);
  text-decoration: none;
  transition: color 0.2s;
}
.study-link:hover { color: white; }
```

**Obsah 3 karet:**

Karta 1 — Evolveum — MidPoint:
- Tagy: Identity Management · AI Integration
- Popis: Sandbox vrstva pro bezpečnou validaci IDM konfigurace před nasazením.
- Checklist: Mapping Simulation screen / AI confidence signaling / Override affordances / Design System
- Link: Číst studii →

Karta 2 — ICZ a.s. — Nemocniční IS:
- Tagy: Healthcare · Design System
- Popis: Token-based Design System od nuly pro prostředí s nulovou tolerancí k nekonzistenci.
- Checklist: Tokenová architektura / Stavové varianty / Developer-operable / API Kalendář
- Link: Číst studii →

Karta 3 — MedTrack — iOS & Android:
- Tagy: Mobile · Cross-platform · Behavioral UX
- Popis: Native design pro dvě platformy s jednotnou informační architekturou a edge-case-first přístupem.
- Checklist: Native iOS & Android / Jednotná IA / Behavioral compliance / Doctor-patient communication
- Link: Číst studii →

---

## SEKCE 5: TICKER (scrollující pás)

Nekonečně scrollující horizontální pás s klíčovými slovy. CSS only animace.

```html
<div class="ticker-section">
  <div class="ticker-track">
    <span>Identity Management</span><span class="sep">·</span>
    <span>Hospital IS</span><span class="sep">·</span>
    <span>Design Systems</span><span class="sep">·</span>
    <span>AI-assisted UX</span><span class="sep">·</span>
    <span>Cross-platform</span><span class="sep">·</span>
    <span>UX Research</span><span class="sep">·</span>
    <span>Figma</span><span class="sep">·</span>
    <span>Claude Code</span><span class="sep">·</span>
    <!-- opakuj stejný obsah pro seamless loop -->
  </div>
</div>
```

```css
.ticker-section {
  overflow: hidden;
  border-top: 1px solid rgba(255,255,255,0.08);
  border-bottom: 1px solid rgba(255,255,255,0.08);
  padding: 18px 0;
}
.ticker-track {
  display: flex;
  gap: 40px;
  white-space: nowrap;
  animation: scroll-left 25s linear infinite;
  font-size: 14px;
  color: rgba(255,255,255,0.4);
}
.ticker-track .sep { color: rgba(255,255,255,0.15); }
@keyframes scroll-left {
  from { transform: translateX(0); }
  to   { transform: translateX(-50%); }
}
```

---

## SEKCE 6: FAQ

```css
.faq-list { max-width: 760px; margin-top: 48px; }
.faq-item { border-bottom: 1px solid rgba(255,255,255,0.08); }
.faq-btn {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 24px 0;
  background: none;
  border: none;
  color: white;
  font-size: 17px;
  font-weight: 500;
  cursor: pointer;
  font-family: 'Inter', sans-serif;
  text-align: left;
}
.faq-icon { font-size: 22px; transition: transform 0.25s; flex-shrink: 0; }
.faq-body {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.3s ease, padding 0.3s;
  font-size: 15px;
  color: rgba(255,255,255,0.55);
  line-height: 1.7;
}
.faq-item.open .faq-body { max-height: 400px; padding-bottom: 24px; }
.faq-item.open .faq-icon { transform: rotate(45deg); }
```

**FAQ obsah pro Elišku:**
1. Na jaký typ rolí se zaměřuješ? → Komplexní produkty, design systémy, enterprise a akademické prostředí.
2. Jaké nástroje používáš? → Figma, Claude Code, GitHub, Miro, Adobe CC.
3. Máš zkušenosti s vývojáři? → Ano, ICZ a Evolveum — přímá spolupráce na komponentech a API integraci.
4. Co je Vibecoding? → Přístup k designu/kódování s AI asistencí — Claude Code, vibe-driven iterace.

---

## SEKCE 7: CONTACT CTA

```html
<section id="contact">
  <div class="cta-inner">
    <h2>Máš projekt na komplexní systém?</h2>
    <a href="mailto:eliska.soukupova.job@gmail.com" class="btn-primary btn-lg">
      Napsat mi
    </a>
  </div>
</section>
```

```css
#contact { text-align: center; padding: 160px 48px; }
#contact h2 { font-size: clamp(36px, 5vw, 64px); font-weight: 600; margin-bottom: 40px; }
.btn-lg { padding: 18px 44px; font-size: 17px; }
```

---

## SEKCE 8: FOOTER

```css
footer { padding: 80px 48px 40px; border-top: 1px solid rgba(255,255,255,0.08); }
.footer-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  gap: 48px;
  margin-bottom: 60px;
}
.footer-logo { font-size: 22px; font-weight: 500; margin-bottom: 12px; }
.footer-desc { font-size: 14px; color: rgba(255,255,255,0.45); line-height: 1.6; max-width: 280px; }
.footer-col h4 { font-size: 12px; letter-spacing: 0.08em; text-transform: uppercase; color: rgba(255,255,255,0.35); margin-bottom: 20px; }
.footer-col a { display: block; font-size: 14px; color: rgba(255,255,255,0.6); text-decoration: none; margin-bottom: 12px; }
.footer-col a:hover { color: white; }
.footer-bottom {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  color: rgba(255,255,255,0.35);
  border-top: 1px solid rgba(255,255,255,0.08);
  padding-top: 24px;
}
```

---

## SOUBORY A SLOŽKY

```
portfolio/
├── index.html              ← celý web v jednom souboru
├── CLAUDE.md               ← tato dokumentace
└── img/
    ├── eliska-foto.jpg         ← čtvercová fotka pro hero avatar (min 400×400px)
    ├── evolveum-preview.jpg    ← screenshot projekt 1 (16:10 poměr)
    ├── icz-preview.jpg         ← screenshot projekt 2
    └── medtrack-preview.jpg    ← screenshot projekt 3
```

---

## RESPONSIVITA

Breakpoint: `768px`

```css
@media (max-width: 768px) {
  nav { padding: 16px 20px; }
  section { padding: 80px 20px; }
  .hero-headline { font-size: 36px; }
  .hero-avatar { width: 48px; height: 48px; }
  .work-grid { grid-template-columns: 1fr; }
  .studies-grid { grid-template-columns: 1fr; }
  .footer-grid { grid-template-columns: 1fr 1fr; }
}
```

---

## SCROLL REVEAL

```css
.reveal { opacity: 0; transform: translateY(20px); transition: opacity 0.6s ease, transform 0.6s ease; }
.reveal.visible { opacity: 1; transform: none; }
```

```js
const io = new IntersectionObserver(entries => {
  entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); io.unobserve(e.target); } });
}, { threshold: 0.1 });
document.querySelectorAll('.reveal').forEach(el => io.observe(el));
```

---

## OSOBNÍ DATA ELIŠKA

```
Jméno:   Eliška Soukupová
Role:    UX/UI Designer · Brno, CZ
Email:   eliska.soukupova.job@gmail.com
Telefon: +420 731 893 227
Aktuálně: Medior UX/UI Designer @ Evolveum (remote)
Skills:  UX Research, Design Systems, Prototyping, AI-assisted UX, Vibecoding
Tools:   Figma, Claude Code, GitHub, Miro, Adobe Creative Suite
```

---

## CO NEDĚLAT

- ❌ Nepoužívej jiný font než Inter
- ❌ Nepřidávej barevné akcenty kromě #4F6EF7 (modrá)
- ❌ Neměň grid mřížku na pozadí — je to klíčový vizuální prvek
- ❌ Nepoužívej rounded corners větší než 16px
- ❌ Nerozděluj do více CSS/JS souborů — vše patří do index.html

---

*Verze: 2.0 | Inspirace: ljubomir.design | 2025*
