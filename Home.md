# Documentação do Banco de Dados

Este documento descreve as tabelas contidas no banco de dados e o propósito de cada uma.
A documentação se destina a fornecer uma visão geral da estrutura do banco de dados e como os dados estão organizados.

## Estrutura:

Cada tabela tem denominado em seu final a origem do dado e se a base contem histórico ou e atualizada.

> "_crm": Origem do Dynamics CRM.  
> "_rm": Origem do Totvs RM.  
> "_estatico": Base não contem histórico e pode ou não ser atualizada verificar olhando o script python.  
> "_operacoes": Dados destinados para o time de operações (Time da Celia).  
> "_nomedetabela": Bases intermediarias para relação de muitos para muitos.  


## Tabelas
### 1. Control de log CRM (auditoria_crm):
 Tabela para controle de Log e atuações dentro do CRM.

### 2. Bases Alunos BH (Base_Alunos_BH_estatico):
 Base para controle calculo de alunos em BH para futuras pesquisas de mercado dentro de região.
 Atualizada Manualmente.

### 3. CatalogoDeDados (catalogodedados):
Esta tabela serve como um catálogo para descrever outras tabelas e campos dentro do banco de dados. Ela facilita a compreensão da estrutura do banco de dados, fornecendo metadados sobre as tabelas, seus campos e os tipos de dados usados.

> [Link para tabela em excel](https://bernoulli-my.sharepoint.com/:x:/g/personal/thiago_marasco_bernoulli_com_br/EQXBLPhyMLhOgPfjquOgxekBPPGdkkSIQRsP1s3ENlYR2g?e=4Zw1ry)

### 4. CepsSsa_estatico, CepsSPBq_estatico,Cep60kmBh_estatico:
Feita com intuito de obter os CEPS de escolas em região emergentes para novas escolas em potencial para negociações bernoulli

 Atualizada Manualmente.

### 5. Churn (churn_estatico):
Tabela com dados provenientes do CRM e RM para indentificar escolas em churn ou processo de churn.

Atualizada mas sem historico.

### 6. coluna_nome_chave_crm:
Coluna para controle interno de indentificacao de dados via api do CRM desconsiderar a tabela

### 7. Concorrência (Concorencia_crm):
Armazena informações sobre concorrências dentro de um sistema CRM. Cada registro detalha uma concorrência, incluindo o nome, tipo de material envolvido, valor associado, tempo de contrato, e mais. Isso ajuda a gerenciar e analisar concorrências relevantes para a empresa.

### 8. Contratos (contrato_crm):
Contratos que já foram cadastrados dentro do CRM

### 9. Empresas (empresa_crm):
Esta tabela hipotética armazena informações sobre escolas e instituições educacionais que estão cadastradas na base de dados. Cada escola representa uma potencial oportunidade de negócio ou parceria. A tabela inclui dados como o nome da escola, localização, contato e status de oportunidade.

### 10. EscolaPrivada (EscolaPrivada_estatica):
Base para EscolaPricava dentro do escopo bernoulli

### 11. (funcionarios_crm):
Funcionarios cadastrados dentro do sistema CRM

### 12. Clientes (gustavo_clientes_estatico):


