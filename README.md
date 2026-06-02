# fat-tech-growthOS-landing

> **Landing page oficial do produto fat-tech-growthOS.**
> Trabalho derivativo da [growthOS-landing original](https://github.com/melgarafael/growthOS-landing) — rebrand visual e editorial pela **FAT Tech**, mantida por [Walfredo Figueiredo Neto](https://www.linkedin.com/in/walfredo-figueiredo-neto-2a04105b/).

[![License: MIT](https://img.shields.io/badge/License-MIT-00f0ff.svg)](LICENSE)
[![Brand: FAT Tech](https://img.shields.io/badge/Brand-FAT_Tech-ff2d78)](https://fattech.com.br)
[![Idioma: PT-BR · EN · ES](https://img.shields.io/badge/i18n-PT--BR_·_EN_·_ES-a855f7)](src/i18n)

---

## O que é

Landing page imersiva de **11 cenas** que apresenta o `fat-tech-growthOS` — o motor autônomo de marketing baseado em Claude Code rebrand para a **FAT Tech**. Construída em **HTML/CSS/JS vanilla** (zero build step, zero framework), com sistema próprio de design tokens, motor de scroll personalizado e i18n triplo (PT-BR / EN / ES).

A página foi desenhada como **prova de capacidade do próprio produto** — todo elemento visual (palette, glow, terminal, scenes) é gerado por skills do `fat-tech-growthOS` ou inspirado na linguagem visual da FAT Tech.

## Diferenciais (vs. landing original)

| Aspecto | growthOS-landing original | fat-tech-growthOS-landing |
|---|---|---|
| Palette | Violet (`#A78BFA`) único | **Cyan + Pink + Purple** FAT Tech (`#00f0ff`, `#ff2d78`, `#a855f7`) |
| Tipografia | Space Grotesk + Inter + JetBrains Mono | **Orbitron + Rajdhani + Share Tech Mono** (oficial FAT Tech) |
| Theme color | (não definido) | `#06060e` (preto profundo FAT Tech) |
| Idioma default | Inglês | **PT-BR** (interior do Brasil first) |
| Footer | "rendered from code" | "Desenvolvido com IA pela FAT Tech" + autoria |
| OG tags | Mínimo | Completo (`og:type`, `og:locale=pt_BR`, `og:site_name=FAT Tech`) |
| Atribuição | Não cita autor | Cita autor original + mantenedor FAT Tech |

## Stack

```
zero build step · zero framework · zero npm install
├── HTML5 semântico
├── CSS custom properties (design tokens em src/css/tokens.css)
├── Vanilla JS (scroll engine + i18n)
├── Google Fonts (Orbitron · Rajdhani · Share Tech Mono)
└── Schema.org JSON-LD (SEO)
```

Cabe num gist. Roda em qualquer CDN estático. Não precisa de Node em produção.

## Estrutura de arquivos

```
fat-tech-growthOS-landing/
├── index.html                # Landing principal — 11 cenas (~500 linhas)
├── LICENSE                   # MIT (original + FAT Tech)
├── README.md                 # Este arquivo
├── docs/
│   ├── index.html            # Página de documentação técnica
│   └── docs.css              # CSS exclusivo das docs
├── src/
│   ├── css/
│   │   ├── tokens.css        # Design tokens FAT Tech (single source of truth)
│   │   ├── base.css          # Reset, body, helpers
│   │   ├── components.css    # Buttons, terminal, eyebrow, body-text
│   │   ├── scenes.css        # CSS por cena (hero, problem, agitation, etc.)
│   │   └── showcase.css      # Cards empilhados + mini-componentes
│   ├── i18n/
│   │   ├── pt-br.js          # Dicionário PT-BR (canônico)
│   │   ├── en.js             # Dicionário EN
│   │   └── es.js             # Dicionário ES
│   └── js/
│       ├── i18n.js           # Engine de troca de idioma
│       └── scroll-engine.js  # Reveals, counters, IntersectionObserver
└── .github/
    └── workflows/
        ├── ci.yml            # Lint HTML + valida links + valida i18n keys
        └── deploy.yml        # Deploy automático em GitHub Pages
```

## Como rodar localmente

**Opção 1 — sem instalar nada** (basta um servidor estático):

```bash
# Python (já vem instalado no macOS/Linux e no WSL)
python -m http.server 8080

# OU Node (se você tem)
npx serve -p 8080

# OU PowerShell (Windows nativo, sem nada instalado)
# Abrir o index.html direto no navegador funciona, mas i18n.js exige servidor.
```

Abrir http://localhost:8080.

**Opção 2 — VS Code Live Server:** instale a extensão Live Server, abra `index.html`, "Open with Live Server".

## Como customizar

### 1. Trocar a palette FAT Tech por outra

Toda cor vive em `src/css/tokens.css` como CSS custom property. **Não tem cor hardcoded** em nenhum outro arquivo. Você muda lá e a landing inteira se adapta.

```css
/* Exemplo: trocar cyan por verde */
--vi:        #00ff88;   /* antes: #00f0ff */
--vi-glow:   rgba(0, 255, 136, 0.4);
```

### 2. Adicionar um 4º idioma

1. Copie `src/i18n/pt-br.js` → `src/i18n/fr.js` (ou outro código ISO).
2. Traduza as strings preservando as chaves.
3. Adicione `<script src="src/i18n/fr.js"></script>` em `index.html` antes do `<script src="src/js/i18n.js">`.
4. Adicione `LANG_FR` ao array `langs` em `src/js/i18n.js`.

### 3. Editar copy sem mexer no HTML

Toda string visível na landing tem um atributo `data-i18n="chave"`. Procure a chave em `src/i18n/pt-br.js` e edite o valor — o HTML não precisa ser tocado.

```html
<h1 class="hero-text"><span data-i18n="hero_h1_3">terminal.</span></h1>
```

```js
// src/i18n/pt-br.js
hero_h1_3: "terminal.",   // <- edite aqui
```

### 4. Adicionar uma cena nova

1. Duplique um bloco `<section class="section">...</section>` em `index.html`.
2. Adicione as chaves de texto em todas as 3 línguas em `src/i18n/`.
3. Se precisar de estilo único, adicione em `src/css/scenes.css`.

## Deploy

### GitHub Pages (recomendado — workflow incluído)

O workflow `.github/workflows/deploy.yml` faz deploy automático em push para `main`:

1. Push para `main`.
2. Em **Settings → Pages**, escolha "GitHub Actions" como source.
3. A URL fica `https://shunwalchin.github.io/fat-tech-growthOS-landing/`.

### Vercel / Netlify / Cloudflare Pages

Conectar o repo. Build command: nenhum. Output dir: `/`. Pronto.

### CDN próprio (S3, R2, BunnyCDN)

```bash
# Upload completo (sem build necessário)
aws s3 sync . s3://meu-bucket --exclude ".git/*" --exclude "node_modules/*"
```

## Segurança

- **Sem dependências runtime.** Zero `npm install`, zero `node_modules`. Surface de ataque mínimo.
- **Sem coleta de dados.** A landing não tem analytics nem rastreio. Adicionar é opt-in via meta tag.
- **Subresource Integrity (SRI)** recomendado para o link do Google Fonts (a próxima versão vai incluir).
- **CSP headers** sugeridos em produção:
  ```
  Content-Security-Policy: default-src 'self'; font-src 'self' https://fonts.gstatic.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; script-src 'self';
  ```
- **Sem links inline para terceiros** além do Google Fonts e do GitHub (que são todos `https://` e checáveis).

## CI / CD

`.github/workflows/ci.yml` valida em cada push:

- HTML válido (htmlhint)
- Links internos resolvem
- i18n: todas as 3 línguas têm o mesmo conjunto de chaves (sem buraco)
- CSS sintaxe OK (stylelint)

`.github/workflows/deploy.yml` faz deploy em GitHub Pages quando o CI passar em `main`.

## Documentação adicional

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — visão técnica das 11 cenas
- [docs/CUSTOMIZATION.md](docs/CUSTOMIZATION.md) — guia profundo de customização visual
- [docs/I18N.md](docs/I18N.md) — como adicionar idiomas
- [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) — deploy em 5 providers (GitHub Pages, Vercel, Netlify, S3, Cloudflare)

## Atribuição

Este repositório é um **trabalho derivativo MIT** da landing original [`melgarafael/growthOS-landing`](https://github.com/melgarafael/growthOS-landing) de Rafael Melga. As mudanças cobertas pelo copyright FAT Tech são:

- Rebrand visual completo (palette, fontes, theme color)
- Rebrand editorial (copy, tagline, mensagem-âncora, voz)
- Footer e atribuição
- Documentação em PT-BR
- CI/CD workflows
- Estrutura de docs interna (`docs/ARCHITECTURE`, `CUSTOMIZATION`, `I18N`, `DEPLOYMENT`)

O LICENSE preserva integralmente o copyright original de Rafael Melga.

## Suporte

- WhatsApp FAT Tech: [wa.me/15559098369](https://wa.me/15559098369)
- Email: contato@fattech.com.br
- LinkedIn: [Walfredo Figueiredo Neto](https://www.linkedin.com/in/walfredo-figueiredo-neto-2a04105b/)
- Issues: use a aba **Issues** deste repositório

---

<sub>**Desenvolvido com IA pela [FAT Tech](https://fattech.com.br)** · Walfredo Figueiredo Neto · 2026</sub>
