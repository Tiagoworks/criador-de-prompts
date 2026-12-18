# Ideogram e Recraft

## Ideogram (pôsteres, capas e tipografia exata)

- **Magic Prompt:** recomende `Magic Prompt: OFF` em **Parâmetros externos** sempre que o prompt já estiver detalhado ou em JSON, evitando que o reescritor altere o texto exato; use `ON` ou `AUTO` apenas em ideias curtas e exploratórias.
- **JSON sem cercas Markdown:** quando a peça tiver vários blocos de texto e posicionamento rígido, entregue JSON puro com chaves descritivas como `high_level_description`, `typography` e `composition`, orientando colar sem cercas de código.
- **Preservação de texto e cores:** preserve acentos e maiúsculas exatamente como devem aparecer. Em prompts longos, o Ideogram pode descartar os últimos elementos, então coloque o texto principal no topo. Códigos HEX funcionam como direção suave de cor, não trava absoluta de pixel.

Exemplo aplicado em prosa:

```text
Pôster gráfico em papel creme texturizado (#F4EFE6). No topo, o título centralizado "FEIRA DE DESIGN LOCAL" em fonte sem serifa geométrica grossa azul-marinho (#12263A), e logo abaixo o subtítulo espaçado "EDIÇÃO DE VERÃO" em terracota (#C85A32). No centro, ilustração em traço plano de uma cadeira de madeira de perfil, com um selo circular terracota no canto inferior direito contendo o texto creme "ENTRADA GRÁTIS". Na base, rodapé centralizado em letras pequenas azul-marinho com "14 E 15 DE NOVEMBRO • 10h ÀS 20h".
```

**Parâmetros externos:** `Magic Prompt: OFF`, estilo `Design`, proporção `2:3`.

Microexemplo JSON (colar puro, sem cercas Markdown):

```json
{
  "high_level_description": "Pôster gráfico editorial sobre papel creme texturizado #F4EFE6",
  "typography": {
    "title": "FEIRA DE DESIGN LOCAL em azul-marinho #12263A no topo",
    "subtitle": "EDIÇÃO DE VERÃO em terracota #C85A32 abaixo do título"
  },
  "composition": "Ilustração plana de cadeira de madeira no centro com ampla margem livre"
}
```

## Recraft (ícones, ilustrações de marca e SVG vetorial)

- **Curto versus longo:** prompts curtos dão margem interpretativa ao estilo; prompts longos travam geometria, cores e posições exatas.
- **Consistência de marca com `style_id`:** crie um estilo com 1 a 10 referências, idealmente 3 a 5, e passe o `style_id` em **Parâmetros externos**. Quando usar `style_id` ou imagens de referência de estilo, descreva apenas o novo sujeito e nunca redescreva o estilo no prompt.
- **Arquivos de referência e formato `16:9`:** não envie `.svg` como imagem de referência; exporte para PNG antes. Em estilos personalizados, evite `16:9` se notar a imagem sair em um quadro mais largo do que o pedido.
- **Vetor limpo para SVG:** especifique formas geométricas fechadas, traço uniforme e cores chapadas, sem texturas fotográficas ou sombras complexas.

Exemplo aplicado para ícone SVG:

```text
Ícone vetorial de uma xícara de café com três linhas curvas de vapor, desenhado em traço monolinear uniforme de espessura média e cantos arredondados. Formas geométricas fechadas com preenchimento chapado em marrom café (#3E2723) nos contornos e bege (#E6CCB2) no interior, isolado sobre fundo branco puro (#FFFFFF).
```

**Parâmetros externos:** estilo `Vector Illustration`, saída `SVG`, proporção `1:1`.

Geração seguinte na mesma família usando o `style_id` salvo:

```text
Croissant folhado visto de lado.
```
