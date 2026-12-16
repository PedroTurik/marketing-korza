# Demanda: reunião agendada no Calendly vira `Schedule` na Meta (servidor) e `schedule` no GA4

**Status:** `aberta`
**Criada em:** 2026-12-07
**Especialidade:** dev (admin `korza/dev/admin` + backend `korza/dev/backend`)
**Skill:** nenhuma

Execute fora do Modo CMO. Este arquivo é o escopo inteiro.

## Objetivo

Quando um lojista agenda a reunião pelo link do Calendly no admin, a Meta recebe um `Schedule` ligado ao anúncio que
trouxe a pessoa, e o GA4 recebe um `schedule`. Assim a Meta mostra o custo por reunião de cada anúncio.

## Por que

Desde 2026-12-07 a venda volta a passar por reunião: a publicação na App Store exige uma conta Apple que o lojista não
cria sem ajuda. O admin ganhou um link de agendamento (Calendly) depois do preview, e a próxima campanha da Meta compara 4
criativos pelo custo por reunião.

No celular, a pessoa clica no anúncio, cria a conta no navegador do Instagram e abre o link mágico em outro navegador.
Um evento que sai desse navegador chega à Meta sem o clique e não é atribuído ao anúncio. O `ViewPreview` e o
`InitiateCheckout` tinham o mesmo problema, resolvido em 2026-11-11 (backend v2.10.0) mandando os dois pelo servidor com
os dados de `signup_attribution`. O `Schedule` segue o mesmo molde.

## Leia antes

- `marketing/demandas/2026-11-11-capi-preview-checkout.md`: o molde (eventos, fila, dados da pessoa)
- `backend/src/services/meta-capi/meta-capi-event.ts` e os jobs `send-meta-*` em `backend/src/queues/background/`
- O link já existe (PR #156 `feat/sales-call-onboarding`, 2026-12-07): `salesCallUrl` no backend
  (`src/domain/platform-billing/sales-call.ts`, já preenche `email`, `a1` e `utm_source=korza-admin`) e `salesCallHref`
  no admin (`src/pages/onboarding/invite-offer.ts`), usado em `subscribe-invite.tsx`, `subscribe-invite-mobile.tsx`,
  `home-subscribe-stage.tsx` e `platform-billing-banner.tsx`. Hoje abre em outra aba (`target="_blank"`) e não dispara
  nenhum evento
- `marketing/estrategia/plano-de-medicao.md`: tabela "Funil e eventos"

## Requisitos

### Admin

1. **O Calendly abre embutido** (widget pop-up ou inline, `https://assets.calendly.com/assets/external/widget.js`), e
   não em outra aba. É o embutido que avisa a página quando a reunião é marcada.
2. **Pré-preenchimento:** manter o que o `salesCallUrl` já manda (`email`, `a1`, `utm_source`, `utm_campaign` da tela).
   A origem do anúncio não precisa ir ao Calendly: o servidor liga a reunião ao anúncio pelo `signup_attribution`.
3. **Clique no link:** GA4 `schedule_click` (sem evento na Meta).
4. **Reunião marcada:** ao receber o `postMessage` `calendly.event_scheduled`:
   - GA4 `schedule`;
   - `POST` para um endpoint novo do backend com `payload.event.uri` e `payload.invitee.uri`;
   - nada de `fbq` no navegador: a Meta recebe o evento só pelo servidor.
5. Rastreamento só no build de produção, como o resto do admin.

### Backend

1. Incluir `'Schedule'` em `MetaCapiEventName`.
2. **Endpoint autenticado** que recebe as URIs do Calendly e enfileira o envio. Responde rápido e nunca espera a Meta.
3. **Pessoa:** o dono da loja (ou o usuário logado, se ainda não houver loja), com e-mail, telefone, `external_id` e
   `attributionUserData(signup_attribution)` (`fbc`, `fbp`, IP e navegador **do cadastro**), como no `ViewPreview`.
4. **Não enviar** quando quem agendou for da equipe Korza (`isBackofficeUser`) ou quando a loja vier da Shopify App Store.
5. **`eventId`:** `schedule-<uuid do invitee>`, tirado de `payload.invitee.uri`. Assim, um retry ou um aviso repetido
   conta uma vez só.
6. **`eventSourceUrl`:** a página do admin onde está o link. Sem `custom_data`.
7. Job `send-meta-schedule` com `META_CAPI_JOB_RETRY` e `jobId` igual ao `eventId`, registrado como os outros
   `send-meta-*`. Se falhar ao enfileirar, só gera log (`meta_capi_enqueue_failed`).

## Fora do escopo

- Webhook do Calendly (pede plano pago): fica para depois, se o embutido perder reuniões.
- Contar reunião realizada ou no-show: isso fica no Calendly e no comercial.
- Mudar o evento de otimização da campanha.

## Critério de pronto

- [ ] Agendamento de teste no celular (conta `pedroturik+<algo>@gmail.com`, `utm_campaign=teste-<algo>`, link mágico
      aberto em outro navegador) chega aos Eventos de teste da Meta como `Schedule`, com e-mail e `fbc`
- [ ] O mesmo agendamento aparece no GA4 como `schedule` e no Calendly com os UTMs e o e-mail pré-preenchidos
- [ ] Agendar duas vezes com o mesmo invitee gera um evento só; agendamento feito por usuário da equipe Korza não gera
- [ ] `plano-de-medicao.md` atualizado com a linha "Reunião agendada"

## Entrega

Preenchido por quem executou: onde está o resultado e o que ficou diferente do pedido.
