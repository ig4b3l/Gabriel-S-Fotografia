# GS.Fotografia — Portfolio Website

## Estrutura de arquivos

```
/
├── index.html          ← Página principal (HTML + CSS + JS)
├── favicon.svg         ← Ícone do site
├── robots.txt          ← Configuração para buscadores
├── sitemap.xml         ← Mapa do site (atualizar a URL do seu domínio)
└── assets/
    └── img/
        ├── perfil.jpg
        ├── portfolio-1.jpg  até  portfolio-6.jpg
        ├── casal-01.jpg     até  casal-06.jpg
        ├── cha-01.jpg       até  cha-06.jpg
        └── evento-01.jpg    até  evento-06.jpg
```

## Como usar

1. Adicione suas fotos na pasta `assets/img/` com os nomes exatos listados acima
2. Faça upload para um repositório público no GitHub
3. Acesse: Settings > Pages > Source: main branch → Save
4. Atualize a URL em `robots.txt` e `sitemap.xml`

## Integração com Google Sheets (formulário)

No `index.html`, localize a variável no JavaScript:
```js
var GOOGLE_SHEETS_ENDPOINT = ''; // <- cole aqui a URL do Google Apps Script
```
Cole a URL gerada pelo seu Web App do Google Apps Script.

## Contatos configurados
- E-mail: agranpolo1@gmail.com
- WhatsApp: (61) 99265-1106
- Instagram: @igab.el
- Localização: Brasília DF
