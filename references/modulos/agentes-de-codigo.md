# Agentes de código e IDEs agênticos

Use este módulo quando o prompt for destinado a agentes de programação em terminal, IDE ou nuvem, como Google Antigravity, OpenAI Codex, Claude Code, Meta Muse Code, Gemini CLI, Cursor, Windsurf ou Cline.

## Regras universais para prompts de código agêntico

- **Diga o que o agente não vê no código:** concentre o prompt no objetivo de negócio, nos arquivos ou módulos alvo, nas restrições ocultas e no que deve ficar intocado, como migrações, assinaturas públicas ou novas dependências. Não peça "olhe o repositório inteiro" quando você já sabe os caminhos exatos.
- **Termine com verificação executável:** inclua sempre um comando concreto que prove o trabalho pronto, como `pytest`, `npm test`, `tsc --noEmit` ou checagem no navegador, para o agente corrigir erros antes de responder.
- **Separe turno de regra permanente:** o prompt do turno carrega só meta, escopo, limites da tarefa e verificação. Convenções recorrentes do projeto, scripts de build e proibições fixas pertencem a `AGENTS.md`, `CLAUDE.md` ou regras do workspace.
- **Não confie só em texto para regra sem exceção:** quando uma regra não puder falhar, como bloquear leitura de segredos ou exigir lint antes de finalizar, recomende travar em hooks ou políticas de sandbox da ferramenta em **Parâmetros externos**.
- **Saída enxuta e contexto limpo:** peça retorno apenas com arquivos alterados, motivo da mudança e saída resumida da validação, sem colar arquivos inteiros. Em refatorações amplas, oriente delegar etapas independentes para subagentes ou worktrees isolados.

## O que muda em cada ambiente

- **Google Antigravity (App, CLI e extensão):** use menções `@arquivo`, `@pasta` e `@subagente` direto no prompt e anexe prints ou vídeos quando o ajuste for visual. Em tarefas com trade-offs abertos, oriente começar por `/plan` ou `/plan /grill-me <tarefa>` antes de editar; feche ajustes de interface com `/browser` e use `/learn` para transformar correções repetidas em regra de `AGENTS.md`.
- **OpenAI Codex (CLI, App e Cloud):** foque no resultado verificável, nos arquivos afetados e na definição de pronto, deixando o agente explorar e iterar no sandbox (`read-only` para consulta, `workspace-write` no dia a dia). Aproveite `AGENTS.md` (`/init`), `/plan` antes de diffs grandes, `/diff` e `/review` para revisão estilo PR, e `codex exec --output-schema` em automações ou CI.
- **Claude Code:** evite microgerenciar etapas que o agente já resolve por padrão; priorize o que não está visível no repositório (regras de negócio, restrições de deploy e critérios de aceite) e dê sempre um check executável. Mova convenções fixas para `CLAUDE.md` e regras inegociáveis para hooks.
- **Meta Muse Code:** explicite sempre a fronteira exata de arquivos, a atualização de imports afetados e o critério de conclusão, mantendo instruções fixas no início do prompt para aproveitar cache de prefixo e usando worktrees em mudanças paralelas.
- **Cursor, Windsurf, Cline e Gemini CLI:** referencie arquivos e símbolos diretamente (`@arquivo`, `@pasta`), peça plano curto antes de editar vários arquivos de uma vez, limite o diff ao escopo mínimo e registre padrões recorrentes nas regras do projeto (`.cursor/rules`, `AGENTS.md`).

## Exemplo aplicado (prompt de turno pronto para agente de código)

```markdown
Adicione limite de taxa no endpoint `/api/export` editando `src/routes/export.ts` e reutilizando o utilitário existente em `src/lib/limiter.ts`. Não instale novas dependências, não altere assinaturas públicas fora dessa rota e preserve todas as migrações e respostas em JSON.

Crie testes unitários cobrindo rajada de requisições e reinício da janela, rode `npm test` até passar sem regressões e entregue apenas os arquivos modificados com o comando e o resultado resumido da execução, sem colar arquivos inteiros.
```
