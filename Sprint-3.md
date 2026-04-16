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
> [ ] Definição de Endpoints: Mapear as rotas necessárias para as telas criadas

> [ ] Especificação de Métodos: Determinar as operações (GET, POST, PUT, DELETE) e seus respectivos códigos de status HTTP. 


### 2. Base das Telas
> [ ] Configuração do Ambiente: Instalação do Tailwind.

> [ ] Layout Base (Shell): Criar containers principais. 

> [ ] Componentização Estática: Construir menus, cards e formulários.


### 3. Responsividade (Mobile-First)
> [ ] Refatoração para Mobile: Garantir que o layout base (classes sem prefixo) atenda telas de celulares. 

> [ ] Ajustes de Visibilidade: Ocultar elementos desnecessários em telas menores


### 4. Script do Banco
> [ ] Criação do Schema (DDL): Escrever os scripts CREATE TABLE para gerar a estrutura física no banco de dados.

> [ ] Implementação de Constraints: Configurar índices, chaves estrangeiras (FK) e regras de integridade.

> [ ] Scripts de Povoamento (DML/Seeds): Criar comandos INSERT com dados de teste para validar a exibição nas telas.
