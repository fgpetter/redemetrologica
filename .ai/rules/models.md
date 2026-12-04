---
paths:
  - 'app/Models/**'
---

# Models

## Guarded vazio e traits padrão
Models usam $guarded = [] e as traits SetDefaultUid e LogsModelActivity, salvo exceção justificada; referências públicas usam o UID, não o ID incremental.
