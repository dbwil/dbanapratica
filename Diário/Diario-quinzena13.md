# Quinzena 13 — Atividade 1: Conhecendo as ferramentas de monitoramento do PostgreSQL

**Data:** 03/12/2026

**Ambiente:** Rocky Linux — PostgreSQL 17.11

**Banco utilizado:** appdb

### 1. O que precisava fazer

Conhecer as principais views administrativas do PostgreSQL e aprender a consultar informações sobre o funcionamento da instância, suas conexões, bancos de dados, tabelas, índices e operações de entrada e saída.

### 2. O que pesquisei

Estudei as seguintes views:

- `pg_stat_activity`: monitoramento das sessões e consultas.
- `pg_stat_database`: estatísticas dos bancos de dados.
- `pg_stat_user_tables`: estatísticas das tabelas dos usuários.
- `pg_stat_user_indexes`: estatísticas de utilização dos índices.
- `pg_stat_io`: estatísticas de operações de entrada e saída.

### 3. Procedimentos executados

1. Verifiquei o estado do serviço `postgresql-17` utilizando `systemctl status`.
2. Confirmei que o serviço estava ativo e em execução.
3. Acessei o banco existente `appdb` utilizando o usuário `postgres`.
4. Consultei a versão instalada por meio de `SELECT version()`.
5. Identifiquei o banco atual utilizando `SELECT current_database()`.
6. Identifiquei o usuário da conexão utilizando `SELECT current_user`.
7. Consultei a view `pg_stat_activity`.
8. Consultei a view `pg_stat_database`.
9. Consultei a view `pg_stat_user_tables`.
10. Consultei a view `pg_stat_user_indexes`.
11. Consultei a view `pg_stat_io`.

### 4. Resultados encontrados

O serviço PostgreSQL estava ativo e funcionando.

A versão instalada era PostgreSQL 17.11.

O banco utilizado foi `appdb`, com conexão realizada pelo usuário `postgres`.

Na view `pg_stat_activity`, identifiquei minha sessão e processos auxiliares do PostgreSQL, incluindo o autovacuum launcher e o logical replication launcher.

Na view `pg_stat_database`, observei estatísticas de transações, conexões, blocos lidos, acertos de cache e registros retornados.

Na view `pg_stat_user_tables`, identifiquei a tabela `pessoas`, localizada no schema `app`.

Na view `pg_stat_user_indexes`, identifiquei dois índices: `pessoas_pkey` e `pessoas_email_unique`.

Na view `pg_stat_io`, observei informações sobre operações de leitura, escrita, utilização de buffers e processos internos.

### 5. Dificuldades encontradas

Tive dificuldade inicialmente para compreender a quantidade de informações retornadas pelas views administrativas, principalmente `pg_stat_database` e `pg_stat_io`.



### 6. O que aprendi

Aprendi que o PostgreSQL disponibiliza views administrativas que permitem acompanhar o comportamento do servidor e identificar possíveis problemas.

Compreendi a diferença entre monitoramento de sessões, estatísticas dos bancos, estatísticas de tabelas.

Também aprendi que algumas informações são estimativas e que os contadores podem representar atividades acumuladas desde a última reinicialização ou redefinição das estatísticas.

### 7. Conclusão

Consegui executar as cinco consultas de monitoramento no ambiente Rocky Linux, utilizando PostgreSQL 17.11 e o banco `appdb`.

A atividade permitiu conhecer as principais ferramentas de monitoramento e compreender sua importância para a administração de bancos de dados.

### 9. Links consultados

- https://www.postgresql.org/docs/18/monitoring.html
- https://www.postgresql.org/docs/18/monitoring-stats.html

