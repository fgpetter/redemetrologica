---
paths:
  - 'app/Casts/**'
  - 'app/Models/**'
  - app/Livewire/Forms/EditarInscritoForm.php
  - 'app/Livewire/PainelCliente/**'
  - resources/views/components/forms/input-field.blade.php
  - 'resources/views/components/painel/**'
  - 'resources/views/livewire/**'
  - 'resources/views/**/*interlab*.blade.php'
---

# Telefones

## Persistir dígitos e formatar na leitura
Colunas de telefone usam TelefoneCast (grava só dígitos; 10/11 dígitos lidos no formato nacional); inputs leem getRawOriginal com máscara Alpine; o backend valida com celular_com_ddd sem descartar caracteres inválidos; telefone de analista é obrigatório. Ver ADR 0005.
