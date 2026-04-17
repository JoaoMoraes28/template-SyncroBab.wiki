Objetivo da Sprint: Entregar o desenvolvimento da API completo, telas do front-end estático responsivo com as funcionalidades em funcionamento e a integração com a API completa.


## Cronograma de entregas -  Sprint 5
> Prazo  |  Atividade |  Descrição  |
>--------|------------|-------------|
> 19/05/2026 | Desenvolvimento da API | Finalização das rotas complexas e integração total com o banco. |
> 22/05/2026 | Base de Telas (Desktop) | Entrega final das interfaces de alta fidelidade com HTML e Tailwind. |
> 26/05/2026 | Mobile | Refinamento da experiência mobile nativa/web e testes de usabilidade. |
> 29/05/2026 | Integração com a API | Conectar as telas desenvolvidas em Tailwind com o Back-end, garantindo que a experiência seja fluida, especialmente em dispositivos móveis. |


***


## Detalhamento das Tarefas

### 1. Desenvolvimento da API
- Buscas Avançadas: Criar rotas que cruzam dados de várias tabelas e usam filtros (ex: relatórios).
- Integração com Banco: Garantir que o código da API converse perfeitamente com todas as tabelas criadas.
- Regras de Negócio: Programar validações rígidas e mensagens de erro para o usuário.
- Melhoria de Velocidade: Revisar o código para que as respostas da API sejam rápidas.


### 2. Base das Telas
- Visual Final: Aplicar o acabamento com Tailwind (sombras, arredondados e cores finais).
- Telas Funcionais: Finalizar a lógica de abrir janelas (modais), trocar abas e máscaras de campos.
- Links e Cliques: Linkar todas as páginas para que o usuário navegue pelo sistema sem erros.
- Avisos na Tela: Criar balões de mensagem para confirmar sucessos ou mostrar erros.

### 3. Mobile
- Botões Próprios para Toque: Ajustar o tamanho de ícones e botões para serem fáceis de clicar com o dedo.
- Teclados Inteligentes: Configurar para que o celular abra o teclado de números ou e-mail automaticamente.
- Teste Real: Usar o sistema em um celular de verdade para garantir que tudo funciona bem.


### 4. Integração com a API
- Consumo de Endpoints: Implementar as chamadas assíncronas para conectar os componentes de UI às rotas da API finalizadas em 19/05.
- Sincronização de Estados: Garantir que as informações enviadas pelos formulários (POST/PUT) reflitam imediatamente na tela sem necessidade de recarregar a página.
- Refinamento Mobile-First: Ajustar o comportamento de elementos dinâmicos (como modais e alertas) para que funcionem perfeitamente via toque, evitando sobreposições em telas pequenas.
- Tratamento de Feedback e Erros: Exibir mensagens de carregamento e notificações de erro/sucesso claras, orientando o usuário caso a conexão com a API falhe.