# Anthropic (Claude)

## Estrutura e tags XML

- **Contexto longo no topo:** em tarefas com vários documentos ou anexos extensos, posicione `<documents>` com `<document index="1">`, `<source>` e `<document_content>` antes de `<instructions>` e da pergunta final, referenciando os nomes das tags na instrução.
- **XML apenas quando separa blocos mistos:** use tags semânticas como `<context>`, `<instructions>`, `<examples>` e `<output_format>` no Nível 3 ou quando houver risco de mistura entre instruções e dados; dispense XML em pedidos curtos de Nível 1.

## Tom, motivo e controle de escopo

- **Tom calmo com motivo prático:** evite gritos em caixa alta ou ameaças repetidas, que geram rigidez excessiva. Uma frase calma explicando o motivo prático da restrição produz melhor adesão.
- **Freio de escopo:** em edição de texto ou código, especifique que o modelo deve alterar apenas o trecho pedido, sem refatorar código vizinho nem criar abstrações extras.
- **Prosa direta sem preâmbulo:** peça explicitamente para começar direto pela resposta, sem frase introdutória nem resumo final. Quando quiser texto corrido, instrua positivamente por parágrafos contínuos sem listas.

## Parâmetros externos

- **Orçamento de tokens e pensamento estendido:** em API, lembre que `max_tokens` inclui tokens de pensamento quando o pensamento estendido estiver ativo; mantenha prefixos estáveis em `system` para cache e use schema estruturado ou ferramenta em vez de depender de assistant prefill.
