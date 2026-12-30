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






## Atividade 7 — Investigando logs e eventos de manutenção

 
**Sistema operacional:** Rocky Linux  
**Banco de dados:** PostgreSQL 17.11  
**Database:** `appdb`  
**Usuário do PostgreSQL:** `postgres`

### 1. Objetivo da atividade

Investigar os registros de eventos do PostgreSQL, compreender como o servidor registra operações de manutenção, conexões, desconexões e possíveis erros, além de verificar o funcionamento do autovacuum e consultar as estatísticas das tabelas.

### 2. O que foi realizado

Inicialmente, acessei o PostgreSQL e confirmei a versão do servidor e o banco de dados utilizado:

```sql
SELECT version();
SELECT current_database();
```

Resultados:
- Versão: PostgreSQL 17.11.
- Banco conectado: `appdb`.

Em seguida, consultei os parâmetros de configuração relacionados aos registros de eventos:

```sql
SELECT
    name,
    setting,
    unit,
    source,
    context,
    pending_restart
FROM pg_settings
WHERE name IN (
    'log_autovacuum_min_duration',
    'log_connections',
    'log_disconnections',
    'log_min_duration_statement'
);
```

Identifiquei os seguintes valores:

| Parâmetro | Valor encontrado | Significado |
|---|---|---|
| `log_autovacuum_min_duration` | 600000 ms | Registra operações de autovacuum que durarem 10 minutos ou mais. |
| `log_connections` | off | Registro de conexões desabilitado. |
| `log_disconnections` | off | Registro de desconexões desabilitado. |
| `log_min_duration_statement` | -1 ms | Registro de consultas por duração desabilitado. |

Também observei que todos os parâmetros consultados apresentaram `pending_restart = false`.

Depois, utilizei os comandos `SHOW` para confirmar individualmente os valores encontrados.

### 3. Verificação da configuração dos arquivos de log

Consultei os parâmetros responsáveis pelo armazenamento e direcionamento dos registros:

```sql
SHOW logging_collector;
SHOW log_directory;
SHOW log_filename;
SHOW log_destination;
SHOW data_directory;
```

Resultados:

| Parâmetro | Resultado |
|---|---|
| `logging_collector` | on |
| `log_directory` | log |
| `log_filename` | postgresql-%a.log |
| `log_destination` | stderr |
| `data_directory` | /var/lib/pgsql/17/data |

Com essas informações, identifiquei que o coletor de logs está habilitado e que os arquivos são armazenados no diretório `log`, dentro do diretório de dados do PostgreSQL.

### 4. Investigação dos arquivos de log

No terminal do Rocky Linux, utilizei:

```bash
ls -lh /var/lib/pgsql/17/data/log/
```

O comando permitiu visualizar os arquivos de log existentes, seus tamanhos e datas.

Depois, utilizei `less` para visualizar o conteúdo de um arquivo e `grep` para pesquisar eventos específicos.

Comandos utilizados:

```bash
grep -i autovacuum /var/lib/pgsql/17/data/log/postgresql-Fri.log

grep -i vacuum /var/lib/pgsql/17/data/log/postgresql-Fri.log

grep -i ERROR /var/lib/pgsql/17/data/log/postgresql-Fri.log

grep -iE "FATAL|PANIC" /var/lib/pgsql/17/data/log/postgresql-Fri.log

grep -iE "connection|disconnection|authentication" /var/lib/pgsql/17/data/log/postgresql-Fri.log
```

**Resultados encontrados:**

- Não encontrei registros de autovacuum ou VACUUM nos arquivos examinados.
- Não foram encontradas mensagens `ERROR` no arquivo consultado.
- Foram encontradas mensagens relacionadas a falhas de autenticação e tentativas de conexão.
- Identifiquei uma tentativa de conexão utilizando a role `wsantos`, que não existia no PostgreSQL.
- Também foram encontradas tentativas de autenticação malsucedidas para o usuário `postgres`.

Essas mensagens indicam tentativas de conexão ou autenticação que não foram bem-sucedidas. Não representam, por si só, uma falha ou interrupção do serviço PostgreSQL.

A ausência de registros de conexão e desconexão também é compatível com os parâmetros `log_connections` e `log_disconnections` configurados como `off`.

### 5. Investigação dos registros do serviço com journalctl

Também utilizei o `journalctl` para consultar os registros do serviço PostgreSQL no Rocky Linux.

Inicialmente, tentei executar a consulta como usuário `postgres`, mas encontrei uma mensagem informando que não tinha permissão para acessar os registros.

Resolvi a situação acessando o terminal como `root`.

Comando utilizado:

```bash
journalctl -u postgresql-17 --no-pager -n 50
```

A consulta apresentou registros relacionados à inicialização do serviço PostgreSQL.

Também filtrei mensagens de erro e inicialização e utilizei o acompanhamento em tempo real:

```bash
journalctl -f -u postgresql-17
```

Interrompi o acompanhamento utilizando `Ctrl+C`.

**Aprendizado:** compreendi que o `journalctl` permite investigar os registros do serviço no sistema operacional, enquanto os arquivos de log do PostgreSQL apresentam os eventos registrados pelo próprio servidor.

### 6. Verificação do funcionamento do autovacuum

Retornei ao PostgreSQL e confirmei se o autovacuum estava habilitado:

```sql
SHOW autovacuum;
```

Resultado:

```text
on
```

Depois, consultei os principais parâmetros relacionados ao funcionamento automático da manutenção:

```sql
SELECT
    name,
    setting,
    unit
FROM pg_settings
WHERE name LIKE 'autovacuum%'
ORDER BY name;
```

Entre os parâmetros identificados, observei:

| Parâmetro | Valor |
|---|---|
| `autovacuum` | on |
| `autovacuum_analyze_scale_factor` | 0.1 |
| `autovacuum_analyze_threshold` | 50 |
| `autovacuum_freeze_max_age` | 200000000 |
| `autovacuum_max_workers` | 3 |
| `autovacuum_multixact_freeze_max_age` | 400000000 |
| `autovacuum_naptime` | 60s |
| `autovacuum_vacuum_cost_delay` | 2ms |
| `autovacuum_vacuum_cost_limit` | -1 |
| `autovacuum_vacuum_insert_scale_factor` | 0.2 |
| `autovacuum_vacuum_insert_threshold` | 1000 |
| `autovacuum_vacuum_scale_factor` | 0.2 |
| `autovacuum_vacuum_threshold` | 50 |
| `autovacuum_work_mem` | -1 kB |

Esses parâmetros controlam aspectos como frequência de verificação, quantidade de trabalhadores, limites para execução de VACUUM e ANALYZE e custos das operações automáticas.

### 7. Consulta das estatísticas das tabelas

Inicialmente, executei a consulta à view `pg_stat_user_tables` conectado ao banco `postgres` e não encontrei registros.

Depois, compreendi que essa view apresenta estatísticas das tabelas do banco de dados ao qual estou conectado, e não de todos os bancos do servidor.

Conectei-me ao banco correto:

```bash
sudo -u postgres psql -d appdb
```

Confirmei a conexão:

```sql
SELECT current_database();
```

Resultado: `appdb`.

Em seguida, executei:

```sql
SELECT
    schemaname,
    relname,
    n_live_tup,
    n_dead_tup,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze
FROM pg_stat_user_tables;
```

**Resultados encontrados na tabela `app.mvcc_teste`:**

| Informação | Resultado |
|---|---|
| Schema | app |
| Tabela | mvcc_teste |
| Tuplas vivas (`n_live_tup`) | 900 |
| Tuplas mortas (`n_dead_tup`) | 0 |
| Último VACUUM manual | 09/12/2026 16:51:39 |
| Último autovacuum | 09/12/2026 16:38:05 |
| Último ANALYZE manual | 09/12/2026 16:51:39 |
| Último autoanalyze | 09/12/2026 16:37:05 |

**Resultados encontrados na tabela `app.pessoas`:**

- Tuplas vivas: 0.
- Tuplas mortas: 0.
- Campos de última execução de VACUUM e ANALYZE sem valores registrados.

**Interpretação:**

Na tabela `app.mvcc_teste`, identifiquei registros de execução tanto de operações manuais quanto automáticas de VACUUM e ANALYZE.

Compreendi que:

- `last_vacuum` indica a última execução manual de VACUUM.
- `last_autovacuum` indica a última execução automática de VACUUM.
- `last_analyze` indica a última execução manual de ANALYZE.
- `last_autoanalyze` indica a última execução automática de ANALYZE.
- `n_live_tup` representa uma estimativa da quantidade de tuplas vivas.
- `n_dead_tup` representa uma estimativa da quantidade de tuplas mortas.

Também compreendi que os valores apresentados são estatísticas estimadas e que a ausência de datas na tabela `app.pessoas` não significa necessariamente que exista algum problema.

### 8. Dificuldades encontradas

A principal dificuldade durante esta atividade foi compreender a relação entre os parâmetros de configuração, os arquivos de log e as estatísticas apresentadas pelas views do PostgreSQL.

Também encontrei algumas situações práticas:

1. **Permissão para consultar o journal:** inicialmente tentei acessar os registros do serviço como usuário `postgres`, mas não possuía permissão. Resolvi utilizando o usuário `root`.

2. **Diferença entre usuário do sistema e usuário do banco:** ao tentar acessar o PostgreSQL diretamente como `root`, recebi o erro `role "root" does not exist`. 

3. **Consulta no banco incorreto:** inicialmente consultei `pg_stat_user_tables` conectado ao banco `postgres`, mas não encontrei as tabelas esperadas. Depois, conectei ao `appdb` e consegui visualizar as estatísticas corretas.

4. **Interpretação dos registros:** precisei relacionar os parâmetros de logging com os resultados encontrados nos arquivos. Compreendi que nem todos os eventos são registrados, pois isso depende da configuração do servidor e dos critérios definidos.

### 9. O que aprendi

Nesta atividade, aprendi a:

- Consultar os parâmetros de registro de eventos com `pg_settings`.
- Interpretar configurações como `log_connections`, `log_disconnections` e `log_autovacuum_min_duration`.
- Identificar o diretório e os arquivos de log do PostgreSQL.
- Utilizar `less` e `grep` para investigar registros.
- Consultar os registros do serviço com `journalctl`.
- Diferenciar os registros do PostgreSQL dos registros do sistema operacional.
- Verificar se o autovacuum está habilitado.
- Consultar parâmetros de configuração do autovacuum.
- Interpretar estatísticas de VACUUM e ANALYZE na view `pg_stat_user_tables`.
- Entender que as estatísticas são específicas do banco conectado e que determinados valores são estimativas.

### 10. Conclusão

Concluí a atividade compreendendo melhor como o PostgreSQL registra eventos e disponibiliza informações para o acompanhamento de sua manutenção.

Consegui verificar que o autovacuum está habilitado no meu ambiente, consultar seus parâmetros e identificar, por meio de `pg_stat_user_tables`, registros de operações manuais e automáticas realizadas na tabela `app.mvcc_teste`.

Também aprendi a investigar os arquivos de log e os registros do serviço no Rocky Linux, identificando mensagens de inicialização e tentativas de autenticação malsucedidas.

Minha maior dificuldade continua sendo memorizar a quantidade de comandos e parâmetros existentes. Entretanto, estou conseguindo compreender a finalidade de cada comando e interpretar melhor os resultados durante a execução prática.



### 11. Documentação oficial consultada

- PostgreSQL 17 — Configuração de logs: https://www.postgresql.org/docs/17/runtime-config-logging.html
- PostgreSQL 17 — Configuração do autovacuum: https://www.postgresql.org/docs/17/runtime-config-autovacuum.html
- PostgreSQL 17 — Monitoramento de estatísticas: https://www.postgresql.org/docs/17/monitoring-stats.html
- PostgreSQL 17 — Manutenção de rotina e VACUUM: https://www.postgresql.org/docs/17/routine-vacuuming.html


# Atividade 8 — Conhecendo as estatísticas de I/O e utilização do banco

**Sistema operacional:** Rocky Linux  
**SGBD:** PostgreSQL 17.11  
**Banco de dados:** appdb  
**Schema:** app

## 1. Objetivo

Conhecer e analisar as estatísticas de entrada e saída (I/O) disponibilizadas pelo PostgreSQL, compreendendo o funcionamento das leituras, gravações, utilização do cache e estatísticas de atividade do banco de dados.

## 2. Ambiente e configurações verificadas

Foi realizada a conexão com o usuário `postgres` e com o banco `appdb`.

Resultados:

- Versão: PostgreSQL 17.11.
- Banco conectado: appdb.
- `track_counts`: on.
- `track_io_timing`: off.
- `block_size`: 8192 bytes (8 KB).

Também foram consultadas as estruturas das views `pg_stat_io` e `pg_stat_database`.

## 3. Atividades realizadas

### Consulta das estatísticas de I/O

Foi utilizada a view `pg_stat_io` para identificar os processos responsáveis pelas operações de leitura, escrita e utilização do cache.

Foram analisados os campos:

- `backend_type`;
- `object`;
- `context`;
- `reads`;
- `writes`;
- `extends`;
- `hits`;
- `evictions`;
- `reuses`;
- `fsyncs`.

Foi possível observar atividades de processos como `client backend`, `autovacuum worker` e `checkpointer`.

### Consulta das estatísticas do banco

Foi utilizada a view `pg_stat_database` para acompanhar transações, blocos lidos, acertos no cache, tuplas retornadas, inseridas, atualizadas e excluídas, conflitos e deadlocks.

### Criação da tabela de teste

Foi criada a tabela `app.io_teste_atividade8`, contendo:

- `id`: identificador automático e chave primária;
- `descricao`: campo de texto;
- `valor`: campo numérico.

### Inserção de registros

Foi utilizado o comando `generate_series(1, 5000)` para inserir 5.000 registros automaticamente.

Resultado confirmado: `INSERT 0 5000`.

### Consultas

Foram realizadas consultas utilizando `LIMIT 10` e `BETWEEN 100 AND 200`, além da repetição de uma consulta para observar o comportamento do cache.

### Atualização

Foram atualizados os registros com identificadores entre 100 e 200.

Resultado: `UPDATE 101`.

### Exclusão

Foram excluídos os registros com identificadores entre 100 e 150.

Resultado: `DELETE 51`.

Após a exclusão, foi realizada uma contagem, que confirmou 4.949 registros restantes.

## 4. Comparação das estatísticas

| Indicador | Antes | Depois |
|---|---:|---:|
| Transações confirmadas | 4.197 | 5.782 |
| Transações desfeitas | 1 | 1 |
| Blocos lidos | 546 | 558 |
| Blocos encontrados no cache | 174.398 | 254.913 |
| Tuplas retornadas | 1.859.319 | 2.576.351 |
| Tuplas consultadas | 37.279 | 49.615 |
| Tuplas inseridas | 1.240 | 6.280 |
| Tuplas atualizadas | 623 | 726 |
| Tuplas excluídas | 300 | 351 |
| Conflitos | 0 | 0 |
| Deadlocks | 0 | 0 |

Os valores são estatísticas cumulativas e podem incluir outras atividades realizadas no banco durante o período.

## 5. Resultado da taxa de acerto do cache

Foi executada uma consulta para calcular o `cache_hit_ratio`.

Resultado obtido:

- `blks_read`: 558.
- `blks_hit`: 255.209.
- `cache_hit_ratio`: 99,78%.

O resultado demonstra que a grande maioria dos blocos contabilizados foi encontrada no cache compartilhado do PostgreSQL.

## 6. Dificuldades e aprendizados

O principal aprendizado foi compreender a diferença entre operações de leitura (`reads`), blocos encontrados no cache (`hits`) e os indicadores de leitura e cache da view `pg_stat_database`.

Também foi importante entender que as estatísticas são cumulativas e podem ser atualizadas entre consultas, não representando necessariamente apenas as operações realizadas durante o teste.



## 7. Conclusão

A atividade permitiu compreender como o PostgreSQL disponibiliza informações sobre operações de entrada e saída, utilização do cache, transações e manipulação de registros.

Por meio da criação de uma tabela de teste e da execução de inserções, consultas, atualizações e exclusões, foi possível observar alterações nas estatísticas do banco.

Com isso, foi possível compreender a importância do monitoramento das estatísticas de I/O para acompanhar o comportamento e investigar possíveis problemas de desempenho no PostgreSQL.



# DIÁRIO DE BORDO — ATIVIDADE 9
## Conhecendo as versões e o processo de atualização do PostgreSQL

### 1. Ambiente utilizado

- Sistema operacional: Rocky Linux 9.
- Sistema de gerenciamento de pacotes: DNF.
- Banco de dados: PostgreSQL 17.11.
- Cliente: psql 17.11.
- Banco utilizado: `appdb`.
- Serviço: `postgresql-17`.
- Porta: 5432.
- Diretório de dados: `/var/lib/pgsql/17/data/`.
- Diretório dos binários: `/usr/pgsql-17/bin/`.
- Repositório de instalação: PGDG 17.

### 2. Objetivo da atividade

Conhecer como identificar a versão instalada do PostgreSQL, consultar os pacotes relacionados ao servidor, verificar os repositórios configurados no Rocky Linux e compreender como funciona o processo de consulta de atualizações.

Também compreender a diferença entre atualizações minor e major, identificando os cuidados necessários antes de atualizar uma instalação PostgreSQL.

### 3. Identificação da versão do PostgreSQL

Inicialmente, foram realizadas consultas para identificar a versão do servidor e do cliente PostgreSQL.

Comandos utilizados no psql:

```sql
SELECT version();

SHOW server_version;

SELECT current_database();
```

**Resultados observados:**

- Versão do PostgreSQL: 17.11.
- Versão do servidor: 17.11.
- Banco de dados utilizado: appdb.
- Arquitetura: 64 bits.

Com essas consultas, foi possível confirmar que o ambiente de laboratório utiliza o PostgreSQL 17.11.

### 4. Identificação dos pacotes instalados

Foi utilizado o comando:

```bash
dnf list installed '*postgresql*'
```

A consulta permitiu identificar os pacotes PostgreSQL instalados no sistema.

Foram identificados:

- `postgresql17`
- `postgresql17-libs`
- `postgresql17-server`

Todos instalados na versão 17.11, provenientes do repositório PGDG 17.

Também foram utilizados:

```bash
dnf info installed postgresql17-server

rpm -qi postgresql17-server
```

Esses comandos permitiram consultar informações detalhadas do pacote, incluindo versão, arquitetura, fornecedor, data de instalação e origem.

Foi identificado como fornecedor o PostgreSQL Global Development Group.

### 5. Verificação dos repositórios PostgreSQL

Foi realizada a verificação dos repositórios configurados no sistema.

Também foi consultado o arquivo:

```bash
/etc/yum.repos.d/pgdg-redhat-all.repo
```

Foi possível observar a configuração de diferentes repositórios PGDG, incluindo versões 14, 15, 16, 17 e 18.

Essa etapa ajudou a compreender que os repositórios são responsáveis por disponibilizar os pacotes e suas respectivas atualizações para instalação pelo DNF.

### 6. Verificação do serviço PostgreSQL

Foram utilizados os comandos:

```bash
systemctl status postgresql-17

systemctl is-enabled postgresql-17

systemctl list-unit-files | grep postgresql
```

**Resultados observados:**

- Serviço PostgreSQL: ativo (active/running).
- Inicialização automática: habilitada (enabled).
- Processo principal identificado: PID 984.
- Executável: `/usr/pgsql-17/bin/postgres`.
- Diretório de dados: `/var/lib/pgsql/17/data/`.

Também foram identificados processos auxiliares do PostgreSQL, como checkpointer, background writer, walwriter, autovacuum launcher e logical replication launcher.

Essa verificação confirmou que o servidor estava funcionando normalmente durante a atividade.

### 7. Consulta de atualizações disponíveis

Inicialmente, foi executado:

```bash
sudo dnf check-update 'postgresql17*'
```

Durante a consulta, ocorreu um erro HTTP 404 ao tentar acessar os metadados do repositório `pgdg14`.

A mensagem indicou que o arquivo de metadados não foi encontrado no endereço consultado.

Para continuar a verificação sem utilizar esse repositório naquela consulta, foi executado:

```bash
sudo dnf --disablerepo=pgdg14 check-update 'postgresql17*'
```

**Resultado observado:**

Foram identificadas atualizações disponíveis no repositório PGDG 17:

| Pacote | Versão instalada | Atualização disponível |
|---|---|---|
| postgresql17 | 17.11 | 17.12 |
| postgresql17-libs | 17.11 | 17.12 |
| postgresql17-server | 17.11 | 17.12 |

Foi compreendido que o comando `check-update` apenas consulta a disponibilidade de atualizações. Ele não realiza a instalação dos novos pacotes.

**Importante:** nenhuma atualização foi instalada. O ambiente permaneceu na versão PostgreSQL 17.11.

### 8. Diferença entre atualização minor e major

Durante a atividade, foi estudada a diferença entre os dois tipos de atualização.

**Atualização minor:**

É uma atualização dentro da mesma versão principal.

Exemplo observado:

PostgreSQL 17.11 → PostgreSQL 17.12.

Esse tipo de atualização mantém a versão principal 17.

**Atualização major:**

É a mudança de uma versão principal para outra.

Exemplo:

PostgreSQL 17 → PostgreSQL 18.

Esse processo exige planejamento, análise de compatibilidade, backup e procedimento apropriado de migração.

Não foi realizada uma atualização major durante esta atividade.

### 9. Dificuldades encontradas

Uma das dificuldades encontradas foi o erro HTTP 404 apresentado durante a consulta ao repositório PGDG 14.

Foi necessário compreender que o problema estava relacionado à obtenção dos metadados desse repositório e que isso não significava, por si só, que a instalação PostgreSQL 17 estivesse com defeito.

Para prosseguir com a consulta, foi utilizado o parâmetro:

```bash
--disablerepo=pgdg14
```

Com isso, foi possível consultar as atualizações disponíveis para os pacotes PostgreSQL 17 sem alterar permanentemente a configuração dos repositórios.

Outra dificuldade foi compreender a diferença entre verificar uma atualização disponível e efetivamente instalar essa atualização.

### 10. Aprendizados obtidos

Com a realização da atividade, aprendi a:

- Identificar a versão do PostgreSQL por meio de consultas SQL.
- Verificar os pacotes PostgreSQL instalados utilizando DNF e RPM.
- Consultar informações detalhadas dos pacotes.
- Identificar os repositórios responsáveis pela disponibilização dos pacotes.
- Verificar o estado de funcionamento do serviço PostgreSQL.
- Consultar atualizações disponíveis sem instalá-las.
- Diferenciar atualização minor de atualização major.
- Reconhecer erros de acesso aos metadados dos repositórios.
- Compreender a importância do planejamento antes de atualizar um servidor de banco de dados.

### 11. Conclusão

A atividade permitiu conhecer melhor o processo de identificação de versões e consulta de atualizações do PostgreSQL no Rocky Linux.

Foi possível confirmar que o ambiente utiliza o PostgreSQL 17.11, identificar os pacotes instalados, verificar o funcionamento do serviço e consultar a disponibilidade da versão 17.12.

Também foi possível compreender a diferença entre atualizações minor e major e perceber que uma atualização de banco de dados exige atenção e planejamento.

Durante os testes, ocorreu uma falha na consulta ao repositório PGDG 14, mas foi possível continuar a verificação utilizando o parâmetro `--disablerepo=pgdg14`.


1. Qual é a diferença entre uma versão principal e uma versão menor?

A versão principal introduz novas funcionalidades e pode modificar estruturas internas do PostgreSQL. A versão menor é destinada principalmente à correção de bugs, vulnerabilidades de segurança e problemas de estabilidade, mantendo a compatibilidade dentro da mesma versão principal.

2. Uma atualização menor exige migração dos arquivos de dados?

Normalmente não. As atualizações menores preservam a compatibilidade dos arquivos de dados da mesma versão principal. Geralmente, é necessário parar o serviço, atualizar os binários e reiniciar o servidor, observando sempre as notas de lançamento.

3. Uma atualização entre versões principais exige procedimentos adicionais?

Sim. Uma mudança como PostgreSQL 17 para PostgreSQL 18 pode exigir migração dos dados. Os procedimentos mais utilizados são pg_upgrade e exportação e importação com pg_dump e pg_restore.

4. Por que é importante acompanhar as atualizações disponibilizadas?

Para corrigir vulnerabilidades de segurança, bugs e problemas de desempenho e estabilidade, evitando riscos de comprometimento e perda de dados.

5. Como identificar a versão instalada?

Podemos utilizar os comandos SELECT version() e SHOW server_version dentro do PostgreSQL, ou psql --version no terminal Linux.

6. Como verificar se existem atualizações disponíveis no Rocky Linux?

Utilizando o gerenciador de pacotes DNF, com o comando sudo dnf check-update. Também podemos filtrar os pacotes do PostgreSQL 17 utilizando sudo dnf check-update 'postgresql17*'.

7. Quais cuidados devem ser tomados antes de atualizar uma instância?

Realizar backups, consultar as notas de lançamento, verificar a compatibilidade das extensões, conferir o espaço disponível, planejar uma janela de manutenção, verificar configurações e preparar um procedimento de recuperação.
