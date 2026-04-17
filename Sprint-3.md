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
- Mapeamento de Rotas: Criar a lista de endereços (endpoints) para as telas.
- Ações da API: Definir o que cada rota faz (criar, ler, editar, excluir) e as respostas de erro/sucesso.


### 2. Base das Telas
- Organização do HTML: Identificar campos de texto e botões com IDs para facilitar a programação.
- Botões e Menus: Fazer os botões de navegação, abas e janelas (modais) funcionarem.
- Entrada de Dados: Criar as funções que pegam o que o usuário digita nos formulários.
- Visual Interativo: Usar Tailwind para mudar a cor de botões ao passar o mouse ou clicar.

### 3. Responsividade (Mobile-First)
- Layout Adaptável: Ajustar tabelas e janelas para que fiquem fáceis de usar em telas pequenas.
- Ajuste de Toque: Melhorar os cliques para que o celular responda rápido, sem atrasos.
- Alertas Visíveis: Garantir que mensagens de aviso apareçam no lugar certo no computador e no celular.


### 4. Script do Banco
- Criação do Schema (DDL): Escrever os scripts CREATE TABLE para gerar a estrutura física no banco de dados.
- Implementação de Constraints: Configurar as chaves (FK) e regras para os dados não ficarem errados.
- Scripts de Inserts: Criar comandos INSERT com dados de teste para validar a exibição nas telas.
