PromptApi – GS2 FIAP

Este projeto foi desenvolvido como parte da atividade prática do GS2, seguindo a proposta de criar uma API organizada em etapas, evoluindo da modelagem inicial até a implementação completa do core e finalização com validações e melhorias gerais.

A aplicação é uma API REST simples para gerenciamento de Prompts, estruturada em camadas (Controller, Service e Repository) e utilizando princípios básicos de organização e separação de responsabilidades.

Etapa 1 – Modelagem do Domínio (branch: feat/domain-prompt):

Na primeira etapa foi criada a base do projeto. Foi definida a classe de domínio Prompt, junto com a interface do repositório responsável por representar as operações de acesso a dados. Também foi feita a organização inicial da solução, estruturando o projeto e preparando o ambiente para as próximas implementações.
Nesta etapa a API ainda não possuía endpoints nem lógica de negócio, apenas a modelagem do domínio e o setup inicial.

Etapa 2 – Implementação do Core (branch: feat/core-implementation):

A segunda etapa foi responsável por transformar a estrutura inicial em uma API funcional.
Foram criados o Controller, o Service e a implementação do Repository. Os endpoints CRUD foram adicionados (listar, buscar por id, criar, atualizar e remover), e a lógica principal ficou concentrada na camada de serviço.
Também foi configurada a injeção de dependência no Program.cs, permitindo que todas as camadas funcionassem de maneira integrada.
Nesta etapa a API passou a ser plenamente utilizável.

Etapa 3 – Validações e Melhorias (branch: feat/validations-readme):
Na etapa final foram incluídas validações simples na camada de serviço, principalmente garantindo que campos obrigatórios fossem informados.
Foi configurado também um tratamento global de exceções para evitar respostas inesperadas e padronizar erros internos.
O README foi finalizado descrevendo as etapas do desenvolvimento e o funcionamento geral do projeto.

Tecnologias utilizadas:
.NET 9
ASP.NET Web API
Dapper (estrutura preparada para uso com MySQL)
Injeção de dependência
C# 12

Como executar:
dotnet restore
dotnet build
dotnet run
A API executa normalmente mesmo sem banco local configurado.

Estrutura do projeto:
PromptApi/
 ├── Controllers/
 ├── Services/
 ├── Repository/
 ├── Models/
 ├── Program.cs
 ├── PromptApi.csproj
 └── README.md