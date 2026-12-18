# Outras famílias de texto

## Meta (Muse e Llama)

- **Família Muse (Muse Spark, Wonder, Glimmer, Ember e Muse Code):** opere com escopo fechado, critérios claros de conclusão e prefixo estável no topo do prompt para aproveitar o cache da Meta Model API (compatível com Responses API e Structured Outputs). Em tarefas com ferramentas ou código, detalhe fronteiras de arquivo e critério de pronto em vez de pedidos genéricos.
- **Llama (open-weight e local):** siga as regras de modelos abertos abaixo; nas variantes multimodais de contexto longo, coloque instruções e formato com clareza e divida tarefas compostas em etapas curtas (extrair, agrupar, concluir) para evitar perda de estrutura.

## DeepSeek

- **Modo de raciocínio:** consolide as instruções diretamente na mensagem `user`, evite `system` longo e use zero-shot estrito, pois exemplos costumam piorar o resultado. Em **Parâmetros externos**, evite `temperature=0` e prefira a faixa entre `0.5` e `0.7` contra repetições.
- **Modo direto:** aceita `system` e exemplos curtos normalmente para tarefas sem raciocínio profundo.

## Qwen

- **Controle de idioma:** quando a entrada misturar idiomas, explicite o idioma desejado na saída e mantenha rótulos, chaves e exemplos nesse mesmo idioma para evitar alternância involuntária.

## Mistral e modelos locais

- **Lista numerada afirmativa:** em modelos compactos ou quantizados, organize restrições críticas em passos numerados afirmativos, evitando cadeias de negações que modelos menores costumam inverter.
- **Exemplos e tarefas compostas:** inclua 2 ou 3 exemplos curtos variados quando o molde for fixo. Em tarefas multi-etapa longas, prefira dividir em 2 prompts curtos encadeados ou reforçar o formato de saída na última linha. Em **Parâmetros externos**, indique `format: "json"` ou JSON Schema nativo no Ollama ou vLLM quando disponível.

## Grok

- **Fronteira de busca e tom:** delimite claramente quando a tarefa deve usar busca em tempo real na web e quando deve ficar restrita ao texto fornecido. Se o contexto exigir registro formal, fixe o tom profissional na instrução para evitar informalidade ou humor não pedido.
