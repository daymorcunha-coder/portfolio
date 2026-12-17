# Portfólio — Dayane Cunha

Site estático de portfólio profissional (EHS, meio ambiente industrial e GIS), pronto para publicação no **GitHub Pages**. Sem dependências de build: apenas HTML, CSS e imagens.

## Conteúdo

| Arquivo | Descrição |
|---|---|
| `index.html` | Página inicial: apresentação e projetos |
| `dashboard.html` | Dashboard EHS interativo de demonstração (**dados fictícios e anonimizados**) |
| `mapas.html` | Dois mapas em QGIS de Jundiaí/SP, com texto técnico, método, fontes e limitações |
| `assets/style.css` | Estilos do site |
| `assets/img/` | Imagens otimizadas dos mapas (WebP) |
| `assets/docs/` | PDFs dos mapas e nota metodológica |
| `.nojekyll` | Impede o processamento Jekyll no GitHub Pages |

## Como publicar no GitHub Pages

1. Crie uma conta no GitHub (se ainda não tiver) e um repositório público, por exemplo `portfolio` — ou `<seu-usuario>.github.io` para o site ficar na raiz do seu domínio do GitHub Pages.
2. Envie **todo o conteúdo desta pasta** para a raiz do repositório (pela interface web: *Add file → Upload files*, arrastando os arquivos e pastas; ou via `git push`).
3. No repositório, abra **Settings → Pages**.
4. Em *Build and deployment*, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`. Salve.
5. Aguarde alguns minutos. O endereço aparece na mesma tela, em geral:
   - `https://<seu-usuario>.github.io/portfolio/` (repositório comum), ou
   - `https://<seu-usuario>.github.io/` (repositório `<seu-usuario>.github.io`).
6. Atualize o link nos Destaques do LinkedIn para o novo endereço.

Para atualizar o site depois, basta substituir os arquivos no repositório; o GitHub Pages republica automaticamente.

## Observações

- O dashboard usa apenas dados fictícios e anonimizados; nenhum dado ou marca de empresa real.
- Os mapas usam dados públicos citados em `mapas.html` e na nota metodológica (IBGE, MapBiomas, ANA/SNIRH, CETESB e OpenStreetMap/ODbL).
- Cursos de auditoria interna ISO 14001/45001 são citados como cursos complementares, não certificações.
