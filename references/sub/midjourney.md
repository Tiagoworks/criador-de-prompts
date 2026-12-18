# Midjourney

Escolha Midjourney para direção de arte autoral, fotografia cinematográfica, atmosferas ricas e exploração criativa. Quando a peça exigir texto longo exato ou vetor editável, limite o texto a 1 a 4 palavras curtas ou direcione para Ideogram, GPT Image ou Recraft.

## Compressão do prompt

Em vez de frases longas e conversacionais, comprima a base visual em sintagmas curtos e concretos separados por vírgula: sujeito nos primeiros tokens, ação, ambiente, luz, lente e estética, fechando com os parâmetros `--` no final separados por espaço e sem pontuação colada.

## Regras e parâmetros reais

- **Comprimento e naturalidade:** evite comandos educados como "por favor crie". Prompts curtos entregam fotos mais cruas; prompts detalhados aumentam o controle de composição e cenário.
- **`--raw`:** reduz o polimento estético automático do motor para máxima fidelidade literal e aspecto fotográfico cru.
- **`--s` ou `--stylize`:** controla a liberdade estética de `0` a `1000`, com padrão em `100`. Use valores baixos para obediência literal e só inclua o parâmetro quando quiser sair do padrão.
- **Flags de controle no fim do prompt:** use apenas os necessários: `--ar` para proporção, `--sref` para referência de estilo, `--oref` com `--ow` para consistência de objeto ou personagem, `--no` para exclusão pontual de elementos indesejados, `--tile` para padrões contínuos, `--chaos` ou `--c` e `--weird` ou `--w` para variação, e `--p` para perfil de personalização.
- **Edit Model:** para edições com até 4 imagens de referência e instruções escritas, oriente o usuário a usar o fluxo do Editor na interface do Midjourney, não uma flag no fim do prompt.
- **Texto curto:** mantenha texto visível em 1 a 4 palavras entre aspas duplas, como `placa de neon "CAFÉ"`.

## Exemplo aplicado

```text
Retrato editorial de um chef picando salsinha fresca sobre tábua de madeira em cozinha de aço inox, vapor subindo de panelas ao fundo, luz lateral fria de janela em manhã chuvosa, lente 85 mm, profundidade de campo rasa, filme Kodak Portra 400 --ar 4:5 --raw --s 50
```

**Parâmetros externos:** não são necessários além dos flags inline acima, salvo quando o usuário anexar imagens de referência ou abrir o Editor.
