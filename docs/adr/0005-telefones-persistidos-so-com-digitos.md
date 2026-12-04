# Telefones são persistidos só com dígitos e formatados na leitura

Status: Aceita · 2026-12-04 · Substitui: —
Afeta: app/Casts/TelefoneCast.php, app/Models/**, app/Livewire/Forms/EditarInscritoForm.php, app/Livewire/PainelCliente/**, resources/views/** · .ai/rules/telefones.md · —

Os telefones eram gravados em formatos variados. A regra foi registrada como rule em vários arquivos e migrada para este registro.

Colunas de telefone usam `App\Casts\TelefoneCast`: a gravação conserva só dígitos; a leitura com 10 ou 11 dígitos apresenta DDD no formato fixo ou celular; outros comprimentos aparecem como dígitos. Inputs editáveis leem `getRawOriginal` e a máscara Alpine (`(99) 9999-9999` ou `(99) 99999-9999`) cuida da apresentação. O backend valida com `celular_com_ddd` (laravellegends/pt-br-validator), sem descartar caracteres inválidos antes da validação. Campos opcionais são `nullable`; o telefone de analista é obrigatório.

Não ler o atributo com o cast ao hidratar um input (a máscara formataria duas vezes) e não descartar caracteres inválidos para "fazer passar" a validação.
