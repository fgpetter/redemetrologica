# As instruções para agentes de IA são mantidas à mão, com cada informação em um só lugar

Status: Aceita · 2026-12-04 · Substitui: —
Afeta: AGENTS.md, CLAUDE.md, CONTEXT.md, .ai/rules/**, .claude/rules, docs/adr/**, boost.json, opencode.json, .gitignore · todas as rules · —

Guidelines e skills geradas pelo Laravel Boost, skills de projeto e regras espalhadas entre `CLAUDE.md`, `.ai/guidelines`, `.ai/skills` e `.agents` ficaram desatualizadas e foram removidas em 2026-11-17. Parte das rules de negócio ficou fora do repositório, e o `AGENTS.md` estava no `.gitignore`.

As instruções ficam em camadas, todas versionadas: `AGENTS.md` (fonte canônica, lida nativamente por Codex, OpenCode e Cursor); `CLAUDE.md` só com imports de `AGENTS.md` e `CONTEXT.md`, e `opencode.json` (versionado) carregando `CONTEXT.md` em `instructions`; `CONTEXT.md` com o glossário do domínio; `.ai/rules/*.md` com restrições de código por caminho (`paths:`), gravadas pelo `record-rule` do Boost e exposta ao Claude Code pelo link `.claude/rules`; `docs/adr` com as decisões de negócio e seu histórico. O Boost é usado só como MCP: `boost.json` não gera guidelines nem skills. Cada informação aparece em uma camada e as outras a referenciam.

Não reativar a geração de guidelines ou skills do Boost, nem copiar conteúdo de uma camada para outra "para garantir". O `.ai/rules/index.md` é gerado pelo Boost e não se edita à mão.
