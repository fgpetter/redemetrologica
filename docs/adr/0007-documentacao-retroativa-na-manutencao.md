# Toda tarefa em ponto sem documentação mapeia as decisões existentes como ADR proposto

Status: Aceita · 2026-12-04 · Substitui: —
Afeta: AGENTS.md, docs/adr/**, CONTEXT.md · — · —

O projeto é legado e tem pouca documentação. Esperar uma tarefa dedicada para documentá-lo não funciona; a documentação precisa crescer durante a manutenção.

Ao fim de toda tarefa, inclusive correções e refatorações, se os arquivos alterados não forem cobertos por um ADR (`Afeta:`) nem por uma rule, o agente mapeia as decisões de arquitetura e as regras de negócio que o código já implementa e as registra como ADRs com `Status: Proposta`, um por decisão, citando arquivo e método de origem. O porquê que não estiver no código, em commits ou em comentários fica como pergunta no ADR. Termos novos entram no `CONTEXT.md` marcados para confirmação. O responsável revisa os registros propostos; só os marcados como `Aceita` valem, e só então geram rules.

Não tratar ADR `Proposta` como regra vigente, não inventar justificativas para completar o registro e não pular o mapeamento por a tarefa ser "só uma correção".
