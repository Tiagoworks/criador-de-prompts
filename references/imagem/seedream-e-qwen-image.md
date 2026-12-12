# Seedream e Qwen-Image

## Seedream (fotografia 4K e séries em lote)

- **Geração e edição em lote:** aceita múltiplas imagens de referência e produz múltiplas saídas coerentes no mesmo pedido, ideal para storyboards, ângulos do mesmo produto e packs de ícones; declare quantas imagens gerar e o que muda em cada quadro.
- **Precisão técnica e anotações visuais:** responde bem a termos fotográficos e de design precisos, além de setas e marcações visuais em imagens de entrada para edições localizadas.
- **Resolução 4K:** informe a resolução `4K` e o tamanho do lote em **Parâmetros externos**.

Exemplo aplicado:

```text
Retrato de estúdio com lente 85 mm f/1.8 de uma mulher usando casaco de lã verde-oliva sobre gola alta creme, segurando um frasco de perfume de vidro âmbar próximo ao queixo. No rótulo branco do frasco, lê-se "SOLAR Nº 4" em tipografia serifada preta. Luz quente de difusor lateral à esquerda acende o vidro âmbar e projeta sombra suave no rosto, contra fundo de linho bege fora de foco.
```

**Parâmetros externos:** proporção `4:5`, resolução `4K`, formato `PNG`.

## Qwen-Image (idiomas nativos, layouts por zona e texto bilíngue)

- **Idioma nativo sem tradução:** suporta mais de 26 idiomas nativamente, incluindo português, inglês, chinês, japonês e coreano; escreva no idioma desejado sem precisar traduzir para o inglês.
- **Layout por regiões e texto bilíngue:** descreva peças gráficas separando topo, centro e rodapé de forma clara, mantendo textos em alfabetos diferentes entre aspas duplas em resolução nativa 2K.
- **Edições encadeadas:** aplicar várias rodadas sobre uma imagem já editada acumula nitidez artificial nas bordas; sempre parta da imagem-base limpa ao fazer novos ajustes.

Exemplo aplicado:

```text
Cardápio vertical impresso em papel off-white de textura leve.
Topo: título centralizado em azul-marinho "CASA DO RAMEN" e, abaixo, o subtítulo em caracteres japoneses "ラーメンハウス".
Centro: foto de topo de uma tigela preta de ramen fumegante com ovo marinado, cebolinha picada e caldo dourado, cercada por margem ampla.
Rodapé: faixa estreita azul-escura com texto branco "ABERTO TODOS OS DIAS • 11h ÀS 22h".
Acabamento: fotografia gastronômica de estúdio combinada com diagramação gráfica plana.
```

**Parâmetros externos:** proporção `3:4`, resolução `2K` nativa, formato `PNG`.
