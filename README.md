# MTS Cards - Landing Page

Landing page estática do MTS Cards.

## Deploy

### Heroku

```bash
# Criar app
heroku create mtscards-landing

# Adicionar remote
git remote add heroku https://git.heroku.com/mtscards-landing.git

# Deploy
git push heroku main
```

### Cloudflare Pages

```bash
# Instalar Wrangler
npm install -g wrangler

# Configurar
wrangler config

# Deploy
wrangler pages deploy . --project-name=mtscards-landing
```

## Estrutura

```
mtscards-landing/
├── index.html          # Arquivo principal (SPA)
├── assets/            # Arquivos estáticos (JS, CSS, imagens)
│   ├── index-*.js
│   ├── index-*.css
│   └── ...
├── favicon.ico
├── logo*.png
├── manifest.json
└── package.json
```

## Scripts

- `npm run build` - Build para produção
- `npm run dev` - Desenvolvimento local
- `npm run preview` - Preview do build

## License

MIT