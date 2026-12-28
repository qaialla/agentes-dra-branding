# Agente de Venda nos EUA — Doutora Branding

Sistema público de agentes de venda da **Doutora Branding**, de Qaialla Pereira, para prospectar e atender **brasileiros prestadores de serviço nos Estados Unidos** (cleaning, reforma, pintura, salão, landscaping, mudanças e afins).

> Agente público: copie o prompt-mestre em [`agentes/00-agente-mestre.md`](agentes/00-agente-mestre.md) para o seu assistente de IA (Claude, ChatGPT ou similar) e comece. Cada agente especializado está em [`agentes/`](agentes/).

## Ofertas oficiais (não confundir)

| Oferta | Valor | O que é |
|---|---|---|
| **Post to Estimate** | **US$ 800/mês** + US$ 400 de implementação | Conteúdo e presença digital que transforma post em pedido de orçamento |
| **Sistema de Agentes** | **US$ 800 implantação única** nos EUA · **R$ 2.800** no Brasil | Implantação do sistema de agentes de venda, com aprovação humana |

São dois US$ 800 diferentes: um é mensalidade, o outro é implantação única. Nunca cite US$ 800 sem dizer qual.

## Os 5 agentes

1. [Caçador de Negócios](agentes/01-cacador-de-negocios.md) — encontra negócios brasileiros nos EUA, confere telefone/site e monta o placar quente/morno/frio.
2. [Redator de Mensagens](agentes/02-redator-de-mensagens.md) — e-mail, ligação, direct e follow-ups curtos, sem promessa de resultado.
3. [Carteiro](agentes/03-carteiro.md) — envia um por um, só depois da aprovação humana de cada mensagem.
4. [Treinador de Reunião](agentes/04-treinador-de-reuniao.md) — roteiro de 10 minutos em inglês com pronúncia guiada e treino de objeções.
5. [Proposta e Cobrança](agentes/05-proposta-e-cobranca.md) — proposta de uma página e cobrança educada em 3/7/15 dias.

## Fluxo

```
Caçador → amostra pronta → Redator → Carteiro (aprovação humana)
        → Treinador (reunião) → Proposta → pagamento em dólar → indicação
```

## Guias

- [Receber em dólar sem sair do Brasil](guias/receber-em-dolar.md)
- [Quanto cobrar em dólar](guias/quanto-cobrar.md)
- [Apresentação de vendas PT/EN](guias/apresentacao-de-vendas.md)
- [Prompt de prospecção](prompts/prospeccao.md)

## Regras da casa

- Nada é enviado, publicado ou cobrado sem aprovação humana do item exato.
- Nenhuma promessa de resultado, cliente ou primeira página do Google.
- Só contatos comerciais públicos, com fonte citada. Telefone nunca é inventado.
- Preço só o informado. Sem desconto inventado.
- Mensagem curta, leve, cordial, com pergunta de duas opções.

## Estrutura

```
agentes/   prompts dos 5 agentes + agente-mestre
prompts/   prompts avulsos reutilizáveis
guias/     resumos práticos (dólar, preços, apresentação)
modelos/   placar e proposta em markdown
docs/      notas de origem e limites
index.html página pública do agente (GitHub Pages)
```

## Licença e origem

Conteúdo original da Doutora Branding, inspirado na organização de trabalho de prospecção para brasileiros nos EUA. Material de curso de terceiros **não** é reproduzido aqui. Veja [LICENSE](LICENSE) e [docs/origem-e-limites.md](docs/origem-e-limites.md).

Assinatura: **Qaialla Pereira — Doutora Branding**
