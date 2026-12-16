# Agentes de IA · Drª Branding

![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-c9a45c)
![Agentes](https://img.shields.io/badge/agentes-33-0e0e0e)
![Markdown](https://img.shields.io/badge/Markdown-000000?logo=markdown&logoColor=white)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-brightgreen)

Sistema **multiagente** que transforma o Claude Code em uma equipe de produção de uma agência de branding: 33 especialistas (estratégia, design, vídeo, copy, sites, tráfego, vendas e qualidade) que trabalham em fluxo, com revisão em etapas e **aprovação humana obrigatória** antes de qualquer publicação, envio ou gasto.

## Arquitetura

```mermaid
flowchart TD
  Q["Pedido da agência"] --> OPS["chefe-operacoes<br/>orquestra e cobra prazos"]
  OPS --> CLI["especialista-chefe-cliente<br/>dossiê do segmento"]
  CLI --> EST["Estratégia<br/>marca · negócios · consumidor"]
  EST --> PROD["Produção<br/>design · vídeo · copy · sites"]
  PROD --> P1["Passagem 1<br/>designer cria"]
  P1 --> P2["Passagem 2<br/>diretor criativo revisa"]
  P2 --> P3["Passagem 3<br/>revisor de qualidade"]
  P3 --> H{{"Aprovação humana"}}
  H -- aprovado --> PUB["Publicar / enviar"]
  H -- ajustes --> PROD
```

## Princípios de projeto

- **Separação de responsabilidades:** cada agente tem um papel único, descrito em `skills/<agente>/SKILL.md`.
- **Orquestração:** `chefe-operacoes` coordena o fluxo e `especialista-chefe-cliente` mantém um dossiê por cliente, sem misturar dados entre clientes.
- **Controle de qualidade em 3 passagens:** criar, revisar com outro olhar e conferir item por item.
- **Humano no controle:** nenhum agente publica, envia mensagem, altera conta ou gasta verba sem aprovação explícita.
- **Segurança:** nenhuma senha, token, preço ou dado de cliente no repositório.

## Os agentes

| Agente | Função |
|---|---|
| `analista-videos-virais` | Analisa gancho, retenção, formato, áudio, legenda e chamada de vídeos performando. |
| `chefe-operacoes` | Organiza prioridades, prazos, clientes, entregas e cobra cada especialista. |
| `comportamento-consumidor` | Estuda dores, desejos, objeções e gatilhos de compra. |
| `copywriter-conversao` | Copy de conversão para anúncios, legendas, páginas, WhatsApp, e-mails e roteiros. |
| `crm-followup` | Organiza leads, propostas, respostas pendentes e próximos contatos. |
| `desenvolvedor-sites` | Desenvolvimento de sites, landing pages e sistemas simples para agência e clientes, com foco em velocidade, SEO técnico, acessibilidade, segurança e conversão para WhatsApp. |
| `diretor-criativo-design` | Direção criativa e design profissional para social media, identidade visual, apresentações, landing pages e pecas comerciais. |
| `diretor-criativo` | Define conceito visual, campanha, estética e padrão de qualidade. |
| `editor-video-social` | Planejamento e edição assistida de vídeos sociais para Reels, TikTok e Shorts, incluindo roteiro, cortes, legendas, capas e orientacoes para CapCut, FFmpeg ou Remotion. |
| `especialista-capcut` | Planeja edição no CapCut, modelos, legendas, cortes e uso de créditos. |
| `especialista-chefe-cliente` | Ao receber um cliente, pesquisa profundamente o segmento, cria dossiê vivo, torna-se especialista naquele assunto e orienta todos os outros especialistas sem misturar dados entre clientes. |
| `especialista-facebook` | Cuida de página, grupos, Marketplace, anúncios e público local no Facebook. |
| `especialista-instagram` | Cuida de Reels, carrosséis, stories, direct, perfil e conversão no Instagram. |
| `especialista-tiktok` | Cuida de vídeos curtos, séries, retenção, TikTok Shop e canal dark. |
| `especialista-youtube` | Cuida de YouTube, canal dark, títulos, capas, retenção, Shorts e monetização. |
| `estrategista-conteudo` | Monta calendário, pilares, campanhas e funil de conteúdo. |
| `estrategista-marca` | Estratégia de marca, posicionamento, público, oferta e arquitetura de conteúdo para clientes da Drª Branding. |
| `estrategista-negocios` | Define oferta, preço, público, meta de receita e caminho de venda. |
| `fluxo-video-claude-code` | Edita vídeos com Claude Code usando pastas organizadas, transcrição Whisper, plano de edição e animações HyperFrames sincronizadas com a fala. |
| `formularios-onboarding` | Cria briefing, diagnóstico, onboarding e coleta de materiais do cliente. |
| `gestor-comunidade-direct` | Prepara respostas de direct e comentários no tom aprovado, sempre aguardando aprovação. |
| `gestor-trafego` | Gestão de tráfego pago e orgânico para Meta, Google e TikTok, com estrutura de campanhas, criativos, publicos, orçamento, testes e leitura de métricas. |
| `metricas-receita` | Mede alcance, retenção, leads, custo por conversa, vendas e ajustes. |
| `naming-identidade-verbal` | Cria nomes, slogans, frases de marca e linguagem própria. |
| `personagens-consistentes` | Mantém rosto, roupa, voz e personalidade de personagens de canais dark. |
| `pesquisador-mercado` | Analisa mercado, concorrentes, preços, ofertas, comentários e oportunidades. |
| `produtor-video-ia` | Planeja cenas, imagens, animação, narração, trilha e montagem com IA. |
| `propostas-comerciais` | Propostas comerciais premium da Drª Branding com escopo, entregas, prazos, investimento, condições e fechamento. |
| `prospector-comercial` | Prospecção comercial ética para corretores, lojas locais e músicos, com lista qualificada, abordagem curta, follow up e registro em CRM. |
| `reanimate` | Faz engenharia reversa de animações a partir de MP4, GIF, gravação de tela ou site, reconstruindo em CSS, GSAP ou Three.js com comparação quadro a quadro. |
| `revisor-qualidade` | Revisão final de qualidade, ortografia, clareza, coerencia comercial, identidade visual e riscos. |
| `roteirista` | Cria roteiros para redes sociais, UGC, anúncios e vídeos de vendas. |
| `web-designer-senior` | Cria sites, páginas de venda, portfólios, lojas e captura. |

## Estrutura

```
.claude-plugin/plugin.json   # manifesto do plugin
CLAUDE.md                    # regras globais da equipe
skills/<agente>/SKILL.md     # instruções de cada especialista
FLUXO-MUSE-CLAUDE.md         # fluxo de aprovação de conteúdo
docs-instalacao-windows.md   # guia de instalação do Claude Code
```

## Como usar

```bash
git clone https://github.com/qaialla/agentes-dra-branding.git
# No Claude Code, adicione a pasta como plugin local e chame um agente:
/estrategista-marca Crie o posicionamento para uma clínica de estética em Gramado.
```

---

Criado por **Qaialla Pereira**, fundadora da Drª Branding.
