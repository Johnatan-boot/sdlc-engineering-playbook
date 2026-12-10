1. porque é importante passar por esta etapa??? Planejamento e Requisitos (O "Porquê")
[ ] Definir o Problema: Qual dor do usuário estamos resolvendo?

========================================================================
1-Pular Planejamento e Requisitos faz você construir rápido a coisa errada.

2- Definir o problema antes de codar evita retrabalho.

3- alinha expectativas e dá critério objetivo para saber quando a tarefa acabou.

4- Evita desperdício de código: Codar sem clareza gera funcionalidades que ninguém usa ou que resolvem o sintoma, não a causa.

5-Alinha o time e o negócio: Produto, backend, QA e frontend passam a falar a mesma língua sobre o que será entregue.

6-Define o fim da tarefa: Sem critérios de aceite claros, o escopo cresce sem fim (o famoso scope creep)

========================================================================
A- Por que essa etapa é crítica no ritual

1-Evita desperdício de código: Codar sem clareza gera funcionalidades que ninguém usa ou que resolvem o sintoma, não a causa.

2-Alinha o time e o negócio: Produto, backend, QA e frontend passam a falar a mesma língua sobre o que será entregue.

3-Define o fim da tarefa: Sem critérios de aceite claros, o escopo cresce sem fim (o famoso scope creep).

4-Reduz risco técnico cedo: Checar APIs, permissões e dados antes evita travar no meio do desenvolvimento.

=======================================================================

B-Como executar este item na prática

1-Quando marcar [ ] Definir o Problema: Qual dor do usuário estamos resolvendo?, responda em 3 linhas diretas:

2-Quem sente a dor: Qual perfil de usuário ou operação é afetado?

3-Qual é o gargalo hoje: O que falha, demora ou exige esforço manual?

4-Como sabemos que melhorou: Qual comportamento ou métrica muda após a entrega?

5-Exemplo prático: Em vez de "Criar tela de filtro de pedidos", o problema real é: "A equipe de atendimento gasta minutos procurando pedidos atrasados por falta de filtro por status e data, atrasando respostas ao cliente."

=====================================================================
porque devo executar esta tarefa???? [ ] Critérios de Aceite: O que define que essa tarefa está pronta? (Definition of Done).


1- Executar Critérios de Aceite define o "contrato de entrega" da tarefa: elimina subjetividade entre você, o time de QA e quem pediu a demanda, impedindo que a funcionalidade fique eternamente em ajustes.


Por que essa etapa é indispensável

2- Blindagem contra Scope Creep: Evita que no meio do desenvolvimento surjam pedidos extras ("já que você está mexendo aí, coloca um botão de exportar PDF") sem renegotiar prazo.

3-Guia direto para testes e QA: Cada critério vira um caso de teste objetivo (passou ou falhou), reduzindo bugs em produção e idas e vindas na homologação.

4-Clareza para o Code Review: Quem revisa seu PR sabe exatamente o que o código precisa cumprir, focando na qualidade técnica em vez de questionar regra de negócio.

5-Fim claro da tarefa: Você sabe com precisão o momento em que o desenvolvimento acabou e pode abrir o Pull Request sem dúvida se "falta mais alguma coisa".

======================================================================
Como escrever bons critérios na prática
Use o formato Dado / Quando / Então (Gherkin) cobrindo sempre o caminho feliz e os cenários de erro:

Caminho Feliz: Dado que o usuário preencheu os campos válidos, quando clicar em salvar, então o registro é criado e uma mensagem de sucesso aparece.

Cenário de Erro / Validação: Dado que o e-mail é inválido, quando tentar enviar o formulário, então o botão permanece desabilitado e exibe o alerta abaixo do campo.

Estados de Interface: Exibir skeleton/spinner durante o carregamento e mensagem amigável caso a lista retorne vazia.


======================================================================