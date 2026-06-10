# O Indie — o agente de GTM que conversou com você

O **Indie** é o mentor de Go-to-Market da Pixel. Foi com ele que você fez o onboarding e o
diagnóstico no workshop. Ele é a prova viva da tese do dia: **humano coordena, agente opera**.
Você não preencheu um formulário — você conversou, e ele estruturou, pontuou e diagnosticou.

Aqui você entende **o que ele é**, **como ele é montado por dentro** e **o que perguntar pra ele**.
A ideia não é só usar o Indie — é você sair daqui sabendo que dá pra montar um igual ([`monte-o-seu.md`](monte-o-seu.md)).

## O que o Indie faz

- **Onboarding como conversa.** Pega as coisas do teu negócio (estágio, ideia, ICP, canais, o que
  já tem no ar) num papo de WhatsApp, não num questionário. Lê teu site se você mandar o link.
- **Q&A de GTM ancorado no método.** Pergunta sobre validação, ICP, canais, precificação, primeiros
  clientes — e responde com o **método do Bruno**, citando o vídeo certo, não opinião genérica de IA.
- **Diagnóstico da ideia (`/validar`).** Puxa tudo que já sabe de você, aprofunda o que tá raso,
  pontua os **4 Pilares + Mercado + Tração** de 0 a 100 e devolve teu PRD com o plano da semana.
- **Memória por pessoa.** Ele lembra do teu caso entre conversas. Você volta semana que vem e ele
  continua de onde parou — não recomeça do zero.

## Como ele é montado (a arquitetura, em nível de conceito)

Nada aqui é mágica. São 4 camadas que **você consegue replicar** com as ferramentas de hoje:

| Camada | O que é | Por que importa |
|--------|---------|-----------------|
| **Runtime / orquestrador** | O "corpo" do agente — recebe mensagem, decide, responde, roda ferramentas. O Indie roda no **Hermes** (da Nous Research, open source); a mesma ideia roda em OpenClaw, ou direto no Claude/ChatGPT com instruções. | É o loop que transforma um chat num agente que **age**, não só responde. |
| **Persona + método (a "alma")** | Um documento que define **quem** o agente é, o **tom** dele e as **regras** que ele nunca quebra (ex: "nunca invente número", "não vire terapeuta"). | É o que faz o Indie soar como o Bruno e não como um chatbot genérico. |
| **Base de conhecimento (KB)** | O método do Bruno indexado — **300+ vídeos transcritos** viram uma base que o agente busca e **cita com a fonte real**. | É o que separa "achismo de IA" de "resposta ancorada no acervo". A KB é o teu diferencial. |
| **Multi-canal** | Um gateway único que fala Telegram, WhatsApp, etc. a partir de um só cérebro. | Você fala onde já está; o agente é o mesmo nos dois lados. |

> A peça que mais muda o jogo é a **KB**. Um agente sem base de conhecimento responde o que qualquer
> IA responderia. Um agente com o teu método indexado responde **como você** — e cita a fonte.

## O que perguntar pro Indie (use o dia todo e depois)

Ele já conhece teu caso. Em cada etapa tem uma pergunta que destrava:

| Onde você está | Pergunta pro Indie |
|----------------|--------------------|
| Começando | "faz meu diagnóstico inicial" · ou manda **`/validar`** |
| Mindset / modelo | "minha ideia é grande demais ou dá pra nichar?" · "devo captar ou bootstrappar?" |
| Validando | "meu ICP tá nichado o suficiente?" · "que 3 dores coloco na Fake Door?" · "testo Google ou Meta Ads?" |
| MVP / modelagem | "quais features são essenciais (e quais cortar)?" · "freemium queima minha margem de IA?" |
| GTM manual | "melhor canal pros meus 10 primeiros?" · "escreve um cold outreach pro meu ICP" |
| GTM com agentes | "que parte do meu GTM eu automatizo primeiro?" · "como monto um agente de ads?" |
| Toda semana | "qual meu próximo experimento essa semana?" |

## Onde falar com ele

- **WhatsApp:** [clica aqui pra abrir](https://wa.me/NUMERO_INDIE) ← o QR do workshop também funciona
- **Telegram:** `@indie_gtm_bot` (fallback)

Ele é grátis, 24/7, e continua depois do workshop. Volta quando quiser e pergunta o próximo passo.
