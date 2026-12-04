---
paths:
  - 'app/Actions/Interlab/**'
  - 'app/Jobs/Interlab/**'
  - 'app/Livewire/Interlab/**'
  - app/Livewire/Forms/LotePostagemForm.php
---

# Interlab

## Lote ativo bloqueia novo lote
CriarInterlabLotePostagemAction persiste lote e itens em transação com lockForUpdate na agenda, recusa outro lote enquanto o status não for concluido ou erro e enfileira ClassificarServicoLotePostagemJob com afterCommit, sem chamar os Correios na transação. Ver ADR 0004.

## Snapshot do destinatário
DestinatarioInterlabSnapshot usa o nome do laboratório (3–255 caracteres, multibyte), regiao sempre "", CEP com 8 dígitos e número separado (recusa ausente ou acima de 6 caracteres); paraPrePostagem trunca o nome em 50 só no payload. Ver ADR 0004.

## Identificador de requisição imutável
Cada item recebe nu_requisicao UUID único na criação e o reutiliza em toda retentativa; o resultado do prazo, a pré-postagem e o rastreio atualizam o mesmo item, sem entidade posterior. Ver ADR 0004.

## Classificação de serviço
ClassificarServicoItensLotePostagemCorreiosAction consulta só 03140 em grupos de 5; PRZ-008 (comparado pelo prefixo PRZ-\d+) grava 03220, inclusive em HTTP 400 com resultados por nuRequisicao; timeout, 429 e 5xx retentam com backoff e Retry-After; demais 4xx encerram o lote e notificam, sem fallback. Ver ADR 0004.

## Pré-postagem só conta com status_atual=2
Uma pré-postagem por destinatário com emiteDCe=S; status 1/7 consultam GET /v2 com Sleep 5s, 6s, 7s… até 5 vezes e retentam sem re-POST; 4/5/6 encerram; com id_prepostagem só consultar; ultima_progressao_em só avança com progresso real e 20 minutos sem avanço encerram o lote. Ver ADR 0004.

## Etiquetas e DACE oficiais e imutáveis
Etiquetas em grupos imutáveis de até 4 IDs com reivindicação atômica (etiqueta_path: não chamar API; recibo: só download; solicitada sem recibo: falhar sem novo POST); uma DACE por lote com todos os IDs em dace_pdf_path, sem Cloudflare/Browsershot e sem sobrescrever. Ver ADR 0004.

## Virada de etapa devolve retentar
ProcessarInterlabLotePostagemAction é a única que tira o lote de classificando_servico; cada virada de etapa avança o status e devolve retentar(5), sem continuar a etapa seguinte no mesmo job. Ver ADR 0004.

## Documentos enviados uma vez
BaixarDaceLotePostagemAction enfileira InterlabLotePostagemDocumentosMail para services.correios.documentos_email e grava documentos_enviados_em; se preenchido, não reenvia. Ver ADR 0004.

## Rastreio diário item a item
interlab:rastrear-itens-postagem (seg–sex 06:00) só enfileira um RastrearItemLotePostagemJob por item com codigo_objeto e status diferente de entregue; status_correios = {codigo}-{tipo}; BDE|BDI|BDR tipo 01 marca entregue; 4xx só loga, sem encerrar o lote. Ver ADR 0004.

## Jobs únicos sem release no driver sync
ClassificarServicoLotePostagemJob e ProcessarInterlabLotePostagemJob (uniqueFor 600s) e RastrearItemLotePostagemJob (uniqueFor 86400s) usam release() com backoff, exceto no driver sync, onde a retentativa recursaria.

## Retomada de lotes órfãos só despacha
interlab:retomar-lotes-postagem-orfaos (everyMinute, withoutOverlapping) libera o UniqueLock e reenfileira ProcessarInterlabLotePostagemJob para lotes em etapa M3 sem job na tabela jobs; não processa no comando.

## Formato fixo em caixa
GerarLotePostagem usa sempre caixa/pacote (formato 2), sem seletor de formato nem diâmetro; altura, largura e comprimento são obrigatórios. Ver ADR 0004.

## Tela de postagens
Com lote ativo, GerarLotePostagem oculta lista e formulário, faz wire:poll.5s e mostra status por item derivado do persistido; lote em erro mostra alerta e "Limpar status" só na sessão; campos ficam adiados até Gerar postagem; erros de validação vão para show-error-alert e #erros-gerar-postagem. Lotes concluídos e ZIP ficam em ItensPostados, sem polling.

## Prefill só em local
LotePostagemForm::setNew só preenche valores de exemplo quando app()->isLocal(); não usar env().
