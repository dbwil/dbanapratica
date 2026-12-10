# Quinzena 13 — Atividade 1: Conhecendo as ferramentas de monitoramento do PostgreSQL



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


Vamos atualizar o diário de bordo da **Atividade 3**, registrando a data de hoje, 07/12/2026, e descrevendo o que você realmente executou e aprendeu.


# Atividade 3 - Identificando consultas demoradas e bloqueios



**Quinzena:** 13\
**Atividade 3:** Identificando consultas demoradas e bloqueios\
**Sistema operacional:** Rocky Linux\
**Banco de dados:** appdb\
**Versão do PostgreSQL:** 17.11

### 1. Atividades realizadas

Nesta atividade, pratiquei a identificação de consultas em execução e o monitoramento de bloqueios no PostgreSQL.

Utilizei a view `pg_stat_activity` para consultar as sessões ativas, identificar os processos por meio do PID e verificar o tempo de execução das consultas utilizando `now() - query_start`.

Também investiguei eventos de espera e conheci melhor as informações apresentadas pela view `pg_locks` e pela função `pg_blocking_pids()`.

Na parte prática, abri duas sessões independentes do PostgreSQL. Na primeira, iniciei uma transação utilizando `BEGIN` e apliquei um bloqueio exclusivo na tabela `app.pessoas` com `ACCESS EXCLUSIVE MODE`.

Na segunda sessão, executei um comando `SELECT` na mesma tabela e observei que a consulta ficou aguardando a liberação do recurso.

### 2. Resultados obtidos

Consegui identificar que:

- O PID 8460 era responsável por manter o bloqueio da tabela.
- O PID 9199 estava aguardando a liberação do recurso.
- A função `pg_blocking_pids()` identificou corretamente a sessão responsável pelo bloqueio.
- A view `pg_locks` mostrou que o bloqueio `AccessExclusiveLock` havia sido concedido, enquanto o `AccessShareLock` da segunda sessão ainda estava aguardando.

Após executar o comando `ROLLBACK` na primeira sessão, o bloqueio foi liberado e a consulta da segunda sessão conseguiu ser concluída normalmente, retornando os registros da tabela.

### 3. Conhecimentos adquiridos

Aprendi a diferenciar uma consulta demorada de uma consulta bloqueada.

Entendi que o PostgreSQL permite várias sessões trabalhando simultaneamente, mas determinadas operações podem impedir temporariamente que outras sessões acessem os mesmos recursos.

Também compreendi a importância de identificar o processo responsável pelo bloqueio e acompanhar as transações para evitar problemas de desempenho no banco de dados.

### 4. Dificuldades encontradas

A principal dificuldade foi compreender a relação entre as duas sessões e interpretar os resultados apresentados pelas views administrativas, principalmente os diferentes modos de bloqueio e a coluna `granted`.

Durante a execução prática, consegui entender melhor como uma sessão pode impedir temporariamente a execução de outra consulta e como identificar essa situação utilizando os recursos de monitoramento do PostgreSQL.

### 5. Conclusão

A atividade foi importante para compreender melhor o funcionamento das transações, dos bloqueios e da concorrência no PostgreSQL.

Consegui reproduzir um bloqueio na prática, identificar a sessão responsável, localizar a sessão que estava aguardando e verificar como a liberação da transação permite que as demais operações continuem normalmente.

Percebi que o monitoramento é fundamental para identificar problemas e manter o bom funcionamento de um banco de dados.



# Atividade 4 – Entendendo MVCC e as tuplas mortas



### 1. Objetivo

Compreender o funcionamento do MVCC no PostgreSQL, investigar como o banco trabalha com diferentes versões de registros e entender o surgimento das tuplas mortas e sua relação com o VACUUM.

### 2. Atividades realizadas

- Acessei o banco de dados `appdb`, utilizando o PostgreSQL 17.11.
- Criei a tabela `app.mvcc_teste` para realizar os experimentos.
- Consultei as estatísticas iniciais utilizando `pg_stat_user_tables`.
- Realizei a inserção de 200 registros utilizando INSERT.
- Atualizei 100 registros utilizando UPDATE.
- Excluí 50 registros utilizando DELETE.
- Consultei novamente as estatísticas da tabela.
- Identifiquei 50 tuplas mortas nas estatísticas.
- Executei `VACUUM (VERBOSE, ANALYZE)` para realizar a manutenção.
- Consultei as estatísticas após o VACUUM e identifiquei que o número estimado de tuplas mortas passou para zero.

### 3. Resultados obtidos

| Operação | Resultado |
|---|---:|
| Registros inseridos | 200 |
| Registros atualizados | 100 |
| Registros excluídos | 50 |
| Registros restantes | 150 |
| Tuplas mortas antes do VACUUM | 50 |
| Tuplas mortas depois do VACUUM | 0 |

Também identifiquei que o contador de autovacuum já apresentava uma execução automática anterior à manutenção manual.

### 4. Conhecimentos adquiridos

Compreendi que o PostgreSQL utiliza MVCC (Multi-Version Concurrency Control) para controlar o acesso simultâneo aos dados, mantendo diferentes versões dos registros conforme as necessidades das transações.

Aprendi que uma operação de UPDATE cria uma nova versão da tupla, enquanto a versão anterior pode permanecer armazenada até não ser mais necessária.

Também entendi que o DELETE não remove imediatamente os dados do armazenamento físico, mas marca a versão correspondente como excluída.

Durante os testes, observei a presença de tuplas mortas por meio da visão `pg_stat_user_tables`.

Após executar o VACUUM, observei que a estimativa de tuplas mortas passou de 50 para zero, demonstrando a importância desse mecanismo para a manutenção das tabelas.

### 5. Dificuldades encontradas

A principal dificuldade foi compreender como o PostgreSQL trabalha com diferentes versões dos registros e por que uma atualização ou exclusão não significa necessariamente a remoção física imediata dos dados.

Também precisei compreender a diferença entre tuplas vivas, tuplas mortas e os contadores de manutenção apresentados em `pg_stat_user_tables`.

Outro ponto importante foi entender que o autovacuum pode realizar manutenções automaticamente, influenciando os resultados observados durante os experimentos.

### 6. Conclusão

A atividade permitiu compreender melhor o funcionamento interno do PostgreSQL e a importância do MVCC para o controle de concorrência.

Na prática, consegui observar o comportamento das operações de INSERT, UPDATE e DELETE, identificar tuplas mortas e verificar a atuação do VACUUM.

Concluí que o MVCC e o VACUUM trabalham de maneira complementar: enquanto o MVCC controla as diferentes versões dos registros e sua visibilidade para as transações, o VACUUM realiza a manutenção das versões que não são mais necessárias.

Essa experiência ajudou a compreender melhor os mecanismos de manutenção e administração de bancos de dados PostgreSQL.


1. O que significa MVCC?

MVCC significa Multi-Version Concurrency Control, ou Controle de Concorrência Multiversão. É um mecanismo que permite ao PostgreSQL controlar o acesso simultâneo aos dados utilizando diferentes versões dos registros.

2. Por que o PostgreSQL mantém diferentes versões de registros?

Para permitir que várias transações consultem e modifiquem os dados simultaneamente, mantendo a consistência e respeitando as regras de visibilidade de cada transação.

3. O que acontece internamente quando um registro é atualizado?

O PostgreSQL cria uma nova versão da tupla com as informações atualizadas. A versão anterior permanece armazenada até não ser mais necessária para nenhuma transação.

4. O que acontece quando um registro é excluído?

O PostgreSQL marca a versão do registro como excluída. Sua remoção física não acontece imediatamente, pois pode ser necessária para transações que ainda tenham permissão para visualizar aquela versão.

5. O que são tuplas mortas?

São versões antigas de registros que não são mais necessárias para atender às regras de visibilidade das transações.

6. Por que essas tuplas precisam ser tratadas?

Porque ocupam espaço de armazenamento e, quando acumuladas, podem prejudicar o desempenho das consultas e aumentar o espaço utilizado pelas tabelas.

7. Qual é a relação entre MVCC e VACUUM?

O MVCC permite o armazenamento de diferentes versões dos registros. O VACUUM realiza a manutenção dessas versões, identificando e removendo aquelas que já não são necessárias, disponibilizando o espaço para reutilização.




### Atividade 5 – Conhecendo VACUUM e ANALYZE



**Objetivo:** compreender os mecanismos de manutenção das tabelas no PostgreSQL, o tratamento das tuplas mortas e a importância das estatísticas para o planejador de consultas.

**Procedimentos realizados:**

- Estudo dos comandos VACUUM, VACUUM FULL, ANALYZE e VACUUM ANALYZE.
- Utilização da tabela `app.mvcc_teste`, no banco de dados `appdb`.
- Inserção de 1.000 registros utilizando a função `generate_series()`.
- Consulta das estatísticas da tabela por meio de `pg_stat_user_tables`.
- Execução de UPDATE em 500 registros.
- Execução de DELETE em 250 registros.
- Execução de VACUUM com a opção VERBOSE.
- Execução de ANALYZE com a opção VERBOSE.
- Consulta das estatísticas das colunas por meio de `pg_stats`.
- Execução de VACUUM ANALYZE.
- Verificação do tamanho físico da tabela e de seu tamanho total.

**Resultados obtidos:**

Após as operações de atualização e exclusão, a tabela passou a apresentar 900 registros vivos, considerando os 150 registros anteriores ao teste.

Na execução do VACUUM, o PostgreSQL examinou as 13 páginas da tabela e informou que 900 tuplas permaneciam, sem identificar tuplas mortas pendentes de remoção naquela execução.

O ANALYZE coletou estatísticas das colunas, incluindo valores distintos, frequência dos valores e proporção de valores nulos.

Ao final, a tabela apresentou tamanho físico de 104 kB e tamanho total de 224 kB, considerando também suas estruturas auxiliares.

**Dificuldades encontradas:**

A principal dificuldade foi compreender por que a coluna `n_dead_tup` permaneceu com valor zero mesmo após as operações de UPDATE e DELETE. Também foi necessário entender que as estatísticas do PostgreSQL são estimativas e não necessariamente refletem imediatamente cada alteração realizada.

**Aprendizado:**

Compreendi que o VACUUM realiza a manutenção das tabelas e permite a reutilização do espaço ocupado por versões antigas dos registros. O VACUUM FULL possui um funcionamento diferente, pois reescreve a tabela e pode devolver espaço físico ao sistema operacional.

Também aprendi que o ANALYZE coleta estatísticas utilizadas pelo planejador de consultas para estimar a quantidade de registros e escolher estratégias de execução mais eficientes.

A atividade ajudou a consolidar os conhecimentos sobre MVCC, tuplas mortas e manutenção do PostgreSQL.


# **Conhecendo VACUUM e ANALYZE**

## **1. VACUUM**

**1. Qual é sua finalidade?**

O comando `VACUUM` tem como finalidade realizar a manutenção das tabelas, identificando e removendo tuplas mortas que surgem após operações de UPDATE e DELETE. Isso permite que o espaço ocupado por essas versões antigas seja reutilizado pelo PostgreSQL.

**2. Quando deve ser utilizado?**

Deve ser utilizado periodicamente, principalmente em tabelas que recebem muitas operações de atualização e exclusão de registros. O PostgreSQL também possui o autovacuum, que automatiza esse processo.

**3. O que acontece com as tuplas mortas?**

O VACUUM identifica as tuplas mortas que não são mais necessárias para nenhuma transação e libera seus espaços para reutilização.

**4. Como o PostgreSQL trata o espaço utilizado pelas tabelas?**

O espaço liberado normalmente permanece disponível dentro da própria tabela para armazenar novos registros. Portanto, não significa que o espaço será devolvido imediatamente ao sistema operacional.

## **2. VACUUM FULL**

**1. Qual é sua finalidade?**

O `VACUUM FULL` tem como finalidade realizar uma limpeza mais profunda, reescrevendo fisicamente a tabela e removendo os espaços vazios que não estão sendo utilizados.

**2. Quando deve ser utilizado?**

Deve ser utilizado em situações específicas, principalmente quando uma tabela acumulou muito espaço desperdiçado após diversas operações de atualização e exclusão. Não é recomendado para manutenção de rotina.

**3. O que acontece com as tuplas mortas?**

As tuplas mortas são descartadas durante a reescrita da tabela. Somente os registros válidos são copiados para a nova estrutura.

**4. Como o PostgreSQL trata o espaço utilizado pelas tabelas?**

O PostgreSQL cria uma nova cópia compactada da tabela, permitindo que o espaço excedente seja devolvido ao sistema operacional.

## **3. ANALYZE**

**1. Qual é sua finalidade?**

O comando `ANALYZE` tem como finalidade coletar estatísticas sobre os dados armazenados nas tabelas do banco de dados.

**2. Quando deve ser utilizado?**

Deve ser utilizado após grandes alterações nos dados, como inserções, atualizações e exclusões, ou quando for necessário atualizar as estatísticas utilizadas pelo planejador de consultas.

**3. O que acontece com as tuplas mortas?**

O ANALYZE não realiza a limpeza das tuplas mortas. Sua função é coletar informações estatísticas sobre os dados da tabela.

**4. Como o PostgreSQL trata o espaço utilizado pelas tabelas?**

O ANALYZE não libera nem recupera espaço físico das tabelas. Ele apenas coleta e atualiza informações sobre os dados existentes.

**5. Qual é a diferença entre VACUUM e VACUUM FULL?**

O VACUUM convencional limpa as tuplas mortas e permite que o espaço seja reutilizado internamente pela tabela. Já o VACUUM FULL reescreve fisicamente a tabela, compactando os dados e permitindo devolver espaço ao sistema operacional.

O VACUUM convencional permite que as operações normais de leitura e escrita continuem acontecendo. Já o VACUUM FULL exige um bloqueio exclusivo, impedindo o acesso à tabela durante sua execução.

## **4. VACUUM ANALYZE**

O `VACUUM ANALYZE` combina as funcionalidades dos dois comandos, executando primeiro o VACUUM e depois o ANALYZE.

**1. Qual é sua finalidade?**

Realizar a limpeza das tuplas mortas e atualizar as estatísticas da tabela em uma única operação.

**2. Quando deve ser utilizado?**

Pode ser utilizado após grandes alterações nos dados ou como parte da manutenção periódica do banco de dados, principalmente quando é necessário atualizar tanto a manutenção física quanto as estatísticas.

**3. O que acontece com as tuplas mortas?**

O VACUUM identifica e remove as tuplas mortas que já podem ser descartadas, liberando o espaço para reutilização.

**4. Como o PostgreSQL trata o espaço utilizado pelas tabelas?**

O espaço liberado fica disponível para reutilização interna, assim como acontece no VACUUM convencional. O comando não realiza a compactação física do VACUUM FULL.

## **5. Qual é a finalidade do ANALYZE?**

A finalidade do ANALYZE é coletar informações estatísticas sobre os dados armazenados nas tabelas, como quantidade de valores distintos, valores mais frequentes, distribuição dos dados e quantidade de valores nulos.

Essas informações permitem que o PostgreSQL conheça melhor o conteúdo das tabelas e consiga planejar a execução das consultas.

## **6. Como as estatísticas coletadas pelo ANALYZE ajudam o planejador de consultas?**

As estatísticas ajudam o planejador de consultas a estimar quantos registros serão encontrados em determinada consulta e escolher a estratégia mais adequada para executá-la.

Por exemplo, dependendo das informações coletadas, o PostgreSQL pode decidir utilizar uma varredura sequencial na tabela ou utilizar um índice.

Com estatísticas atualizadas, o planejador consegue tomar decisões mais eficientes, contribuindo para melhorar o desempenho das consultas.

## **7. Resumo comparativo**

| Comando          | Principal função                                                         |
| ---------------- | ------------------------------------------------------------------------ |
| `VACUUM`         | Limpar tuplas mortas e liberar espaço para reutilização.                 |
| `VACUUM FULL`    | Compactar fisicamente a tabela e devolver espaço ao sistema operacional. |
| `ANALYZE`        | Coletar estatísticas sobre os dados.                                     |
| `VACUUM ANALYZE` | Limpar tuplas mortas e atualizar estatísticas.                           |

## **8. Fontes de pesquisa**

Utilizei como referência a documentação oficial do PostgreSQL:

- [PostgreSQL – VACUUM](https://www.postgresql.org/docs/17/sql-vacuum.html?utm_source=chatgpt.com).
- [PostgreSQL – ANALYZE](https://www.postgresql.org/docs/17/sql-analyze.html?utm_source=chatgpt.com).
- [PostgreSQL – Routine Vacuuming](https://www.postgresql.org/docs/17/routine-vacuuming.html?utm_source=chatgpt.com).
- [PostgreSQL – Updating Planner Statistics](https://www.postgresql.org/files/documentation/pdf/17/postgresql-17-US.pdf?utm_source=chatgpt.com#page=853).




## Atividade 6 – Conhecendo o autovacuum

**Data:** 10/12/2026

### 1. Objetivo

Compreender o funcionamento do mecanismo autovacuum do PostgreSQL, identificar seus processos, consultar os parâmetros de configuração e analisar as estatísticas de manutenção das tabelas.

### 2. Ambiente utilizado

- Sistema operacional: Rocky Linux.
- Banco de dados: PostgreSQL 17.11.
- Database: appdb.
- Schema: app.
- Tabelas analisadas: mvcc_teste e pessoas.

### 3. Atividades realizadas

- Verificação do parâmetro `autovacuum`, identificando que está habilitado.
- Verificação do parâmetro `track_counts`, também habilitado.
- Consulta dos parâmetros relacionados ao autovacuum por meio da view `pg_settings`.
- Identificação do processo autovacuum launcher por meio da view `pg_stat_activity`.
- Consulta das estatísticas das tabelas utilizando `pg_stat_user_tables`.
- Verificação das configurações individuais das tabelas por meio de `pg_tables` e `pg_class`.

### 4. Principais resultados encontrados

O autovacuum está habilitado na instância PostgreSQL 17.11.

Foram identificados os seguintes parâmetros:

- `autovacuum_max_workers`: 3.
- `autovacuum_naptime`: 60 segundos.
- `autovacuum_vacuum_threshold`: 50.
- `autovacuum_vacuum_scale_factor`: 0.2.
- `autovacuum_analyze_threshold`: 50.
- `autovacuum_analyze_scale_factor`: 0.1.

Na view `pg_stat_activity`, foi identificado o processo autovacuum launcher, com PID 1048.

Na tabela `app.mvcc_teste`, foram encontradas aproximadamente 900 tuplas vivas e nenhuma tupla morta estimada. Também foram identificados registros de VACUUM e ANALYZE automáticos.

Na tabela `app.pessoas`, não foram encontrados registros de manutenção automática no histórico consultado.

As duas tabelas apresentaram `reloptions` vazia, indicando ausência de configurações individuais registradas.

### 5. Conhecimentos adquiridos

Compreendi que o autovacuum automatiza operações de VACUUM e ANALYZE, evitando o acúmulo excessivo de tuplas mortas e mantendo atualizadas as estatísticas utilizadas pelo otimizador.

Também entendi a diferença entre autovacuum launcher e autovacuum worker, além de como os parâmetros threshold e scale factor determinam os limites para a manutenção automática.

### 6. Dificuldades encontradas

A principal dificuldade foi compreender a relação entre os parâmetros de configuração e os critérios utilizados pelo PostgreSQL para decidir quando uma tabela precisa de manutenção.

Também estou trabalhando para memorizar os nomes dos parâmetros e das views administrativas, pois são muitas informações. Entretanto, consigo compreender melhor a finalidade dos comandos quando os executo e analiso os resultados.

### 7. Conclusão

A atividade permitiu compreender a importância do autovacuum para a manutenção automática do PostgreSQL.

Aprendi que esse mecanismo não trabalha em intervalos fixos para cada tabela, mas utiliza estatísticas e limites configurados para identificar a necessidade de manutenção.

Também consegui verificar na prática que minha instância PostgreSQL possui o autovacuum habilitado e que a tabela `mvcc_teste` já apresenta registros de manutenção automática.
