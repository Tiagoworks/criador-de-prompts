# Meta (Muse Image)

Escolha Meta Muse Image para texto curto legível, infográficos, gráficos, QR codes funcionais e composição com múltiplas imagens de referência. Escreva em prosa conversacional com layout explícito e recuse pedidos com celebridades, figuras públicas reais ou logotipos protegidos por marca.

## O que muda na prática

- **Prosa conversacional com layout claro:** escreva em frases naturais como se falasse com um diretor de arte, evitando sequências soltas de palavras-chave. Diga a mídia e a luz, onde cada elemento fica no quadro e coloque o texto visível entre aspas duplas, pedindo cada frase uma única vez.
- **Proporção no próprio texto quando não houver seletor:** em interfaces sem controle dedicado de formato, informe a proporção direto no prompt, como `proporção 4:3` ou `16:9`. Na API, o parâmetro `size` define a proporção final do quadro.
- **Múltiplas referências e séries coerentes:** aceita múltiplas imagens de entrada na edição e composição, atribuindo uma função clara a cada imagem. Em séries ou quadrinhos, ancore tanto o personagem quanto o cenário com imagens de referência e repita as mesmas palavras de estilo e a instrução de manter o mesmo sujeito em todos os quadros.
- **Preservação de identidade em estilização:** ao estilizar uma foto real, instrua manter os traços faciais e a aparência fiéis à foto original.
- **Limites reais:** bloqueia pedidos com celebridades, figuras públicas reais ou logotipos protegidos por marca; cada geração é não determinística e composições complexas podem rearranjar o layout se a posição não estiver bem descrita.

## Exemplo aplicado

```text
Fotografia editorial 35 mm com luz lateral suave de manhã em estúdio claro. Organize os três objetos das imagens de referência em uma grade limpa sobre mesa de madeira clara, espaçados de forma uniforme para que cada peça fique inteira no quadro, com uma pequena etiqueta manuscrita de preço ao lado de cada item contendo "R$ 89", "R$ 120" e "R$ 145". Mantenha as cores e texturas originais de cada produto sem alterar o formato das peças.
```

**Parâmetros externos:** endpoint de edição (`images.edit`) na Meta Model API com as imagens de referência anexadas e parâmetro `size` definindo a proporção desejada.
