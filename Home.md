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

### 4. CepsSsa_estatico, CepsSPBq_estatico, Cep60kmBh_estatico:
Feita com intuito de obter os CEPS de escolas em região emergentes para novas escolas em potencial para negociações Bernoulli

 Atualizada Manualmente.

### 5. Churn (churn_estatico):
Tabela com dados provenientes do CRM e RM para identificar escolas em churn ou processo de churn.

Atualizada mas sem historico.

### 6. coluna_nome_chave_crm:
Coluna para controle interno de identificação de dados via API do CRM desconsiderar a tabela

### 7. Concorrência (Concorencia_crm):
Armazena informações sobre concorrências dentro de um sistema CRM. Cada registro detalha uma concorrência, incluindo o nome, tipo de material envolvido, valor associado, tempo de contrato, e mais. Isso ajuda a gerenciar e analisar concorrências relevantes para a empresa.

### 8. Contratos (contrato_crm):
Contratos que já foram cadastrados dentro do CRM

### 9. Empresas (empresa_crm):
Esta tabela hipotética armazena informações sobre escolas e instituições educacionais que estão cadastradas na base de dados. Cada escola representa uma potencial oportunidade de negócio ou parceria. A tabela inclui dados como o nome da escola, localização, contato e status de oportunidade.

### 10. EscolaPrivada (EscolaPrivada_estatica):
Base para Escola Privada dentro do escopo Bernoulli

### 11. Funcionarios (funcionarios_crm):
Funcionários cadastrados dentro do sistema CRM

### 12. Clientes (gustavo_clientes_estatico):
Base de Clientes com um filtro para consulta do Vinicius do time de IM

### 13. Localizacao (localizacao_crm):
Tabela consolidada de todas os dados de localização do CRM cada endereço consolidado para exibir todos os dados necessários sobre endereços de cada escola cadastrada 

### 14. log_python :
Controle de atividade do ETL do time de IM para verificar o histórico de consulta.

### 15. oportunidades (oportunidades_crm):
Todas as oportunidades aberta no CRM com dados de abertura temperatura da negociação entre outros dados importante para entender a situação de oportunidade com uma escola.

### 16. parceiroBSE (parceiro_bse_operacoes):
Essa base serve como um guia para a equipe de operações, fornecendo dados detalhados sobre os parceiros para avaliar o potencial de compras futuras, o que é crucial para a gestão eficaz do estoque.

### 17. passaporte(passaporte_estatico):
Base gerada através de varias consultas dentro do CRM para entender escolas que entram para essa validação com dados de escola endereço e em relação a escola esta hoje com o Bernoulli

### 18. Preço concorrentes (PrecoConcorrentesFinal_estatico):
Dados de como esta a relação dos concorrentes com a escola desde a contrato ou nível de satisfação 

### 19. PrecosBernoulli (PrecosBernoulli_estatico):
Precos do bernoulli de cada material disponibilizado por nos

### 20. solicitações (solicitacoes_crm)
Solicitações do comercial ou correlatos para o time de IM como paper de mercado entre outros dados de pedidos

### 21. UnidadesBernoulli (UnidadesBernoulli_estatico):
Dados sobre as unidades Bernoulli disponibilizados para entender a localização de nossas escolas para pesquisa futuras

### 22. visitas (visitas_crm):
Registros de visitas a escolas parceiras ou em potencial contem dados de data de visita quem realizou que atendeu o funcionário e observações importante sobre a visita

@InteligenciaMercado
