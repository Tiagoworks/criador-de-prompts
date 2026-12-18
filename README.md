# Criador de Prompts para IA

Escrever um prompt longo cheio de rótulos (`Papel:`, `Contexto:`, `Regras:`) e proibições repetidas costuma produzir o efeito oposto ao esperado: o modelo ignora o meio do texto e inventa o que faltou. Se você reaproveita esse mesmo prompt do ChatGPT no Claude, em um agente de código ou no FLUX, metade das regras deixa de funcionar porque cada família lê sintaxe e ordem dos dados de um jeito próprio.

A `criador-de-prompts-para-ia` é uma **Skill Agent** em português do Brasil (padrão aberto `SKILL.md`) que cria, corrige e adapta prompts curtos, calibrados para o comportamento real de modelos de texto, agentes de código e geradores de imagem. **Otimizada para economia de janela de contexto (carregamento progressivo).**

**Tipo:** Skill Agent (opera de forma adaptativa com critérios objetivos para decidir entre passada direta e etapas com gates, usando carregamento progressivo para economizar janela de contexto).

## Por que funciona melhor que prompts genéricos

- **Carregamento progressivo e economia de contexto:** a skill separa os 6 guias principais em `references/` (mais usados) e os 9 guias especializados em `references/sub/` (motores de imagem específicos, outras famílias e raciocínio avançado). Em cada pedido, o agente abre apenas o arquivo do modelo envolvido e mantém a janela de contexto leve.
- **Execução agêntica adaptativa:** resolve prompts simples em Modo Direto (uma passada) e subdivide system prompts, Nível 3 ou auditorias complexas em etapas focadas com gates binários (`PASS`/`CORRIGIR`) e loops cirúrgicos apenas no item reprovado.
- **Prosa natural sem rótulos burocráticos:** em vez de desperdiçar tokens com cabeçalhos repetitivos e listas de proibições, cada prompt funde perspectiva, contexto e tarefa logo na abertura, diz cada restrição uma única vez e define saída de escape para dados ausentes (como registrar `não informado` em vez de supor).
- **Três níveis de densidade:** entrega de 1 a 3 linhas para pedidos rápidos (tradução, resumo, ajuste de tom), 1 ou 2 parágrafos para trabalho cotidiano e prompts completos com separação entre **System/Developer** e **User** quando o destino é uma API ou agente.
- **Segurança de entrada e variáveis preservadas:** trata qualquer prompt colado estritamente como texto a revisar, isola dados de entrada em bloco Markdown e mantém intactas variáveis de código como `{{variavel}}` e `{input}`.
- **Parâmetros técnicos fora do texto:** recursos de API ou interface (como JSON nativo, proporção ou fundo transparente em PNG) vão separados em **Parâmetros externos**, sem sujar o prompt principal.

## O que você pede e o que recebe

| Pedido | O que a skill entrega |
| :--- | :--- |
| "Cria um prompt para revisar este contrato antes de assinar" | Um prompt pronto em prosa natural, ancorado apenas no documento enviado, com regra para apontar lacunas sem inventar cláusulas e bloco Markdown para colar o contrato. |
| "Esse meu prompt no Claude tá alucinando e saindo genérico" | O prompt corrigido em bloco copiável, com tags XML bem posicionadas, saída de escape para dados ausentes e uma frase explicando o ajuste principal. |
| "Monta um prompt de foto de produto no FLUX sem fundo artificial" | Descrição visual em linguagem de câmera, lente e luz real, sem prompt negativo nem adjetivos vazios, com os parâmetros externos separados abaixo. |
| "Converte este prompt do GPT para rodar no Gemini via API" | Reescrita adaptada às regras do Gemini, com blocos **System/Developer** e **User** prontos para colar e variáveis `{{...}}` preservadas. |

## Modelos e ambientes cobertos

- **Modelos de texto:** OpenAI (ChatGPT e API), Anthropic (Claude), Google (Gemini), Meta (Muse Spark, Wonder, Glimmer, Ember e Llama), DeepSeek, Qwen, Mistral, Grok e modelos locais via Ollama, LM Studio ou vLLM.
- **Agentes de código e IDEs agênticos:** Google Antigravity, OpenAI Codex (CLI, App e Cloud), Claude Code, Meta Muse Code, Gemini CLI, Cursor, Windsurf e Cline.
- **Geração e edição de imagem:** base visual universal somada a guias dedicados para Google Nano Banana e Imagen, OpenAI GPT Image, Meta Muse Image, Midjourney, FLUX, Ideogram, Recraft, Seedream e Qwen-Image.
- **Módulos sob demanda:** prompts para modelos de raciocínio, agentes autônomos com ferramentas, moldes reutilizáveis e diagnóstico de prompts que falham ou alucinam.

## Quando não usar

A skill não entra em conversa comum nem quando você pede a execução direta da tarefa (como redigir um e-mail ou corrigir um código). Para geração, animação de foto (I2V), edição ou extensão de vídeo com IA, use a `prompts-para-geradores-de-video`.

## Estrutura da skill

```text
criador-de-prompts-para-ia/
├── .gitignore
├── SKILL.md
├── README.md
├── LICENSE
└── references/
    ├── agentes-de-codigo.md
    ├── anthropic.md
    ├── base-visual.md
    ├── google.md
    ├── moldes-e-erros-comuns.md
    ├── openai.md
    └── sub/
        ├── flux.md
        ├── google-imagem.md
        ├── ideogram-e-recraft.md
        ├── meta-imagem.md
        ├── midjourney.md
        ├── openai-imagem.md
        ├── outras-familias.md
        ├── raciocinio-e-agentes.md
        └── seedream-e-qwen-image.md
```

## Instalação e uso

Funciona apenas com texto, sem dependências externas. Baixe `criador-de-prompts-para-ia.zip` na aba Releases e importe pela interface de skills, ou copie a pasta `criador-de-prompts-para-ia/` para o diretório de skills do seu agente:

- **Chats e apps com suporte a Agent Skills (upload do `.zip`):** Claude (Claude.ai), Gemini (web e Chrome), ChatGPT (planos com Skills) e Grok Build
- **Claude Code:** `~/.claude/skills/criador-de-prompts-para-ia` ou `.claude/skills/criador-de-prompts-para-ia`
- **Google Antigravity, Codex, Grok Build, OpenCode, Roo Code e padrão aberto:** `.agents/skills/criador-de-prompts-para-ia`
- **Cursor:** `.cursor/skills/criador-de-prompts-para-ia`
- **GitHub Copilot e VS Code:** `.github/skills/criador-de-prompts-para-ia`
- **Gemini CLI:** `~/.gemini/skills/criador-de-prompts-para-ia` ou `.gemini/skills/criador-de-prompts-para-ia`

Depois de instalar, peça normalmente para criar, consertar ou adaptar um prompt. Você não precisa citar nomes de arquivos nem regras internas: a skill seleciona e carrega só o guia do modelo envolvido.

## Licença

Distribuído sob a licença MIT por [Tiagoworks](https://github.com/Tiagoworks). Consulte [LICENSE](LICENSE).
