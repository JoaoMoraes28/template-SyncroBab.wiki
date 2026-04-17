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
- Plano de Testes de UI (Telas): Criar checklist de funcionalidade das telas (ex: "Ao clicar no botão X, o formulário deve validar o campo Y").
- Cenários de Borda (Edge Cases): Definir testes para entradas inválidas, como campos vazios ou formatos de dados incorretos.


### 2. Base das Telas
- Início das Funções de Tela: Implementar a lógica de abertura de modais, troca de abas e máscaras de inputs (CPF, Telefone).
- Captura de Dados: Criar os scripts de captura de formulário para preparar o envio dos dados (JSON) para a API futuramente.
- Estados de Interface: Definir o visual para estados de "carregando" (Spinners/Skeletons) e mensagens de sucesso/erro.


### 3. Responsividade (Mobile-First)
- 


### 4. Desenvolvimento da API
- Navegação Adaptativa: Implementar o funcionamento lógico do menu hambúrguer e barras de ação inferiores (tab bar).
- Ajuste de Tabelas e Listas: Converter tabelas desktop em listas de cards responsivos para manter a usabilidade em telas pequenas.
- Homologação Touch: Garantir que todos os botões e funções iniciadas no desktop funcionem via toque sem atrasos (delay).