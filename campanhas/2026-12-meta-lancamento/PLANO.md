# Campanha `2026-12-meta-lancamento`

Segunda campanha de conversão na Meta, a primeira com a venda passando por reunião: conta grátis → preview → link do
Calendly no admin ("agendar o lançamento") → reunião → equipe libera o preço → assinatura. Decidida com o Pedro em
2026-12-07/08. Hipótese, não regra.

## O que testa

1. **Funil de reunião:** quantas contas viram agendamento, quantas reuniões acontecem e quantas fecham.
2. **Criativo:** 3 vídeos novos contra o controle (`m2-do-zero-busca`, o que mais trouxe conta em novembro), lidos por
   **custo por reunião realizada**, não por custo por conta.

## Configuração

| Item | Valor |
| --- | --- |
| Conta | Korza Brasil `1982997825669595` (Graph API, token `leitor-marketing`) |
| Objetivo | Leads, conversão no site, evento `CompleteRegistration`, Pixel `1174311258139587` |
| Orçamento | Por conjunto (ABO): **um conjunto por anúncio, R$ 50/dia cada, R$ 200/dia no total** (escolha do Pedro) |
| Lance | Maior volume, sem teto |
| Atribuição | 7 dias clique, 1 dia visualização (decisão só pelo clique) |
| Período | Da ativação até **2026-12-19 23:59**. Pausa nas festas; volta em janeiro com o que aprendemos |
| Público | Igual a novembro: Brasil, 22+, Advantage+ com sugestões (Shopify, comércio eletrônico, empreendedorismo, pequenas e médias empresas, marketing digital) |
| Exclusão | Pixel `CompleteRegistration` nos últimos 180 dias (reusar o público `52648743539287`) |
| Posicionamentos | Instagram (feed, stories, reels, perfil) e Facebook (feed, stories, reels). Sem Audience Network nem Threads |
| Destino | `https://admin.korza.app/create-account`, botão "Cadastre-se" (os vídeos terminam em "Criar conta gratuita") |
| UTMs | `utm_source=meta&utm_medium=paid_social&utm_campaign=2026-12-meta-lancamento&utm_content=<id>` |
| Melhorias automáticas de criativo | **Ligadas** (pedido do Pedro, 2026-12-08), só as que não geram texto nem mídia: `adapt_to_placement`, `enhance_cta`, `image_brightness_and_contrast`, `image_touchups`, `inline_comment`, `text_optimizations`, `video_auto_crop`, `video_uncrop`. Texto, voz, música e overlay gerados por IA ficam desligados (claims) |

## Conjuntos e anúncios (um anúncio por conjunto, todos 9:16)

| `utm_content` | Vídeo | Observação |
| --- | --- | --- |
| `gravado-app-completo` | `~/Downloads/Korza Ads 2 - v2.mp4` (30s, sócio + telas, "Clique aqui e tenha seu aplicativo") | — |
| `motion-voce-tem-loja` | `~/Downloads/Motion-Guilhermo.mp4` (16s, "Você tem loja?", "Criar conta gratuita") | — |
| `gravado-gera-seu-app` | `~/Downloads/Korza - video final HDR (com legendas, cor saturada)(1).MP4` (46s) | Era HDR (HLG): subiu convertido para 8 bits bt709, sem tone mapping (o tone mapping lavava a cor), em `inbox/ads-lancamento/` |
| `m2-do-zero-busca` | Vídeos de novembro (v1, 9:16 + 4:5) | Controle. Sobe na v1, com "conta na Apple" no vídeo (decisão do Pedro, 2026-12-08). Se a v2 sair, trocar |

## Copy

Uma copy por anúncio, a escrever (`COPY.md`). Regras:

- Mensagem: "Crie a conta, veja o app da sua loja e agende o lançamento".
- Proibido: `sem-conta-dev` e `assina-sozinho` (suspensos), "sem reunião", "não precisa fazer mais nada", preço.
- Pode: `preview-gratis`, `app-nativo`, `prazo-14-dias` (sem a frase da ressalva), `sem-setup-comissao` (conferir a data
  em `claims.md`).

## Medição

- Conta: banco/GA4 (Meta só por clique).
- Agendamento: Calendly → e-mail → `signup_attribution`; `Schedule` enviado manualmente pela Conversions API até a
  demanda `2026-12-07-capi-schedule-calendly` sair. Enviar até 7 dias depois do agendamento.
- Reunião realizada e fechamento: comercial.

## Regras de decisão

| Sinal | Decisão |
| --- | --- |
| Anúncio com R$ 150 e nenhuma conta | Pausar (a verba não vai para os outros) |
| Conta → agendamento < 15% depois de ~20 contas | Problema na tela ou na oferta, não no anúncio |
| Reunião realizada ÷ agendada < 60% | Mexer em lembrete e confirmação antes do anúncio |
| Custo por reunião realizada > R$ 200 depois de R$ 1.000 | Rever a campanha |
| Vencedor | Menor custo por reunião realizada |

## Status

- [x] Copy (`COPY.md`)
- [x] Vídeo HDR convertido para SDR
- [x] Campanha, conjuntos e anúncios criados **pausados** em 2026-12-08 (IDs em `ids.tsv`)
- [x] Ativada com OK do Pedro em 2026-12-08
