# Demanda: M2 "busca" reeditado para o funil de reunião (v2)

**Status:** `aberta`
**Criada em:** 2026-12-08
**Especialidade:** motion
**Skill:** `/korza-video`

Execute fora do Modo CMO. Este arquivo é o escopo inteiro.

## Objetivo

Uma versão nova do `m2-do-zero-busca` (9:16 e 4:5) sem a conta na Apple como dor que a Korza resolve, sem o "e pronto".

## Por que

O `m2-do-zero-busca` foi o anúncio que mais trouxe conta em novembro (R$ 609, 17 contas, ~R$ 36 por conta). Ele volta
como **controle** da campanha de reunião de dezembro: o criativo já provado contra os 4 novos.

Desde 2026-12-07 duas coisas mudaram:

- **A Apple exige o app na conta do lojista**, que paga os US$ 99/ano. O claim `sem-conta-dev` foi suspenso. O M2 hoje
  empilha "Conta na Apple e no Google" entre as dores de fazer do zero, e o ato 2 responde "e pronto", o que dá a entender
  que a Korza tira essa conta do caminho.
- **A venda passa por uma reunião**, chamada "agendar o lançamento do seu app" (mesmo termo dos e-mails do onboarding).
  O anúncio continua levando ao cadastro; o link de agendamento aparece no admin depois do preview.

## Leia antes

- `studio/motion/2026-11-05-m2-do-zero/STORYBOARD.md` (mapa de tempo, variante "busca", voz) e o `frame.md` da pasta
- `contexto/claims.md`: `sem-conta-dev` e `assina-sozinho` **suspensos**; `prazo-14-dias` com ressalva (sem "não precisa
  fazer mais nada")
- `contexto/voz.md`

## Requisitos

1. **Tirar a batida "Conta na Apple e no Google."** (quadro 3 do ato 1, ~1,8s, tela e voz). Se a pilha ficar curta,
   pode trocar por outra dor sem número e sem Apple/Google (ex.: "Equipe de desenvolvimento.").
2. **Ato 2:** tirar o "e pronto" da voz. Manter "a gente constrói e publica seu app, iOS e Android, em até quatorze dias
   úteis" (`prazo-14-dias`, `app-nativo`).
3. **CTA:** manter como está ("Crie sua conta grátis"): os outros 3 vídeos da campanha também terminam em "Criar conta
   gratuita" e o anúncio leva ao cadastro. O "agende o lançamento" fica no texto do anúncio.
4. Preferir corte sem voz nova; se precisar, voz nova só nos trechos alterados, com a Bea nas configurações aprovadas (`conexoes/CONEXOES.md`), casando nível com o
   resto. Trilha e mix como no v1.
5. Saída: `renders/m2-do-zero-busca-9x16-v2.mp4` e `renders/m2-do-zero-busca-4x5-v2.mp4`. Não sobrescrever o v1.

## Fora do escopo

- Gancho da busca, ato 2 visual e apps de clientes: não mexer.
- Outros motions (M1, M3).

## Critério de pronto

- [ ] Nenhum "conta na Apple", "conta de desenvolvedor", "sem reunião" ou "e pronto" na tela ou na voz
- [ ] Duração até ~30s; `build.sh check` passa; os dois formatos renderizados
- [ ] Storyboard atualizado com a seção "v2 lançamento"

## Entrega

Preenchido por quem executou: onde está o resultado e o que ficou diferente do pedido.
