# Google (Nano Banana e Imagen)

Use **Nano Banana** para edição conversacional, fusão de múltiplas referências e ajustes por anotações desenhadas; use **Imagen** para geração fotográfica ou comercial direta a partir de texto. Ambos respondem melhor a prosa corrida de direção de arte do que a tags separadas por vírgula.

## O que muda na prática

- **Limites de múltiplas referências:** respeite o teto do Nano Banana de até 5 personagens consistentes (preservando até 5 rostos reais) e até 14 objetos na mesma cena, declarando o papel exato de cada imagem enviada.
- **Proporções extremas e alta resolução:** configure formatos panorâmicos ou verticais extremos como `4:1`, `1:4`, `8:1` e `1:8`, além de resolução 2K e 4K, sempre em **Parâmetros externos**.
- **Edição por anotações desenhadas:** aceite setas, círculos ou marcações sobre a imagem enviada para delimitar a região exata da mudança e instrua explicitamente a remoção de todas as marcações na imagem final.
- **Fundo transparente e saída raster:** peça recorte limpo com transparência real em PNG para produtos, stickers e logos. Como a saída do motor de imagem é raster, quando o usuário pedir SVG vetorial editável, direcione diagramas ou ilustrações em código para `diagramas-visuais-html-svg` ou gere um prompt vetorial para Recraft.
- **Limitações reais:** evite confiar cegamente em infográficos muito densos com dezenas de números pequenos, rostos minúsculos em multidões e trocas radicais de dia para noite sem reescrever todas as fontes de luz.

## Exemplo aplicado

```text
Uma garrafa térmica cilíndrica de aço fosco na cor azul #1626C7, posicionada de frente e isolada sobre fundo totalmente transparente, sem piso, reflexos externos ou sombra projetada. No terço médio da face frontal, o texto "SERRA 750ML" aparece centralizado em caixa alta branca #FFFFFF, fonte sem serifa condensada com acabamento serigrafado fosco. Dois difusores laterais de estúdio criam brilho suave nas bordas e revelam a pintura metálica levemente granulada.
```

**Parâmetros externos:** proporção `4:5`, resolução `2K` ou `4K`, saída `PNG` com transparência; ativar grounding na busca do Google apenas quando a cena exigir referências reais atualizadas, como produtos ou monumentos.
