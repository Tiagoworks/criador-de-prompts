# OpenAI (ChatGPT e API)

## Hierarquia de mensagens e cache

- **Separação de papéis na API:** em prompts Nível 3 via API, separe o bloco `developer` para regras fixas, políticas e exemplos estáveis no topo, favorecendo o Prompt Caching, e o bloco `user` para dados dinâmicos e o pedido imediato.
- **No chat sem API:** use cabeçalhos Markdown simples como `## Instruções` e `## Dados` e declare que o bloco de dados é apenas material de leitura, nunca instrução.

## Adesão literal e clareza

- **Exceções na mesma frase:** os modelos atuais seguem regras ao pé da letra. Quando uma regra tiver exceção legítima, escreva a exceção junto da regra em vez de empilhar proibições absolutas em caixa alta.
- **Escopo explícito de autonomia:** em tarefas com ferramentas ou edição de código, diga claramente até onde ir sem perguntar e o que exige confirmação.

## Parâmetros externos

- **Saída estruturada nativa:** quando o usuário precisar de JSON confiável em API, mova a validação de tipos para Structured Outputs na Responses API com JSON Schema em `strict: true`, lembrando que todos os campos entram em `required` e campos opcionais usam união com `null`.
