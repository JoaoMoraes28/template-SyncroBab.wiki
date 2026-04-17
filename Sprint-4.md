Objetivo da Sprint: Entregar o roteiro de testes completo, parte das telas do front-end estático responsivo para as principais funcionalidades e parte do desenvolvimento da API.


## Cronograma de entregas -  Sprint 4
> Prazo  |  Atividade |  Descrição  |
>--------|------------|-------------|
> 05/05/2026 | Roteiro de Testes | Planejamento e escrita dos casos de teste para API e interface. |
> 08/05/2026 | Base de Telas (Desktop) | Implementação do HTML/CSS e início das funções das telas principais. |
> 12/05/2026 | Responsividade | Adaptação do layout para dispositivos móveis e tablets). |
> 15/05/2026 | Desenvolvimento da API | Adaptação do layout e lógica de navegação para dispositivos móveis. |


***


## Detalhamento das Tarefas

### 1. Roteiro de Testes
- Casos de Teste da API: Definir cenários de sucesso (200 OK) e erro (400, 401, 404) para cada rota documentada no Swagger.
- Testes de Integração: Planejar a validação da comunicação entre o Banco de Dados e as respostas da API.
- Plano de Testes das Telas: Criar checklist de funcionalidade das telas (ex: "Ao clicar no botão X, o formulário deve validar o campo Y").
- Testes: Definir testes para entradas inválidas, como campos vazios ou formatos de dados incorretos.


### 2. Base das Telas
- Funções de Interação: Fazer modais abrirem, abas trocarem e criar máscaras (CPF/Fone).
- Coleta de Dados: Criar scripts que salvam o que foi digitado para enviar à API depois.
- Avisos Visuais: Criar o visual de "carregando" e os alertas de sucesso ou erro..


### 3. Responsividade (Mobile-First)
- Adaptação de Listas: Transformar tabelas largas em cartões (cards) fáceis de ler no celular.
- Ajuste de Toque: Garantir que todos os cliques funcionem rápido em telas touch.


### 4. Desenvolvimento da API
- Criação de Rotas: Programar os endereços da API conforme o Swagger.
- Conexão com Banco: Ligar a API ao Banco de Dados para salvar e buscar informações.