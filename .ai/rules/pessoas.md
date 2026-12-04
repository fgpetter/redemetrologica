---
paths:
  - app/Http/Controllers/PessoaController.php
---

# Pessoas

## Criar usuário a partir de pessoa exige e-mail
associaUsuario recusa com toast de erro quando blank($pessoa->email), antes de CreateUserForPessoaAction. Ver ADR 0006.
