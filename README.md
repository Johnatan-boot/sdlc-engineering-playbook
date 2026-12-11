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
