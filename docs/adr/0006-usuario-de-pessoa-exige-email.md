# Criar usuário a partir de uma pessoa exige e-mail preenchido

Status: Aceita · 2026-12-04 · Substitui: —
Afeta: app/Http/Controllers/PessoaController.php · .ai/rules/pessoas.md · —

Associar um usuário a uma pessoa sem e-mail fazia `User::create` falhar.

`PessoaController::associaUsuario` recusa a criação quando o e-mail da pessoa está vazio, antes de chamar `CreateUserForPessoaAction`, e informa a falha por toast.

Não deixar a criação seguir para falhar no banco nem gerar e-mail fictício para a pessoa.
