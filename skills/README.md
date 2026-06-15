# Skills

Skill é uma instrução que você dá pro seu agente (Claude, ChatGPT, Gemini, OpenClaw) pra ele executar
uma tarefa do jeito certo — com o framework e as boas práticas embutidos. Aqui ficam as **focadas em
Go-to-Market, marketing e vendas**: as que movem a agulha pra sair do zero ao primeiro cliente.

> **Mostrar ≠ entregar.** No workshop você viu o leque inteiro de um sistema de marketing com IA.
> Aqui ficam só as curadas pra você começar. O arsenal completo é o que tem dentro do Pixel AI Hub.

> **Nunca usou IA pra trabalhar? Comece pelo [`GUIA.md`](GUIA.md)** — o manual completo do kit: o que é uma skill, como usar passo a passo, glossário dos termos, o mapa da jornada e cada skill com um exemplo real do começo ao fim.

## Como usar

Baixe o kit, abra qualquer IA no navegador ou celular, e **arraste a pasta da skill (ou só o
`SKILL.md`) pra dentro do chat**. Depois fala em linguagem natural — a skill entra em ação sozinha.
Algumas têm comando (ex: `/validar`).

## A skill-âncora

- **[`valida-ideia/`](valida-ideia/)** — valida sua ideia pelos 4 Pilares, pontua /100 e **gera seu
  PRD** (markdown + HTML). É a versão portável do Indie: roda em qualquer agente, conversa do zero,
  método inline. **Joga a pasta `valida-ideia/` no seu agente e manda `/validar`.**

## As skills, na ordem da jornada

A `valida-ideia` (acima) é o ponto de partida. Depois, cada skill resolve uma pergunta — primeiro **validar**, depois **ir ao mercado**:

**Validar (descobrir se a ideia presta)**
- **[`entrevista-cliente/`](entrevista-cliente/)** — *"que perguntas faço pro cliente sem me enganar?"* → roteiro de entrevista pelo Teste da Mãe (pergunta o passado, nunca "você usaria?").
- **[`customer-research/`](customer-research/)** — *"o que meu cliente realmente quer?"* → minera comunidades, organiza o que você ouviu e monta persona com dados reais (voice-of-customer). *(em inglês)*

**Ir ao mercado (conquistar os primeiros clientes)**
- **[`product-marketing-context/`](product-marketing-context/)** — *"como explico meu produto?"* → destila ICP, positioning e JTBD no "documento-mãe" que as outras skills leem.
- **[`copywriting/`](copywriting/)** — *"a copy da minha landing / Fake Door"* → headline, CTA e estrutura de página que convertem.
- **[`cold-email/`](cold-email/)** — *"como chego nos meus 10 primeiros?"* → a primeira mensagem (WhatsApp/Direct no Brasil) + os follow-ups.
- **[`launch-strategy/`](launch-strategy/)** — *"vou lançar, e agora?"* → plano de lançamento em fases, pensado pra quem começa sem audiência.

> **Fake Door** (testar o interesse antes de construir) vive no material [`../01-validar/fake-door.md`](../01-validar/fake-door.md): ache as 3 dores reais com a `entrevista-cliente` e monte a copy com a `copywriting`.

## O leque completo (mostrado no telão, não publicado aqui)

~30 skills de marketing do sistema da Pixel: ads, SEO, pricing, paywall, referral, lifecycle, etc.
→ é o que tem dentro do **Pixel AI Hub** (ver [`../FALE-COMIGO.md`](../FALE-COMIGO.md)).

## Crédito

As skills de marketing deste diretório são baseadas no projeto **[Marketing Skills](https://github.com/coreyhaines31/marketingskills)**
de **Corey Haines**, sob licença MIT. `customer-research` é o original em inglês, sem modificação; as
outras quatro foram adaptadas pro português e o contexto brasileiro. Licença completa em
[`LICENSE`](LICENSE).

`valida-ideia` e `entrevista-cliente` são skills próprias da Pixel Educação — a `entrevista-cliente` usa o método **The Mom Test**, de **Rob Fitzpatrick**.
