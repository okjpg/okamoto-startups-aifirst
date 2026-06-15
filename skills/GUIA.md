# Guia do Kit de Skills — do zero ao primeiro cliente

Este é o manual das skills de marketing e vendas do kit. Foi escrito pra quem **nunca usou IA pra trabalhar** — se você sabe abrir o ChatGPT no celular, você consegue usar tudo aqui.

Leia este guia uma vez. Depois é só voltar na skill que você precisa no momento.

---

## 1. O que é uma "skill" (sem enrolação)

Uma skill é um **arquivo de texto com instruções** que você entrega pra uma IA (ChatGPT, Claude ou Gemini). Esse arquivo ensina a IA a fazer uma tarefa específica do jeito certo — com o método e os exemplos já embutidos.

Sem a skill, você pergunta "como escrevo a página do meu site?" e a IA dá uma resposta genérica. Com a skill `copywriting` carregada, ela já sabe a estrutura, as fórmulas de título que funcionam, e te faz as perguntas certas antes de escrever. É a diferença entre pedir conselho pra um conhecido e contratar um especialista que já tem um processo.

> **A ideia central do workshop:** você não vira especialista em marketing. Você **coordena** uma IA que já é — uma skill de cada vez.

---

## 2. Como usar qualquer skill (3 passos)

1. **Baixe o kit.** No GitHub, botão verde **Code → Download ZIP**, e descompacte.
2. **Abra uma IA** — ChatGPT, Claude (claude.ai) ou Gemini, no navegador ou no celular. Tanto faz.
3. **Arraste o arquivo `SKILL.md` da skill** pra dentro da janela do chat (ou abra o arquivo, copie tudo, e cole como mensagem). Depois é só falar em português normal: *"me ajuda com [o que você precisa]"*.

Pronto. A IA "aprendeu" a tarefa e vai te conduzir.

### Dois avisos que valem pra TODAS as skills

- **A IA comum não salva arquivo no seu computador.** Quando uma skill mandar "gerar um documento" ou "salvar", o conteúdo vai **aparecer ali no chat** — você copia e cola num Google Docs ou bloco de notas. (Só ferramentas mais avançadas, tipo o Claude Code, salvam arquivo de verdade. No ChatGPT/Gemini do dia a dia, é copiar e colar.)
- **Às vezes a IA cita outra skill que você não tem.** Estas skills fazem parte de um sistema maior (o Pixel AI Hub). Se a IA disser *"use a skill `page-cro`"* e você não tem esse arquivo, **ignore e siga** — não é erro seu.

---

## 3. Glossário rápido (os termos que vão aparecer)

Você não precisa decorar nada — a IA explica no caminho. Mas se bater dúvida:

| Termo | O que é, em português |
|-------|----------------------|
| **ICP** | Seu cliente ideal — quem exatamente você quer atender |
| **PRD** | O documento-resumo da sua startup: o que é, pra quem, e o plano |
| **MRR** | A receita que entra todo mês de assinatura (receita recorrente) |
| **GTM** | "Go-to-market": o plano de como levar seu produto ao mercado |
| **CAC** | Quanto custa conquistar um cliente |
| **VOC** | "Voz do cliente": o que o cliente fala, com as palavras dele |
| **JTBD** | O "trabalho" que o cliente contrata seu produto pra resolver |
| **Teste da Mãe** | Jeito de entrevistar cliente sem receber só elogio — pergunta sobre o passado, não opinião |
| **hero** | O topo da página do site (a primeira coisa que aparece) |
| **CTA** | O botão de ação ("Começar grátis", "Quero testar") |
| **value prop** | A frase que diz por que vale a pena usar seu produto |
| **landing page** | Uma página de site com um objetivo só (ex: capturar interessados) |
| **Fake Door** | Uma página de teste que mede interesse **antes** de você construir o produto |
| **no-show** | Cliente que marca e não aparece |
| **follow-up** | A mensagem de lembrete que você manda se a pessoa não respondeu |

---

## 4. O mapa: a jornada do zero ao primeiro cliente

As skills seguem a ordem natural de quem está começando. Você não precisa usar todas — pule pra que resolve seu momento.

```
 ── VALIDAR (de manhã) ──────────────────────────────────

   VOCÊ TEM    [valida-ideia]        "minha ideia presta?"  → nota /100 + PRD
   UMA IDEIA  →    /validar
                      │
                      ▼
              [entrevista-cliente]   "que perguntas faço pro cliente?" (Teste da Mãe)
                      │              └─ (+ Fake Door: material em 01-validar/, copy pela copywriting)
                      ▼
              [customer-research]    "o que meu cliente quer?"  → persona + palavras reais

 ── IR AO MERCADO (à tarde) ─────────────────────────────

              [product-marketing-context]  "como explico meu produto?" → o "documento-mãe"
                      │  (esse doc alimenta as 3 de baixo)
            ┌─────────┼─────────┐
            ▼         ▼         ▼
     [copywriting] [cold-email] [launch-strategy]
      "a página"   "10 primeiros"  "como lanço?"
```

**A regra do "documento-mãe":** a `product-marketing-context` gera um documento com tudo sobre o seu negócio (cliente, dor, diferencial, linguagem). Guarde ele. Quando for usar `copywriting`, `cold-email` ou `launch-strategy`, **cole esse documento no começo da conversa** — assim a IA já sabe tudo sobre você e a resposta sai com a cara do seu negócio, não genérica.

---

## 5. As 7 skills, uma a uma

Pra mostrar cada skill funcionando, usamos o mesmo negócio fictício do começo ao fim:

> **AgendaZap** — um sistema de agendamento online com lembrete automático no WhatsApp, pra salões de beleza e barbearias pequenas não perderem cliente que marca e não aparece. R$ 49/mês. A fundadora é a **Camila**, que está começando do zero, sozinha, sem time de marketing.

---

### 1. `valida-ideia` — "minha ideia presta?"

**O que faz:** é um mentor de validação dentro do chat. Você conta sua ideia, ele te faz ~10 perguntas (uma de cada vez, como conversa de WhatsApp) e te dá uma **nota de 0 a 100** dizendo o quão pronta a ideia está, onde está fraca, e o que testar primeiro. No fim, entrega o **PRD** — o documento-resumo da sua startup.

**Quando usar:** você tem uma ideia na cabeça e quer saber se vale a pena antes de gastar tempo/dinheiro. Ou já começou e quer um diagnóstico honesto.
**Quando não:** seu negócio não é software/app (o método é desenhado pra Micro-SaaS).

**Como usar:** arraste o `SKILL.md`, digite `/validar` (ou "quero validar minha ideia") e responda as perguntas. Pode chutar — chute é hipótese, e o objetivo é descobrir o que ainda falta testar.

**Exemplo real (AgendaZap):** a Camila roda `/validar`. Depois de 10 perguntas, recebe:

```
 VALIDAÇÃO · AgendaZap
 SCORE  58/100   🔴 Confiança POUCA pra avançar
 Ideia com dor real e clara, mas zero prova de mercado.

 Proposta  16/20   ICP 14/20   Canais 9/15
 Modelo     8/15   Mercado 4/10  Tração 7/20

 LACUNAS
 • Lista de 10 salões reais → bate na porta dos 3-4 que conhece essa semana
 • Custo do WhatsApp não mapeado → descobre o preço por mensagem antes de cravar R$ 49
 • Zero comportamento de compra → transforma "minha amiga pagaria" em pré-venda real

 → PRÓXIMO PASSO: liga pros salões que você conhece e pergunta
   "quanto você perde por mês com horário furado?" — só escuta, não vende.
```

Repare: a nota **58** não é "desista". É um mapa — mostra que a ideia é boa (dor real) mas falta **prova** de que alguém paga. A skill aponta exatamente o que fazer essa semana.

**Pegadinha:** se você usa ChatGPT/Gemini comum, a IA **não vai salvar** o arquivo do PRD no seu PC — ela cola o conteúdo no chat. Copie e guarde num Google Docs.

---

### 2. `entrevista-cliente` — "que perguntas eu faço pro cliente?"

**O que faz:** monta o roteiro de entrevista de validação pro seu caso e te ensina a perguntar sem se enganar. Usa o **Teste da Mãe**: o segredo é perguntar sobre o **passado** ("me conta a última vez que...") e nunca sobre o futuro ("você usaria?") — opinião educada não vale como validação.

**Quando usar:** antes de construir, pra validar a dor conversando com 10-15 pessoas do seu ICP. Ou pra trabalhar a waitlist da sua Fake Door.
**Quando não:** você já fez as entrevistas e quer extrair os padrões → use `customer-research`.

**Exemplo real (AgendaZap):** a Camila pede um roteiro pra entrevistar donas de salão. A skill entrega as perguntas certas e marca as armadilhas:

```
PERGUNTE (revela a verdade — comportamento passado):
 "Me conta a última vez que uma cliente marcou e não apareceu."
 "Como você faz hoje pra evitar? Já tentou alguma coisa?"
 "Quanto você acha que perde por mês com horário furado?"

NÃO PERGUNTE (engana — opinião sobre o futuro):
 "Você pagaria R$ 49/mês nisso?" → ela diz sim por educação.
 Em vez disso, descubra quanto ela já PERDE — se some R$ 300/mês,
 os R$ 49 se justificam sozinhos.
```

**Pegadinha:** "adorei a ideia" não é validação, é educação. Sinal de verdade é compromisso real: a pessoa te dá o contato de outra dona de salão, ou pede pra ser avisada no lançamento.

---

### 3. `customer-research` — "o que meu cliente realmente quer?"

**O que faz:** transforma a IA num pesquisador de clientes. Ela te mostra **onde procurar** seu público na internet, e quando você traz o que achou (comentários, conversas), ela organiza os padrões — a dor que mais aparece, **nas palavras exatas do cliente** — e monta uma persona baseada em coisa real, não em chute.

**Quando usar:** antes de escrever o site ou o anúncio, pra usar as palavras que o cliente usa. Ou pra decidir qual dor atacar primeiro.
**Quando não:** você ainda não sabe se a ideia presta (comece pela `valida-ideia`).

> Esta skill está **em inglês** (é a original, mantida no idioma), mas a IA conversa com você em português normal.

**Exemplo real (AgendaZap):** a Camila pede ajuda pra entender as donas de salão. A skill manda ela buscar em **grupos de Facebook do setor, comentários de Instagram/YouTube e Google Maps** (não nos sites gringos). Ela cola 25 comentários reais, e a skill devolve:

```
TEMA 1 (apareceu em 14 de 25 falas) — "o horário morto não volta"
 "separei a cor, esperei 40 min e a cliente não apareceu nem deu satisfação"
 → seu site não deve falar "reduza faltas" (genérico), e sim do prejuízo
   do horário vazio que não dá pra reembolsar.

TEMA 2 (11 de 25) — "confirmo na mão, uma por uma, toda noite"
 "todo dia de noite eu fico mandando zap pra confirmar, é cansativo demais"
 → essa é sua frase-mãe de copy: "confirma sozinho".
```

Veja o ouro: a Camila agora sabe que a dona de salão diz **"confirma sozinho"** e **"horário morto"** — palavras que vão direto pro site dela converter mais.

**Pegadinha:** se seu negócio é local (salão, loja), ignore G2/SparkToro/Reddit que a skill cita — pro Brasil o que vale é Facebook, Instagram, Google Maps e WhatsApp.

---

### 4. `product-marketing-context` — "como explico meu produto?"

**O que faz:** organiza tudo sobre seu produto num documento de uma página: quem é o cliente, qual problema você resolve, por que você é melhor, e as palavras que o cliente usa. Esse vira o **"documento-mãe"** — você cola ele no começo de qualquer conversa com IA e ela já entende seu negócio.

**Quando usar:** quando você vai usar várias skills e não quer repetir o contexto toda vez. É o alicerce das outras.
**Quando não:** você quer a copy pronta agora (vá direto na `copywriting`).

**Exemplo real (AgendaZap):** a Camila descreve o produto e a skill devolve um documento completo. O trecho mais valioso — a **linguagem do cliente**:

```
Palavras pra USAR: "horário furado", "cliente que some/dá bolo",
  "confirmar no zap", "cadeira vazia", "agenda bagunçada"
Palavras pra EVITAR: "otimização de agenda", "gestão de no-show",
  "automação de fluxo" (jargão que dona de salão não fala)
```

**Pegadinha (importante):** essa skill foi escrita pensando em ferramenta com acesso a arquivos. Ela pode mandar "rodar comandos" (`ls`, `mkdir`) ou "salvar em `.agents/`" — **ignore isso no ChatGPT/Gemini.** A IA vai te entregar o documento no chat; copie, guarde, e cole de volta quando usar outra skill.

---

### 5. `copywriting` — "o texto do meu site / página de vendas"

**O que faz:** escreve o texto da sua página — o título grande do topo, a frase de apoio, o botão e a estrutura em blocos — de um jeito que faz o visitante entender e clicar.

**Quando usar:** você precisa do texto de uma página nova (vendas, inicial, preço, ou uma Fake Door).
**Quando não:** é texto de e-mail/mensagem (use `cold-email`) ou você só quer melhorar um texto que já tem.

**Exemplo real (AgendaZap):** a Camila pede a landing. A skill entrega 3 opções de título + a página inteira. O título recomendado:

```
"Cliente que marca e não aparece? O AgendaZap lembra ela por você."

(usa a palavra da dona de salão — "marca e não aparece" — não o jargão "no-show")

Botão: "Testar grátis por 7 dias"  ·  abaixo: "Sem cartão. Configura em 10 minutos."
```

Repare como o texto usa exatamente a linguagem que a `customer-research` descobriu. É por isso que a ordem das skills importa.

**Pegadinha:** "hero", "CTA", "value prop", "meta tags" são jargão de marketing — o bloco no topo da skill traduz cada um.

---

### 6. `cold-email` — "como chego nos meus 10 primeiros clientes?"

**O que faz:** escreve sua **primeira mensagem** pra um cliente que ainda não te conhece, mais os lembretes (follow-ups) pra mandar se ele não responder. **No Brasil, pra cliente local, o canal é WhatsApp/Instagram Direct** — e a skill já te leva por aí (não por e-mail).

**Quando usar:** vai abordar gente que ainda não te conhece (sua lista de primeiros clientes).
**Quando não:** a pessoa já é sua cliente, ou você quer texto de site (use `copywriting`).

**Exemplo real (AgendaZap):** a Camila pede pra abordar donas de salão. A skill entrega a primeira mensagem de WhatsApp:

```
Oi, Fernanda! Vi que você fecha bastante horário pelo direct aqui do Insta 💇‍♀️

Posso te fazer uma pergunta meio direta? Quanto cliente te fura horário por
semana — marca e não aparece?

Pergunto porque montei uma ferramentinha que manda lembrete automático no
WhatsApp do cliente um dia antes, e quem usa cortou quase pela metade os furos.

Faz sentido eu te mostrar em 1 minutinho? Sem compromisso.
```

\+ 2-3 lembretes pra mandar com 1-2 dias de intervalo, e um encerramento elegante.

**Pegadinha séria (LGPD):** **não dispare a mesma mensagem pra 200 pessoas** — queima seu número e fere a lei. Mande uma a uma, lotes de 10-15/dia, só pra quem tem algum vínculo com você. A skill avisa sobre isso logo no começo.

---

### 7. `launch-strategy` — "como eu lanço isso?"

**O que faz:** monta seu plano de lançamento em fases — onde divulgar, em que ordem, e uma checklist do antes / dia / depois. **Esta versão assume que você está começando do zero, sem audiência** (sem lista de e-mail, sem seguidores).

**Quando usar:** você vai colocar o produto no mercado e quer um plano em vez de improviso.
**Quando não:** você ainda não validou a ideia (volte pra `valida-ideia` e `entrevista-cliente`).

**Exemplo real (AgendaZap):** a Camila (solo, sem audiência) pede um plano. A skill **não** manda ela "lançar no Product Hunt" — entrega um plano local realista:

```
FASE 0 — As 5 primeiras (semana 1-2): instala de graça no salão da amiga +
  vai presencialmente em 3-4 salões que conhece. Objetivo: 5 usando de verdade.
FASE 1 — Lista de espera (semana 3-4): WhatsApp comercial + página simples.
  Cada interessada = um número salvo. Meta: 20-30 na lista.
FASE 2 — Abre pra lista com preço de fundadora (1º mês R$ 19).
FASE 3 — Boca a boca: "indica outro salão, os dois ganham 1 mês grátis".

A real: seu lançamento não é um dia, é um processo de 6-8 semanas. Seus
primeiros 10 clientes vêm da sua mão, um por um. Os próximos 50, da indicação.
```

**Pegadinha:** a skill traduz os termos (ORB = Seu/Alugado/Emprestado; waitlist = lista de espera). E se ela falar de "Product Hunt", saiba que é pra produto de tecnologia gringo — dona de salão não está lá.

---

## 6. Dúvidas comuns

**"A IA disse que salvou um arquivo, mas não acho ele no meu computador."**
Ela não salvou de verdade — ChatGPT/Gemini comum não mexem nos seus arquivos. O conteúdo está no chat. Role pra cima, copie o texto e cole num Google Docs.

**"A IA mandou eu usar uma skill que não tenho."**
Normal. Estas skills são um pedaço de um sistema maior (o Pixel AI Hub). Ignore a menção e siga com o que você tem.

**"Uma das skills está em inglês (customer-research). Tenho que traduzir?"**
Não. Carregue do mesmo jeito e fale com a IA em português — ela entende o arquivo em inglês e responde em português.

**"A skill citou uma ferramenta gringa (G2, SparkToro, Product Hunt, Lemlist) que não faz sentido pra mim."**
Pro público brasileiro de negócio local, ignore. O que vale aqui é WhatsApp, Instagram, Facebook, Google Maps. Os blocos no topo de cada skill já apontam a alternativa BR.

**"Em que ordem uso?"**
Siga o mapa (seção 4). Mas não precisa de todas — pule pra que resolve seu momento agora.

---

## 7. Crédito

As skills de marketing deste kit (`cold-email`, `copywriting`, `product-marketing-context`, `launch-strategy`, `customer-research`) são baseadas no projeto **[Marketing Skills](https://github.com/coreyhaines31/marketingskills)** de **Corey Haines**, sob licença MIT. `customer-research` é o original em inglês; as outras foram adaptadas pro português e o contexto brasileiro (canal WhatsApp, LGPD, exemplos locais). Licença completa em [`LICENSE`](LICENSE).

`valida-ideia` e `entrevista-cliente` são skills próprias da Pixel Educação — a `entrevista-cliente` usa o método **The Mom Test**, de **Rob Fitzpatrick**.
