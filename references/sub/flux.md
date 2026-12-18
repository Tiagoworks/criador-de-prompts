# FLUX (Black Forest Labs)

Escolha FLUX para fotorrealismo, luz física crível, texturas de materiais e texto integrado sobre superfícies reais como placas, rótulos e embalagens. Escreva sempre em fraseado positivo, sem prompt negativo e sem pesos numéricos.

## O que muda na prática

- **Ordem por prioridade de tokens:** coloque o sujeito e a ação logo nos primeiros tokens, seguidos de estilo, cenário e detalhes secundários; o FLUX dá peso muito maior ao início do prompt.
- **Sem prompt negativo:** o FLUX não suporta prompts negativos. Nunca escreva listas de exclusão nem parâmetros negativos; descreva o ambiente exato desejado.
- **Sem pronomes vagos em edições:** substitua "ele", "ela" ou "isso" pelo nome concreto do objeto ou pessoa em cada frase.
- **Sem pesos numéricos nem jargão legado:** nunca use sintaxe `(termo:1.3)`. Para fotografia real, cite câmera, lente em milímetros com espaço, abertura e película ou iluminação física real.
- **Texto integrado à superfície:** além do texto entre aspas duplas, descreva em qual superfície física ele está, como placa esmaltada, bordado ou rótulo de papel, com perspectiva e textura compatíveis.
- **Prosa ou JSON estruturado:** prosa natural funciona para quase tudo; quando o usuário precisar de controle repetível em lote, prefira um bloco JSON estruturado.

## Exemplos aplicados

Prosa natural:

```text
Uma confeiteira de 35 anos polvilha açúcar de confeiteiro sobre um bolo de chocolate em uma bancada de mármore branco riscado, fotografada em câmera full-frame com lente 35 mm f/2.8. A confeiteira usa camisa de linho azul-claro com mangas dobradas; em primeiro plano à direita há uma peneira de inox e farelos de cacau. Na parede de azulejos brancos ao fundo, uma placa esmaltada gasta traz o texto "PADARIA DO PARQUE" em letras pretas sem serifa. Luz natural de fim de tarde entrando por uma janela lateral à esquerda, acendendo a nuvem de açúcar no ar em filme de grão fino.
```

**Parâmetros externos:** proporção `3:2`, sem prompt negativo.

JSON estruturado para controle repetível:

```json
{
  "scene": "Bancada de mármore branco riscado em cozinha artesanal",
  "subject": "Frasco de vidro âmbar com rótulo de papel kraft dizendo \"MEL SILVESTRE\" em tinta preta",
  "lighting": "Luz lateral de manhã entrando por janela à esquerda com sombras suaves",
  "camera": "Full-frame, lente 50 mm f/2.8, foco nítido no rótulo e fundo desfocado"
}
```
