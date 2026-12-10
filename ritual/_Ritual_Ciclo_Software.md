1. Planejamento e Requisitos (O "Porquê")
[ ] Definir o Problema: Qual dor do usuário estamos resolvendo?

[ ] Critérios de Aceite: O que define que essa tarefa está pronta? (Definition of Done).

[ ] Análise de Viabilidade: Temos as APIs e os dados necessários?

2. Design e Arquitetura (O "Como")
[ ] Desenho de Componentes: Esboçar a hierarquia de componentes (quem é pai, quem é filho).

[ ] Contrato de Interface: Definir o formato do JSON que será trocado com o backend.

[ ] Escolha de Estado: O estado será local, global (Redux/Zustand/Signals) ou via URL?

3. Desenvolvimento (O "Fazer")
[ ] Setup do Ambiente: Branch criada seguindo o padrão (ex: feature/nome-da-task).

[ ] Desenvolvimento UI: Construir a interface seguindo o design/protótipo.

[ ] Integração: Conectar com serviços externos ou mocks.

[ ] Auto-Review: Rodar o Linter e verificar se há "code smells" antes de abrir o PR.

4. Testes e Qualidade (O "Garantir")
[ ] Testes Unitários: Cobrir a lógica crítica de negócio.

[ ] Testes de Integração: O fluxo principal da funcionalidade funciona de ponta a ponta?

[ ] Acessibilidade: A navegação via teclado e leitores de tela está funcional?

5. Deploy e Monitoramento (O "Entregar")
[ ] Build de Produção: Gerar os artefatos otimizados.

[ ] Code Review: Aprovação por outro par (ou via IA de revisão).

[ ] Observabilidade: Verificar logs após o deploy para garantir que não surgiram erros 500 ou 404.

⚖️ React vs. Angular: O Embate
Embora ambos sirvam para criar Single Page Applications (SPAs) modernas, a filosofia de trabalho muda drasticamente.

🤝 Similaridades
Baseados em Componentes: Ambos dividem a UI em peças reutilizáveis.

Ecossistema Poderoso: Possuem CLIs (Command Line Interfaces) robustas para automação.

Virtual/Incremental DOM: Ambos buscam otimizar a renderização para performance.

TypeScript: Embora o React aceite JS puro, o uso de TS é o padrão profissional em ambos.



6. Resposta a Incidentes e Correção Contínua (O "Sustentar")
Triagem de Erros: Investigar alertas de logs, picos de latência ou falhas 4xx/5xx assim que aparecem.

Hotfix ou Rollback: Reverter o deploy rapidamente se o impacto for grave, ou abrir uma branch de correção (hotfix/...) com teste cobrindo a causa raiz.

Post-mortem: Registrar o que falhou e qual ajuste de processo ou teste evita que o mesmo erro volte a acontecer.




7. Análise de Uso e Feedback Real (O "Aprender")
Métricas de Produto e Performance: Observar tempo de carregamento real (Core Web Vitals), taxas de conversão ou conclusão do fluxo entregue.

Feedback de Usuários e Suporte: Coletar atritos reais da operação e comparar com a dor inicial definida na Etapa 1.

Validação de Hipótese: Confirmar se a entrega realmente resolveu o problema ou se exige ajuste fino.

8. Manutenção, Evolução e Refatoração (O "Evoluir")
Débito Técnico e Atualizações: Atualizar dependências, corrigir gargalos encontrados no uso real e refatorar trechos complexos com segurança.

Novas Iterações: Transformar aprendizados de produção em novas tarefas que voltam ao início do ciclo (1. Planejamento e Requisitos).


9. Segurança e Conformidade (O "Proteger" — DevSecOps)
Auditoria de Dependências: Verificar vulnerabilidades em pacotes (npm audit, Dependabot, Snyk) antes e depois do deploy.

Proteção de Dados e Acesso: Validar exposição de chaves/tokens, regras de autenticação/autorização, sanitização de entradas e conformidade com LGPD.

Revisão de Permissões: Garantir princípio do menor privilégio em APIs, bancos de dados e variáveis de ambiente.

10. Documentação Viva e Handover (O "Compartilhar")
Documentação Técnica: Atualizar README.md, contratos de API (Swagger/OpenAPI), decisões arquiteturais (ADRs) e variáveis de ambiente necessárias.

Guia Operacional (Runbook): Registrar como rodar, debugar, fazer rollback e resolver falhas comuns daquela entrega.

Alinhamento com Time/Suporte: Comunicar o que mudou para QA, suporte e demais desenvolvedores.

11. Desativação / Sunset (O "Encerrar")
Depreciação Controlada: Avisar usuários e sistemas consumidores antes de desligar rotas, telas ou versões antigas.

Remoção de Código Morto: Limpar feature flags antigas, componentes obsoletos e endpoints sem uso para evitar débito técnico acumulado.

Arquivamento de Dados: Migrar ou arquivar registros históricos conforme regras de retenção antes de desligar serviços.

Como tudo se conecta
Na literatura tradicional de Engenharia de Software (SDLC), você vê entre 5 e 7 fases macro (Planejamento, Análise, Design, Implementação, Testes, Deploy e Manutenção). Quando quebramos isso em ritual prático de engenharia, chegamos nessas 11 etapas, que cobrem desde a ideia inicial até a aposentadoria do código.




⚔️ Diferenças Principais
Característica	React	Angular
Natureza	Biblioteca (Library)	Framework "Full-blown"
Curva de Aprendizado	Moderada (foca em JS/JSX)	Alta (exige RxJS, Injeção de Dependência)
Data Binding	Unidirecional (One-way)	Bidirecional (Two-way)
Gerenciamento de Estado	Externo (Zustand, Redux, Context)	Integrado (Services, Signals, RxJS)
Arquitetura	Flexível (você decide a estrutura)	Opinativa (segue o padrão do Google)
Roteamento	Via bibliotecas (React Router)	Nativo e integrado
Qual escolher?
React brilha quando você precisa de agilidade, flexibilidade e quer escolher cada peça do seu ecossistema. É ideal para microfrontends devido à sua leveza e facilidade de integração via Module Federation.

Angular é imbatível em projetos corporativos massivos, onde a padronização é vital. Ele já vem com "baterias inclusas" (HTTP Client, Router, Forms, Validações), o que evita discussões sobre quais bibliotecas usar.

Qual desses dois frameworks você sente que melhor se adapta à complexidade do seu projeto atual?