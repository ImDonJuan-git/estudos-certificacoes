# CCAR-F: Claude Certified Architect, Foundations

Fonte: guia oficial da prova, versão 1.2 (em vigor desde dezembro de 2026), baixado da página da certificação no Anthropic Academy:
https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification

Prova: 60 questões de múltipla escolha baseadas em cenário, 120 min, 4 cenários sorteados de 6, nota de corte 720 (escala 100 a 1000).

O que a v1.2 acrescentou em relação à v1.1 (marcado com **[v1.2]** nas tabelas):
- 3.1: regras de permissão no settings e hooks como configuração obrigatória; escolher entre CLAUDE.md, permissão e hook conforme o requisito seja preferência, proibição ou ação que tem que rodar sempre.
- 3.6: `--max-turns` e `--max-budget-usd`, `--system-prompt` e `--append-system-prompt`, `REVIEW.md` para instruções só de code review.
- 5.1: janela deslizante sobre histórico e resultados, e o espaço de contexto que as definições de ferramenta ocupam.
- Formato: só múltipla escolha com uma resposta (a v1.1 tinha questões de múltiplas respostas).

Cursos gratuitos que a própria página recomenda para a prova (Anthropic Academy):
Building with the Claude API, Introduction to Model Context Protocol, Claude Code in Action, Claude 101, AI Fluency: Framework & Foundations, Claude with Amazon Bedrock, Claude on Google Cloud.
Banco de simulados: 360 questões nos mesmos 5 domínios.

Cada linha abaixo é uma aula (`/lesson`) e, se você escolher, um vídeo (`/video-lesson`).

## Domínio 1: Agentic Architecture & Orchestration (27%, 92 questões no banco)

| # | Aula | Conceito central |
|---|------|------------------|
| 1.1 | O loop agêntico | `stop_reason` "tool_use" vs "end_turn", resultado de ferramenta volta pro histórico, anti-padrões de parada |
| 1.2 | Coordenador e subagentes | hub-and-spoke, contexto isolado, decomposição ampla vs estreita, refinamento iterativo |
| 1.3 | Invocar subagentes e passar contexto | ferramenta Task, `allowedTools`, AgentDefinition, contexto explícito no prompt, subagentes em paralelo |
| 1.4 | Fluxos com regra obrigatória e handoff | trava programática vs instrução no prompt, handoff estruturado para humano |
| 1.5 | Hooks do Agent SDK | PostToolUse para normalizar dados, interceptar chamada para bloquear regra de negócio |
| 1.6 | Estratégias de decomposição de tarefa | prompt chaining fixo vs decomposição adaptativa, revisão por arquivo + passe de integração |
| 1.7 | Sessões: retomar e bifurcar | `--resume <nome>`, `fork_session`, quando começar do zero com resumo |

## Domínio 2: Tool Design & MCP Integration (18%, 60 questões no banco)

| # | Aula | Conceito central |
|---|------|------------------|
| 2.1 | Descrição de ferramenta | descrição como mecanismo de escolha, sobreposição causa roteamento errado, dividir ferramentas genéricas |
| 2.2 | Erros estruturados em ferramentas MCP | `isError`, categorias (transitório, validação, negócio, permissão), `isRetryable`, vazio vs falha |
| 2.3 | Distribuir ferramentas e `tool_choice` | poucas ferramentas por agente, acesso por papel, "auto" / "any" / forçado |
| 2.4 | Servidores MCP no Claude Code | `.mcp.json` vs `~/.claude.json`, `${VAR}` para segredo, resources como catálogo |
| 2.5 | Ferramentas nativas | Grep vs Glob, Read/Write vs Edit, explorar código aos poucos |

## Domínio 3: Claude Code Configuration & Workflows (20%, 81 questões no banco)

| # | Aula | Conceito central |
|---|------|------------------|
| 3.1 | Hierarquia do CLAUDE.md | usuário / projeto / diretório, `@import`, `.claude/rules/`, `/memory`; **[v1.2]** CLAUDE.md vs permissão no settings vs hook |
| 3.2 | Slash commands e skills | `.claude/commands/` vs `~/.claude/commands/`, frontmatter `context: fork`, `allowed-tools`, `argument-hint` |
| 3.3 | Regras por caminho | `paths:` com glob no frontmatter, quando vence o CLAUDE.md por pasta |
| 3.4 | Plan mode vs execução direta | quando planejar, subagente Explore para não lotar o contexto |
| 3.5 | Refinamento iterativo | exemplos de entrada e saída, testes primeiro, padrão entrevista, problemas juntos vs um por vez |
| 3.6 | Claude Code no CI/CD | `-p`, `--output-format json`, `--json-schema`, revisor independente de quem gerou; **[v1.2]** `--max-turns`, `--max-budget-usd`, `--system-prompt`, `REVIEW.md` |

## Domínio 4: Prompt Engineering & Structured Output (20%, 76 questões no banco)

| # | Aula | Conceito central |
|---|------|------------------|
| 4.1 | Critérios explícitos contra falso positivo | critério categórico vence "seja conservador", confiança do dev |
| 4.2 | Few-shot | 2 a 4 exemplos para casos ambíguos, formato, generalização, menos alucinação na extração |
| 4.3 | Saída estruturada com tool use | JSON schema via ferramenta, erro de sintaxe vs erro semântico, campos nulos, enum com "other" |
| 4.4 | Validação, retry e feedback | retry com o erro anexado, quando retry não adianta, `detected_pattern` |
| 4.5 | Processamento em lote | Message Batches API (50% mais barato, até 24 h), `custom_id`, quando não usar |
| 4.6 | Revisão em várias instâncias e passes | limite da autorrevisão, instância independente, passe por arquivo + integração |

## Domínio 5: Context Management & Reliability (15%, 51 questões no banco)

| # | Aula | Conceito central |
|---|------|------------------|
| 5.1 | Preservar o que importa em conversas longas | bloco de "fatos do caso", cortar saída verbosa, "lost in the middle"; **[v1.2]** janela deslizante, tamanho das definições de ferramenta |
| 5.2 | Escalonamento e ambiguidade | gatilhos certos, pedido explícito de humano, várias correspondências pedem mais dado |
| 5.3 | Propagar erro entre agentes | contexto de erro estruturado, não engolir erro nem derrubar tudo |
| 5.4 | Contexto em exploração de código grande | scratchpad, subagente para exploração verbosa, manifesto para retomar, `/compact` |
| 5.5 | Revisão humana e calibração de confiança | acurácia agregada engana, amostragem estratificada, confiança por campo |
| 5.6 | Proveniência em síntese de várias fontes | mapa afirmação-fonte, conflito anotado, datas nas saídas |

## Os 6 cenários da prova (4 caem por prova)

1. Agente de suporte ao cliente (domínios 1, 2, 5)
2. Geração de código com Claude Code (3, 5)
3. Sistema de pesquisa multiagente (1, 2, 5)
4. Produtividade de desenvolvedor (2, 3, 1)
5. Claude Code no CI (3, 4)
6. Extração de dados estruturados (4, 5)
