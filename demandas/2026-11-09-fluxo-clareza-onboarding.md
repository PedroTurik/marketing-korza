# Demanda: fluxo de clareza do cadastro ao plano (artifact para o dev)

**Status:** `feita`
**Criada em:** 2026-11-09
**Especialidade:** design (UX de produto)
**Skill:** nenhuma (Artifact tool + skill `artifact-design`)

Execute fora do Modo CMO. Este arquivo é o escopo inteiro.

## Objetivo

Um artifact HTML (Artifact tool, privado) que mostre ao desenvolvedor, tela a tela, o fluxo novo do cadastro até a
assinatura do plano. O lojista precisa terminar o fluxo sabendo **como o app vai ficar**, **quanto tempo leva**,
**como funciona** e **o que ele precisa fazer** (nada, além de assinar). O artifact precisa ser claro e completo o
bastante para o dev implementar. Não precisa ser refinado.

## Por que

Nas pesquisas com clientes, quem cria a conta e termina o onboarding sai com dúvidas: como o app vai ficar, quanto tempo
leva, como funciona. O onboarding de hoje funciona bem como demonstração, mas não explica o que vem depois. **O foco é
conversão:** é a conta grátis que termina o onboarding e não assina. Quem já assinou está bem atendido.

Decisões do CMO (com o Pedro, em 2026-11-09):

1. **Três dúvidas a resolver, nesta ordem:**
   - **"Como vai ficar":** o preview de hoje é um esqueleto com a marca do lojista e sem produtos, uma versão bem limitada
     do produto final. A tela precisa dizer isso com honestidade e mostrar o que entra no app final.
   - **"Quanto tempo leva":** uma data estimada concreta, calculada a partir de hoje + 14 dias úteis
     (ex.: "seu app publicado até 27/11"). Uma data concreta tira a dúvida melhor do que "até 14 dias úteis" solto.
   - **"Como funciona / o que eu faço":** uma linha do tempo do que acontece depois de assinar (Korza constrói → envia para
     Apple e Google → publicado → você manda push pelo painel), sempre com "você não precisa fazer mais nada".
2. **O emulador entra em dois pontos.** Em paralelo, o Pedro está construindo um emulador que mostra a loja real do lojista,
   com produtos, como app. Ele fica muito mais próximo do produto final do que o preview de hoje. O fluxo deve prever:
   - **Antes do cadastro:** o lojista informa a URL da loja e vê a loja como app; depois cria a conta para seguir.
   - **Dentro do onboarding:** o emulador substitui o esqueleto como preview principal.
   - Desenhe também o **fallback** com o preview atual (esqueleto), para o período até o emulador ficar pronto, e deixe
     marcado o que muda quando ele entrar.
3. **Simplicidade acima de tudo.** O mínimo de passos e de texto por tela. Para cada tela nova, pergunte se ela pode virar
   um bloco numa tela que já existe.
4. **Isto é uma peça de venda, não um fluxograma.** Pense como alguém de marketing e comercial desenhando o funil, não
   como quem só documenta telas. Clareza é o meio, e a assinatura é o fim. Cada tela precisa tirar uma dúvida **e**
   aumentar a vontade de ter o app:
   - **Desejo antes do preço.** O lojista vê o app dele (com o emulador, com os produtos dele) e se imagina vendendo por
     ali antes de chegar na página do plano. A página do plano é o ponto alto do fluxo, não uma tela de cobrança.
   - **Objeções respondidas onde aparecem.** Junto do preço: sem setup, sem comissão, sem fidelidade, sem conta de
     desenvolvedor, "você não precisa fazer mais nada". Junto do preview: "isto é uma prévia; o app final terá…".
   - **Prova social na medida certa.** No máximo um bloco discreto na página do plano (ex.: `clientes-60` e
     `downloads-200k`). Não transforme o fluxo num anúncio.
   - **CTAs.** Principal: assinar. Secundário e discreto: falar com um especialista, para quem ainda tem dúvida, em vez de
     abandonar.
   - **Copy na voz da Korza** (`contexto/voz.md`), com a mensagem do dono de loja (`contexto/posicionamento.md`). O
     benefício vem antes da feature: "seus clientes recebem sua oferta na tela do celular" vale mais que "push ilimitado".
   - Para cada tela, a nota ao dev diz também **qual objeção ela resolve e qual o próximo clique que ela quer gerar**.

## Leia antes

- `CLAUDE.md` (regras do hub)
- `contexto/produto.md`: "Funil real" e "Preço e condições"
- `contexto/claims.md`: só os IDs listados em Requisitos
- `contexto/voz.md`: tom e CTAs
- `contexto/posicionamento.md`: pilares e mensagem para o dono da loja
- `contexto/publico.md`: quem é o lojista e o que o preocupa
- `contexto/telas/onboarding/` e `contexto/telas/painel/create-account.png`: prints de 2026-10-30. Ainda não têm a etapa
  de assinatura, então confira na conta nova.
- **Conta nova para ver o fluxo atual de ponta a ponta:** crie em `https://admin.korza.app/create-account` com
  `pedroturik+999999@gmail.com` e peça ao Pedro o magic link. Não assine o plano. Prints com dados ficam em `inbox/`,
  fora do git.

## Requisitos

O artifact tem estas seções:

1. **Fluxo atual:** mapa das etapas reais (cadastro → plataforma → nome/loja/e-mail → logo → navegação e cor →
   notificação de teste → página do plano → assinatura), com os pontos de dúvida marcados em cada uma.
2. **Fluxo proposto:** um diagrama de ponta a ponta, com as entradas "com emulador" e "sem emulador (fallback)".
3. **Tela a tela:** para cada tela nova ou alterada, um wireframe com:
   - a copy final em pt-BR
   - estados (carregando, erro, sem loja conectada)
   - o que muda em relação a hoje
   - nota para o dev: dados necessários, por exemplo o cálculo da data estimada em dias úteis com feriados nacionais
4. **Tela "como funciona daqui pra frente"** antes ou junto da página do plano: a linha do tempo com a data estimada, o
   que está incluso e "você não precisa fazer mais nada".
5. **Lista de mudanças para o dev**, priorizada da maior clareza com o menor esforço até o maior esforço.

Claims permitidos: `prazo-14-dias`, `preview-gratis`, `sem-conta-dev`, `assina-sozinho`, `push-ilimitado`,
`plataformas`, `app-nativo`. `sem-setup-comissao` e o preço de R$ 399 foram verificados em 2026-11-06 e podem ser usados
até 2026-12-06. Prova social: só `clientes-60` e `downloads-200k`, num bloco discreto na página do plano. Os cases com %
ficam de fora: no onboarding eles soam como promessa de resultado.

## Fora do escopo

- Tela de status da implantação depois da assinatura: quem já assinou está bem atendido.
- Construir o emulador ou definir a parte técnica dele: só os pontos de entrada e o que ele mostra.
- Mexer no código do admin ou do site. O entregável é o artifact.
- Acabamento visual. Use a marca (`contexto/marca/tokens.css`) só no que for barato.
- Públicos e carrinho abandonado: não aparecem como disponíveis.

## Critério de pronto

- [ ] Um lojista que vê o fluxo proposto consegue responder sozinho às três perguntas: como vai ficar, quando fica pronto
      e o que precisa fazer
- [ ] Data estimada concreta visível antes da decisão de assinar
- [ ] Preview atual rotulado como prévia, com o que entra no app final
- [ ] Emulador nos dois pontos (antes do cadastro e no onboarding) mais o fallback sem ele
- [ ] Cada tela com copy final, estados e nota para o dev
- [ ] Fluxo proposto com o mesmo número de passos de hoje ou menos até a assinatura (ou justificativa do passo extra)
- [ ] Lido como um funil de venda: o lojista vê o app dele antes do preço, e as objeções (prazo, custo, trabalho,
      cancelamento) estão respondidas na página do plano
- [ ] Cada tela com a objeção que resolve e o próximo clique que quer gerar
- [ ] CTA principal (assinar) e secundário (especialista) claros, sem competir entre si
- [ ] Só claims da lista acima
- [ ] Artifact publicado e link passado ao Pedro

## Entrega

Feita em 2026-11-09.

- **Spec:** https://claude.ai/artifact/5amFqPoPHEKtdVcEipzN3o (privado). Fonte: `demandas/entregas/fluxo-clareza-onboarding.html`.
- **Mockups** (telas reais do admin com as mudanças aplicadas, comparadas com as de hoje): https://claude.ai/artifact/FwFwvrZ85Fyh9pLXiwvdZh.
  Fonte: `demandas/entregas/fluxo-mockups.html`. As imagens ficaram fora do repo.
- Pedido do Pedro depois da primeira entrega: incluir o Início do painel sem assinatura (seção 4b da spec e mockup).
- **Fluxo atual** percorrido numa conta nova (pedroturik+999999, loja "Loja Teste", Nuvemshop), sem assinar. Os prints
  ficaram fora do repo.
- **Diferente do pedido:**
  1. Emulador antes do cadastro saiu. O emulador é um app de celular e só abre depois da configuração (QR ou deep link),
     segundo o Pedro. Ele entra numa tela nova, "Veja seu app no celular", logo antes do plano, e a tela de cadastro só promete.
  2. Contagem de passos: com o emulador fica igual (8), sem ele cai para 7. A tela nova é paga pela fusão de "Nome e link" com
     "Logo" (com a logo opcional).
  3. Data calculada com o 20/11 como feriado nacional: hoje + 14 dias úteis dá 30/11, não 27/11.
- **Achado fora do escopo, listado como mudança 3:** a página de Cobrança, antes da assinatura, usa números fora de `claims.md`
  (Loum 26,8%, Hiven 68%, Belletonn 20,7%, "em média 7 dias úteis", "migração sem custo"). O CMO precisa decidir se aprova
  esses números ou se eles saem.
- **Data estimada no backend:** `estimatedCompletionDateIso` já existe, mas é calculado como hoje + 14 dias corridos, no fim do
  onboarding. Está registrado na nota ao dev.
