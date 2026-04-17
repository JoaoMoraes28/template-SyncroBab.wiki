Objetivo da Sprint: Entregar o desenvolvimento da API completo, telas do front-end estático responsivo com as funcionalidades em funcionamento e a integração com a API completa.


## Cronograma de entregas -  Sprint 3
> Prazo  |  Atividade |  Descrição  |
>--------|------------|-------------|
> 19/05/2026 | Desenvolvimento da API | Finalização das rotas complexas e integração total com o banco. |
> 22/05/2026 | Base de Telas (Desktop) | Entrega final das interfaces de alta fidelidade com HTML e Tailwind. |
> 26/05/2026 | Mobile | Refinamento da experiência mobile nativa/web e testes de usabilidade. |
> 29/05/2026 | Integração com a API | Conectar as telas desenvolvidas em Tailwind com o Back-end, garantindo que a experiência seja fluida, especialmente em dispositivos móveis. |


***


## Detalhamento das Tarefas

### 1. Desenvolvimento da API
> [ ] Implementação de Consultas Complexas: Desenvolver rotas que envolvam múltiplos joins, agregações e filtros avançados (ex: relatórios ou buscas globais).

> [ ] Integração Total com o Banco: Garantir que todas as tabelas e relacionamentos definidos no Script SQL (01/05) estejam operacionais no código.

> [ ] Lógica de Negócio Final: Codificar as regras de validação mais rigorosas e o tratamento de erros (ex: mensagens personalizadas para o usuário).

> [ ] Otimização de Performance: Revisar o tempo de resposta das rotas e aplicar técnicas de cache ou indexação onde necessário.


### 2. Base das Telas
> [ ] Fidelidade Visual Tailwind: Aplicação rigorosa de estilos finais (sombras projetadas, gradientes suaves, bordas arredondadas e micro-interações).

> [ ] Funções das Telas Completas: Implementação de toda a lógica de interface — abertura de modais, alternância de abas (tabs), máscaras de campos (CPF, Data) e estados de carregamento.

> [ ] Navegação Integrada: Configuração de todos os links e botões de ação para garantir que o fluxo entre telas desktop esteja 100% contínuo.

> [ ] Feedback ao Usuário: Criação de alertas visuais (Toasts/Modais) para interações de sucesso ou erro, integrados à lógica do front-end.


### 3. Mobile
> [ ] Otimização de Touch UX: Garantir que todos os elementos clicáveis tenham o tamanho adequado (mínimo 44px) para evitar cliques acidentais.

> [ ] Menu Adaptativo: Finalização do menu "Hambúrguer" ou barra de navegação inferior (tab bar) com transições fluidas.

> [ ] Configuração de Teclados Móveis: Garantir que ao clicar em um campo de e-mail ou número, o smartphone abra o teclado correto automaticamente.

> [ ] Teste de Usabilidade Final: Realizar uma "jornada do usuário" completa em um dispositivo móvel real, validando desde o login até a tarefa final do sistema.


### 4. Mobile
[ ] Consumo de Endpoints: Implementar as chamadas assíncronas (fetch ou axios) para conectar os componentes de UI às rotas da API finalizadas em 19/05.

[ ] Sincronização de Estados: Garantir que as informações enviadas pelos formulários (POST/PUT) reflitam imediatamente na tela sem necessidade de recarregar a página (UX moderna).

[ ] Refinamento Mobile-First: Ajustar o comportamento de elementos dinâmicos (como modais e alertas) para que funcionem perfeitamente via toque, evitando sobreposições em telas pequenas.

[ ] Tratamento de Feedback e Erros: Exibir mensagens de carregamento (spinners) e notificações de erro/sucesso claras, orientando o usuário caso a conexão com a API falhe.