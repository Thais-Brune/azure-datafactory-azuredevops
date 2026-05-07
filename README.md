# Azure Data Factory com Integração ao Azure DevOps

Descrição do Projeto

Este projeto demonstra como integrar o Azure Data Factory ao Azure DevOps para realizar versionamento, controle de mudanças e backup automático de pipelines e artefatos de dados.

A integração entre as plataformas permite maior governança, rastreabilidade e organização no desenvolvimento de soluções de engenharia de dados dentro do Microsoft Azure.

O projeto contempla desde a criação da organização no Azure DevOps até a conexão completa do Azure Data Factory com repositórios Git, utilizando branches e versionamento estruturado.

## Objetivos do Projeto
## Objetivo Geral

Implementar a integração entre Azure Data Factory e Azure DevOps para gerenciamento e versionamento de pipelines e recursos de dados.

## Objetivos Específicos

Criar organização no Azure DevOps;
Configurar projeto no DevOps;
Criar repositório Git;
Configurar branches de desenvolvimento;
Integrar Azure Data Factory ao repositório;
Versionar pipelines e datasets;
Realizar backup automático dos artefatos;
Aplicar boas práticas de governança e controle de alterações.
Tecnologias Utilizadas
Microsoft Azure
Azure Data Factory
Azure DevOps
Git
Azure Repos
CI/CD
JSON
Versionamento Git

## Etapas Desenvolvidas

1. Criação da Organização no Azure DevOps

Foi criada uma organização no Azure DevOps para gerenciamento do projeto.

Estrutura criada
Recurso	Finalidade
Organização	Administração do ambiente
Projeto	Gestão da solução
Repositório Git	Controle de versão

2. Criação do Projeto no Azure DevOps

Foi criado um projeto para armazenar os pipelines e artefatos do Azure Data Factory.

Configuração utilizada
Configuração	Valor
Nome do Projeto	adf-devops-project
Visibilidade	Private
Controle de Versão	Git

3. Configuração do Repositório Git

O repositório Git foi utilizado para armazenar:

Pipelines;
Datasets;
Linked Services;
Triggers;
Templates ARM.

4. Criação de Branches

Foram criadas branches para separação de ambientes.

Exemplo de branches
main
develop
feature/pipeline-ingestao
feature/backup-dados

5. Criação do Azure Data Factory

O Azure Data Factory foi criado no portal Azure para desenvolvimento dos pipelines de dados.

Configurações
Configuração	Valor
Região	Brazil South
Resource Group	RG-DIO-ADF
Versão	V2

6. Integração do Data Factory com Azure DevOps

A integração foi realizada através da opção:

Manage > Git Configuration
Configurações realizadas
Configuração	Valor
Tipo de Repositório	Azure DevOps Git
Organização	dio-lab
Projeto	adf-devops-project
Repositório	adf-repo
Branch Principal	main
Branch Colaboração	develop

7. Versionamento dos Artefatos

Após integração, todos os artefatos passaram a ser armazenados automaticamente no repositório Git.

Artefatos versionados
Pipelines;
Datasets;
Linked Services;
Dataflows;
Triggers;
ARM Templates.

8. Backup Automático

A integração com Git permite manter histórico completo das alterações realizadas.

Benefícios
Controle de mudanças;
Recuperação de versões anteriores;
Backup automático;
Colaboração entre equipes;
Auditoria de alterações.

9. Publicação e Deploy

Após validação dos pipelines, as alterações podem ser publicadas no ambiente Azure.

Processo
Develop → Pull Request → Merge → Publish
Boas Práticas Aplicadas
Uso de branches separadas;
Padronização de nomenclatura;
Separação entre desenvolvimento e produção;
Controle de permissões;
Backup contínuo;
Organização dos artefatos por pastas;
Comentários nos commits.
Estrutura dos Artefatos
Pipelines

Responsáveis pela orquestração dos fluxos de dados.

Datasets

Representam estruturas de origem e destino dos dados.

Linked Services

Realizam conexão com bancos e serviços externos.

Monitoramento e Governança

A integração permite:

Auditoria de alterações;
Histórico de versões;
Controle de publicação;
Maior rastreabilidade;
Governança de dados.
Aprendizados Obtidos

Durante o desenvolvimento deste projeto foi possível aprender:

Configuração do Azure DevOps;
Integração Git com Azure Data Factory;
Versionamento de pipelines;
Gerenciamento de branches;
Controle de mudanças;
Organização de ambientes de dados;
Preparação para CI/CD.
Capturas de Tela

Conclusão

O projeto demonstrou como integrar o Azure Data Factory ao Azure DevOps para implementar versionamento, controle de alterações e backup automático de pipelines e artefatos de dados.

A utilização do Git trouxe maior organização, governança e rastreabilidade ao ambiente, além de preparar a estrutura para futuras automações de CI/CD.

