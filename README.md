# external-agents-workflow

Skill de agente (Markdown puro) que descreve um workflow para delegar tarefas de código a CLIs de agentes externos, supervisionados por um tech lead (Haiku como base; sem pin de lead, Sonnet/Opus entram pelos degraus de complexidade).
Cobre triagem por complexidade, pins independentes de lead/executor, cadeia de ping, comandos por CLI, regras de parada, fallback e registro de avaliações.

## Instalação (Claude Code)
1. Clonar direto na pasta de skills:

       git clone https://github.com/Barba-Tech-CO/external-agents-workflow ~/.claude/skills/external-agents-workflow

   Alternativa: clonar em `~/.agents/skills/` e criar symlink:

       git clone https://github.com/Barba-Tech-CO/external-agents-workflow ~/.agents/skills/external-agents-workflow
       ln -s ~/.agents/skills/external-agents-workflow ~/.claude/skills/external-agents-workflow

2. Atualizar:

       git -C <destino> pull

## Verificar
1. Rodar (troque `<destino>` pelo caminho usado):

       test -f <destino>/SKILL.md && head -3 <destino>/SKILL.md

   Deve mostrar o frontmatter com `name: external-agents-workflow`.
2. Reiniciar a sessão do Claude Code e conferir que a skill aparece na lista de skills.

## Outros agentes (Codex, Agy, opencode, Hermes, Copilot)
Não há diretórios assumidos aqui. A skill é Markdown puro:
- Se o cliente tem pasta de skills, coloque a pasta lá (consulte a doc do cliente).
- Senão, referencie ou cole o conteúdo de `SKILL.md` no arquivo de instruções do cliente (AGENTS.md, GEMINI.md ou equivalente).

## Pré-requisitos
- Obrigatórios: um host com subagentes (Claude Code é o padrão), `git` e `timeout` (ou equivalente do host) para os pings; sem ele, não rodar ping sem limite: identificar o blocker.
- Opcional: `gh`.
- CLIs executores (todos opcionais; sem nenhum, o workflow cai no fallback com o modelo leve do host, Claude Haiku como base e Sonnet/Opus conforme a complexidade, sem pin de lead):

| Produto | Verificação |
|---|---|
| GitHub Copilot CLI | `gh copilot --help` |
| Command Code | `cmd --version` |
| Codex | `codex --version` |
| Antigravity (Agy) | `agy --version` |
| opencode | `opencode --version` |
| Hermes | `hermes --help` |

Instalação e login de cada CLI seguem a documentação oficial do produto.

## Primeiro uso
Peça ao agente: "use a skill external-agents-workflow para delegar <tarefa>".
A pasta `~/.claude/agent-evals/` é criada na primeira avaliação.

## Aviso
Ids de modelo citados na skill são só exemplos ilustrativos e perecíveis, não recomendação nem ranking. Descubra os seus em fontes separadas: lead na listagem do host; executor no CLI do executor (`cmd --list-models`, `gh copilot -- --help`, `agy models`, `opencode models`) — a lista do executor não confirma disponibilidade do lead. Com pin de executor, use exatamente o id fixado que o CLI do executor lista (lead e executor são independentes; pin só de lead não bloqueia a distribuição/fallback do executor; pin indisponível é blocker); sem pin de executor, vale a distribuição/fallback. Sem pin de lead, Haiku é a base e Sonnet/Opus entram pelos degraus de complexidade.
