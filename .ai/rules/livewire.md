---
paths:
  - 'app/Livewire/**'
---

# Livewire

## Validação em Form Objects
Regras e campos de validação ficam em Form Objects (app/Livewire/Forms), não na propriedade $rules do componente; o componente ou a Action valida e seleciona os dados antes de persistir.
