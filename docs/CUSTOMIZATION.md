# Customization — fat-tech-growthOS-landing

> Guia profundo de como adaptar a landing para outra marca, cor, idioma ou produto.

---

## Cenário 1 — Trocar a palette inteira

Toda cor vive em [`src/css/tokens.css`](../src/css/tokens.css). Substitua os valores e a landing inteira se reflete.

### Exemplo: tema "Solar" (laranja + creme)

```css
:root {
  --bg:         #1a0e08;
  --bg-1:       #2a1810;
  --bg-2:       #361e15;
  --bg-3:       #422b20;
  --bg-code:    #15090a;

  --ink:        #fef3e2;
  --ink-2:      #d4a574;
  --ink-3:      #8a6240;

  --vi:         #ff8c1a;   /* laranja FAT */
  --vi-hover:   #ffb366;
  --vi-active:  #cc6600;
  --vi-glow:    rgba(255, 140, 26, 0.4);

  --pink:       #ff4500;
  --purple:     #ff6b35;
  --ok:         #d4ed16;
}
```

Não toque em nenhum outro arquivo — a propagação é automática.

## Cenário 2 — Trocar tipografia

1. **Mude o `<link>` no `index.html`**:
   ```html
   <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap" rel="stylesheet">
   ```
2. **Atualize os tokens em `tokens.css`**:
   ```css
   --font-display: 'Inter', system-ui, sans-serif;
   --font-body:    'Inter', system-ui, sans-serif;
   --font-mono:    ui-monospace, monospace;
   ```

Pronto.

## Cenário 3 — Adaptar para outro produto (não growthOS)

Trabalho conceitual: a estrutura PAS (Problem → Agitation → Solution → CTA) das cenas 3-11 é genérica. Para reusar:

1. **Reescreva os dicionários i18n** com o copy do seu produto (mantenha as chaves).
2. **Atualize as 4 demos do showcase** (cenas 6a-6d) — substitua os 4 cards por screenshots/mockups do seu produto.
3. **Atualize a árvore de arquitetura** (cena 8) — troque os nomes dos agentes pela hierarquia/módulos do seu sistema.
4. **Atualize as métricas** (cena 2) — `data-count="9"` etc.

O HTML não precisa ser tocado.

## Cenário 4 — Reduzir para landing single-scene

Cole só a `<section class="scene-hero">` e o `<section id="final">` em um arquivo novo. Inclua apenas:
- `tokens.css`
- `base.css`
- `components.css`
- Apenas as classes da cena hero do `scenes.css`

Resultado: ~10 KB. Lighthouse 100.

## Cenário 5 — Adicionar dark/light toggle

A landing já é dark por padrão. Para suportar light:

1. **Em `tokens.css`**, mova `:root` para `[data-theme="dark"]`. Crie `[data-theme="light"]` com os equivalentes.
2. **Adicione um botão no nav**:
   ```html
   <button id="theme-toggle">☀ / ☾</button>
   ```
3. **Engine** (inline em `index.html`):
   ```js
   const tog = document.getElementById('theme-toggle');
   tog?.addEventListener('click', () => {
     const cur = document.documentElement.dataset.theme || 'dark';
     document.documentElement.dataset.theme = cur === 'dark' ? 'light' : 'dark';
     localStorage.setItem('ftgo_theme', document.documentElement.dataset.theme);
   });
   document.documentElement.dataset.theme = localStorage.getItem('ftgo_theme') || 'dark';
   ```

## Cenário 6 — Trocar a cena de "showcase" inteira

Cena 6 (cards empilhados com 4 demos) é o item mais custoso de manter. Se você não vai usar:

1. Apague `<section class="showcase ...">` em `index.html`.
2. Apague `src/css/showcase.css` e o `<link>` correspondente.
3. Apague o inline script que controla os pips (em `index.html`, linhas ~442-467).

Economiza ~12 KB.

## Cenário 7 — Adicionar analytics opt-in (LGPD-safe)

```html
<!-- Antes do </body> -->
<script>
  // Só carrega se o usuário consentiu via cookie banner
  if (localStorage.getItem('ftgo_analytics_ok') === '1') {
    const s = document.createElement('script');
    s.async = true;
    s.src = 'https://plausible.io/js/script.js';
    s.dataset.domain = 'seudominio.com.br';
    document.head.appendChild(s);
  }
</script>
```

Recomendamos Plausible ou Umami (sem cookies, sem PII) sobre GA4.

## Cenário 8 — Trocar idioma default

Em `src/js/i18n.js`, procure a lógica de detecção e force o default:

```js
// antes
const browserLang = navigator.language?.toLowerCase().startsWith('pt') ? 'pt-br' : 'en';

// depois (força PT-BR para todo mundo, ignora navegador)
const browserLang = 'pt-br';
```

## Cenário 9 — Internacionalizar para outro mercado (sem ser PT/EN/ES)

Adicionar **francês** como exemplo — siga o passo a passo em [`I18N.md`](I18N.md).

## Checklist anti-erro pós-customização

- [ ] `tokens.css` válido (sem `;` faltando, vars não duplicadas)
- [ ] Todas as cores hardcoded foram movidas para tokens
- [ ] `data-i18n` keys batem nos 3 dicts (use o lint do CI)
- [ ] OG image existe em `dist/og.png` (1200×630) ou o `<meta og:image>` foi removido
- [ ] Lighthouse local ≥ 95 em todas as 4 métricas (Performance, A11y, BP, SEO)
- [ ] Funciona com JavaScript desabilitado (texto i18n cai pro fallback EN)
- [ ] Botões `.copy-btn` copiam comando correto
