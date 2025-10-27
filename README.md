# ☁️ Projeto SQL em MySQL no Azure - Simulação Empresarial

Este projeto demonstra a criação e manipulação de um banco de dados MySQL na nuvem (Azure), a conexão com ferramentas locais (MySQL Workbench) e a simulação de processos de análise de dados.

## 🚀 Tecnologias Utilizadas

* **Banco de Dados:** MySQL
* **Serviço em Nuvem:** Microsoft Azure (para hospedagem do BD MySQL)
* **Ferramenta Cliente:** MySQL Workbench
* **Análise de Dados:** Power Query (simulada)
* **Linguagem:** SQL

## ⚙️ Estrutura do Projeto

O projeto é composto pelos seguintes arquivos e etapas:

1.  **`script_bd_company.sql`**: Contém o código SQL para a criação da estrutura do banco de dados (DDL - Data Definition Language), incluindo tabelas, chaves primárias e estrangeiras.
2.  **`insercao_de_dados_e_queries_sql.sql`**: Contém os comandos SQL para a inserção de dados fictícios (DML - Data Manipulation Language) e algumas *queries* de exemplo utilizadas para simular cenários de negócio.
3.  **`desafio-projeto-willian-dio-azure.docx`**: (Mencionado no contexto) Arquivo simulando um desafio ou requisito de negócio que guiou a criação do banco de dados e as consultas, visando a posterior utilização dos dados no Power Query.

## 📋 Detalhamento das Etapas

### 1. Criação e Configuração do Banco de Dados no Azure

* Um serviço de **MySQL Database** foi provisionado e configurado no **Microsoft Azure**.
* As regras de firewall e as credenciais de acesso foram definidas para permitir a conexão externa.

### 2. Conexão via MySQL Workbench

* A conexão com o banco de dados em nuvem no Azure foi estabelecida com sucesso utilizando o **MySQL Workbench**.
* Foi necessário utilizar o hostname, a porta, o nome de usuário (com o sufixo de servidor do Azure) e a senha definidos durante a configuração no Azure.

### 3. Criação da Estrutura do Banco de Dados

* O arquivo `script_bd_company.sql` foi executado no Workbench, resultando na criação do esquema e das tabelas que representam a estrutura de dados da "Company".

### 4. Inserção de Dados Fictícios e Simulação de Processos

* O arquivo `insercao_de_dados_e_queries_sql.sql` foi executado para popular as tabelas com dados fictícios.
* Os dados inseridos e as *queries* elaboradas foram baseados nos requisitos simulados pelo documento `desafio-projeto-willian-dio-azure.docx`.
* As *queries* serviram para extrair informações específicas, simulando a preparação dos dados para serem consumidos por uma ferramenta de Business Intelligence (BI), como o Power Query.

### 5. Simulação de Integração com Power Query

* A etapa final do projeto envolveu a extração e o processamento desses dados simulados, como se estivessem sendo importados diretamente do banco de dados MySQL para o **Power Query**, demonstrando a prontidão do banco de dados para a análise e visualização de dados.

## 🔑 Como Rodar o Projeto (Passos de Replicação)

1.  **Configurar o MySQL no Azure:** Criar um serviço de MySQL Database no Azure e configurar as regras de acesso.
2.  **Conectar via Workbench:** Utilizar o MySQL Workbench para conectar ao servidor Azure.
3.  **Criar o BD:** Executar o script `script_bd_company.sql` para criar as tabelas.
4.  **Inserir dados no BD:** Executar o script `insercao_de_dados_e_queries_sql.sql` para inserir os dados.
5.  **Testar:** Executar as *queries* de exemplo para verificar a integridade e o funcionamento do banco de dados.
