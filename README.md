# 🧭 SDLC Engineering Playbook

Repositório vivo de **Engenharia de Software** criado para padronizar e aplicar um ritual prático de desenvolvimento — da concepção do problema e arquitetura à qualidade, deploy, observabilidade, evolução e manutenção em produção.

## 🎯 Objetivo
Transformar boas práticas de engenharia em um processo repetível e auditável, registrando como cada decisão técnica, arquitetural e de qualidade é aplicada na prática ao longo da evolução dos meus projetos.

## 📂 Estrutura do Repositório
- **`/ritual`**: Checklist mestre do Ciclo de Vida de Desenvolvimento de Software (11 etapas) e comparativos técnicos de arquitetura.
- **`/templates`**: Modelos reutilizáveis para planejamento de features, critérios de aceite, contratos de interface e análise de evolução.
- **`/projetos`**: Dossiês individuais documentando o problema resolvido, arquitetura adotada, trade-offs, qualidade, evolução e lições aprendidas de cada sistema.

## 🚀 Projetos em Evolução no Playbook
1. **[SweetFlow (SaaS Confeitaria)](./projetos/saas-confeitaria/README.md)** — Plataforma SaaS multi-tenant para gestão de confeitarias (`saas-conf-backend` em Node.js/Fastify/MySQL + `saas-conf-frontend` em React/Vite/TypeScript), com assinatura de planos, aceite eletrônico de contrato, múltiplos gateways de pagamento e recibo em PDF.
2. **[Sweet FlowJ Automação](./projetos/sweet-flowj-automacao/README.md)** — Camada de orquestração de produção, robótica e gêmeo digital com módulo Chefe de Confeitaria, controle de esteiras, braços robóticos (`BR-01` a `BR-04`) e planta 3D em três escalas (`45 m²`, `96 m²` e `216 m²`).

## 🔄 O Ciclo Completo (11 Etapas)
1. **Planejamento e Requisitos** (O "Porquê")
2. **Design e Arquitetura** (O "Como")
3. **Desenvolvimento** (O "Fazer")
4. **Testes e Qualidade** (O "Garantir")
5. **Deploy e Monitoramento** (O "Entregar")
6. **Resposta a Incidentes e Correção Contínua** (O "Sustentar")
7. **Análise de Uso e Feedback Real** (O "Aprender")
8. **Manutenção, Evolução e Refatoração** (O "Evoluir")
9. **Segurança e Conformidade** (O "Proteger")
10. **Documentação Viva e Handover** (O "Compartilhar")
11. **Desativação / Sunset** (O "Encerrar")

# 🤖 Sweet FlowJ Automação — Dossiê de Engenharia de Software

## 📌 Visão Geral
O **Sweet FlowJ Automação** é o módulo de automação, supervisão industrial e gêmeo digital voltado à execução física na cozinha de confeitaria — conectando pedidos e receitas ao controle de estoque via sensores (`KG`, `LT`, `ML`), esteiras transportadoras, braços robóticos especializados e visualização 3D da planta fabril.

## 🗺️ Navegação do Dossiê
- [Etapa 1 — Planejamento e Requisitos](./01-planejamento-e-requisitos.md)
- [Etapa 2 — Design e Arquitetura](./02-design-e-arquitetura.md)
- [Etapas 3 e 4 — Evolução Técnica e Lições Aprendidas](./03-evolucao-e-licoes.md)

## 🧩 Módulos e Capacidades Principais
- **Chefe de Confeitaria:** Recebimento de comandas, cruzamento com leitura real de estoque/validade dos sensores, roteiro técnico (*Mise en Place*, massas, recheios, coberturas e temperaturas de forno/batedeira), despacho para a linha e base de conhecimento/consulta com IA no servidor.
- **Controle de Esteiras:** Controle global (Ligar Linha Completa e Parada de Emergência) e individual para 4 tramos (*Mise en Place* & Formas, Dosagem -> Forno, Túnel de Resfriamento, Acabamento & Embalagem), com PWM (`0–100%` e `m/min`), sentido, comportas desviadoras, corrente (`A`), temperatura (`°C`) e intertravamento por sensores ópticos IR.
- **Braços Robóticos (`BR-01` a `BR-04`):** Controle cinemático e rotinas para batedeira (`BR-01`), carregamento de forno com pá PTFE (`BR-02`), retirada de forno e rack seguro com pinça refratária (`BR-03`) e recheios/coberturas/cadeia de frio em geladeira (`3.5°C`) e freezer (`-19°C`) (`BR-04`), com juntas manuais, `Home` e `E-STOP`.
- **Planta 3D Cozinha:** Layouts padronizados em três escalas (**Pequena · 45 m²**, **Média · 96 m²** e **Grande · 216 m²**), integrando estoque com sensores, balcões inox, pias duplas, equipamentos de cocção/robótica e frio com inspeção de telemetria em tempo real.
