2. Design e Arquitetura (O "Como")
[ ] Desenho de Componentes: Esboçar a hierarquia de componentes (quem é pai, quem é filho).

[ ] Contrato de Interface: Definir o formato do JSON que será trocado com o backend.

[ ] Escolha de Estado: O estado será local, global (Redux/Zustand/Signals) ou via URL?



Executar Design e Arquitetura antes de codar transforma requisitos em um plano técnico claro. Você evita acoplamento excessivo, refatorações pesadas no meio da tarefa e decisões de estado tomadas no improviso.

Por que executar cada item da etapa 2
Desenho de Componentes: Evita componentes gigantes que fazem tudo (buscam dados, formatam texto, controlam modal e renderizam tabela). Separar responsabilidade facilita reuso, leitura e testes.

Contrato de Interface: Alinha o formato exato de entrada e saída entre frontend e backend (nomes de campos, tipos, nulos, paginação e erros). Reduz bugs silenciosos de tipagem e retrabalho quando a API muda.

Escolha de Estado: Impede misturar estado de tela, estado compartilhado e estado de navegação no mesmo lugar. Cada tipo de estado tem um lugar natural para viver, evitando re-renderizações desnecessárias e bugs de sincronia.

Como executar na prática
Desenho de Componentes: Liste os blocos visuais e defina quem gerencia dados e quem apenas recebe props/entradas e dispara eventos.

Exemplo: PedidosPage (busca dados e coordena filtros) -> PedidosFiltroBar + PedidosTabela -> PedidoLinhaAcao.

Contrato de Interface: Escreva os tipos/interfaces de request, response e estados de erro antes de implementar a chamada HTTP.

Exemplo: Defina { items: Pedido[], total: number, page: number } e trate null/ausência de campos opcionais explicitamente.

Escolha de Estado: Aplique a regra de menor escopo possível:

Local: Abrir/fechar dropdown, foco de input ou estado temporário de um componente.

Via URL: Filtros, paginação, busca e ordenação que devem sobreviver a reload ou compartilhamento de link.

Global (Redux, Zustand, Signals, etc.): Dados realmente compartilhados entre várias telas/fluxos (ex.: sessão do usuário ou estado complexo cross-feature).



Como executar na prática
Desenho de Componentes: Liste os blocos visuais e defina quem gerencia dados e quem apenas recebe props/entradas e dispara eventos.

Exemplo: PedidosPage (busca dados e coordena filtros) -> PedidosFiltroBar + PedidosTabela -> PedidoLinhaAcao.

Contrato de Interface: Escreva os tipos/interfaces de request, response e estados de erro antes de implementar a chamada HTTP.

Exemplo: Defina { items: Pedido[], total: number, page: number } e trate null/ausência de campos opcionais explicitamente.

Escolha de Estado: Aplique a regra de menor escopo possível:

Local: Abrir/fechar dropdown, foco de input ou estado temporário de um componente.

Via URL: Filtros, paginação, busca e ordenação que devem sobreviver a reload ou compartilhamento de link.

Global (Redux, Zustand, Signals, etc.): Dados realmente compartilhados entre várias telas/fluxos (ex.: sessão do usuário ou estado complexo cross-feature).

