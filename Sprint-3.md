Objetivo da Sprint: Entregar os scripts do banco de dados completo, parte das telas do front-end estático responsivo para as principais funcionalidades e documentação do swagger completa.


## Cronograma de entregas -  Sprint 3
> Prazo  |  Atividade |  Descrição  |
>--------|------------|-------------|
> 21/04/2026 | Documentação do Swagger | Definição dos contratos da API, rotas, métodos e formatos de JSON. |
> 24/04/2026 | Base de Telas (Desktop) | Implementação do HTML/CSS das telas principais com foco no layout estático. |
> 28/04/2026 | Responsividade | Adaptação do layout para dispositivos móveis e tablets). |
> 01/05/2026 | Script do Banco | Implementação física do banco em SQL. |


***


## Detalhamento das Tarefas

### 1. Documentação do Swagger
- Definição de Endpoints: Mapear as rotas necessárias para as telas criadas
- Especificação de Métodos: Determinar as operações (GET, POST, PUT, DELETE) e seus respectivos códigos de status HTTP. 


### 2. Base das Telas
- Estrutura de Componentes Funcionais: Organizar o HTML de forma semântica, já identificando os campos que receberão dados (ex: usar IDs ou referências claras em inputs e botões).
- Lógica de Navegação Inicial: Implementar o funcionamento básico de botões de navegação, troca de abas (tabs) e abertura/fechamento de modais de formulário.
- Captura de Dados (Forms): Iniciar as funções que "escutam" o que o usuário digita nos inputs, preparando os objetos que serão enviados para a API (JSON).
- Estados Visuais de Interação: Configurar as classes do Tailwind para estados de hover, focus e disabled nos botões, dando feedback visual de que a tela já "reage" ao usuário.


### 3. Responsividade (Mobile-First)
- Funções de Menu Mobile: Implementar a lógica de abertura e fechamento do menu lateral (drawer) ou menu hambúrguer, garantindo que o clique funcione em telas touch.
- Ajuste de Comportamento Dinâmico: Garantir que modais e tabelas se adaptem funcionalmente (ex: uma tabela que vira uma lista de cards no mobile, mas mantém as mesmas funções de editar/excluir).
- Otimização de Eventos de Toque: Iniciar a substituição ou ajuste de eventos de click para garantir que não haja atraso (delay) em dispositivos móveis.
- Validação Visual Responsiva: Verificar se as mensagens de erro e alertas (toasts) aparecem em locais visíveis tanto no monitor quanto na tela do celular, sem cobrir campos importantes.


### 4. Script do Banco
- Criação do Schema (DDL): Escrever os scripts CREATE TABLE para gerar a estrutura física no banco de dados.
- Implementação de Constraints: Configurar índices, chaves estrangeiras (FK) e regras de integridade.
- Scripts de Povoamento (DML/Seeds): Criar comandos INSERT com dados de teste para validar a exibição nas telas.
