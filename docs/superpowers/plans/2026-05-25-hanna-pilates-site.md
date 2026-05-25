# Hanna Pilates Site Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a mobile-first, single-page institutional site for Hanna Pilates (Fazenda Rio Grande, PR) that funnels visitors to a WhatsApp conversation.

**Architecture:** Vanilla HTML5 + CSS3 (custom properties, grid, flexbox) + minimal vanilla JS. No build step, no framework. Mobile-first responsive. Botanical/organic visual direction with teal palette and serif headings. Single `index.html` with section anchors; styles split by concern (`tokens.css`, `base.css`, `layout.css`); inline SVGs for decoration.

**Tech Stack:** HTML5, CSS3, vanilla JS (ES2017+), Google Fonts (Cormorant Garamond + Inter), Netlify (static deploy).

**Spec:** `docs/superpowers/specs/2026-05-25-hanna-pilates-design.md`

---

## File Structure

```
hanna-pilates/
├── index.html                         # Single page, all 8 sections + floating WhatsApp
├── assets/
│   ├── css/
│   │   ├── tokens.css                 # CSS custom properties: colors, fonts, spacing
│   │   ├── base.css                   # Reset, body, typography, utility classes
│   │   └── layout.css                 # All section-specific styles + responsive
│   ├── js/
│   │   └── main.js                    # Smooth scroll + IntersectionObserver fade-ins
│   ├── images/
│   │   ├── logo.svg                   # Brand logo (extracted/recreated from IG)
│   │   ├── hero-studio.jpg            # Placeholder — to swap for IG photo
│   │   ├── hanna-portrait.jpg
│   │   ├── modalidade-solo.jpg
│   │   ├── modalidade-aparelhos.jpg
│   │   ├── modalidade-aereo.jpg
│   │   └── gallery-01.jpg ... gallery-06.jpg
│   └── svg/
│       ├── leaf-1.svg                 # Botanical decoration (reusable)
│       ├── leaf-2.svg
│       └── lotus.svg
├── netlify.toml
├── README.md
├── .gitignore                         # already exists
└── docs/
    └── superpowers/
        ├── specs/2026-05-25-hanna-pilates-design.md
        └── plans/2026-05-25-hanna-pilates-site.md
```

**Why this split:** CSS is broken into three files by concern (tokens / base / layout) so a future edit to colors only touches `tokens.css` and a section style change stays in `layout.css`. Single HTML keeps deploy trivial. No bundler needed — browser loads three CSS files in parallel.

**Note on testing:** This is a static site with no dynamic behavior beyond smooth scroll and fade-ins. Traditional unit tests don't apply. Verification per task is **manual + visual + Lighthouse**: open `index.html` in a browser, inspect the section, confirm behavior, run accessibility/perf audit at the end. Each task ends with a verification step and a commit.

---

## Task 1: Scaffold project folders and placeholder images

**Files:**
- Create: `assets/css/tokens.css`, `assets/css/base.css`, `assets/css/layout.css` (empty)
- Create: `assets/js/main.js` (empty)
- Create: `assets/images/.gitkeep`
- Create: `assets/svg/.gitkeep`
- Create: `README.md`

- [ ] **Step 1: Create folder structure**

Run (PowerShell):
```powershell
New-Item -ItemType Directory -Force -Path assets/css, assets/js, assets/images, assets/svg | Out-Null
```

- [ ] **Step 2: Create empty CSS/JS files**

Run:
```powershell
"" | Set-Content -Encoding utf8 assets/css/tokens.css
"" | Set-Content -Encoding utf8 assets/css/base.css
"" | Set-Content -Encoding utf8 assets/css/layout.css
"" | Set-Content -Encoding utf8 assets/js/main.js
"" | Set-Content -Encoding utf8 assets/images/.gitkeep
"" | Set-Content -Encoding utf8 assets/svg/.gitkeep
```

- [ ] **Step 3: Create README.md**

Write to `README.md`:

```markdown
# Hanna Pilates — site institucional

Single-page site para o estúdio Hanna Pilates (Fazenda Rio Grande, PR).

## Stack
HTML5 + CSS3 + JS vanilla. Sem build step.

## Como rodar local
Abrir `index.html` em qualquer navegador.

## Como trocar fotos
Substituir os arquivos em `assets/images/` mantendo o mesmo nome. O HTML não precisa ser editado.

| Arquivo | O que é |
|---|---|
| `hero-studio.jpg` | Foto principal do hero — estúdio com o logo na parede |
| `hanna-portrait.jpg` | Retrato da Hanna para a seção "Sobre" |
| `modalidade-solo.jpg` | Card de modalidade — pilates solo |
| `modalidade-aparelhos.jpg` | Card de modalidade — aparelhos (Cadillac/Reformer) |
| `modalidade-aereo.jpg` | Card de modalidade — pilates aéreo (tiras turquesa) |
| `gallery-01.jpg` ... `gallery-06.jpg` | Fotos da galeria do estúdio |

Formato recomendado: JPG ou WebP, largura mínima 1200px para hero e portrait, 800px para o resto.

## Deploy
Arrastar a pasta no Netlify ou conectar o repositório.
```

- [ ] **Step 4: Verify structure**

Run:
```powershell
Get-ChildItem -Recurse -Name | Select-Object -First 30
```
Expected: lists `assets/css/...`, `assets/js/...`, `assets/images/.gitkeep`, `assets/svg/.gitkeep`, `README.md`, `docs/...`, `.gitignore`.

- [ ] **Step 5: Commit**

```powershell
git add README.md assets
git commit -m "chore: scaffold project folders and placeholder files"
```

---

## Task 2: HTML skeleton with full metadata

**Files:**
- Create: `index.html`

- [ ] **Step 1: Write `index.html` skeleton**

Write to `index.html`:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Hanna Pilates — Pilates conduzido por fisioterapeuta em Fazenda Rio Grande</title>
  <meta name="description" content="Estúdio de pilates em Fazenda Rio Grande conduzido por fisioterapeuta. Solo, aparelhos e aéreo. Movimento que cuida do seu corpo.">
  <meta name="theme-color" content="#0F4F4A">

  <!-- Open Graph -->
  <meta property="og:type" content="website">
  <meta property="og:title" content="Hanna Pilates">
  <meta property="og:description" content="Pilates conduzido por fisioterapeuta. Solo, aparelhos e aéreo em Fazenda Rio Grande.">
  <meta property="og:locale" content="pt_BR">
  <meta property="og:image" content="assets/images/hero-studio.jpg">

  <!-- Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;1,400&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">

  <!-- Styles -->
  <link rel="stylesheet" href="assets/css/tokens.css">
  <link rel="stylesheet" href="assets/css/base.css">
  <link rel="stylesheet" href="assets/css/layout.css">

  <!-- LocalBusiness Schema -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "HealthAndBeautyBusiness",
    "name": "Hanna Pilates",
    "description": "Estúdio de pilates conduzido por fisioterapeuta.",
    "telephone": "+55-41-99902-0565",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "R. Manoel Claudino Barbosa, 1934 - Sala 9",
      "addressLocality": "Fazenda Rio Grande",
      "addressRegion": "PR",
      "postalCode": "83833-080",
      "addressCountry": "BR"
    },
    "url": "https://hannapilates.com.br",
    "sameAs": ["https://www.instagram.com/hannapilates.fisioterapia/"]
  }
  </script>
</head>
<body>
  <main>
    <!-- Sections populated in subsequent tasks -->
  </main>

  <!-- Floating WhatsApp button (Task 13) -->

  <script src="assets/js/main.js" defer></script>
</body>
</html>
```

- [ ] **Step 2: Verify HTML opens in browser**

Open `index.html` in a browser. Expected: blank page, browser tab title says "Hanna Pilates — Pilates conduzido por fisioterapeuta em Fazenda Rio Grande". No console errors (some 404s for empty CSS/JS files are OK).

- [ ] **Step 3: Commit**

```powershell
git add index.html
git commit -m "feat: html skeleton with seo, og and schema.org"
```

---

## Task 3: Design tokens

**Files:**
- Modify: `assets/css/tokens.css`

- [ ] **Step 1: Write design tokens**

Write to `assets/css/tokens.css`:

```css
:root {
  /* Palette */
  --color-teal-900: #0F4F4A;
  --color-teal-600: #2A9D8F;
  --color-teal-50:  #E9F3F1;
  --color-paper:    #FDFBF7;
  --color-ink:      #1A3733;
  --color-muted:    #5A6F6B;
  --color-line:     #D4E6E2;
  --color-whatsapp: #25D366;

  /* Typography */
  --font-serif: 'Cormorant Garamond', 'Times New Roman', serif;
  --font-sans:  'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

  --fs-xs:   0.75rem;
  --fs-sm:   0.875rem;
  --fs-base: 1rem;
  --fs-md:   1.125rem;
  --fs-lg:   1.5rem;
  --fs-xl:   2rem;
  --fs-2xl:  2.75rem;
  --fs-3xl:  3.75rem;

  /* Spacing scale (4px base) */
  --sp-1:  0.25rem;
  --sp-2:  0.5rem;
  --sp-3:  0.75rem;
  --sp-4:  1rem;
  --sp-6:  1.5rem;
  --sp-8:  2rem;
  --sp-12: 3rem;
  --sp-16: 4rem;
  --sp-20: 5rem;
  --sp-24: 6rem;

  /* Layout */
  --max-width:    1140px;
  --content-pad:  clamp(1.25rem, 4vw, 2.5rem);
  --section-pad:  clamp(3rem, 8vw, 6rem);
  --radius-sm:    4px;
  --radius-md:    8px;
  --radius-lg:    20px;

  /* Motion */
  --ease: cubic-bezier(0.25, 0.46, 0.45, 0.94);
  --dur:  600ms;
}
```

- [ ] **Step 2: Verify file loads without errors**

Reload `index.html` in browser. DevTools → Network → confirm `tokens.css` returns 200. DevTools → Console → no errors.

- [ ] **Step 3: Commit**

```powershell
git add assets/css/tokens.css
git commit -m "feat: design tokens (palette, typography, spacing)"
```

---

## Task 4: Base styles (reset + typography + utilities)

**Files:**
- Modify: `assets/css/base.css`

- [ ] **Step 1: Write base styles**

Write to `assets/css/base.css`:

```css
*, *::before, *::after { box-sizing: border-box; }

html { scroll-behavior: smooth; }

body {
  margin: 0;
  font-family: var(--font-sans);
  font-weight: 300;
  font-size: var(--fs-base);
  line-height: 1.65;
  color: var(--color-ink);
  background: var(--color-paper);
  -webkit-font-smoothing: antialiased;
  text-rendering: optimizeLegibility;
}

img, svg { display: block; max-width: 100%; height: auto; }

h1, h2, h3, h4 {
  font-family: var(--font-serif);
  font-weight: 500;
  color: var(--color-teal-900);
  line-height: 1.15;
  margin: 0 0 var(--sp-4);
  letter-spacing: -0.01em;
}

h1 { font-size: clamp(var(--fs-2xl), 6vw, var(--fs-3xl)); font-weight: 400; }
h2 { font-size: clamp(var(--fs-xl), 4.5vw, var(--fs-2xl)); }
h3 { font-size: var(--fs-lg); }

p { margin: 0 0 var(--sp-4); }

a { color: var(--color-teal-900); text-decoration: none; transition: color .2s var(--ease); }
a:hover { color: var(--color-teal-600); }

/* Utility classes */
.container {
  max-width: var(--max-width);
  margin: 0 auto;
  padding-left: var(--content-pad);
  padding-right: var(--content-pad);
}

.section { padding: var(--section-pad) 0; position: relative; }
.section--tint { background: var(--color-teal-50); }

.label {
  display: inline-block;
  font-size: var(--fs-xs);
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--color-teal-600);
  margin-bottom: var(--sp-3);
}

.subtitle { color: var(--color-muted); font-size: var(--fs-md); margin-bottom: var(--sp-8); }

.cta {
  display: inline-flex;
  align-items: center;
  gap: var(--sp-2);
  padding: var(--sp-3) var(--sp-6);
  background: var(--color-teal-900);
  color: var(--color-paper);
  font-family: var(--font-sans);
  font-size: var(--fs-sm);
  font-weight: 500;
  letter-spacing: 0.04em;
  border-radius: var(--radius-sm);
  border: 1px solid var(--color-teal-900);
  cursor: pointer;
  transition: background .2s var(--ease), transform .2s var(--ease);
}
.cta:hover { background: var(--color-teal-600); color: var(--color-paper); transform: translateY(-1px); }

.cta--ghost {
  background: transparent;
  color: var(--color-teal-900);
}
.cta--ghost:hover { background: var(--color-teal-900); color: var(--color-paper); }

/* Fade-in (toggled by IntersectionObserver in Task 14) */
.fade-in { opacity: 0; transform: translateY(16px); transition: opacity var(--dur) var(--ease), transform var(--dur) var(--ease); }
.fade-in.is-visible { opacity: 1; transform: none; }

/* Reduced motion */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
  html { scroll-behavior: auto; }
  .fade-in { opacity: 1; transform: none; }
}
```

- [ ] **Step 2: Verify in browser**

Reload `index.html`. Background should be off-white (`#FDFBF7`). No errors.

- [ ] **Step 3: Commit**

```powershell
git add assets/css/base.css
git commit -m "feat: base styles, typography, utilities"
```

---

## Task 5: Botanical SVG decorations

**Files:**
- Create: `assets/svg/leaf-1.svg`, `assets/svg/leaf-2.svg`, `assets/svg/lotus.svg`

- [ ] **Step 1: Create `leaf-1.svg`**

Write to `assets/svg/leaf-1.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 200" fill="none" stroke="currentColor" stroke-width="1.2">
  <path d="M60,195 Q50,140 65,95 Q80,55 70,10"/>
  <path d="M65,95 Q45,90 30,80"/>
  <path d="M68,75 Q50,68 38,55"/>
  <path d="M70,55 Q56,48 46,35"/>
  <path d="M72,38 Q62,30 55,20"/>
  <path d="M65,95 Q85,90 100,80"/>
  <path d="M68,75 Q86,68 96,55"/>
</svg>
```

- [ ] **Step 2: Create `leaf-2.svg`**

Write to `assets/svg/leaf-2.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 140 180" fill="none" stroke="currentColor" stroke-width="1.2">
  <path d="M20,170 Q40,120 70,90 Q105,55 130,15"/>
  <ellipse cx="55" cy="110" rx="6" ry="14" transform="rotate(-30 55 110)"/>
  <ellipse cx="78" cy="80" rx="6" ry="14" transform="rotate(-30 78 80)"/>
  <ellipse cx="100" cy="55" rx="6" ry="14" transform="rotate(-30 100 55)"/>
  <ellipse cx="42" cy="135" rx="6" ry="14" transform="rotate(-30 42 135)"/>
</svg>
```

- [ ] **Step 3: Create `lotus.svg`**

Write to `assets/svg/lotus.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 140" fill="none" stroke="currentColor" stroke-width="1.2">
  <path d="M100,130 Q70,100 100,55"/>
  <path d="M100,130 Q130,100 100,55"/>
  <path d="M100,130 Q55,110 60,70"/>
  <path d="M100,130 Q145,110 140,70"/>
  <path d="M100,130 Q40,120 25,90"/>
  <path d="M100,130 Q160,120 175,90"/>
  <path d="M20,130 L180,130"/>
</svg>
```

- [ ] **Step 4: Verify SVGs**

Open each `.svg` file directly in a browser. Expected: visible botanical line art on white background.

- [ ] **Step 5: Commit**

```powershell
git add assets/svg
git commit -m "feat: botanical SVG decorations (leaves, lotus)"
```

---

## Task 6: Hero section

**Files:**
- Modify: `index.html` (inside `<main>`)
- Modify: `assets/css/layout.css`
- Create placeholder: `assets/images/hero-studio.jpg`, `assets/images/logo.svg`

- [ ] **Step 1: Add placeholder logo**

Write to `assets/images/logo.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 220 80" fill="none">
  <text x="0" y="40" font-family="Cormorant Garamond, serif" font-size="38" font-weight="500" fill="#1A3733" letter-spacing="2">HANNA</text>
  <text x="0" y="65" font-family="Inter, sans-serif" font-size="14" font-weight="300" fill="#2A9D8F" letter-spacing="6">PILATES</text>
  <path d="M170,15 Q185,30 175,50 Q165,65 180,75" stroke="#2A9D8F" stroke-width="2.5" fill="none" stroke-linecap="round"/>
  <circle cx="180" cy="12" r="4" fill="#2A9D8F"/>
</svg>
```

- [ ] **Step 2: Add hero placeholder image (SVG used as JPG fallback marker)**

Create `assets/images/hero-studio.jpg.placeholder.txt` with the note:

Write to `assets/images/hero-studio.jpg.placeholder.txt`:

```
Substituir este arquivo por uma JPG real chamada `hero-studio.jpg`.
Sugestão: foto do estúdio com o logo na parede (a do feed do Instagram).
Largura mínima: 1600px. Formato: JPG ou WebP.
```

(The HTML will reference `hero-studio.jpg`; until a real photo is dropped in, the image will be broken. That's intentional — engineer/user can drop in any Instagram photo with that name.)

- [ ] **Step 3: Add hero markup to `index.html`**

In `index.html`, replace the placeholder comment `<!-- Sections populated in subsequent tasks -->` inside `<main>` with:

```html
    <header class="site-header container">
      <a href="#top" class="brand" aria-label="Hanna Pilates — início">
        <img src="assets/images/logo.svg" alt="Hanna Pilates" width="160" height="58">
      </a>
      <nav class="nav" aria-label="Navegação principal">
        <a href="#sobre">Sobre</a>
        <a href="#modalidades">Modalidades</a>
        <a href="#como-chegar">Como chegar</a>
        <a href="#contato" class="cta cta--ghost">Conversar</a>
      </nav>
    </header>

    <section id="top" class="hero">
      <div class="hero__inner container">
        <div class="hero__copy fade-in">
          <span class="label">Estúdio Hanna Pilates</span>
          <h1>Movimento que <em>respira</em> com você.</h1>
          <p class="hero__sub">Pilates conduzido por fisioterapeuta em Fazenda Rio Grande — solo, aparelhos e aéreo.</p>
          <a class="cta" href="https://wa.me/5541999020565?text=Oi%20Hanna%2C%20vi%20seu%20site%20e%20queria%20conhecer%20o%20est%C3%BAdio" target="_blank" rel="noopener">
            Agendar uma conversa
            <span aria-hidden="true">→</span>
          </a>
        </div>
        <div class="hero__visual fade-in">
          <img src="assets/images/hero-studio.jpg" alt="Estúdio Hanna Pilates com o logo na parede" loading="eager" width="800" height="900">
          <svg class="hero__deco hero__deco--tl" viewBox="0 0 140 180" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.2">
            <path d="M20,170 Q40,120 70,90 Q105,55 130,15"/>
            <ellipse cx="55" cy="110" rx="6" ry="14" transform="rotate(-30 55 110)"/>
            <ellipse cx="78" cy="80" rx="6" ry="14" transform="rotate(-30 78 80)"/>
            <ellipse cx="100" cy="55" rx="6" ry="14" transform="rotate(-30 100 55)"/>
            <ellipse cx="42" cy="135" rx="6" ry="14" transform="rotate(-30 42 135)"/>
          </svg>
        </div>
      </div>
    </section>
```

(SVG is inlined directly — the standalone files in `assets/svg/` from Task 5 are kept as reference/library but the page uses inline copies for simpler styling via `currentColor`.)

- [ ] **Step 4: Add hero styles to `assets/css/layout.css`**

Write to `assets/css/layout.css` (this is the first content):

```css
/* ---------- Site header ---------- */
.site-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: var(--sp-6);
  padding-bottom: var(--sp-6);
  position: relative;
  z-index: 10;
}
.brand img { width: 140px; height: auto; }
.nav { display: flex; gap: var(--sp-6); align-items: center; }
.nav a { font-size: var(--fs-sm); color: var(--color-ink); }
.nav a.cta { padding: var(--sp-2) var(--sp-4); }

@media (max-width: 640px) {
  .nav a:not(.cta) { display: none; }
  .site-header { padding-top: var(--sp-4); padding-bottom: var(--sp-4); }
  .brand img { width: 110px; }
}

/* ---------- Hero ---------- */
.hero { padding: var(--sp-8) 0 var(--section-pad); position: relative; overflow: hidden; }
.hero__inner {
  display: grid;
  grid-template-columns: 1.05fr 1fr;
  gap: var(--sp-16);
  align-items: center;
}
.hero__copy h1 em { font-style: italic; color: var(--color-teal-600); font-family: var(--font-serif); }
.hero__sub { font-size: var(--fs-md); color: var(--color-muted); margin-bottom: var(--sp-8); max-width: 38ch; }

.hero__visual { position: relative; }
.hero__visual img {
  width: 100%;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  border-radius: var(--radius-lg);
  background: var(--color-teal-50);
}
.hero__deco {
  position: absolute;
  width: 140px;
  color: var(--color-teal-600);
  opacity: 0.35;
  pointer-events: none;
}
.hero__deco--tl { top: -30px; left: -40px; }

@media (max-width: 900px) {
  .hero__inner { grid-template-columns: 1fr; gap: var(--sp-8); }
  .hero__visual { order: -1; }
  .hero__visual img { aspect-ratio: 4 / 3; }
}
```

- [ ] **Step 5: Verify hero in browser**

Reload `index.html`. Expected:
- Header at top with logo and nav
- Hero with headline "Movimento que respira com você." (italic on "respira")
- CTA button visible
- Image placeholder (broken or empty) on the right on desktop, on top on mobile
- Resize to <640px width — nav links collapse, hero stacks

- [ ] **Step 6: Commit**

```powershell
git add index.html assets/css/layout.css assets/images/logo.svg assets/images/hero-studio.jpg.placeholder.txt
git commit -m "feat: hero section with headline, cta and visual placeholder"
```

---

## Task 7: Sobre a Hanna section

**Files:**
- Modify: `index.html` (append after hero)
- Modify: `assets/css/layout.css` (append)
- Create: `assets/images/hanna-portrait.jpg.placeholder.txt`

- [ ] **Step 1: Add placeholder note for portrait**

Write to `assets/images/hanna-portrait.jpg.placeholder.txt`:

```
Substituir por foto vertical da Hanna (1200x1500 mínimo).
Sugestão: retrato no estúdio, sorrindo, look profissional/casual.
```

- [ ] **Step 2: Add section markup after the hero in `index.html`**

After the closing `</section>` of `.hero`, insert:

```html
    <section id="sobre" class="section sobre">
      <div class="container sobre__inner">
        <figure class="sobre__photo fade-in">
          <img src="assets/images/hanna-portrait.jpg" alt="Hanna, fisioterapeuta e instrutora do estúdio" loading="lazy" width="720" height="900">
        </figure>
        <div class="sobre__copy fade-in">
          <span class="label">Sobre a Hanna</span>
          <h2>Fisioterapeuta antes de ser pilates.</h2>
          <p>O estúdio nasceu da prática clínica — a Hanna é fisioterapeuta e usa o pilates como ferramenta de cuidado. Cada aula é pensada pra postura, força profunda e consciência do próprio corpo.</p>
          <p>O ambiente é pequeno por escolha: aulas individuais e em duplas, atenção real ao que cada aluno traz.</p>
          <span class="badge">Fisioterapia + Pilates</span>
        </div>
      </div>
      <svg class="sobre__deco" viewBox="0 0 120 200" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.2">
        <path d="M60,195 Q50,140 65,95 Q80,55 70,10"/>
        <path d="M65,95 Q45,90 30,80"/>
        <path d="M68,75 Q50,68 38,55"/>
        <path d="M70,55 Q56,48 46,35"/>
        <path d="M65,95 Q85,90 100,80"/>
        <path d="M68,75 Q86,68 96,55"/>
      </svg>
    </section>
```

- [ ] **Step 3: Append styles to `assets/css/layout.css`**

```css
/* ---------- Sobre ---------- */
.sobre { position: relative; overflow: hidden; }
.sobre__inner {
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
  gap: var(--sp-16);
  align-items: center;
}
.sobre__photo { margin: 0; }
.sobre__photo img {
  width: 100%;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  border-radius: var(--radius-lg);
  background: var(--color-teal-50);
}
.sobre__copy p { font-size: var(--fs-md); color: var(--color-ink); max-width: 50ch; }
.badge {
  display: inline-block;
  margin-top: var(--sp-4);
  padding: var(--sp-2) var(--sp-4);
  border: 1px solid var(--color-teal-600);
  border-radius: 999px;
  font-size: var(--fs-xs);
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--color-teal-900);
  background: var(--color-paper);
}
.sobre__deco {
  position: absolute;
  width: 100px;
  bottom: -20px;
  right: -20px;
  color: var(--color-teal-600);
  opacity: 0.2;
  pointer-events: none;
}

@media (max-width: 900px) {
  .sobre__inner { grid-template-columns: 1fr; gap: var(--sp-8); }
}
```

- [ ] **Step 4: Verify**

Reload. Expected: "Sobre" section with portrait placeholder on left, copy on right. Badge "Fisioterapia + Pilates" visible. Mobile: stacks.

- [ ] **Step 5: Commit**

```powershell
git add index.html assets/css/layout.css assets/images/hanna-portrait.jpg.placeholder.txt
git commit -m "feat: sobre a hanna section"
```

---

## Task 8: Modalidades section

**Files:**
- Modify: `index.html` (append after sobre)
- Modify: `assets/css/layout.css` (append)
- Create placeholders: `assets/images/modalidade-solo.jpg.placeholder.txt`, etc.

- [ ] **Step 1: Add placeholder notes**

Write to `assets/images/modalidade-solo.jpg.placeholder.txt`:

```
Foto de aula de pilates solo (chão, com bolas/faixas). Quadrada, 1000x1000 mínimo.
```

Write to `assets/images/modalidade-aparelhos.jpg.placeholder.txt`:

```
Foto de aula em aparelho (Cadillac, Reformer ou Ladder Barrel). Quadrada, 1000x1000 mínimo.
```

Write to `assets/images/modalidade-aereo.jpg.placeholder.txt`:

```
Foto de pilates aéreo (tiras turquesa). Quadrada, 1000x1000 mínimo.
```

- [ ] **Step 2: Add section markup to `index.html`** (after sobre)

```html
    <section id="modalidades" class="section section--tint modalidades">
      <div class="container">
        <header class="section-header fade-in">
          <span class="label">Modalidades</span>
          <h2>Três caminhos, um mesmo cuidado.</h2>
          <p class="subtitle">Escolhe a porta de entrada conforme seu objetivo — ou combina mais de uma.</p>
        </header>
        <div class="cards-grid">
          <article class="mod-card fade-in">
            <div class="mod-card__photo"><img src="assets/images/modalidade-solo.jpg" alt="Aula de pilates solo" loading="lazy" width="600" height="600"></div>
            <div class="mod-card__body">
              <h3>Pilates Solo</h3>
              <p>Trabalho no chão com acessórios — bolas, faixas e magic circle. Base do método, ótimo pra começar.</p>
            </div>
          </article>
          <article class="mod-card fade-in">
            <div class="mod-card__photo"><img src="assets/images/modalidade-aparelhos.jpg" alt="Aula de pilates em aparelhos" loading="lazy" width="600" height="600"></div>
            <div class="mod-card__body">
              <h3>Pilates com Aparelhos</h3>
              <p>Cadillac, Reformer, Ladder Barrel e Chair. Resistência ajustável, exercícios personalizados pro seu corpo.</p>
            </div>
          </article>
          <article class="mod-card fade-in">
            <div class="mod-card__photo"><img src="assets/images/modalidade-aereo.jpg" alt="Aula de pilates aéreo com tiras suspensas" loading="lazy" width="600" height="600"></div>
            <div class="mod-card__body">
              <h3>Pilates Aéreo</h3>
              <p>Tiras suspensas que descomprimem a coluna e desafiam o equilíbrio. Aula completa e diferente do convencional.</p>
            </div>
          </article>
        </div>
      </div>
    </section>
```

- [ ] **Step 3: Append styles**

```css
/* ---------- Section header ---------- */
.section-header { text-align: center; margin-bottom: var(--sp-12); max-width: 640px; margin-left: auto; margin-right: auto; }
.section-header h2 { margin-bottom: var(--sp-3); }

/* ---------- Cards grid (modalidades) ---------- */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--sp-8);
}
.mod-card {
  background: var(--color-paper);
  border-radius: var(--radius-md);
  overflow: hidden;
  border: 1px solid var(--color-line);
  transition: transform .3s var(--ease), box-shadow .3s var(--ease);
}
.mod-card:hover { transform: translateY(-4px); box-shadow: 0 16px 40px -20px rgba(15,79,74,.25); }
.mod-card__photo img { aspect-ratio: 1 / 1; object-fit: cover; width: 100%; background: var(--color-teal-50); }
.mod-card__body { padding: var(--sp-6); }
.mod-card__body h3 { margin-bottom: var(--sp-2); }
.mod-card__body p { color: var(--color-muted); font-size: var(--fs-sm); margin: 0; }

@media (max-width: 900px) {
  .cards-grid { grid-template-columns: 1fr; gap: var(--sp-6); }
}
@media (min-width: 641px) and (max-width: 900px) {
  .cards-grid { grid-template-columns: 1fr 1fr; }
}
```

- [ ] **Step 4: Verify**

Reload. Expected: three modalidade cards in a row on desktop, stacked on mobile. Hover lifts the card.

- [ ] **Step 5: Commit**

```powershell
git add index.html assets/css/layout.css assets/images
git commit -m "feat: modalidades section with three cards"
```

---

## Task 9: Para quem é section

**Files:**
- Modify: `index.html` (append)
- Modify: `assets/css/layout.css` (append)

- [ ] **Step 1: Add markup**

```html
    <section id="para-quem" class="section para-quem">
      <div class="container">
        <header class="section-header fade-in">
          <span class="label">Para quem é</span>
          <h2>Pilates é pra quase todo mundo.</h2>
          <p class="subtitle">Indicado pra diferentes objetivos — alguns dos casos que atendemos no estúdio.</p>
        </header>
        <ul class="indications">
          <li class="ind-item fade-in"><span class="ind-icon">✦</span><div><strong>Postura</strong><p>Quem passa o dia sentado e sente o corpo travado.</p></div></li>
          <li class="ind-item fade-in"><span class="ind-icon">✦</span><div><strong>Dor crônica</strong><p>Lombar, cervical, joelhos — alívio com movimento consciente.</p></div></li>
          <li class="ind-item fade-in"><span class="ind-icon">✦</span><div><strong>Gestantes</strong><p>Preparo pro parto e cuidado com a coluna na gravidez.</p></div></li>
          <li class="ind-item fade-in"><span class="ind-icon">✦</span><div><strong>Pós-cirúrgico</strong><p>Reabilitação supervisionada por fisioterapeuta.</p></div></li>
          <li class="ind-item fade-in"><span class="ind-icon">✦</span><div><strong>Mobilidade na maturidade</strong><p>Manter força, equilíbrio e independência depois dos 50.</p></div></li>
          <li class="ind-item fade-in"><span class="ind-icon">✦</span><div><strong>Força e flexibilidade</strong><p>Pra quem já treina e quer trabalhar o corpo de outra forma.</p></div></li>
        </ul>
      </div>
    </section>
```

- [ ] **Step 2: Append styles**

```css
/* ---------- Para quem é ---------- */
.indications {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--sp-6) var(--sp-12);
}
.ind-item {
  display: flex;
  gap: var(--sp-4);
  align-items: flex-start;
}
.ind-icon {
  color: var(--color-teal-600);
  font-size: var(--fs-lg);
  line-height: 1;
  margin-top: 2px;
}
.ind-item strong { display: block; font-family: var(--font-serif); font-size: var(--fs-md); font-weight: 500; color: var(--color-teal-900); margin-bottom: var(--sp-1); }
.ind-item p { color: var(--color-muted); margin: 0; font-size: var(--fs-sm); }

@media (max-width: 640px) {
  .indications { grid-template-columns: 1fr; gap: var(--sp-6); }
}
```

- [ ] **Step 3: Verify**

Reload. Expected: 2-column grid of indication items on desktop, single column on mobile.

- [ ] **Step 4: Commit**

```powershell
git add index.html assets/css/layout.css
git commit -m "feat: para quem é section with indication list"
```

---

## Task 10: Por que pilates section

**Files:**
- Modify: `index.html` (append)
- Modify: `assets/css/layout.css` (append)

- [ ] **Step 1: Add markup**

```html
    <section id="por-que" class="section section--tint por-que">
      <div class="container">
        <header class="section-header fade-in">
          <span class="label">Por que pilates</span>
          <h2>O método que cuida do todo.</h2>
          <p class="subtitle">Quatro benefícios que aparecem rápido — e ficam.</p>
        </header>
        <div class="benefits">
          <article class="benefit fade-in">
            <svg viewBox="0 0 60 60" aria-hidden="true" class="benefit__icon"><path d="M30,8 Q40,28 30,50 Q20,28 30,8" fill="none" stroke="currentColor" stroke-width="1.5"/><circle cx="30" cy="30" r="3" fill="currentColor"/></svg>
            <h3>Postura</h3>
            <p>Realinha a coluna e reduz tensão no pescoço e ombros.</p>
          </article>
          <article class="benefit fade-in">
            <svg viewBox="0 0 60 60" aria-hidden="true" class="benefit__icon"><circle cx="30" cy="30" r="18" fill="none" stroke="currentColor" stroke-width="1.5"/><circle cx="30" cy="30" r="8" fill="none" stroke="currentColor" stroke-width="1.5"/></svg>
            <h3>Força profunda</h3>
            <p>Trabalha o core e os músculos estabilizadores que sustentam o corpo.</p>
          </article>
          <article class="benefit fade-in">
            <svg viewBox="0 0 60 60" aria-hidden="true" class="benefit__icon"><path d="M15,45 Q30,15 45,45" fill="none" stroke="currentColor" stroke-width="1.5"/><path d="M22,40 Q30,28 38,40" fill="none" stroke="currentColor" stroke-width="1.5"/></svg>
            <h3>Consciência corporal</h3>
            <p>Você passa a perceber o corpo em movimentos do dia a dia.</p>
          </article>
          <article class="benefit fade-in">
            <svg viewBox="0 0 60 60" aria-hidden="true" class="benefit__icon"><path d="M30,12 Q42,30 30,48 Q18,30 30,12" fill="none" stroke="currentColor" stroke-width="1.5"/><path d="M30,12 L30,48" stroke="currentColor" stroke-width="1.5"/></svg>
            <h3>Alívio de dor</h3>
            <p>Movimento controlado libera tensão sem agredir as articulações.</p>
          </article>
        </div>
      </div>
    </section>
```

- [ ] **Step 2: Append styles**

```css
/* ---------- Por que pilates ---------- */
.benefits {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: var(--sp-6);
}
.benefit {
  text-align: center;
  padding: var(--sp-6) var(--sp-4);
}
.benefit__icon {
  width: 56px;
  height: 56px;
  color: var(--color-teal-600);
  margin: 0 auto var(--sp-4);
}
.benefit h3 { font-size: var(--fs-md); margin-bottom: var(--sp-2); }
.benefit p { color: var(--color-muted); font-size: var(--fs-sm); margin: 0; }

@media (max-width: 900px) { .benefits { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 480px) { .benefits { grid-template-columns: 1fr; } }
```

- [ ] **Step 3: Verify**

Reload. Expected: 4 benefit cards in a row with icons, stacks responsively.

- [ ] **Step 4: Commit**

```powershell
git add index.html assets/css/layout.css
git commit -m "feat: por que pilates section with 4 benefits"
```

---

## Task 11: Galeria section

**Files:**
- Modify: `index.html` (append)
- Modify: `assets/css/layout.css` (append)
- Create: 6 placeholder text files for gallery images

- [ ] **Step 1: Add placeholder notes**

For each of `gallery-01.jpg` through `gallery-06.jpg`, create `assets/images/gallery-0N.jpg.placeholder.txt` with content:

```
Foto do estúdio (parede botânica, equipamentos, tiras aéreas, plano geral, detalhe).
800x800 mínimo, JPG ou WebP.
```

Run:
```powershell
1..6 | ForEach-Object {
  $n = "{0:D2}" -f $_
  "Foto do estúdio (parede botânica, equipamentos, tiras aéreas, plano geral, detalhe).`n800x800 mínimo, JPG ou WebP." | Set-Content -Encoding utf8 "assets/images/gallery-$n.jpg.placeholder.txt"
}
```

- [ ] **Step 2: Add markup**

```html
    <section id="galeria" class="section galeria">
      <div class="container">
        <header class="section-header fade-in">
          <span class="label">O estúdio</span>
          <h2>Um espaço pensado pra você respirar.</h2>
        </header>
        <div class="gallery-grid">
          <img src="assets/images/gallery-01.jpg" alt="Estúdio Hanna Pilates" loading="lazy" class="fade-in" width="800" height="800">
          <img src="assets/images/gallery-02.jpg" alt="Aula no estúdio" loading="lazy" class="fade-in" width="800" height="800">
          <img src="assets/images/gallery-03.jpg" alt="Equipamentos de pilates" loading="lazy" class="fade-in" width="800" height="800">
          <img src="assets/images/gallery-04.jpg" alt="Detalhe da parede botânica" loading="lazy" class="fade-in" width="800" height="800">
          <img src="assets/images/gallery-05.jpg" alt="Tiras aéreas turquesa" loading="lazy" class="fade-in" width="800" height="800">
          <img src="assets/images/gallery-06.jpg" alt="Plano geral do estúdio" loading="lazy" class="fade-in" width="800" height="800">
        </div>
      </div>
    </section>
```

- [ ] **Step 3: Append styles**

```css
/* ---------- Galeria ---------- */
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--sp-3);
}
.gallery-grid img {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  border-radius: var(--radius-sm);
  background: var(--color-teal-50);
}

@media (max-width: 640px) { .gallery-grid { grid-template-columns: repeat(2, 1fr); } }
```

- [ ] **Step 4: Verify**

Reload. Expected: 3x2 grid of (currently broken) gallery images on desktop, 2-column on mobile.

- [ ] **Step 5: Commit**

```powershell
git add index.html assets/css/layout.css assets/images
git commit -m "feat: galeria section with 3x2 grid"
```

---

## Task 12: Como chegar section with Google Maps embed

**Files:**
- Modify: `index.html` (append)
- Modify: `assets/css/layout.css` (append)

- [ ] **Step 1: Add markup**

```html
    <section id="como-chegar" class="section section--tint como-chegar">
      <div class="container como-chegar__inner">
        <div class="como-chegar__info fade-in">
          <span class="label">Como chegar</span>
          <h2>Visite o estúdio.</h2>
          <address class="address">
            R. Manoel Claudino Barbosa, 1934 — Sala 9<br>
            Iguaçu — Fazenda Rio Grande / PR<br>
            CEP 83833-080
          </address>
          <a class="cta" href="https://www.google.com/maps/dir/?api=1&destination=R.+Manoel+Claudino+Barbosa%2C+1934+-+Iguaçu%2C+Fazenda+Rio+Grande+-+PR%2C+83833-080" target="_blank" rel="noopener">
            Traçar rota no Google Maps
            <span aria-hidden="true">→</span>
          </a>
        </div>
        <div class="como-chegar__map fade-in">
          <iframe
            title="Mapa — Hanna Pilates"
            src="https://www.google.com/maps?q=R.+Manoel+Claudino+Barbosa%2C+1934+-+Iguaçu%2C+Fazenda+Rio+Grande+-+PR%2C+83833-080&output=embed"
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
            allowfullscreen></iframe>
        </div>
      </div>
    </section>
```

- [ ] **Step 2: Append styles**

```css
/* ---------- Como chegar ---------- */
.como-chegar__inner {
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
  gap: var(--sp-12);
  align-items: center;
}
.address {
  font-style: normal;
  font-size: var(--fs-md);
  color: var(--color-ink);
  line-height: 1.7;
  margin: var(--sp-4) 0 var(--sp-6);
}
.como-chegar__map iframe {
  width: 100%;
  aspect-ratio: 4 / 3;
  border: 0;
  border-radius: var(--radius-md);
  background: var(--color-teal-50);
}

@media (max-width: 900px) {
  .como-chegar__inner { grid-template-columns: 1fr; gap: var(--sp-8); }
}
```

- [ ] **Step 3: Verify**

Reload. Expected: address text + CTA button on left, Google Maps embed on right (a real map should render). Test CTA → opens Google Maps directions page in new tab.

- [ ] **Step 4: Commit**

```powershell
git add index.html assets/css/layout.css
git commit -m "feat: como chegar section with maps embed and directions cta"
```

---

## Task 13: Contato final section + footer

**Files:**
- Modify: `index.html` (append)
- Modify: `assets/css/layout.css` (append)

- [ ] **Step 1: Add markup**

```html
    <section id="contato" class="section contato">
      <div class="container">
        <header class="section-header fade-in">
          <span class="label">Fale com a gente</span>
          <h2>Vem conhecer o estúdio.</h2>
          <p class="subtitle">Manda uma mensagem que a gente combina um horário pra você visitar.</p>
        </header>
        <div class="contact-grid">
          <a class="contact-card contact-card--wpp fade-in" href="https://wa.me/5541999020565?text=Oi%20Hanna%2C%20vi%20seu%20site%20e%20queria%20conhecer%20o%20est%C3%BAdio" target="_blank" rel="noopener">
            <span class="contact-card__icon" aria-hidden="true">
              <svg viewBox="0 0 32 32" width="28" height="28" fill="currentColor"><path d="M16 3C9 3 3.5 8.5 3.5 15.5c0 2.5.7 4.8 1.9 6.8L3 29l6.9-2.3c1.9 1 4 1.6 6.1 1.6 7 0 12.5-5.5 12.5-12.5S23 3 16 3zm0 22.7c-1.9 0-3.8-.5-5.4-1.5l-.4-.2-4.1 1.4 1.4-4-.2-.4c-1-1.7-1.6-3.7-1.6-5.7 0-5.8 4.7-10.5 10.5-10.5s10.5 4.7 10.5 10.5-4.7 10.4-10.7 10.4zm5.7-7.8c-.3-.2-1.8-.9-2.1-1-.3-.1-.5-.2-.7.2-.2.3-.8 1-.9 1.2-.2.2-.3.2-.6.1-.3-.2-1.3-.5-2.5-1.5-.9-.8-1.5-1.8-1.7-2.1-.2-.3 0-.5.1-.6.1-.1.3-.3.4-.5.1-.2.2-.3.3-.5.1-.2 0-.4 0-.5 0-.1-.7-1.6-.9-2.2-.2-.6-.5-.5-.7-.5h-.6c-.2 0-.5.1-.8.4-.3.3-1 1-1 2.5s1.1 2.9 1.2 3.1c.2.2 2.2 3.4 5.4 4.7.8.3 1.4.5 1.9.7.8.3 1.5.2 2.1.1.6-.1 1.8-.7 2.1-1.4.3-.7.3-1.3.2-1.4-.1-.1-.3-.2-.6-.4z"/></svg>
            </span>
            <div>
              <strong>WhatsApp</strong>
              <span>(41) 99902-0565</span>
            </div>
          </a>
          <a class="contact-card fade-in" href="https://www.instagram.com/hannapilates.fisioterapia/" target="_blank" rel="noopener">
            <span class="contact-card__icon" aria-hidden="true">
              <svg viewBox="0 0 32 32" width="28" height="28" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="5" width="22" height="22" rx="5"/><circle cx="16" cy="16" r="5"/><circle cx="22.5" cy="9.5" r="1.3" fill="currentColor" stroke="none"/></svg>
            </span>
            <div>
              <strong>Instagram</strong>
              <span>@hannapilates.fisioterapia</span>
            </div>
          </a>
          <a class="contact-card fade-in" href="tel:+5541999020565">
            <span class="contact-card__icon" aria-hidden="true">
              <svg viewBox="0 0 32 32" width="28" height="28" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 5h5l2 6-3 2c1.5 3 4 5.5 7 7l2-3 6 2v5c0 1.5-1.5 3-3 3C13 27 5 19 5 8c0-1.5 1.5-3 3-3z"/></svg>
            </span>
            <div>
              <strong>Telefone</strong>
              <span>(41) 99902-0565</span>
            </div>
          </a>
        </div>
      </div>
    </section>

    <footer class="footer">
      <div class="container footer__inner">
        <p>© <span id="year">2026</span> Hanna Pilates · R. Manoel Claudino Barbosa, 1934 — Sala 9, Fazenda Rio Grande/PR</p>
      </div>
    </footer>
```

- [ ] **Step 2: Append styles**

```css
/* ---------- Contato ---------- */
.contact-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--sp-4);
  max-width: 900px;
  margin: 0 auto;
}
.contact-card {
  display: flex;
  align-items: center;
  gap: var(--sp-4);
  padding: var(--sp-6);
  background: var(--color-paper);
  border: 1px solid var(--color-line);
  border-radius: var(--radius-md);
  color: var(--color-ink);
  transition: transform .2s var(--ease), border-color .2s var(--ease);
}
.contact-card:hover { transform: translateY(-2px); border-color: var(--color-teal-600); color: var(--color-ink); }
.contact-card__icon {
  width: 48px;
  height: 48px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: var(--color-teal-50);
  border-radius: 50%;
  color: var(--color-teal-900);
  flex-shrink: 0;
}
.contact-card strong { display: block; font-family: var(--font-sans); font-size: var(--fs-sm); letter-spacing: 0.05em; text-transform: uppercase; color: var(--color-teal-600); }
.contact-card span { font-family: var(--font-serif); font-size: var(--fs-md); color: var(--color-teal-900); }
.contact-card--wpp .contact-card__icon { background: var(--color-whatsapp); color: white; }

@media (max-width: 900px) { .contact-grid { grid-template-columns: 1fr; } }

/* ---------- Footer ---------- */
.footer {
  background: var(--color-teal-900);
  color: var(--color-paper);
  padding: var(--sp-8) 0;
  text-align: center;
  font-size: var(--fs-sm);
}
.footer p { margin: 0; opacity: 0.85; }
```

- [ ] **Step 3: Verify**

Reload. Expected: 3 contact cards (WhatsApp, Instagram, Telefone) with icons. Footer with copyright. Test WhatsApp card → opens WhatsApp. Test phone card → triggers `tel:` (on desktop may show a prompt; on mobile dials).

- [ ] **Step 4: Commit**

```powershell
git add index.html assets/css/layout.css
git commit -m "feat: contato final section and footer"
```

---

## Task 14: Floating WhatsApp button

**Files:**
- Modify: `index.html` (add just before closing `</body>`)
- Modify: `assets/css/layout.css` (append)

- [ ] **Step 1: Add floating button before `<script src="assets/js/main.js" defer></script>`**

```html
  <a
    class="whatsapp-float"
    href="https://wa.me/5541999020565?text=Oi%20Hanna%2C%20vi%20seu%20site%20e%20queria%20conhecer%20o%20est%C3%BAdio"
    target="_blank"
    rel="noopener"
    aria-label="Conversar pelo WhatsApp">
    <svg viewBox="0 0 32 32" width="28" height="28" fill="currentColor" aria-hidden="true"><path d="M16 3C9 3 3.5 8.5 3.5 15.5c0 2.5.7 4.8 1.9 6.8L3 29l6.9-2.3c1.9 1 4 1.6 6.1 1.6 7 0 12.5-5.5 12.5-12.5S23 3 16 3zm0 22.7c-1.9 0-3.8-.5-5.4-1.5l-.4-.2-4.1 1.4 1.4-4-.2-.4c-1-1.7-1.6-3.7-1.6-5.7 0-5.8 4.7-10.5 10.5-10.5s10.5 4.7 10.5 10.5-4.7 10.4-10.7 10.4zm5.7-7.8c-.3-.2-1.8-.9-2.1-1-.3-.1-.5-.2-.7.2-.2.3-.8 1-.9 1.2-.2.2-.3.2-.6.1-.3-.2-1.3-.5-2.5-1.5-.9-.8-1.5-1.8-1.7-2.1-.2-.3 0-.5.1-.6.1-.1.3-.3.4-.5.1-.2.2-.3.3-.5.1-.2 0-.4 0-.5 0-.1-.7-1.6-.9-2.2-.2-.6-.5-.5-.7-.5h-.6c-.2 0-.5.1-.8.4-.3.3-1 1-1 2.5s1.1 2.9 1.2 3.1c.2.2 2.2 3.4 5.4 4.7.8.3 1.4.5 1.9.7.8.3 1.5.2 2.1.1.6-.1 1.8-.7 2.1-1.4.3-.7.3-1.3.2-1.4-.1-.1-.3-.2-.6-.4z"/></svg>
  </a>
```

- [ ] **Step 2: Append styles**

```css
/* ---------- Floating WhatsApp ---------- */
.whatsapp-float {
  position: fixed;
  bottom: clamp(1rem, 3vw, 1.5rem);
  right: clamp(1rem, 3vw, 1.5rem);
  width: 56px;
  height: 56px;
  background: var(--color-whatsapp);
  color: white;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 8px 24px -4px rgba(0,0,0,0.25);
  z-index: 100;
  transition: transform .2s var(--ease), box-shadow .2s var(--ease);
  animation: wpp-pulse 2.4s infinite;
}
.whatsapp-float:hover { transform: scale(1.07); color: white; box-shadow: 0 12px 30px -4px rgba(37,211,102,0.45); }
.whatsapp-float:focus-visible { outline: 3px solid var(--color-teal-900); outline-offset: 3px; }

@keyframes wpp-pulse {
  0%, 100% { box-shadow: 0 8px 24px -4px rgba(0,0,0,0.25), 0 0 0 0 rgba(37,211,102,0.4); }
  50% { box-shadow: 0 8px 24px -4px rgba(0,0,0,0.25), 0 0 0 14px rgba(37,211,102,0); }
}

@media (prefers-reduced-motion: reduce) { .whatsapp-float { animation: none; } }
```

- [ ] **Step 3: Verify**

Reload. Expected: green WhatsApp circle pinned to bottom-right, pulsing gently. Click → opens WhatsApp with pre-filled message. Tab focus works (visible outline).

- [ ] **Step 4: Commit**

```powershell
git add index.html assets/css/layout.css
git commit -m "feat: floating whatsapp button with pulse and pre-filled message"
```

---

## Task 15: JavaScript — smooth scroll polyfill + fade-in observer + year

**Files:**
- Modify: `assets/js/main.js`

- [ ] **Step 1: Write JS**

Write to `assets/js/main.js`:

```javascript
(function () {
  'use strict';

  // 1. Footer year
  var yearEl = document.getElementById('year');
  if (yearEl) yearEl.textContent = new Date().getFullYear();

  // 2. Fade-in on scroll
  var fadeEls = document.querySelectorAll('.fade-in');
  if ('IntersectionObserver' in window && fadeEls.length) {
    var observer = new IntersectionObserver(function (entries) {
      entries.forEach(function (entry) {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible');
          observer.unobserve(entry.target);
        }
      });
    }, { rootMargin: '0px 0px -10% 0px', threshold: 0.05 });
    fadeEls.forEach(function (el) { observer.observe(el); });
  } else {
    // Fallback — show everything immediately
    fadeEls.forEach(function (el) { el.classList.add('is-visible'); });
  }

  // 3. Smooth scroll for in-page anchors (extra safety beyond CSS scroll-behavior)
  document.querySelectorAll('a[href^="#"]').forEach(function (link) {
    link.addEventListener('click', function (e) {
      var id = this.getAttribute('href');
      if (id.length <= 1) return;
      var target = document.querySelector(id);
      if (!target) return;
      e.preventDefault();
      target.scrollIntoView({ behavior: 'smooth', block: 'start' });
      // Update URL without jumping
      if (history.replaceState) history.replaceState(null, '', id);
    });
  });
})();
```

- [ ] **Step 2: Verify**

Reload. Expected:
- Footer year shows current year (2026)
- Scrolling down → sections fade in as they enter viewport
- Clicking nav links → smooth scrolls to section
- No console errors

- [ ] **Step 3: Commit**

```powershell
git add assets/js/main.js
git commit -m "feat: fade-in observer, smooth scroll and dynamic year"
```

---

## Task 16: Responsive polish + final visual pass

**Files:**
- Modify: `assets/css/layout.css` (append final responsive overrides)

- [ ] **Step 1: Test current state on multiple widths**

Open `index.html` in browser. Use DevTools device toolbar. Test:
- 360px (small Android)
- 390px (iPhone 14)
- 768px (tablet)
- 1024px (small desktop)
- 1440px (desktop)

Note any visual issues.

- [ ] **Step 2: Append final responsive polish**

```css
/* ---------- Final responsive polish ---------- */
@media (max-width: 480px) {
  .hero__copy h1 { font-size: 2rem; }
  .hero__sub { font-size: var(--fs-base); }
  .section { padding-top: 3.5rem; padding-bottom: 3.5rem; }
  .whatsapp-float { width: 52px; height: 52px; }
}

@media (min-width: 1280px) {
  .container { padding-left: var(--sp-8); padding-right: var(--sp-8); }
}

/* Tighten section header spacing on mobile */
@media (max-width: 640px) {
  .section-header { margin-bottom: var(--sp-8); }
}
```

- [ ] **Step 3: Verify each breakpoint again**

Re-test all five widths from Step 1. Expected: no horizontal scroll, no overlapping text, hero readable at 360px, CTAs tappable (>44px tall).

- [ ] **Step 4: Commit**

```powershell
git add assets/css/layout.css
git commit -m "style: responsive polish for small and large viewports"
```

---

## Task 17: Accessibility, SEO, Lighthouse pass

**Files:**
- Modify (if needed): `index.html`, CSS files

- [ ] **Step 1: Validate HTML**

Run:
```powershell
# Use the online validator with a local file: easiest path is to copy file content into validator.w3.org/nu/#textarea
# Or install html-validate locally:
npx --yes html-validate index.html
```

Expected: no errors. Fix any (typical issues: missing `alt`, invalid attribute order, etc.).

- [ ] **Step 2: Run Lighthouse**

In Chrome DevTools → Lighthouse → run mobile audit on `index.html` (use `file://` URL or `npx serve .`).

Targets:
- Performance ≥ 85
- Accessibility ≥ 90
- Best Practices ≥ 90
- SEO ≥ 90

- [ ] **Step 3: Fix common issues**

If accessibility flags any:
- Missing `lang` on `<html>` → already set to `pt-BR`
- Low contrast → all text uses teal-900 on paper, which passes AA
- Missing form labels → no forms in this site, so N/A
- Missing alt → check every `<img>` has `alt`
- Skipped heading levels → confirm h1 → h2 → h3 only, no skipping

If SEO flags:
- Missing meta description → already in head
- Missing `<title>` → already present

If performance flags large images:
- Add `loading="lazy"` to all images below the hero (already done in earlier tasks)
- Consider WebP conversion for production images (note in README, don't block here)

- [ ] **Step 4: Run an alternate audit (optional)**

Run:
```powershell
npx --yes pa11y http://localhost:3000  # if you ran `npx serve .`
```

Expected: 0 errors.

- [ ] **Step 5: Commit any fixes**

```powershell
git add -A
git commit -m "fix: accessibility and lighthouse pass"
```

(Skip if no changes were needed.)

---

## Task 18: Deploy config + final README

**Files:**
- Create: `netlify.toml`
- Modify: `README.md`

- [ ] **Step 1: Create `netlify.toml`**

Write to `netlify.toml`:

```toml
[build]
  publish = "."

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
    Permissions-Policy = "geolocation=(), microphone=(), camera=()"

[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

- [ ] **Step 2: Update `README.md` with deploy instructions**

Replace the contents of `README.md` with:

```markdown
# Hanna Pilates — site institucional

Site single-page do estúdio Hanna Pilates (Fazenda Rio Grande, PR).

## Stack
HTML5 + CSS3 + JS vanilla. Sem build step.

## Como rodar local
Abrir `index.html` em qualquer navegador. Para um servidor local (recomendado pra testar fonts/embed):

```bash
npx serve .
```

## Como trocar fotos
Substituir os arquivos em `assets/images/` mantendo o mesmo nome. O HTML não precisa ser editado.

| Arquivo | O que é | Tamanho mínimo |
|---|---|---|
| `hero-studio.jpg` | Hero — estúdio com logo na parede | 1600px de largura |
| `hanna-portrait.jpg` | Retrato da Hanna (vertical) | 1200x1500 |
| `modalidade-solo.jpg` | Card — pilates solo | 1000x1000 |
| `modalidade-aparelhos.jpg` | Card — aparelhos (Cadillac/Reformer) | 1000x1000 |
| `modalidade-aereo.jpg` | Card — pilates aéreo (tiras) | 1000x1000 |
| `gallery-01.jpg` ... `gallery-06.jpg` | Galeria do estúdio | 800x800 |

Formato recomendado: JPG ou WebP otimizados (<200KB cada).

Arquivos `.placeholder.txt` podem ser deletados após colocar as fotos reais.

## Como editar textos
Todo o conteúdo está em `index.html`. As decisões de design vivem em `assets/css/tokens.css` (cores, fontes, espaçamento).

## Deploy

### Opção 1 — Netlify (drag and drop)
1. Acessar https://app.netlify.com/drop
2. Arrastar a pasta inteira do projeto
3. Pronto — URL gerada automaticamente

### Opção 2 — Netlify (via git)
1. Subir o repositório no GitHub
2. Netlify → "Add new site" → "Import from git" → escolher repo
3. Build settings: deixar vazio (não há build). Publish directory: `.`

### Opção 3 — Vercel
1. `npx vercel` na raiz do projeto
2. Aceitar os defaults

## Domínio
Comprar em registro.br ou similar. Apontar para Netlify/Vercel via DNS conforme instruções do provedor.

## Decisões de design
Spec completo em `docs/superpowers/specs/2026-05-25-hanna-pilates-design.md`.

## Conteúdo pendente
Após call com a Hanna, refinar:
- Headline do hero
- Texto da seção "Sobre"
- Descrições das modalidades
- Lista real de "Para quem é"
- Quais 4-6 fotos exatas usar na galeria
```

- [ ] **Step 3: Verify deploy locally**

Run:
```powershell
npx --yes serve .
```

Open the printed URL (usually `http://localhost:3000`). Expected: site loads identical to opening `index.html` directly, but with proper headers.

- [ ] **Step 4: Commit**

```powershell
git add netlify.toml README.md
git commit -m "chore: netlify deploy config and complete README"
```

- [ ] **Step 5: Final verification**

Read through the whole site end-to-end one last time:
- Every section renders
- All CTAs work (WhatsApp opens, Instagram opens, phone triggers, maps directions work)
- Floating WhatsApp visible and clickable
- Mobile layout intact at 360px
- Lighthouse scores still meet targets

If everything passes, the site is ready for the user to drop in real photos and deploy.

---

## Spec coverage self-check

| Spec section | Implemented in |
|---|---|
| 2. Objetivos: WhatsApp funnel | Tasks 6, 13, 14 (hero CTA, contact cards, floating button) |
| 3. Posicionamento híbrido | Tasks 6, 7 (hero headline + sobre section) |
| 3. Direção visual orgânico botânico | Tasks 3, 4, 5, 6, 7 (tokens, SVG decorations, hero/sobre styling) |
| 3. Só WhatsApp | Tasks 6, 13, 14 (no form anywhere) |
| 3. Modalidades solo/aparelhos/aéreo | Task 8 |
| 3. Fotos placeholder swappable | Tasks 1, 6, 7, 8, 11 (`.placeholder.txt` notes) |
| 3. Tech HTML/CSS/JS estático | Entire plan |
| 3. Netlify hosting | Task 18 |
| 4. Paleta | Task 3 |
| 4. Tipografia (Cormorant + Inter) | Tasks 2, 4 |
| 4. Motivo botânico recorrente | Tasks 5, 6, 7 |
| 5.1 Hero | Task 6 |
| 5.2 Sobre | Task 7 |
| 5.3 Modalidades | Task 8 |
| 5.4 Para quem é | Task 9 |
| 5.5 Por que pilates | Task 10 |
| 5.6 Galeria | Task 11 |
| 5.7 Como chegar + maps | Task 12 |
| 5.8 Contato final | Task 13 |
| 5.9 Floating WhatsApp | Task 14 |
| 7. Mobile-first | Tasks 4-16 (all breakpoints) |
| 7. Performance (lazy load, font-display) | Tasks 2, 6, 7, 8, 11 + Task 17 |
| 7. Accessibility (alt, contrast, headings) | Tasks 2, 6+, Task 17 |
| 7. SEO + Open Graph + Schema | Task 2 |
| 8. Conteúdo pendente da call | README (Task 18) lists items |
| 10. Critérios de "pronto" | Task 17 (Lighthouse) + Task 18 (final verification) |

All spec sections covered.

---

## Execution Handoff

**Plan complete and saved to `docs/superpowers/plans/2026-05-25-hanna-pilates-site.md`. Two execution options:**

**1. Subagent-Driven (recommended)** — I dispatch a fresh subagent per task, review between tasks, fast iteration.

**2. Inline Execution** — Execute tasks in this session using executing-plans, batch execution with checkpoints.

**Which approach?**
