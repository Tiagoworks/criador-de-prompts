# OpenAI (GPT Image)

Escolha OpenAI GPT Image para infográficos, diagramas, interfaces, ângulos de câmera literais e recortes PNG transparentes via API. Abra sempre pela geometria de câmera e peça balanço de branco neutro em cenas claras.

## O que muda na prática

- **Comece pela câmera:** abra o prompt com enquadramento, ângulo e lente, como plano médio frontal no nível dos olhos com lente 50 mm. O modelo interpreta geometria de câmera ao pé da letra.
- **Combate ao tom amarelado:** em cenas claras, neutras ou de estúdio, peça balanço de branco neutro para evitar desvio amarelado nas superfícies brancas.
- **Layouts e tipografia estruturada:** em UI, diagramas, fluxogramas ou infográficos, descreva a hierarquia bloco por bloco de cima para baixo, com o texto literal entre aspas duplas em cada bloco.
- **Edições com referências:** imagens enviadas já entram em alta fidelidade por padrão, sem necessidade de parâmetros legados como `input_fidelity`.
- **Fundo transparente confiável:** combine três travas sempre juntas: pedir sujeito isolado em fundo transparente sem cenário, piso ou quadriculado; configurar `background="transparent"` em formato `png` ou `webp`, nunca `jpeg`, nos **Parâmetros externos**; e reafirmar a preservação do fundo transparente em qualquer edição posterior.

## Exemplos aplicados

Geração com câmera literal e luz neutra:

```text
Plano médio frontal na altura dos olhos com lente 50 mm de uma arquiteta analisando plantas impressas sobre uma mesa branca em um estúdio claro. Manhã de céu encoberto com luz natural difusa entrando por uma parede de vidro à direita, balanço de branco neutro preservando o branco puro do papel e da parede sem tom amarelado. Foco nítido na arquiteta e nos desenhos, com estantes de maquetes suavemente desfocadas ao fundo.
```

**Parâmetros externos:** `size="1024x1536"`, `quality="high"`, formato `png`.

Edição preservando transparência:

```text
Mantenha a garrafa, a posição, o ângulo e a iluminação da imagem original e preserve o fundo transparente sem adicionar piso, sombra ou cenário. Troque apenas a cor da tampa para laranja fosco #E85D04.
```

**Parâmetros externos:** `background="transparent"`, `quality="high"`, formato `png` (valores válidos de `quality` na API: `low`, `medium`, `high` ou `auto`; `output_compression` só em `jpeg` ou `webp`).
