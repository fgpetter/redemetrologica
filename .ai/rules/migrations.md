---
paths:
  - 'database/migrations/**'
---

# Migrations

## Nome curto em FK e índices no MySQL
Identificadores do MySQL têm até 64 caracteres: em tabelas longas como interlab_lote_postagem_*, usar constrained(table: '...', indexName: '...') e index()/unique() com prefixo curto (ilpi_, ilpe_), e no down() dropForeign('nome_curto') + dropColumn().
