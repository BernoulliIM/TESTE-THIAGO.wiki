# Documentação do Banco de Dados

Este documento descreve as tabelas contidas no banco de dados e o propósito de cada uma.
A documentação se destina a fornecer uma visão geral da estrutura do banco de dados e como os dados estão organizados.

## Estrutura:

Cada tabela tem denominado em seu final a origem do dado e se a base contem histórico ou e atualizada.

> * "_crm": Origem do Dynamics CRM.
> * "_rm": Origem do Totvs RM.
> * "_estatico": Base não contem histórico e pode ou não ser atualizada verificar olhando o script python.
> * "_operacoes": Dados destinados para o time de operações (Time da Celia).
> * "_'nomedetabela'": Bases intermediarias para relação de muitos para muitos.


## Tabelas

### 1. CatalogoDeDados
Esta tabela serve como um catálogo para descrever outras tabelas e campos dentro do banco de dados. Ela facilita a compreensão da estrutura do banco de dados, fornecendo metadados sobre as tabelas, seus campos e os tipos de dados usados.

### 2. concorrencia_crm
Armazena informações sobre concorrências dentro de um sistema CRM. Cada registro detalha uma concorrência, incluindo o nome, tipo de material envolvido, valor associado, tempo de contrato, e mais. Isso ajuda a gerenciar e analisar concorrências relevantes para a empresa.

### 3. Empresas (Descrição Exemplar)
Esta tabela hipotética armazena informações sobre escolas e instituições educacionais que estão cadastradas na base de dados. Cada escola representa uma potencial oportunidade de negócio ou parceria. A tabela inclui dados como o nome da escola, localização, contato e status de oportunidade.
