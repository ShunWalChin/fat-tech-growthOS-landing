# Arquitetura — fat-tech-growthOS-landing

> Visão técnica das 11 cenas, dos sistemas de design tokens, scroll engine e i18n.

---

## Diagrama geral

```
                ┌─────────────────────────────────┐
                │     index.html (32 KB)           │
                │  ── 11 sections semânticas       │
                │  ── atributos data-i18n          │
                │  ── data-reveal / data-count     │
                └────────┬────────────────────────┘
                         │
                         ▼
        ┌────────────────┴────────────────┐
        │                                 │
   ┌────▼────┐                       ┌────▼────┐
   │ CSS     │                       │ JS      │
   │ camadas │                       │ engines │
   └────┬────┘                       └────┬────┘
        │                                 │
  tokens.css ──► base.css                 i18n.js (lang switcher)
                  ► components.css        scroll-engine.js (reveals, counters)
                  ► scenes.css            inline scripts (showcase pips, copy)
                  ► showcase.css
```

## As 11 cenas

| # | Section | Skill demonstrada | Função narrativa |
|---|---|---|---|
| 1 | `scene-hero` | sales-page-builder | Hook + comando git clone |
| 2 | metrics band | data-story (animated counters) | Provas numéricas |
| 3 | `scene-problem` | copywriting (PAS) | Problema do dev solo |
| 4 | `scene-agitation` | copywriting (PAS) | Custo da inação |
| 5 | solução + terminal | terminal-mockup | A solução visualizada |
| 6 | `showcase` (cards empilhados) | múltiplas skills | 4 demos: landing, carrossel, vídeo, estratégia |
| 7 | how-it-works (3 passos) | content-creation | Onboarding em 3 comandos |
| 8 | architecture-tree | platform-mastery | Hierarquia de agentes |
| 9 | safety grid | safety-doc | DRY-RUN, kill switch, MIT, markdown |
| 10 | FAQ accordion | content-creation | Quebra objeções |
| 11 | `scene-final` (CTA) | copywriting | Conversão final |

## Design tokens (single source of truth)

Arquivo: [`src/css/tokens.css`](../src/css/tokens.css)

**Regra de ouro:** nenhuma cor, fonte, tamanho ou tempo é hardcoded em `base.css`, `components.css`, `scenes.css` ou `showcase.css`. Tudo vem de `tokens.css`.

Grupos de tokens:

- **Backgrounds** — 5 níveis de elevação (`--bg` a `--bg-3`, `--bg-code`)
- **Ink** — 4 níveis de hierarquia de texto (`--ink` a `--ink-4`)
- **Accent primário** — cyan FAT Tech (`--vi` e variantes)
- **Accents secundários** — pink e purple FAT Tech
- **Semantic** — ok/err/warn/gold
- **Borders** — 2 níveis (`--line`, `--line-h`)
- **Type** — 3 famílias + 7 tamanhos clamp() responsivos
- **Spacing** — 3 gaps clamp() + 3 larguras-âncora
- **Motion** — 2 easings + 3 durations
- **Syntax** — 5 cores exclusivas para blocos de código

## Sistema de scroll (reveal + counters)

Arquivo: [`src/js/scroll-engine.js`](../src/js/scroll-engine.js)

Usa `IntersectionObserver` para 3 padrões:

1. **`data-reveal`** — fade-in + slide-up quando elemento entra no viewport.
2. **`data-reveal-stagger`** — mesmo padrão, mas filhos diretos entram em cascata (delay incremental de 80ms).
3. **`data-count="N"`** — contador numérico anima de 0 a N quando entra no viewport (suporta `data-suffix="+"`).

Zero dependência. ~150 linhas.

## Sistema i18n

Arquivos:
- `src/i18n/pt-br.js` (canônico)
- `src/i18n/en.js`
- `src/i18n/es.js`
- `src/js/i18n.js` (engine)

**Mecanismo:**

1. Cada elemento traduzível tem `data-i18n="chave"`.
2. Os 3 dicionários expõem `LANG_PT_BR`, `LANG_EN`, `LANG_ES` no `window`.
3. `i18n.js` detecta `navigator.language` (default) ou usa o seletor injetado no nav.
4. Salva escolha em `localStorage` (`ftgo_lang`).

**Adicionar idioma:** veja [`I18N.md`](I18N.md).

## Showcase — cards empilhados com pips

Cena 6 (`#showcase-section`) usa CSS `position: sticky` para empilhar 4 cards conforme o scroll. Um `IntersectionObserver` (inline em `index.html` linhas 442-467) atualiza os pips de progresso à direita.

## Performance

| Métrica | Valor |
|---|---|
| Tamanho total (HTML+CSS+JS) | < 50 KB |
| Build step | nenhum |
| Runtime deps | zero (só Google Fonts) |
| First Contentful Paint (target) | < 800ms |
| Lighthouse (target) | 95+ em performance / acessibilidade / SEO |

## Acessibilidade

- HTML semântico (`<nav>`, `<main>`, `<section aria-label>`, `<button>`)
- Skip link `<a class="sr-only">Skip to content</a>`
- Foco visível mantido por padrão (não desabilita outline)
- Contraste WCAG AA validado (cyan `#00f0ff` em bg `#06060e` = 14.5:1)
- `prefers-reduced-motion` respeitado no scroll-engine

## Pontos de extensão

- Trocar palette → editar só `tokens.css`
- Trocar fontes → 1 linha em `index.html` + 3 vars em `tokens.css`
- Adicionar cena → duplicar `<section>` + adicionar chaves i18n + (opcional) regras em `scenes.css`
- Adicionar idioma → ver `I18N.md`
- Trocar i18n key namespace → reformar `data-i18n` + dicts (operação mecânica)
