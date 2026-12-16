# Demanda: `ViewPreview` e `InitiateCheckout` pela Conversions API (servidor)

**Status:** `feita` (no ar no backend v2.10.0, 2026-11-26; sem tráfego pago para validar ainda)
**Criada em:** 2026-11-11
**Especialidade:** dev (backend `korza/dev/backend` + admin `korza/dev/admin`)

## Problema

Os eventos de preview e de checkout chegam à Meta, mas quase nunca ficam ligados ao anúncio que trouxe a pessoa.

| Evento | Recebido pelo Pixel desde 07/11 (bruto) | Atribuído aos anúncios por clique |
| --- | --- | --- |
| `CompleteRegistration` (navegador + servidor) | 114 | 20 |
| `ViewPreview` (só navegador) | 37 | **0** |
| `InitiateCheckout` (só navegador) | 16 | **1** |

O que acontece: no celular, a pessoa clica no anúncio, cria a conta no navegador do Instagram e abre o link mágico no
Safari ou no Chrome. Esse navegador não tem o cookie do clique (`_fbc`), e o `ViewPreview` e o `InitiateCheckout` saem
dele sem e-mail. A Meta recebe o evento mas não sabe de quem é. O GA4 mostra o mesmo: 18 pessoas da campanha pararam em
`/login/success` e os previews aparecem como "direto".

`CompleteRegistration` e `Subscribe` não têm esse problema, porque saem do servidor com o e-mail e os dados guardados em
`signup_attribution`.

## O que fazer

Mandar `ViewPreview` e `InitiateCheckout` **só pelo servidor**, no mesmo molde do `Subscribe`, e tirar os dois do Pixel
no navegador. O GA4 não muda.

### Backend

1. **Tipos:** incluir `'ViewPreview' | 'InitiateCheckout'` em `MetaCapiEventName`
   (`src/services/meta-capi/meta-capi-event.ts`).
2. **`ViewPreview`:** quando `UsecaseCompleteOnboarding`
   (`src/usecases/tenant-creation-request/complete-onboarding.usecase.ts`) conclui.
   - Enfileirar **depois do commit**: o usecase roda em `@RunInTransaction`, então enfileire no controller
     (`tenant-creation-request.controller.ts`, `completeOnboarding`) depois do `execute`, ou num wrapper, como o
     `SyncPlatformBillingUsecase` faz com o `Subscribe`.
   - Não enviar quando `fromShopifyAppStore` for true, a mesma regra que o admin aplica hoje.
   - `eventId`: `viewpreview-<creationRequest.slug>`, estável, para que um retry não conte duas vezes.
   - Pessoa: o dono (`ownerAdminUserId`). O usecase já exige que ele seja o usuário logado.
   - `eventSourceUrl`: `<frontendBaseUrl>/onboarding/<slug>/complete`.
   - `eventTime`: o momento da conclusão.
3. **`InitiateCheckout`:** em `CreatePlatformCheckoutUsecase`
   (`src/usecases/platform-billing/create-platform-checkout.usecase.ts`), depois de obter a sessão do Stripe.
   - Só quando uma sessão **nova** é criada. Sessão aberta reaproveitada (clique duplo, duas abas) não gera evento.
   - `eventId`: `checkout-<session.id>`.
   - Pessoa: **o dono da loja**, buscado como no `SendMetaSubscribeUsecase` (`findByCreatedTenantIdWithOwner`), nunca o
     usuário logado. Se quem abriu o checkout é da equipe Korza (`tenantAccess.isBackofficeUser`), **não enviar**: não é
     ação do cliente.
   - Sem `custom_data` (sem `value`/`currency`): o valor só vai no `Subscribe`.
   - `eventSourceUrl`: `<frontendBaseUrl>/<tenant.slug>/dashboard` ou a página de onde saiu.
   - Enfileirar sem bloquear a resposta. Uma falha ao enfileirar só gera log (`meta_capi_enqueue_failed`), e o checkout
     nunca espera a Meta.
4. **Dados da pessoa:** os mesmos do `Subscribe`: e-mail, telefone (`contactPhone`), `external_id` = id do dono, mais
   `attributionUserData(signup_attribution do dono)` (`fbc`, `fbp`, IP e navegador **do cadastro**). É isso que liga o
   evento ao clique no anúncio.
5. **Fila:** dois jobs novos (`send-meta-view-preview`, `send-meta-initiate-checkout`) em
   `src/queues/background/`, com `META_CAPI_JOB_RETRY` e `jobId` igual ao `eventId`, registrados como o
   `send-meta-subscribe` (`background.queue.ts`, `background.queue-handler.ts`, `queue-handlers.module.ts`).
6. **Retenção:** sem colunas novas, então nada muda em `clearIdentifiersCreatedBefore`. Atualizar o
   `src/services/meta-capi/CLAUDE.md` com os dois eventos novos.

### Admin

7. Em `src/lib/tracking.ts`: tirar `fbq('trackCustom', 'ViewPreview')` de `trackOnboardingComplete` e
   `fbq('track', 'InitiateCheckout')` de `trackBeginCheckout`. Os `gtag` (`onboarding_complete`, `begin_checkout`) ficam.
   Ajustar o `tracking.spec.ts`.

**Não mudar o nome dos eventos.** `ViewPreview` e `InitiateCheckout` já são usados no Pixel e no plano de medição.

## Critério de pronto

1. **Antes do deploy:** com `APP__META_CAPI__TEST_EVENT_CODE`, fazer um cadastro → onboarding → checkout de teste
   (`pedroturik+<algo>@gmail.com`, `utm_campaign=teste-<algo>&fbclid=teste123`; sem `fbclid` o `fbc` fica vazio). Em Gerenciador de Eventos → Eventos de teste, aparecem
   `ViewPreview` e `InitiateCheckout` **uma vez cada, só como "Servidor"**, com e-mail e `fbc` preenchidos.
2. Um segundo clique em "Assinar" com a sessão ainda aberta não gera um segundo `InitiateCheckout`.
3. Checkout aberto por usuário da equipe Korza não gera evento.
4. **Depois do deploy (o hub confere em ~3 dias):** no Gerenciador de Eventos, a qualidade da correspondência de
   `ViewPreview` e `InitiateCheckout` fica ≥ 6, e nos anúncios da `2026-11-meta-conta-gratis` começam a aparecer
   `ViewPreview` atribuídos por **clique** (hoje: 0).

## Entrega

(preencher)
