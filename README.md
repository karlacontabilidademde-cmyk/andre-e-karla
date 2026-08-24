# Convite interativo — André & Karla

## Publicar no GitHub Pages ou Vercel

1. Mantenha `index.html`, `capa.png` e `convite.jpeg` na mesma pasta.
2. Suba os três arquivos para um repositório do GitHub.
3. Para a Vercel, importe esse repositório e faça o deploy como um projeto estático.
4. Não é necessário instalar Node.js, criar `package.json` ou configurar build.

### Funcionamento

Na primeira tela, existe uma área invisível sobre o selo. Ao tocar/clicar nela,
o link `href="#informacoes"` leva suavemente para a segunda tela com as informações.

Se você trocar a arte da capa por outra imagem, ajuste no CSS `.selo-link`
os valores de `left`, `top`, `width` e `height` para reposicionar a área clicável.
