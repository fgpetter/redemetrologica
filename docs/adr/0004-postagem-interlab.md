# A postagem Interlab gera um lote por agenda, nacional, em caixa, com documentos oficiais dos Correios emitidos uma única vez

Status: Aceita · 2026-12-04 · Substitui: —
Afeta: app/Actions/Interlab/**, app/Jobs/Interlab/**, app/Livewire/Interlab/**, app/Livewire/Forms/LotePostagemForm.php, app/Integrations/Correios/**, app/Mail/InterlabLotePostagemDocumentosMail.php · .ai/rules/interlab.md, .ai/rules/correios.md · Lote de Postagem, Item do Lote, Pré-postagem, Etiqueta, DACE

O envio de amostras Interlab aos laboratórios passou a ser feito pela API dos Correios (prazo, pré-postagem, etiquetas, DACE e rastreio). As regras abaixo foram registradas como rules durante a implementação e migradas para este registro.

- **Um lote ativo por agenda:** outro lote da mesma agenda só é criado quando o anterior estiver `concluido` ou `erro`. Lote antigo em erro deixa de ser exibido quando há lote mais novo.
- **Destinatário:** o nome é o do laboratório (`interlab_laboratorios.nome`), nunca a razão social da empresa. O snapshot exige nome com 3–255 caracteres; o limite de 50 da API só trunca o payload, sem alterar o snapshot.
- **Endereço:** só há postagem nacional; `regiao` é sempre `""`. CEP com 8 dígitos e número separado do logradouro; número ausente ou com mais de 6 caracteres recusa o lote.
- **Formato e declaração:** sempre caixa/pacote; dimensões, peso e itens da declaração são informados uma vez e copiados para todos os destinatários do lote. Endereço e serviço são individuais.
- **Serviço:** consulta-se o prazo do PAC (03140); PRZ-008 escolhe SEDEX (03220). Falha técnica nunca escolhe SEDEX por fallback: timeout, 429 e 5xx retentam; demais 4xx encerram o lote e notificam o administrador.
- **Documentos:** etiquetas e DACE são os PDFs oficiais dos Correios, nunca montados ou sobrescritos localmente; reemissão cria novo lote. Os documentos são enviados por e-mail uma única vez (`documentos_enviados_em`).
- **Rastreio:** diário, seg–sex às 06h; o item é entregue com evento BDE, BDI ou BDR tipo 01. Erro 4xx de rastreio não encerra o lote.
- **Sem progresso:** o lote é encerrado e o administrador notificado após 20 minutos sem avanço, sem retomada automática.

Não trocar a classificação por SEDEX como fallback técnico, não usar a razão social no destinatário, não derivar `regiao` da UF e não reenviar documentos já enviados.
