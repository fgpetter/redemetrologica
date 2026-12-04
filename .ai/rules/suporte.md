---
paths:
  - 'app/Actions/Suporte/**'
---

# Suporte

## Metadados antes de armazenar uploads do Livewire
No Livewire 4, storeAs move o TemporaryUploadedFile no mesmo disco: ler nome, MIME e tamanho antes de armazenar (UploadedFile::fake mascara o problema); anexos são enviados um a um, com 5 MB por arquivo e sem limite de quantidade.
