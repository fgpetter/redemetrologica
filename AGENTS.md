# Instruções para agentes

## Contexto e regras de negócio

- `AGENTS.md` (este arquivo): instruções canônicas para todos os agentes.
- `CONTEXT.md`: glossário do domínio. Use os termos dele e evite os sinônimos listados em `_Avoid_`.
- `.ai/rules/*.md`: restrições de código por caminho (frontmatter `paths:`). O `index.md` é gerado pelo Boost e não se edita à mão.
- `docs/adr/NNNN-*.md`: decisões de negócio e o porquê delas, com histórico. Só vale ADR com `Status: Aceita`.
- Antes de planejar ou editar, leia `.ai/rules/index.md` e as rules cujos caminhos cubram os arquivos da tarefa, e busque em `docs/adr` (linha `Afeta:`) os caminhos e termos da tarefa.
- Grave rules com `record-rule` do Boost só quando o usuário pedir ou quando um ADR criar restrição para arquivos específicos.

## Registro de decisões

- Ao fim de toda tarefa, verifique se ela criou ou mudou uma regra de negócio: quem pode fazer o quê e em qual status; quando um dado nasce, muda ou nunca se apaga; o que é calculado, impresso ou enviado; exceções e casos-limite que o código não explica.
- Se sim, crie `docs/adr/NNNN-titulo.md` a partir de `docs/adr/0000-modelo.md`, com o próximo número livre. Se a decisão restringir arquivos específicos, registre também a rule (com "Ver ADR NNNN"); se criar ou redefinir termo, atualize `CONTEXT.md`.
- Se não, escreva "Sem decisão de negócio" no resumo final. Correções, refatorações e mudanças visuais não geram registro de decisão nova (o mapeamento abaixo vale para elas também).
- Registro aceito não se edita: crie um novo com `Substitui: NNNN`, marque o antigo como `Substituída por NNNN` e atualize as rules e os termos que o citavam.
- Se a tarefa contradizer um registro aceito, aponte o conflito antes de implementar.

## Documentação durante a manutenção

O projeto é legado e pouco documentado; a documentação cresce a cada tarefa.

- Ao fim de toda tarefa, inclusive correções e refatorações, verifique se os arquivos alterados já são cobertos por um ADR (linha `Afeta:`) ou por uma rule. Se não forem, mapeie as decisões de arquitetura e as regras de negócio que o código desse ponto já implementa.
- Registre o mapeamento em `docs/adr/NNNN-titulo.md` a partir do modelo, com `Status: Proposta`: um ADR por decisão, descrevendo o que o código faz hoje e citando o arquivo e o método de onde cada regra foi lida. Não invente o porquê; o que não estiver no código, em commits ou em comentários fica como pergunta no próprio ADR.
- Novos termos do domínio entram no `CONTEXT.md` com `<!-- confirmar -->`.
- Liste no resumo final os registros propostos para eu revisar. Só passam a valer quando eu os marcar como `Aceita`; aí, se restringirem arquivos específicos, registre também a rule.

## Planejamento e implementação

- Consistência é a regra número 1: soluções semelhantes seguem a mesma implementação e os padrões existentes. Antes de planejar, verifique como soluções semelhantes já foram feitas; se houver padrões divergentes, apresente as alternativas e pergunte qual adotar.
- Detalhe o plano com decisões, arquivos, etapas e critérios de validação, para que a implementação precise do mínimo de inferências.
- Antes de tratar um caso extremo, apresente o cenário e peça orientação. Não presuma regra de negócio.
- Controllers e componentes Livewire cuidam de entrada e orquestração. Lógica complexa vai para **Actions** (uma responsabilidade cada) ou, se for comportamento da entidade, para o **Model**.
- Valide e selecione explicitamente os dados antes de persistir; nunca persista a entrada completa.
- Todo feedback de sucesso ou falha usa **SweetAlert2 (SWAL)**: em Livewire, `App\Traits\Livewire\WithSweetAlert` (`swalToastSuccess`, `swalToastError`…); em controllers, Requests e Actions, `App\Support\Swal` (`toastSuccess`, `toastError`…), cujo feedback sobrevive a redirecionamentos. Não chame o pacote diretamente nem crie renderizadores de toast.
- Registre erros de validação no canal de log `validation` (só rota/caminho, campos e quantidade de erros; nunca valores, senhas, tokens ou dados sensíveis) e informe a falha por SWAL.
- Ao alterar um trecho com antipadrão coberto por estas regras, refatore-o para o padrão, preservando o comportamento.
- Ao criar ou alterar fluxos operacionais, siga o [guia de observabilidade](docs/observabilidade.md) e reutilize o resumo da execução para etapas, resultados e exceções.

## Dependências e documentação

- Confira versões em `composer.json` / `composer show` e `package.json` antes de depender de uma API, e mantenha o código consistente com a documentação dessas versões.
- Use `search-docs` do Boost para o ecossistema Laravel e Context7 (se configurado) para outras bibliotecas.
- Alterar dependências ou criar diretórios de primeiro nível exige aprovação.

## Ferramentas, testes e formatação

- Use os geradores do Artisan quando existirem, com `--no-interaction`.
- Em mudanças de comportamento, adicione ou ajuste testes Pest e execute o recorte afetado com `php artisan test --compact`. Remover testes exige aprovação.
- Após editar PHP, execute `vendor/bin/pint --dirty --format agent`.
- Para tarefas com documentos, prefira o OnlyOffice instalado; não instale outras suítes sem necessidade.

## Revisão de código

- Confira consistência com soluções semelhantes, a solução mais simples possível, escopo limitado à tarefa e divergências em relação ao plano.
- Os testes devem proteger comportamentos relevantes, sem acoplamento à implementação, e verificar o feedback SWAL das ações.

## Manutenção da instrumentação

- `boost.json` fica só com MCP; não reative a geração de guidelines e skills sem revisar o impacto (ver ADR 0003).
- Cada informação fica em um só lugar; referencie em vez de repetir.
