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



# Atividade 2 – Monitorando conexões e consultas

**Data:** 03/12/2026
**Ambiente:** Rocky Linux  
**Banco de dados:** PostgreSQL 17.11  
**Ferramenta:** psql  
**View utilizada:** pg_stat_activity

### 1. Objetivo

Investigar o comportamento das conexões e consultas de uma instância PostgreSQL em funcionamento, identificando usuários conectados, databases acessados, quantidade de sessões, estados das conexões e tempo de execução das consultas.

### 2. Atividades realizadas

Foram executadas consultas utilizando a view `pg_stat_activity` para identificar:

- PID dos processos.
- Usuários conectados.
- Databases acessados.
- Aplicações conectadas.
- Estados das sessões.
- Horário de início das consultas.
- Tempo decorrido das consultas.

Também foram utilizadas as funções `COUNT()`, `DISTINCT`, `GROUP BY` e `now()`.

### 3. Resultados encontrados

A primeira investigação retornou seis registros na view `pg_stat_activity`, incluindo processos internos do PostgreSQL.

O usuário identificado nas conexões de cliente foi `postgres`, utilizando o database `postgres`.

Na consulta de contagem, foram encontrados seis registros.

Na investigação dos estados, foi identificada uma sessão `active` e cinco registros com estado nulo.

### 4. Experimentos com duas sessões

Foram abertos dois terminais independentes utilizando o comando `sudo -u postgres psql`.

**Experimento 1 – Consulta demorada**

Foi utilizada a função `SELECT pg_sleep(60)` para simular uma consulta com duração de 60 segundos.

**Experimento 2 – Sessão ociosa**

Após a execução das consultas, foi identificada a sessão de PID 3742 no estado `idle`, demonstrando que uma conexão pode permanecer aberta sem executar consultas.

**Experimento 3 – Transação aberta**

Foi executado `BEGIN`, seguido de `SELECT 1`, mantendo a transação aberta.

O Terminal 2 identificou corretamente a sessão como `idle in transaction`.

**Experimento 4 – Encerramento da transação**

Foi executado `COMMIT`, encerrando a transação. Na consulta seguinte, não foram encontradas sessões em estado `idle in transaction`.

### 5. Respostas às questões

1. Qual é a diferença entre uma sessão ativa e uma sessão ociosa?

Uma sessão ativa (active) está executando uma consulta no PostgreSQL. Já uma sessão ociosa (idle) permanece conectada ao banco de dados, mas está aguardando uma nova solicitação.


2. O que significa uma sessão estar em estado idle in transaction?

Significa que uma transação foi iniciada, mas não existe uma consulta sendo executada naquele momento. A transação continua aberta, aguardando uma operação como COMMIT ou ROLLBACK.


3. Como identificar há quanto tempo uma consulta está em execução?

Utilizando o campo query_start da view pg_stat_activity e calculando a diferença entre o horário atual e o início da consulta:

```text

SELECT
    pid,
    now() - query_start AS tempo_execucao
FROM pg_stat_activity
WHERE state = 'active';

```


4. Como identificar o usuário e o database associados a uma sessão?

Utilizando os campos usename e datname:

```text
SELECT
    pid,
    usename,
    datname
FROM pg_stat_activity;


```

5. Todas as conexões abertas estão necessariamente executando consultas?

Não. Uma conexão pode permanecer aberta sem executar consultas. Nesse caso, ela normalmente apresenta o estado idle. Também pode estar em idle in transaction, quando existe uma transação aberta sem atividade naquele instante.

### 6. Dificuldades encontradas

Neste momento, minha maior dificuldade está em memorizar os comandos, pois são muitas informações e diferentes instruções. Porém, já consegui compreender como eles funcionam e qual é a finalidade de cada um durante a execução. Ainda preciso praticar para ganhar mais familiaridade e segurança na utilização dos comandos.

### 7. Conclusão

A atividade permitiu compreender como monitorar conexões e consultas utilizando a view `pg_stat_activity`.

Foi possível identificar sessões, usuários, databases e estados de conexão, além de compreender a diferença entre sessões ativas, ociosas e transações abertas.

Também foi possível observar na prática como o PostgreSQL registra as informações das sessões e como essas informações podem auxiliar na administração e no diagnóstico de um banco de dados.
