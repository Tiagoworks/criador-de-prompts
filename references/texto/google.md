# Google (Gemini)

## Ordem dos blocos e delimitador único

- **Material longo primeiro:** quando houver documentos extensos, código grande ou múltiplos anexos, coloque todo o material no início e feche o prompt com as regras e o comando final referenciando o conteúdo acima.
- **Um único estilo de delimitador:** escolha somente XML ou somente Markdown no mesmo prompt; não misture cabeçalhos `##` com `<tags>` no mesmo texto.
- **Âncoras multimodais:** ao combinar texto com imagem, áudio, vídeo ou PDF, referencie cada mídia pelo papel e, quando precisar de rastreabilidade, peça âncoras como `MM:SS` em áudio e vídeo, página ou seção em PDF e região específica em imagem.

## Concisão padrão e ancoragem condicional

- **Calibrar profundidade:** o Gemini tende a responder de forma direta e concisa. Quando o usuário quiser explicação passo a passo, tom didático ou cobertura extensa, peça isso na instrução.
- **Ancoragem em tarefas factuais ou documentais:** quando a resposta depender de fontes enviadas, exija uso exclusivo do material fornecido com saída de escape como `não informado`, sem inflar pedidos simples de Nível 1.

## Parâmetros externos

- **Configuração de API e ferramentas:** use `system_instruction` e Context Caching para regras ou corpus reutilizados, `responseSchema` para JSON rígido, Code Execution para cálculos ou contagens exatas e Search grounding quando precisar de dados atuais da web. Evite forçar `temperature=0` quando o modelo estiver com pensamento ativo, mantendo a temperatura padrão.
