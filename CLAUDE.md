# Site-Principal

Herda a Constituição (`C:\Workspace\CLAUDE.md`) e o steering (`frontend.md`).

- **Produto**: portfólio profissional, publicado no GitHub Pages (repositório público).
- **Stack**: HTML, CSS e JavaScript sem framework; testes com Vitest + jsdom.
- **Estrutura**: `index.html`, `contato/`, `curriculo/` · `js/` · `css/` · `tests/` · `server.js` (só desenvolvimento).
- **Regra**: código novo em `js/` vem com testes em `tests/`; cobertura ≥ 80% em código novo.

## Comandos

```bash
npm ci --silent --no-audit --no-fund && npm test
npm start                                             # http://localhost:8000
npm run test:coverage && ../sonarqube/scripts/scan.sh .
```

## Fluxo

`master` é publicada. Desenvolver em `DEV-NNN` e entrar por PR com o CI verde.
