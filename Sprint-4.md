Objetivo da Sprint: Entregar o roteiro de testes completo, parte das telas do front-end estático responsivo para as principais funcionalidades e parte do desenvolvimento da API.


## Cronograma de entregas -  Sprint 3
> Prazo  |  Atividade |  Descrição  |
>--------|------------|-------------|
> 05/05/2026 | Roteiro de Testes | Planejamento e escrita dos casos de teste para API e interface. |
> 08/05/2026 | Base de Telas (Desktop) | Implementação do HTML/CSS das telas principais com foco no layout estático. |
> 12/05/2026 | Responsividade | Adaptação do layout para dispositivos móveis e tablets). |
> 15/05/2026 | Desenvolvimento da API | Construção do código back-end, integração com banco e lógica de negócio. |


***


## Detalhamento das Tarefas

### 1. Roteiro de Testes
> [ ] Casos de Teste da API: Definir cenários de sucesso (200 OK) e erro (400, 401, 404) para cada rota documentada no Swagger.

> [ ] Testes de Integração: Planejar a validação da comunicação entre o Banco de Dados e as respostas da API.

> [ ] Plano de Testes de UI (Telas): Criar checklist de funcionalidade das telas (ex: "Ao clicar no botão X, o formulário deve validar o campo Y").

> [ ] Cenários de Borda (Edge Cases): Definir testes para entradas inválidas, como campos vazios ou formatos de dados incorretos.


### 2. Base das Telas
> [ ] Configuração do Ambiente: Instalação do Tailwind.

> [ ] Layout Base (Shell): Criar containers principais. 

> [ ] Componentização Estática: Construir menus, cards e formulários.


### 3. Responsividade (Mobile-First)
> [ ] Refatoração para Mobile: Garantir que o layout base (classes sem prefixo) atenda telas de celulares. 

> [ ] Ajustes de Visibilidade: Ocultar elementos desnecessários em telas menores


### 4. Desenvolvimento da API
> [ ] Criação das Rotas (Routing): Implementar os endpoints seguindo exatamente o que foi definido no Swagger.

> [ ] Camada de Controller e Lógica: Desenvolver a lógica de processamento dos dados e regras de negócio.

> [ ] Conexão com Banco de Dados (ORM/Query Builder): Implementar a persistência de dados utilizando o Script de Banco criado anteriormente.
