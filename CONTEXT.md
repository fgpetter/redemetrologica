# Glossário do domínio

Termos marcados com `<!-- confirmar -->` foram extraídos do código, dos ADRs ou de rules antigas e ainda precisam de confirmação.

## Language

**Agenda Interlab**: <!-- confirmar -->
Edição agendada de um programa interlaboratorial, na qual laboratórios se inscrevem.
_Avoid_: Interlab (sozinho), evento

**Inscrito**: <!-- confirmar -->
Laboratório inscrito em uma Agenda Interlab.
_Avoid_: Participante, cliente

**Analista**: <!-- confirmar -->
Pessoa de um Inscrito avaliada individualmente quando a inscrição é Interlab por Analista.
_Avoid_: Técnico, participante

**Tag Senha**:
Código de identificação alfanumérico atribuído a um laboratório inscrito ou a um analista.
_Avoid_: Senha, código, tag

**Carta Senha**:
PDF gerado sob demanda a partir dos dados da inscrição, contendo a Tag Senha e dados do laboratório (e do analista, quando aplicável).
_Avoid_: Senha PDF, documento de senha, tag PDF

**Link de Download**:
URL pública única associada a um registro de geração de documento, pela qual o destinatário baixa a Carta Senha.
_Avoid_: Link de senha, URL da senha

**Interlab por Laboratório**:
Modalidade em que a Tag Senha e a Carta Senha pertencem ao laboratório inscrito (`avaliacao` diferente de `ANALISTA`).
_Avoid_: Fluxo de lab, senha do inscrito

**Interlab por Analista**:
Modalidade em que cada analista da inscrição possui Tag Senha e Carta Senha próprias (`avaliacao = ANALISTA`).
_Avoid_: Fluxo de analista, senha individual

**Lote de Postagem**: <!-- confirmar -->
Conjunto de envios aos laboratórios de uma Agenda Interlab, com formato, dimensões, peso e declaração de conteúdo comuns.
_Avoid_: Remessa, conjunto de envios

**Item do Lote**: <!-- confirmar -->
Envio a um laboratório dentro de um Lote de Postagem, com snapshot do destinatário, serviço dos Correios e objeto rastreável.
_Avoid_: Remessa, postagem, objeto

**Pré-postagem**: <!-- confirmar -->
Registro do Item do Lote na API dos Correios que gera o código do objeto.
_Avoid_: Postagem, etiqueta

**Etiqueta**: <!-- confirmar -->
PDF oficial dos Correios com o rótulo de até 4 pré-postagens.
_Avoid_: Rótulo, label

**DACE**: <!-- confirmar -->
PDF oficial dos Correios com a declaração de conteúdo eletrônica de todas as pré-postagens do lote.
_Avoid_: Declaração de conteúdo (HTML), DC-e

**Rodada Agendada**: <!-- confirmar -->
Execução diária (`agendamentos:executar-rodada`) que encadeia os comandos de envio de e-mails agendados.
_Avoid_: Rodada (sozinho, confunde com `InterlabRodada`), cron, job

## Relationships

- Uma **Agenda Interlab** tem muitos **Inscritos**.
- Um **Inscrito** tem zero ou muitos **Analistas**.
- Um **Inscrito** (Interlab por Laboratório) ou cada **Analista** (Interlab por Analista) tem uma **Tag Senha** e uma **Carta Senha**.
- Uma **Carta Senha** é baixada por um **Link de Download**.
- Uma **Agenda Interlab** tem muitos **Lotes de Postagem**, com no máximo um ativo por vez.
- Um **Lote de Postagem** tem muitos **Itens do Lote**, uma **DACE** e uma ou mais **Etiquetas**.
- Um **Item do Lote** pertence a um **Inscrito** e tem uma **Pré-postagem**.
- Uma **Etiqueta** cobre de 1 a 4 **Pré-postagens**.
