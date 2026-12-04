---
paths:
  - 'app/Integrations/Correios/**'
---

# Correios

## Autenticação por cartão de postagem com token em cache
CorreiosTokenClient autentica só em POST /token/v1/autentica/cartaopostagem (Basic API_USERNAME:API_KEY, numero via config) e cacheia o Bearer até expiraEm menos 5 minutos com lock; 401 não renova nem repete; sem env() direto, autentica/contrato, CWS_* ou token estático.

## Clients devolvem Response sem retry
CorreiosPrazoClient, CorreiosPrePostagemClient e CorreiosRastroClient devolvem a Response (4xx/5xx inclusive) para a Action decidir, sem retry HTTP genérico. Ver ADR 0004.

## API Prazo aceita no máximo 5 itens
CorreiosPrazoClient::TAMANHO_LOTE = 5 (PRZ-109 acima disso), mesmo que o manual público cite 20.

## Rastro consulta um objeto por vez
CorreiosRastroClient usa GET /srorastro/v1/objetos/{codigo}?resultado=T, sem o endpoint de lista.

## DACE não é a declaração HTML
O fluxo envia emiteDCe=S e baixa a DACE em POST /prepostagens/dce/dace/impressao com tipoDace de config('services.correios.tipo_dace'); não usar GET /declaracaoconteudo nem PATCH /prepostagens/dce e não persistir chave da DC-e. Ver ADR 0004.

## Logs sem segredos nem binários
O canal correios e CorreiosLog registram request, response e decisão por etapa, redigindo token, Authorization, password e api_key e resumindo PDF/HTML (chaves, bytes, trecho), sem base64 ou HTML completo.
