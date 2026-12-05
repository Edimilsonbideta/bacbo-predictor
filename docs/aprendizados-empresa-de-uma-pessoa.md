# Aprendizados — "A Empresa de Uma Pessoa" (guia, dez/2026)

Resumo do guia de Diego Almeida (@diegoalmeida.ia), usado como referência de trabalho.

## A ideia central
**Uma pessoa decide, sete sistemas executam.** O dono deixa de ser o gargalo: cada função da empresa vira um software que ele instala e controla. O que não se delega: escolher o que vender, para quem, e aprovar o que sai com o seu nome.

## As 7 funções e ferramentas
| # | Função | Ferramenta | Entrega | Licença / custo real |
|---|--------|-----------|---------|----------------------|
| 01 | Direção | **Paperclip** (`npx paperclipai@latest onboard --yes`, painel em localhost:3100) | Agente CEO divide a meta em tarefas para "cargos" (CTO, engenharia, design, marketing) | MIT · IA custa ~US$ 20–100/mês |
| 02 | Produto | **Craft Anything** (Rust 1.97+, `craft-anything-cli rebuild <url> "..."`) | Estuda um software e reconstrói versão própria, em ciclo construir → comparar → corrigir | MIT/Apache · alfa |
| 03 | Presença | **Open Lovable** (Firecrawl + modelo de IA + sandbox Vercel/E2B) | Página de vendas em React, editável por chat | MIT · Firecrawl 1.000 créditos grátis/mês |
| 04 | Vídeo | **HyperFrames** (HeyGen; plugin do Claude Code) | Vídeo escrito em HTML, renderizado em MP4 (Chrome + FFmpeg) | Apache 2.0 · narração Kokoro / trilha MusicGen locais grátis |
| 05 | Atendimento | **Chatwoot** (Docker, ≥4 GB RAM) | Caixa única: site, e-mail, WhatsApp, Instagram, Facebook, Telegram | MIT núcleo · agente IA "Captain" só pago (US$ 19/agente) |
| 06 | Vendas | **Odoo Community** (Docker, porta 8069, v20) | CRM em funil → cotação → pedido | LGPL v3 · NF-e/NFS-e só via Avalara paga |
| 07 | Cobrança | **Invoice Ninja** (Docker) | Faturas, recorrência, lembretes, portal de pagamento (Stripe/Square/Mollie) | Elastic 2.0 — **não** pode ser revendido como serviço hospedado; sem Pix |

Cadeia: produto → página → anúncio → chat → funil → fatura. **Nenhuma integração vem pronta**: quase todas as passagens são manuais ou por API construída por você.

## Regras de segurança (adotar sempre)
1. Confira o endereço do repositório antes de instalar (imitações com nome parecido).
2. **Reconstrua a ideia, nunca a marca** — nome, logo, textos e imagens de terceiros, não.
3. Chave de API fica no arquivo de configuração (`.env`), **nunca** em chat, repositório público ou print.
4. Teste local antes de qualquer servidor. Em produção: trocar senhas de exemplo, HTTPS, backups, LGPD.

## "Gratuito não é sem custo"
- Código aberto ≠ código disponível ≠ gratuito ≠ sem custo de operação.
- A maior despesa recorrente é a **IA**: defina teto mensal antes e acompanhe a primeira semana.
- No Brasil: **fatura não é nota fiscal**. NF-e/NFS-e pelos canais oficiais; falar com contador antes da 1ª venda.

## Ordem de implementação (com prova de que funcionou)
1. **Base** — Claude Code, Node, Docker, Git; produto + público + oferta em uma frase; teto de gasto de IA.
2. **Produto e página** — versão própria com identidade própria; página publicada em domínio seu.
3. **Anúncios e atendimento** — 3–5 variações de vídeo (mudar um elemento por vez, ex.: só o gancho); Chatwoot + teste ponta a ponta.
4. **Venda e cobrança** — funil no Odoo; Invoice Ninja com gateway em modo teste; emissão fiscal definida.
5. **Direção** — só então Paperclip, com orçamento por agente e horário fixo para revisar o painel.

Simplificação válida: o Odoo já fatura — comece com 6 peças e acrescente o Invoice Ninja depois.

## Três modelos de receita
- **A — Vídeos sob demanda:** pacote mensal fixo de anúncios (exige repertório de roteiro).
- **B — Implantar a estrutura para pequenos negócios:** taxa de implantação + mensalidade (ler licenças; contrato com cláusula LGPD).
- **C — Produto próprio:** um produto e uma página; o segundo só quando o primeiro tiver cliente.

**Primeiro cliente:** monte a estrutura para você mesmo, documente e publique o processo, mostre a quem já confia em você.

## Como aplicar no nosso trabalho
- Cada nova peça: problema → como funciona → recebe / entrega / **você decide** → instalação → cuidados.
- Prompts para o Claude Code: pedir para explicar cada passo antes de executar, e colar chaves direto no `.env`.
- Honestidade como diferencial: "ferramenta instalada não é cliente pagante"; nada de promessa de faturamento.
