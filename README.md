# Biblioteca de CDs

Site estático (HTML + JS puro), sem build. Para publicar no GitHub Pages:
1. Crie um repositório e envie estes arquivos mantendo a pasta `discos/`.
2. Settings > Pages > Source: branch `main`, pasta `/ (root)`.

- `index.html`: a biblioteca (Monk, Miles Davis, Lee Morgan embutidos).
- `discos/blakey.js`: dados do disco do Art Blakey (carregado pelo index).
- Capas estão embutidas como imagens base64, não dependem de nada externo.
- Fontes vêm do Google Fonts (precisa de internet).
- O que é salvo no navegador usa `localStorage`: fica só naquele navegador/dispositivo.
- `livretos/`: os 4 livretos digitais (Art Blakey, Lee Morgan, Miles Davis, Thelonious Monk); os botões da biblioteca abrem essas páginas.
- Os links do Notion seguem as permissões do Notion. Os botões de faixa abrem o YouTube.
