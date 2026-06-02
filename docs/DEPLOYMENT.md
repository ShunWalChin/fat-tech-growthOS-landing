# Deployment — fat-tech-growthOS-landing

> Como publicar em 5 providers diferentes. A landing é estática puro — qualquer CDN serve.

---

## Pré-requisitos

Nenhum. **Não precisa de build step.** O repo está pronto para produção.

(Opcional: se você quer minificar HTML/CSS, use o workflow `deploy-minified.yml` que aplica `html-minifier-terser` + `csso`. Economiza ~20% de bytes.)

## Opção 1 — GitHub Pages (incluso no repo)

O workflow `.github/workflows/deploy.yml` já está configurado.

1. Push para `main`.
2. Em **Settings → Pages**, source = "GitHub Actions".
3. Disponível em `https://shunwalchin.github.io/fat-tech-growthOS-landing/`.

Domain custom: adicione `CNAME` na raiz com seu domínio + configure DNS A record para `185.199.108.153`.

## Opção 2 — Vercel

```bash
# Via CLI
npm i -g vercel
vercel

# Via dashboard
# 1. Import Git Repository
# 2. Framework Preset: Other
# 3. Build Command: (vazio)
# 4. Output Directory: ./
# 5. Deploy
```

Vercel detecta auto, sem config necessária.

## Opção 3 — Netlify

```bash
# Via CLI
npm i -g netlify-cli
netlify deploy --prod --dir=.

# Via dashboard
# 1. Add new site → Import existing project
# 2. Selecione o repo
# 3. Build command: (vazio)
# 4. Publish directory: .
# 5. Deploy
```

Adicione `_headers` na raiz para CSP/security headers:

```
/*
  Content-Security-Policy: default-src 'self'; font-src 'self' https://fonts.gstatic.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; script-src 'self'; img-src 'self' data: https:;
  X-Frame-Options: DENY
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  Permissions-Policy: camera=(), microphone=(), geolocation=()
```

## Opção 4 — Cloudflare Pages

```bash
# Via dashboard
# 1. Workers & Pages → Create application → Pages → Connect to Git
# 2. Selecione o repo
# 3. Framework preset: None
# 4. Build command: (vazio)
# 5. Build output directory: /
# 6. Deploy
```

Cloudflare aplica `_headers` no mesmo formato do Netlify.

## Opção 5 — AWS S3 + CloudFront

```bash
# 1. Criar bucket
aws s3 mb s3://fat-tech-growthos-landing

# 2. Subir
aws s3 sync . s3://fat-tech-growthos-landing \
  --exclude ".git/*" \
  --exclude "node_modules/*" \
  --exclude "docs/*"

# 3. Configurar como site estático
aws s3 website s3://fat-tech-growthos-landing \
  --index-document index.html \
  --error-document index.html

# 4. (Opcional) CloudFront para CDN + HTTPS
aws cloudfront create-distribution \
  --origin-domain-name fat-tech-growthos-landing.s3.amazonaws.com \
  --default-root-object index.html
```

## Opção 6 — Servidor próprio (nginx)

`/etc/nginx/sites-available/landing.conf`:

```nginx
server {
    listen 443 ssl http2;
    server_name growthos.fattech.com.br;

    root /var/www/fat-tech-growthOS-landing;
    index index.html;

    ssl_certificate     /etc/letsencrypt/live/growthos.fattech.com.br/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/growthos.fattech.com.br/privkey.pem;

    # Cache estático
    location ~* \.(css|js|woff2|png|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Headers de segurança
    add_header Content-Security-Policy "default-src 'self'; font-src 'self' https://fonts.gstatic.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; script-src 'self';" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;

    # Index fallback (SPA-like)
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## Configurar domínio próprio

Sugestão: `growthos.fattech.com.br` ou similar.

**DNS:**
- GitHub Pages: `CNAME` apontando para `shunwalchin.github.io`
- Vercel/Netlify/Cloudflare: o provider devolve um CNAME — apontar lá
- S3/CloudFront/nginx: `A` record apontando pro IP

## Pós-deploy: validação

```bash
# Lighthouse
npx lighthouse https://growthos.fattech.com.br --view

# Validação HTML
curl -sS https://growthos.fattech.com.br | npx htmlhint stdin

# Validação SSL/security
curl https://www.ssllabs.com/ssltest/analyze.html?d=growthos.fattech.com.br
curl https://securityheaders.com/?q=growthos.fattech.com.br
```

Target Lighthouse: **95+ em todas as 4 métricas** (Performance, A11y, Best Practices, SEO).

## Rollback

A landing é Git-versionada. Para reverter:

```bash
git revert <sha-do-deploy-ruim>
git push
# CI dispara novo deploy automático
```

Em S3, mantenha versionamento ativo e use `aws s3api list-object-versions` + `restore`.
