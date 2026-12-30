# Quinzena 13 - Manutenção, monitoramento e atualização do PostgreSQL

Tema: Administração, manutenção, monitoramento e atualização de instâncias PostgreSQL

Sistema Operacional: Rocky Linux

Versão de referência: PostgreSQL 18

Dedicação: aproximadamente 30 minutos por dia

---

# Objetivo da quinzena

Na última quinzena, você estudou como o PostgreSQL funciona internamente e como o administrador controla seu comportamento.

Aprendeu sobre:

- arquitetura do PostgreSQL;
- processo principal e processos auxiliares;
- processos responsáveis pelas conexões;
- memória compartilhada;
- WAL e checkpoints;
- arquivos de configuração;
- parâmetros da instância;
- gerenciamento de conexões;
- localização e consulta dos logs.

Agora vamos avançar para as atividades de administração e manutenção de uma instância em funcionamento.

Conhecer a arquitetura é importante, mas também precisamos saber como acompanhar o comportamento do banco, identificar problemas e executar procedimentos de manutenção.

Nesta quinzena, vamos estudar:

- monitoramento da instância;
- estatísticas de atividade;
- acompanhamento de conexões e sessões;
- identificação de consultas demoradas;
- bloqueios e concorrência;
- MVCC e tuplas mortas;
- VACUUM e ANALYZE;
- funcionamento do autovacuum;
- monitoramento de I/O;
- atualização do PostgreSQL;
- diferenças entre atualizações menores e versões principais.

O objetivo não é aprofundar em tuning ou otimização de consultas.

Primeiro precisamos aprender a observar o funcionamento do PostgreSQL, identificar situações que exigem intervenção e executar procedimentos básicos de manutenção.

Também vamos realizar uma atualização do PostgreSQL em ambiente de laboratório.

---

# Como estudar

Continue utilizando aproximadamente 30 minutos por dia.

A proposta é trabalhar em pequenas etapas.

Para cada atividade:

1. Leia o enunciado.
2. Pesquise o assunto.
3. Consulte a documentação oficial.
4. Execute os testes no ambiente de laboratório.
5. Observe os resultados.
6. Registre suas descobertas no diário de bordo.

Não execute procedimentos de manutenção ou atualização sem antes entender sua finalidade e seu impacto.

Sempre que for realizar uma operação que possa modificar dados ou interromper o serviço:

- identifique a instância;
- verifique seu estado atual;
- faça uma cópia de segurança quando necessário;
- registre a versão instalada;
- consulte a documentação;
- execute o procedimento no ambiente de laboratório;
- valide o resultado.

Não faça alterações no ambiente de produção.

---

# Material de apoio

## Documentação oficial do PostgreSQL 18

Documentação geral:

https://www.postgresql.org/docs/18/

Monitoring Database Activity:

https://www.postgresql.org/docs/18/monitoring.html

The Statistics Collector:

https://www.postgresql.org/docs/18/monitoring-stats.html

Viewing Statistics:

https://www.postgresql.org/docs/18/monitoring-stats.html

Routine Vacuuming:

https://www.postgresql.org/docs/18/routine-vacuuming.html

VACUUM:

https://www.postgresql.org/docs/18/sql-vacuum.html

ANALYZE:

https://www.postgresql.org/docs/18/sql-analyze.html

Autovacuum:

https://www.postgresql.org/docs/18/runtime-config-autovacuum.html

Database Physical Storage:

https://www.postgresql.org/docs/18/storage.html

I/O Statistics:

https://www.postgresql.org/docs/18/monitoring-stats.html

Server Administration:

https://www.postgresql.org/docs/18/admin.html

Upgrading a PostgreSQL Cluster:

https://www.postgresql.org/docs/18/upgrading.html

pg_upgrade:

https://www.postgresql.org/docs/18/pgupgrade.html

Backup and Restore:

https://www.postgresql.org/docs/18/backup.html

## Material complementar

Para conteúdos em português, pesquise por:

- PostgreSQL monitoring;
- PostgreSQL pg_stat_activity;
- PostgreSQL pg_stat_database;
- PostgreSQL pg_stat_user_tables;
- PostgreSQL pg_stat_io;
- PostgreSQL locks and blocking queries;
- PostgreSQL MVCC;
- PostgreSQL dead tuples;
- PostgreSQL VACUUM;
- PostgreSQL autovacuum;
- PostgreSQL ANALYZE;
- PostgreSQL minor upgrade;
- PostgreSQL major upgrade;
- PostgreSQL pg_upgrade;
- PostgreSQL update Rocky Linux.

Não é necessário assistir a vários vídeos sobre o mesmo assunto. Escolha um material que consiga acompanhar e utilize a documentação oficial para complementar.

---

# Diário de bordo

Continue utilizando o arquivo:

`diario.md`

Para cada atividade registre:

- Data
- Atividade
- O que precisava fazer
- O que pesquisou
- Dificuldades encontradas
- Como resolveu
- O que aprendeu
- Links consultados

Nesta quinzena, dê atenção especial ao registro das consultas utilizadas para monitoramento e dos procedimentos de manutenção.

Quando investigar uma situação, registre:

- o que estava sendo observado;
- qual ferramenta ou consulta foi utilizada;
- quais informações foram encontradas;
- como interpretou os resultados;
- qual conclusão obteve.

Quando realizar uma operação de manutenção ou atualização, registre:

- estado anterior;
- procedimento executado;
- comandos utilizados;
- resultado obtido;
- validações realizadas;
- eventuais dificuldades.

---

# Atividade 1 - Conhecendo as ferramentas de monitoramento do PostgreSQL

Nível: Básico

Dificuldade: Moderada

Tempo estimado: 30 minutos

---

## Enunciado

Na última quinzena, você aprendeu a identificar os processos do PostgreSQL no Rocky Linux.

Agora vamos avançar e investigar como o próprio PostgreSQL disponibiliza informações sobre seu funcionamento.

O PostgreSQL possui diversas views administrativas que permitem acompanhar a atividade da instância.

Pesquise o funcionamento das seguintes views:

- `pg_stat_activity`;
- `pg_stat_database`;
- `pg_stat_user_tables`;
- `pg_stat_user_indexes`;
- `pg_stat_io`.

Procure compreender:

1. Qual é a finalidade de cada view?
2. Que tipo de informação ela disponibiliza?
3. Qual a diferença entre estatísticas da instância e estatísticas de uma tabela?
4. Como essas informações podem ajudar um administrador?
5. Existem diferenças entre as estatísticas coletadas e os dados efetivamente armazenados nas tabelas?

Depois, utilize o `psql` para consultar essas views.

Não é necessário interpretar todos os campos neste momento.

O objetivo é conhecer as principais fontes de informação disponíveis para acompanhar uma instância PostgreSQL.

---

## Dica

O PostgreSQL disponibiliza estatísticas internas que permitem acompanhar diferentes aspectos do funcionamento do banco.

Não confunda as views de estatísticas com as tabelas que armazenam os dados dos usuários.

As views administrativas apresentam informações sobre a atividade e o comportamento do servidor.

---

## Palavras-chave para pesquisa

- PostgreSQL monitoring
- PostgreSQL statistics views
- PostgreSQL pg_stat_activity
- PostgreSQL pg_stat_database
- PostgreSQL pg_stat_user_tables
- PostgreSQL pg_stat_io

---

## Ao concluir esta atividade você deverá ser capaz de:

- identificar as principais views de monitoramento;
- explicar a finalidade de cada uma;
- consultar estatísticas da instância;
- compreender a importância dessas informações para a administração.

---

## Checklist

- [x] Views administrativas pesquisadas.
- [x] `pg_stat_activity` consultada.
- [x] `pg_stat_database` consultada.
- [x] `pg_stat_user_tables` consultada.
- [x] `pg_stat_user_indexes` consultada.
- [x] `pg_stat_io` pesquisada.
- [x] Diferenças entre as informações compreendidas.
- [x] Diário de bordo atualizado.

---

# Atividade 2 - Monitorando conexões e consultas

Nível: Básico

Dificuldade: Moderada

Tempo estimado: 30 minutos

---

## Enunciado

Na Quinzena 12, você estudou os parâmetros relacionados às conexões e conheceu a view `pg_stat_activity`.

Agora vamos utilizá-la para investigar o comportamento de uma instância em funcionamento.

Pesquise como identificar:

- usuários conectados;
- databases acessados;
- quantidade de sessões;
- sessões ativas;
- sessões ociosas;
- consultas em execução;
- horário de início das consultas;
- tempo de duração das consultas.

Utilize a view `pg_stat_activity` para realizar a investigação.

Depois abra duas ou mais sessões utilizando o `psql`.

Execute consultas em diferentes sessões e observe como elas aparecem nas estatísticas.

Investigue também:

1. Qual é a diferença entre uma sessão ativa e uma sessão ociosa?
2. O que significa uma sessão estar em estado `idle in transaction`?
3. Como identificar há quanto tempo uma consulta está em execução?
4. Como identificar o usuário e o database associados a uma sessão?
5. Todas as conexões abertas estão necessariamente executando consultas?

Registre as consultas SQL utilizadas e os resultados encontrados.

---

## Dica

Observe especialmente os campos:

- `pid`;
- `usename`;
- `datname`;
- `application_name`;
- `state`;
- `query_start`;
- `state_change`;
- `query`.

Pesquise também a função `now()` e como calcular o tempo decorrido de uma consulta.

---

## Palavras-chave para pesquisa

- PostgreSQL pg_stat_activity
- PostgreSQL active sessions
- PostgreSQL idle connections
- PostgreSQL query monitoring
- PostgreSQL connection monitoring
- PostgreSQL idle in transaction

---

## Ao concluir esta atividade você deverá ser capaz de:

- monitorar sessões conectadas;
- identificar consultas em execução;
- diferenciar sessões ativas e ociosas;
- identificar o usuário e o database de cada sessão;
- interpretar informações básicas de atividade.

---

## Checklist

- [x] Sessões consultadas.
- [x] Usuários conectados identificados.
- [x] Databases identificados.
- [x] Sessões ativas identificadas.
- [x] Sessões ociosas identificadas.
- [x] Consultas em execução observadas.
- [x] Tempo de execução investigado.
- [x] Diário de bordo atualizado.

---

# Atividade 3 - Identificando consultas demoradas e bloqueios

Nível: Intermediário

Dificuldade: Moderada

Tempo estimado: 45 minutos

---

## Enunciado

Agora vamos investigar duas situações comuns na administração de bancos de dados:

- consultas que permanecem em execução por muito tempo;
- transações que ficam aguardando a liberação de recursos.

Primeiro, pesquise como identificar consultas demoradas utilizando `pg_stat_activity`.

Investigue:

1. Como identificar consultas que estão em execução?
2. Como calcular seu tempo de execução?
3. Como identificar consultas que estão aguardando algum recurso?
4. Como identificar o processo responsável por uma sessão?

Em seguida, vamos trabalhar com bloqueios.

Crie duas sessões utilizando o `psql`.

Em uma delas:

- inicie uma transação;
- execute uma operação que mantenha um bloqueio sobre uma tabela;
- mantenha a transação aberta.

Na segunda sessão, tente executar uma operação que dependa do bloqueio mantido pela primeira.

Observe o comportamento.

Pesquise como utilizar:

- `pg_stat_activity`;
- `pg_locks`;
- `pg_blocking_pids()`.

Depois responda:

1. Qual sessão está aguardando?
2. Qual sessão está mantendo o bloqueio?
3. Como identificar a relação entre as duas sessões?
4. O que acontece quando a transação responsável pelo bloqueio é encerrada?
5. Por que transações abertas por muito tempo podem prejudicar o funcionamento do banco?

Finalize a atividade encerrando corretamente as transações.

---

## Dica

Não confunda uma consulta demorada com uma consulta bloqueada.

Uma consulta pode estar demorando devido ao volume de dados processado, à espera por I/O ou a outros fatores.

Uma consulta bloqueada pode estar simplesmente aguardando outra transação liberar determinado recurso.

Investigue os dois cenários.

---

## Palavras-chave para pesquisa

- PostgreSQL locks
- PostgreSQL blocking queries
- PostgreSQL pg_locks
- PostgreSQL pg_blocking_pids
- PostgreSQL long running queries
- PostgreSQL transaction locks

---

## Ao concluir esta atividade você deverá ser capaz de:

- identificar consultas demoradas;
- identificar sessões bloqueadas;
- localizar a sessão responsável por um bloqueio;
- compreender a relação entre transações e concorrência;
- utilizar views administrativas para investigar problemas.

---

## Checklist

- [x] Consultas demoradas pesquisadas.
- [x] Duas sessões abertas.
- [x] Bloqueio reproduzido.
- [x] Sessão bloqueada identificada.
- [x] Sessão responsável pelo bloqueio identificada.
- [x] `pg_locks` pesquisada.
- [x] `pg_blocking_pids()` pesquisada.
- [x] Transações encerradas corretamente.
- [x] Diário de bordo atualizado.

---

# Atividade 4 - Entendendo MVCC e as tuplas mortas

Nível: Intermediário

Dificuldade: Moderada

Tempo estimado: 45 minutos

---

## Enunciado

Na Quinzena 12, você estudou a arquitetura interna do PostgreSQL e compreendeu como o banco utiliza memória, processos e arquivos de armazenamento.

Agora vamos aprofundar um conceito importante para entender a manutenção das tabelas: MVCC (Multi-Version Concurrency Control).

Pesquise como o PostgreSQL utiliza MVCC para controlar o acesso concorrente aos dados.

Procure compreender:

- versões de registros;
- transações;
- visibilidade dos dados;
- operações de INSERT;
- operações de UPDATE;
- operações de DELETE;
- tuplas mortas (*dead tuples*).

Depois responda:

1. O que significa MVCC?
2. Por que o PostgreSQL mantém diferentes versões de registros?
3. O que acontece internamente quando um registro é atualizado?
4. O que acontece quando um registro é excluído?
5. O que são tuplas mortas?
6. Por que essas tuplas precisam ser tratadas?
7. Qual é a relação entre MVCC e VACUUM?

Crie uma tabela de testes e execute operações de inserção, atualização e exclusão.

Observe as estatísticas da tabela antes e depois das operações.

Utilize `pg_stat_user_tables` para investigar as informações disponíveis.

Não tente excluir manualmente arquivos ou modificar estruturas internas do banco.

O objetivo é compreender por que o PostgreSQL precisa de mecanismos de manutenção.

---

## Dica

Uma operação de UPDATE no PostgreSQL não significa simplesmente sobrescrever os dados existentes.

O funcionamento do MVCC envolve versões de registros e regras de visibilidade associadas às transações.

Procure entender esse comportamento antes de estudar o VACUUM.

---

## Palavras-chave para pesquisa

- PostgreSQL MVCC
- PostgreSQL tuple versions
- PostgreSQL dead tuples
- PostgreSQL transaction visibility
- PostgreSQL UPDATE internals
- PostgreSQL DELETE internals

---

## Ao concluir esta atividade você deverá ser capaz de:

- explicar o conceito de MVCC;
- compreender como o PostgreSQL trabalha com versões de registros;
- explicar o que são tuplas mortas;
- compreender a relação entre MVCC e manutenção das tabelas.

---

## Checklist

- [x] MVCC pesquisado.
- [x] Funcionamento das transações compreendido.
- [x] Comportamento do UPDATE investigado.
- [x] Comportamento do DELETE investigado.
- [x] Conceito de tuplas mortas compreendido.
- [x] Tabela de testes criada.
- [x] Estatísticas observadas.
- [x] Diário de bordo atualizado.

---

# Atividade 5 - Conhecendo VACUUM e ANALYZE

Nível: Intermediário

Dificuldade: Moderada

Tempo estimado: 45 minutos

---

## Enunciado

Agora que você compreende o conceito de MVCC e sabe o que são tuplas mortas, vamos estudar os mecanismos utilizados pelo PostgreSQL para realizar a manutenção das tabelas.

Pesquise o funcionamento dos seguintes comandos:

- `VACUUM`;
- `VACUUM FULL`;
- `ANALYZE`;
- `VACUUM ANALYZE`.

Para cada um, investigue:

1. Qual é sua finalidade?
2. Quando deve ser utilizado?
3. O que acontece com as tuplas mortas?
4. Como o PostgreSQL trata o espaço utilizado pelas tabelas?
5. Qual é a diferença entre VACUUM e VACUUM FULL?
6. Qual é a finalidade do ANALYZE?
7. Como as estatísticas coletadas pelo ANALYZE ajudam o planejador de consultas?

Depois utilize a tabela criada na atividade anterior.

Execute operações de atualização e exclusão para produzir tuplas mortas.

Observe as estatísticas antes e depois de executar VACUUM.

Execute também ANALYZE e investigue as informações atualizadas.

Não é necessário executar VACUUM FULL em tabelas grandes.

Se desejar experimentar esse comando, utilize somente uma tabela pequena de laboratório.

---

## Dica

Não confunda liberar espaço internamente com devolver espaço ao sistema operacional.

O VACUUM convencional e o VACUUM FULL possuem comportamentos diferentes.

O VACUUM FULL reescreve a tabela e exige um bloqueio mais restritivo, podendo causar indisponibilidade de acesso à tabela durante sua execução.

Também não confunda VACUUM com ANALYZE.

Um atua na manutenção das estruturas e no tratamento das tuplas mortas; o outro coleta estatísticas utilizadas pelo planejador de consultas.

---

## Palavras-chave para pesquisa

- PostgreSQL VACUUM
- PostgreSQL VACUUM FULL
- PostgreSQL ANALYZE
- PostgreSQL VACUUM ANALYZE
- PostgreSQL table bloat
- PostgreSQL query planner statistics

---

## Ao concluir esta atividade você deverá ser capaz de:

- explicar a finalidade do VACUUM;
- diferenciar VACUUM e VACUUM FULL;
- compreender a finalidade do ANALYZE;
- identificar a importância da manutenção das tabelas;
- compreender como as estatísticas ajudam o planejador de consultas.

---

## Checklist

- [x] VACUUM pesquisado.
- [x] VACUUM FULL pesquisado.
- [x] ANALYZE pesquisado.
- [x] Diferenças entre os comandos compreendidas.
- [x] Operações de atualização e exclusão realizadas.
- [x] VACUUM executado.
- [x] ANALYZE executado.
- [x] Estatísticas comparadas.
- [x] Diário de bordo atualizado.

---

# Atividade 6 - Conhecendo o autovacuum

Nível: Intermediário

Dificuldade: Moderada

Tempo estimado: 30 minutos

---

## Enunciado

Na atividade anterior, você executou manualmente operações de VACUUM e ANALYZE.

Entretanto, o PostgreSQL possui um mecanismo que automatiza parte dessas tarefas: o autovacuum.

Pesquise como funciona esse mecanismo.

Investigue:

- autovacuum launcher;
- autovacuum worker;
- condições que disparam o autovacuum;
- vacuum threshold;
- vacuum scale factor;
- analyze threshold;
- analyze scale factor;
- configurações por tabela.

Depois responda:

1. Qual é a finalidade do autovacuum?
2. Qual é a responsabilidade do autovacuum launcher?
3. Qual é a responsabilidade do autovacuum worker?
4. Como o PostgreSQL identifica tabelas que precisam de manutenção?
5. O autovacuum executa somente VACUUM?
6. É possível configurar parâmetros diferentes para tabelas específicas?
7. O que pode acontecer quando o autovacuum não consegue acompanhar o volume de alterações?

Utilize as views administrativas para investigar as informações disponíveis sobre as tabelas.

Verifique também os parâmetros relacionados ao autovacuum na sua instância.

Não altere os parâmetros nesta atividade.

O objetivo é compreender como o PostgreSQL realiza a manutenção automática e por que esse mecanismo é importante.

---

## Dica

O autovacuum não executa suas operações em intervalos fixos para todas as tabelas.

A necessidade de manutenção depende das estatísticas e dos limites configurados.

Pesquise como o PostgreSQL calcula esses limites.

---

## Palavras-chave para pesquisa

- PostgreSQL autovacuum
- PostgreSQL autovacuum launcher
- PostgreSQL autovacuum worker
- PostgreSQL autovacuum threshold
- PostgreSQL vacuum scale factor
- PostgreSQL autovacuum configuration

---

## Ao concluir esta atividade você deverá ser capaz de:

- explicar o funcionamento do autovacuum;
- identificar seus principais processos;
- compreender os critérios que disparam a manutenção automática;
- consultar os parâmetros relacionados;
- compreender a importância do autovacuum para a manutenção da instância.

---

## Checklist

- [x] Autovacuum pesquisado.
- [x] Launcher identificado.
- [x] Worker identificado.
- [x] Parâmetros de configuração pesquisados.
- [x] Critérios de execução compreendidos.
- [x] Estatísticas das tabelas consultadas.
- [x] Configurações por tabela pesquisadas.
- [x] Diário de bordo atualizado.

---

# Atividade 7 - Investigando os logs e eventos de manutenção

Nível: Intermediário

Dificuldade: Moderada

Tempo estimado: 30 minutos

---

## Enunciado

Na Quinzena 12, você aprendeu a localizar os logs do PostgreSQL e conheceu os principais parâmetros de logging.

Agora vamos utilizar esse conhecimento para investigar eventos relacionados à manutenção e ao funcionamento da instância.

Pesquise como identificar mensagens relacionadas a:

- inicialização e encerramento do serviço;
- execução de VACUUM;
- execução de autovacuum;
- erros durante operações de manutenção;
- consultas demoradas;
- sessões encerradas;
- problemas relacionados a conexões.

Investigue os parâmetros:

- `log_autovacuum_min_duration`;
- `log_min_duration_statement`;
- `log_connections`;
- `log_disconnections`.

Para cada parâmetro, identifique:

1. Qual é sua finalidade?
2. Qual é o valor atual?
3. A alteração exige reload ou restart?
4. Que tipo de informação pode ser encontrada nos logs?

Depois consulte os logs do PostgreSQL no Rocky Linux.

Identifique se existem registros de atividades de autovacuum e procure compreender as mensagens encontradas.

Não é necessário modificar os parâmetros nesta atividade.

---

## Dica

A ausência de mensagens de autovacuum não significa necessariamente que o mecanismo não esteja funcionando.

A geração dessas mensagens depende da configuração de logging e das condições estabelecidas para seu registro.

Observe também que a localização dos logs depende da configuração da instância e da forma como o serviço foi instalado.

---

## Palavras-chave para pesquisa

- PostgreSQL log_autovacuum_min_duration
- PostgreSQL autovacuum logs
- PostgreSQL logging configuration
- PostgreSQL log_min_duration_statement
- Rocky Linux journalctl
- PostgreSQL maintenance logs

---

## Ao concluir esta atividade você deverá ser capaz de:

- identificar registros relacionados à manutenção;
- consultar mensagens de autovacuum;
- compreender os parâmetros de logging relacionados;
- utilizar logs para investigar o comportamento da instância.

---

## Checklist

- [x] Parâmetros de logging pesquisados.
- [x] Valores atuais identificados.
- [x] Necessidade de reload ou restart pesquisada.
- [x] Logs consultados.
- [x] Mensagens de manutenção investigadas.
- [x] Eventos de autovacuum pesquisados.
- [x] Diário de bordo atualizado.

---

# Atividade 8 - Conhecendo as estatísticas de I/O e utilização do banco

Nível: Intermediário

Dificuldade: Moderada

Tempo estimado: 30 minutos

---

## Enunciado

Na Quinzena 12, você estudou o funcionamento do WAL, dos checkpoints e da memória compartilhada.

Agora vamos investigar como o PostgreSQL disponibiliza informações sobre operações de leitura e escrita.

Pesquise a view `pg_stat_io`.

Investigue:

- operações de leitura;
- operações de escrita;
- operações de extensão;
- operações de sincronização;
- quantidade de blocos processados;
- estatísticas por tipo de backend;
- estatísticas por contexto de I/O.

Pesquise também a view `pg_stat_database` e identifique informações relacionadas a:

- blocos lidos;
- blocos encontrados em cache;
- transações executadas;
- operações de leitura e escrita;
- conflitos e deadlocks.

Depois execute algumas operações no banco de dados e compare as estatísticas antes e depois.

Responda:

1. O que é I/O?
2. Qual é a diferença entre leitura em cache e leitura em disco?
3. O que significa um bloco ser encontrado em cache?
4. Como as estatísticas de I/O podem ajudar na investigação de problemas?
5. Por que essas informações não devem ser analisadas isoladamente?

Não é necessário realizar otimizações nesta atividade.

O objetivo é aprender a interpretar informações básicas sobre a utilização dos recursos do banco.

---

## Dica

O PostgreSQL 18 disponibiliza a view `pg_stat_io` para acompanhar estatísticas de I/O.

Também é importante conhecer a diferença entre estatísticas de I/O e estatísticas de checkpoints.

Consulte a documentação específica da versão 18, evitando materiais antigos que apresentem a organização das estatísticas de versões anteriores.

---

## Palavras-chave para pesquisa

- PostgreSQL pg_stat_io
- PostgreSQL I/O statistics
- PostgreSQL shared buffers
- PostgreSQL cache hit ratio
- PostgreSQL pg_stat_database
- PostgreSQL checkpoint statistics

---

## Ao concluir esta atividade você deverá ser capaz de:

- explicar o conceito de I/O;
- consultar estatísticas de leitura e escrita;
- interpretar informações básicas de `pg_stat_io`;
- compreender a diferença entre leitura em cache e leitura em disco;
- utilizar estatísticas para investigar o comportamento do banco.

---

## Checklist

- [x] Conceito de I/O pesquisado.
- [x] `pg_stat_io` pesquisada.
- [x] `pg_stat_database` consultada.
- [x] Estatísticas de leitura investigadas.
- [x] Estatísticas de escrita investigadas.
- [x] Diferença entre cache e disco compreendida.
- [x] Estatísticas antes e depois comparadas.
- [x] Diário de bordo atualizado.

---

# Atividade 9 - Conhecendo as versões e o processo de atualização do PostgreSQL

Nível: Intermediário

Dificuldade: Moderada

Tempo estimado: 30 minutos

---

## Enunciado

Agora vamos estudar como funciona o versionamento e o processo de atualização do PostgreSQL.

Até aqui utilizamos o PostgreSQL 18 como referência.

Entretanto, o PostgreSQL recebe atualizações periódicas, tanto para correções quanto para a introdução de novas funcionalidades.

Pesquise como o PostgreSQL organiza suas versões.

Investigue:

- versões principais (*major versions*);
- versões menores (*minor releases*);
- correções de segurança;
- correções de bugs;
- compatibilidade entre versões;
- ciclo de suporte das versões.

Depois responda:

1. Qual é a diferença entre uma versão principal e uma versão menor?
2. Uma atualização menor exige migração dos arquivos de dados?
3. Uma atualização entre versões principais exige procedimentos adicionais?
4. Por que é importante acompanhar as atualizações disponibilizadas?
5. Como identificar a versão instalada?
6. Como verificar se existem atualizações disponíveis no Rocky Linux?
7. Quais cuidados devem ser tomados antes de atualizar uma instância?

Investigue também como o PostgreSQL é distribuído no Rocky Linux.

Identifique:

- origem dos pacotes instalados;
- repositório utilizado;
- pacotes relacionados ao servidor;
- versão atualmente instalada;
- serviço responsável pela instância.

Não execute a atualização nesta atividade.

O objetivo é compreender o versionamento e preparar o ambiente para a atividade prática seguinte.

---

## Dica

No PostgreSQL, uma atualização menor dentro da mesma versão principal normalmente preserva a compatibilidade dos arquivos de dados.

Já uma atualização entre versões principais pode exigir procedimentos específicos, como `pg_upgrade` ou exportação e importação dos dados.

Não confunda a atualização dos pacotes com a migração de uma instância entre versões principais.

---

## Palavras-chave para pesquisa

- PostgreSQL versioning policy
- PostgreSQL minor release
- PostgreSQL major version
- PostgreSQL release notes
- Rocky Linux PostgreSQL packages
- PostgreSQL PGDG repository
- PostgreSQL update

---

## Ao concluir esta atividade você deverá ser capaz de:

- diferenciar versões principais e menores;
- identificar a versão instalada;
- identificar a origem dos pacotes;
- compreender as diferenças entre os processos de atualização;
- identificar os cuidados necessários antes de atualizar.

---

## Checklist

- [ ] Política de versionamento pesquisada.
- [ ] Diferença entre major e minor compreendida.
- [ ] Versão instalada identificada.
- [ ] Repositório utilizado identificado.
- [ ] Pacotes instalados investigados.
- [ ] Processo de atualização pesquisado.
- [ ] Cuidados antes da atualização registrados.
- [ ] Diário de bordo atualizado.

---

# Atividade 10 - Atualizando o PostgreSQL 18 no Rocky Linux

Nível: Intermediário

Dificuldade: Moderada

Tempo estimado: 45 minutos

---

## Enunciado

Agora vamos realizar uma atualização do PostgreSQL em ambiente de laboratório.

O objetivo é praticar o procedimento de atualização de uma versão menor do PostgreSQL 18.

Antes de começar, verifique a versão instalada.

Utilize o PostgreSQL e o sistema operacional para identificar:

- versão do servidor;
- versão dos pacotes instalados;
- repositório utilizado;
- estado atual do serviço.

Antes de atualizar:

1. Consulte as notas de versão (*release notes*).
2. Verifique se existe uma atualização menor disponível.
3. Identifique os pacotes que serão atualizados.
4. Faça um backup dos bancos de dados de teste.
5. Registre a versão original.
6. Verifique o procedimento recomendado para o repositório utilizado.

Depois execute a atualização utilizando o gerenciador de pacotes do Rocky Linux.

Utilize o `dnf` para consultar e atualizar os pacotes.

Após a atualização:

- verifique novamente a versão instalada;
- confirme se o serviço está em funcionamento;
- verifique se os databases continuam acessíveis;
- execute consultas de teste;
- consulte os logs;
- confirme se as aplicações conseguem estabelecer conexões.

Registre todo o procedimento no diário de bordo.

Não realize atualização entre versões principais nesta atividade.

---

## Dica

No Rocky Linux, a atualização dos pacotes é realizada por meio do `dnf`.

Pesquise como utilizar:

- `dnf check-update`;
- `dnf list installed`;
- `dnf info`;
- `dnf update`.

Atenção: os nomes dos pacotes e serviços podem variar conforme a origem da instalação.

Se estiver utilizando os pacotes do repositório PGDG, identifique os pacotes correspondentes à versão 18.

Não utilize comandos genéricos de atualização sem verificar quais pacotes serão modificados.

Uma atualização menor normalmente preserva os arquivos de dados, mas os novos binários precisam ser carregados pelo serviço. Siga o procedimento de reinicialização recomendado para a instalação.

---

## Palavras-chave para pesquisa

- Rocky Linux dnf update
- PostgreSQL 18 minor upgrade
- PostgreSQL PGDG packages
- PostgreSQL release notes
- PostgreSQL systemctl restart
- PostgreSQL version verification
- PostgreSQL backup before upgrade

---

## Ao concluir esta atividade você deverá ser capaz de:

- verificar atualizações disponíveis;
- identificar os pacotes do PostgreSQL;
- preparar um ambiente antes da atualização;
- realizar uma atualização menor;
- verificar a versão após a atualização;
- validar o funcionamento da instância.

---

## Checklist

- [ ] Versão original registrada.
- [ ] Pacotes instalados identificados.
- [ ] Atualização disponível verificada.
- [ ] Release notes consultadas.
- [ ] Backup realizado.
- [ ] Pacotes atualizados.
- [ ] Serviço verificado.
- [ ] Nova versão confirmada.
- [ ] Databases acessíveis.
- [ ] Consultas de teste executadas.
- [ ] Logs consultados.
- [ ] Diário de bordo atualizado.

---

# Atividade 11 - Planejando uma atualização entre versões principais

Nível: Intermediário

Dificuldade: Moderada

Tempo estimado: 45 minutos

---

## Enunciado

Na atividade anterior, você realizou uma atualização menor do PostgreSQL.

Agora vamos estudar uma operação mais complexa: a atualização entre versões principais.

Por exemplo:

- PostgreSQL 17 para PostgreSQL 18;
- PostgreSQL 18 para uma versão principal futura.

Diferentemente de uma atualização menor, esse procedimento pode exigir a migração dos dados para um novo formato de armazenamento.

Pesquise as estratégias disponíveis:

- `pg_upgrade`;
- `pg_dump`;
- `pg_restore`.

Para cada estratégia, investigue:

1. Como funciona?
2. Quais são suas vantagens?
3. Quais são suas limitações?
4. Como são tratados os arquivos de dados?
5. Qual é o impacto sobre o tempo de indisponibilidade?
6. Quais cuidados devem ser tomados com extensões?

Depois elabore um procedimento de atualização entre duas versões principais do PostgreSQL.

O planejamento deverá contemplar:

- identificação das versões de origem e destino;
- levantamento das extensões instaladas;
- verificação de compatibilidade das aplicações;
- backup completo;
- estratégia de atualização;
- planejamento da indisponibilidade;
- validação dos dados;
- atualização das estatísticas;
- estratégia de retorno em caso de falha.

Não é necessário executar uma migração real.

O objetivo é compreender o processo e saber quais etapas devem ser planejadas antes de uma atualização entre versões principais.

---

## Dica

O `pg_upgrade` permite atualizar um cluster PostgreSQL entre versões principais sem precisar realizar uma exportação e importação completa de todos os dados.

Entretanto, existem requisitos e procedimentos específicos.

Pesquise também as opções de execução do `pg_upgrade`, como os modos `copy` e `link`.

Não considere o backup uma etapa opcional.

Uma atualização precisa ter uma estratégia de recuperação caso alguma validação falhe.

---

## Palavras-chave para pesquisa

- PostgreSQL major upgrade
- PostgreSQL pg_upgrade
- PostgreSQL pg_dump
- PostgreSQL pg_restore
- PostgreSQL upgrade compatibility
- PostgreSQL extension compatibility
- PostgreSQL upgrade rollback
- PostgreSQL upgrade downtime

---

## Ao concluir esta atividade você deverá ser capaz de:

- diferenciar atualizações menores e principais;
- explicar as estratégias de atualização;
- compreender a finalidade do `pg_upgrade`;
- identificar os principais riscos de uma migração;
- elaborar um planejamento básico de atualização.

---

## Checklist

- [ ] Atualização entre versões principais pesquisada.
- [ ] `pg_upgrade` pesquisado.
- [ ] `pg_dump` e `pg_restore` pesquisados.
- [ ] Estratégias comparadas.
- [ ] Compatibilidade das extensões considerada.
- [ ] Backup incluído no planejamento.
- [ ] Indisponibilidade considerada.
- [ ] Validação pós-atualização planejada.
- [ ] Estratégia de retorno documentada.
- [ ] Diário de bordo atualizado.

---

# Distribuição sugerida dos 15 dias

A distribuição abaixo é uma referência. Se uma atividade exigir mais pesquisa, avance no seu próprio ritmo, mantendo a dedicação aproximada de 30 minutos por dia.

| Dia | Atividade |
|---|---|
| 1 | Atividade 1 - Ferramentas de monitoramento |
| 2 | Atividade 2 - Monitoramento de conexões |
| 3 | Atividade 3 - Consultas demoradas e bloqueios |
| 4 | Atividade 3 - Investigação de bloqueios |
| 5 | Atividade 4 - MVCC e tuplas mortas |
| 6 | Atividade 5 - VACUUM e ANALYZE |
| 7 | Atividade 6 - Autovacuum |
| 8 | Atividade 7 - Logs e eventos de manutenção |
| 9 | Atividade 8 - Estatísticas de I/O |
| 10 | Atividade 9 - Versionamento do PostgreSQL |
| 11 | Atividade 10 - Preparação para atualização |
| 12 | Atividade 10 - Atual






# Quinzena 13 - Manutenção, monitoramento e atualização do PostgreSQL



### Atividade 1 - Conhecendo as ferramentas de monitoramento do PostgreSQL


1. Verificando o serviço PostgreSQL

```text


[wsantos@localhost ~]$ su
Senha: 
[root@localhost wsantos]# systemctl status postgresql-17
● postgresql-17.service - PostgreSQL 17 database server
     Loaded: loaded (/usr/lib/systemd/system/postgresql-17.service; enabled; pr>
     Active: active (running) since Thu 2026-12-03 16:08:39 -03; 2h 53min ago
       Docs: https://www.postgresql.org/docs/17/static/
    Process: 961 ExecStartPre=/usr/pgsql-17/bin/postgresql-17-check-db-dir ${PG>
   Main PID: 975 (postgres)
      Tasks: 7 (limit: 10515)
     Memory: 4.6M (peak: 29.9M)
        CPU: 701ms
     CGroup: /system.slice/postgresql-17.service
             ├─ 975 /usr/pgsql-17/bin/postgres -D /var/lib/pgsql/17/data/
             ├─1036 "postgres: logger "
             ├─1050 "postgres: checkpointer "
             ├─1051 "postgres: background writer "
             ├─1539 "postgres: walwriter "
             ├─1540 "postgres: autovacuum launcher "
             └─1541 "postgres: logical replication launcher "

dez 03 16:08:37 localhost.localdomain systemd[1]: Starting PostgreSQL 17 databa>
dez 03 16:08:38 localhost.localdomain postgres[975]: 2026-12-03 16:08:38.181 -0>
dez 03 16:08:38 localhost.localdomain postgres[975]: 2026-12-03 16:08:38.181 -0>
dez 03 16:08:39 localhost.localdomain systemd[1]: Started PostgreSQL 17 databas>
lines 1-22/22 (END)

```


2. Entrando no PostgreSQL

```text
[root@localhost wsantos]# sudo -u postgres psql -d appdb 
psql (17.11)
Digite "help" para obter ajuda.

appdb=#

```

3.Identificando a versão do sgbd

```text
appdb=# SELECT version();
                                                  version                       
                            
--------------------------------------------------------------------------------
----------------------------
 PostgreSQL 17.11 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 11.5.0 20240719 
(Red Hat 11.5.0-14), 64-bit
(1 linha)

appdb=# 

```

4. Identificando o banco no qual estou conectado.

```text
appdb=# SELECT current_database();
 current_database 
------------------
 appdb
(1 linha)

appdb=# 
```

5. Identificando o usuário atual da conexão
   
```text

appdb=# SELECT current_user;
 current_user 
--------------
 postgres

```


Esses três comandos são importantes porque eu como administrador preciso saber em qual ambiente estou trabalhando antes de executar qualquer operação.


6. Consultando pg_stat_activity
   
```text
appdb=# SELECT * FROM pg_stat_activity;
 datid | datname |  pid  | leader_pid | usesysid | usename  | application_name |
 client_addr | client_hostname | client_port |         backend_start         |  
        xact_start           |          query_start          |         state_cha
nge          | wait_event_type |     wait_event      | state  | backend_xid | ba
ckend_xmin | query_id |              query              |         backend_type  
       
-------+---------+-------+------------+----------+----------+------------------+
-------------+-----------------+-------------+-------------------------------+--
-----------------------------+-------------------------------+------------------
-------------+-----------------+---------------------+--------+-------------+---
-----------+----------+---------------------------------+-----------------------
-------
 24577 | appdb   | 14485 |            |       10 | postgres | psql             |
             |                 |          -1 | 2026-12-03 19:06:45.631341-03 | 2
026-12-03 19:18:10.960827-03 | 2026-12-03 19:18:10.960827-03 | 2026-12-03 19:18:
10.960927-03 |                 |                     | active |             |   
       807 |          | SELECT * FROM pg_stat_activity; | client backend
       |         |  1540 |            |          |          |                  |
             |                 |             | 2026-12-03 16:08:39.803593-03 |  
                             |                               |                  
             | Activity        | AutovacuumMain      |        |             |   
           |          |                                 | autovacuum launcher
       |         |  1541 |            |       10 | postgres |                  |
             |                 |             | 2026-12-03 16:08:39.804315-03 |  
                             |                               |                  
             | Activity        | LogicalLauncherMain |        |             |   
           |          |                                 | logical replication la
uncher
       |         |  1050 |            |          |          |                  |
             |                 |             | 2026-12-03 16:08:38.223602-03 |  
                             |                               |                  
--Mais--

```

7. Consultando pg_stat_database

```text
appdb=# SELECT * FROM pg_stat_database;
 datid |   datname   | numbackends | xact_commit | xact_rollback | blks_read | b
lks_hit | tup_returned | tup_fetched | tup_inserted | tup_updated | tup_deleted 
| conflicts | temp_files | temp_bytes | deadlocks | checksum_failures | checksum
_last_failure | blk_read_time | blk_write_time | session_time | active_time | id
le_in_transaction_time | sessions | sessions_abandoned | sessions_fatal | sessio
ns_killed | stats_reset 
-------+-------------+-------------+-------------+---------------+-----------+--
--------+--------------+-------------+--------------+-------------+-------------
+-----------+------------+------------+-----------+-------------------+---------
--------------+---------------+----------------+--------------+-------------+---
-----------------------+----------+--------------------+----------------+-------
----------+-------------
     0 |             |           0 |           0 |             0 |        10 |  
    268 |           93 |          62 |            0 |           0 |           0 
|         0 |          0 |          0 |         0 |                   |         
              |             0 |              0 |            0 |           0 |   
                     0 |        0 |                  0 |              0 |       
        0 | 
     5 | postgres    |           0 |           0 |             0 |         0 |  
      0 |            0 |           0 |            0 |           0 |           0 
|         0 |          0 |          0 |         0 |                   |         
              |             0 |              0 |            0 |           0 |   
                     0 |        0 |                  0 |              0 |       
        0 | 
 16388 | laboratorio |           0 |           0 |             0 |         0 |  
      0 |            0 |           0 |            0 |           0 |           0 
|         0 |          0 |          0 |         0 |                   |         
              |             0 |              0 |            0 |           0 |   
                     0 |        0 |                  0 |              0 |       
        0 | 
     1 | template1   |           0 |           0 |             0 |         0 |  
      0 |            0 |           0 |            0 |           0 |           0 
|         0 |          0 |          0 |         0 |                   |         
              |             0 |              0 |            0 |           0 |   
                     0 |        0 |                  0 |              0 |       
        0 | 
     4 | template0   |           0 |           0 |             0 |         0 |  
      0 |            0 |           0 |            0 |           0 |           0 
|         0 |          0 |          0 |         0 |                   |         
              |             0 |              0 |            0 |           0 |   
                     0 |        0 |                  0 |              0 |       
        0 | 
 24577 | appdb       |           1 |          35 |             0 |       143 |  
   2959 |        14551 |        1210 |            0 |           0 |           0 
|         0 |          0 |          0 |         0 |                   |         
              |             0 |              0 |   685406.248 |      46.745 |   
                     0 |        1 |                  0 |              0 |       
        0 | 
(6 linhas)

appdb=# 

```

8. Consultando pg_stat_user_tables
   
```text
appdb=# SELECT * FROM pg_stat_user_tables;
 relid | schemaname | relname | seq_scan | last_seq_scan | seq_tup_read | idx_sc
an | last_idx_scan | idx_tup_fetch | n_tup_ins | n_tup_upd | n_tup_del | n_tup_h
ot_upd | n_tup_newpage_upd | n_live_tup | n_dead_tup | n_mod_since_analyze | n_i
ns_since_vacuum | last_vacuum | last_autovacuum | last_analyze | last_autoanalyz
e | vacuum_count | autovacuum_count | analyze_count | autoanalyze_count 
-------+------------+---------+----------+---------------+--------------+-------
---+---------------+---------------+-----------+-----------+-----------+--------
-------+-------------------+------------+------------+---------------------+----
----------------+-------------+-----------------+--------------+----------------
--+--------------+------------------+---------------+-------------------
 24580 | app        | pessoas |        0 |               |            0 |       
 0 |               |             0 |         0 |         0 |         0 |        
     0 |                 0 |          0 |          0 |                   0 |    
              0 |             |                 |              |                
  |            0 |                0 |             0 |                 0
(1 linha)

appdb=# 

   ```

10.Consultando pg_stat_user_indexes

```text
appdb=# SELECT * FROM pg_stat_user_indexes;
 relid | indexrelid | schemaname | relname |     indexrelname     | idx_scan | l
ast_idx_scan | idx_tup_read | idx_tup_fetch 
-------+------------+------------+---------+----------------------+----------+--
-------------+--------------+---------------
 24580 |      24585 | app        | pessoas | pessoas_pkey         |        0 |  
             |            0 |             0
 24580 |      24587 | app        | pessoas | pessoas_email_unique |        0 |  
             |            0 |             0
(2 linhas)

appdb=# 

   ```

11. Consultando pg_stat_io

 ```text


appdb=# SELECT * FROM pg_stat_io;
    backend_type     |    object     |  context  | reads | read_time | writes | 
write_time | writebacks | writeback_time | extends | extend_time | op_bytes | hi
ts | evictions | reuses | fsyncs | fsync_time |          stats_reset          
---------------------+---------------+-----------+-------+-----------+--------+-
-----------+------------+----------------+---------+-------------+----------+---
---+-----------+--------+--------+------------+-------------------------------
 client backend      | relation      | bulkread  |     0 |         0 |      0 | 
         0 |          0 |              0 |         |             |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 client backend      | relation      | bulkwrite |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 client backend      | relation      | normal    |   196 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 | 26
13 |         0 |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 client backend      | relation      | vacuum    |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 client backend      | temp relation | normal    |     0 |         0 |      0 | 
         0 |            |                |       0 |           0 |     8192 |   
 0 |         0 |        |        |            | 2026-12-03 16:08:39.763678-03
 autovacuum launcher | relation      | bulkread  |     0 |         0 |      0 | 
         0 |          0 |              0 |         |             |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 autovacuum launcher | relation      | normal    |     0 |         0 |      0 | 
         0 |          0 |              0 |         |             |     8192 |   
 0 |         0 |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 autovacuum worker   | relation      | bulkread  |     0 |         0 |      0 | 
         0 |          0 |              0 |         |             |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 autovacuum worker   | relation      | normal    |     2 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 | 20
91 |         0 |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 autovacuum worker   | relation      | vacuum    |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 background worker   | relation      | bulkread  |     0 |         0 |      0 | 
         0 |          0 |              0 |         |             |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 background worker   | relation      | bulkwrite |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 background worker   | relation      | normal    |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 background worker   | relation      | vacuum    |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 background worker   | temp relation | normal    |     0 |         0 |      0 | 
         0 |            |                |       0 |           0 |     8192 |   
 0 |         0 |        |        |            | 2026-12-03 16:08:39.763678-03
 walsender           | relation      | bulkread  |     0 |         0 |      0 | 
         0 |          0 |              0 |         |             |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 walsender           | relation      | bulkwrite |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 walsender           | relation      | normal    |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 walsender           | relation      | vacuum    |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 walsender           | temp relation | normal    |     0 |         0 |      0 | 
         0 |            |                |       0 |           0 |     8192 |   
 0 |         0 |        |        |            | 2026-12-03 16:08:39.763678-03
 slotsync worker     | relation      | bulkread  |     0 |         0 |      0 | 
         0 |          0 |              0 |         |             |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 slotsync worker     | relation      | bulkwrite |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 slotsync worker     | relation      | normal    |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 slotsync worker     | relation      | vacuum    |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 slotsync worker     | temp relation | normal    |     0 |         0 |      0 | 
         0 |            |                |       0 |           0 |     8192 |   
 0 |         0 |        |        |            | 2026-12-03 16:08:39.763678-03
 standalone backend  | relation      | bulkread  |     0 |         0 |      0 | 
         0 |          0 |              0 |         |             |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 standalone backend  | relation      | bulkwrite |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 standalone backend  | relation      | normal    |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 standalone backend  | relation      | vacuum    |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 background writer   | relation      | normal    |       |           |      0 | 
         0 |          0 |              0 |         |             |     8192 |   
   |           |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 checkpointer        | relation      | normal    |       |           |      0 | 
         0 |          0 |              0 |         |             |     8192 |   
   |           |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 startup             | relation      | bulkread  |     0 |         0 |      0 | 
         0 |          0 |              0 |         |             |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 startup             | relation      | bulkwrite |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 startup             | relation      | normal    |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 startup             | relation      | vacuum    |     0 |         0 |      0 | 
         0 |          0 |              0 |       0 |           0 |     8192 |   
 0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
(35 linhas)

appdb=# 

```

12. Importante


a. Qual é a finalidade de cada view?
- pg_stat_activity: acompanhar sessões, conexões e consultas em execução.
- pg_stat_database: acompanhar estatísticas gerais de cada banco.
- pg_stat_user_tables: acompanhar operações e estatísticas das tabelas dos usuários.
- pg_stat_user_indexes: acompanhar a utilização dos índices.
- pg_stat_io: acompanhar operações de entrada e saída do PostgreSQL.


  
b. Que tipo de informação cada view disponibiliza?

Informações sobre conexões, consultas, transações, operações nas tabelas, utilização de índices e operações de leitura e escrita.


c. Qual a diferença entre estatísticas da instância e estatísticas de uma tabela?

As estatísticas da instância permitem acompanhar o comportamento geral do servidor ou de seus bancos e processos. As estatísticas de tabela permitem observar o comportamento de tabelas específicas.


d. Como essas informações ajudam o administrador?

Permitem identificar consultas demoradas, acompanhar conexões, investigar possíveis gargalos, verificar a utilização dos índices e observar operações de leitura e escrita.


e. Existem diferenças entre estatísticas coletadas e dados efetivamente armazenados?

Sim. Os dados armazenados são os registros reais das tabelas. As estatísticas são informações coletadas pelo PostgreSQL para auxiliar o monitoramento e podem ser acumuladas, estimadas ou apresentar algum atraso em relação à atividade real.




# Atividade 2 - Monitorando conexões e consultas


1. Acessando o PostgreSQL

   ```text
   [root@localhost wsantos]# sudo -u postgres psql
psql (17.11)
Digite "help" para obter ajuda.

   ```

2 Investigando as sessões conectadas

   ```text
postgres=# SELECT
    pid,
    usename,
    datname,
    application_name,
    state
FROM pg_stat_activity;
 pid  | usename  | datname  | application_name | state  
------+----------+----------+------------------+--------
 3742 | postgres | postgres | psql             | active
 1048 |          |          |                  | 
 1049 | postgres |          |                  | 
 1040 |          |          |                  | 
 1047 |          |          |                  | 
 1041 |          |          |                  | 
(6 linhas)

postgres=#

```


2.1 Identificando os usuários conectados


   ```text
postgres=# SELECT DISTINCT usename
FROM pg_stat_activity;
 usename  
----------
 
 postgres
(2 linhas)

postgres=# 


   ```

O DISTINCT evita que o mesmo usuário apareça repetidamente.


2.2 Identificando os databases acessados


```text
postgres=# SELECT DISTINCT datname
FROM pg_stat_activity;
 datname  
----------
 
 postgres
(2 linhas)

postgres=#

```


2.3 Contando a quantidade de sessões


```text

postgres=# SELECT COUNT(*) AS total_sessoes
FROM pg_stat_activity;
 total_sessoes 
---------------
             6
(1 linha)

postgres=# 


```


2.4 Identificando sessões por estado

```text
postgres=# SELECT
    state,
    COUNT(*) AS quantidade
FROM pg_stat_activity
GROUP BY state;
 state  | quantidade 
--------+------------
        |          5
 active |          1
(2 linhas)

postgres=# 


```

3. Identificando consultas em execução

```text

postgres=# SELECT
    pid,
    usename,
    datname,
    state,
    query
FROM pg_stat_activity
WHERE state = 'active';
 pid  | usename  | datname  | state  |          query          
------+----------+----------+--------+-------------------------
 3742 | postgres | postgres | active | SELECT                 +
      |          |          |        |     pid,               +
      |          |          |        |     usename,           +
      |          |          |        |     datname,           +
      |          |          |        |     state,             +
      |          |          |        |     query              +
      |          |          |        | FROM pg_stat_activity  +
      |          |          |        | WHERE state = 'active';
(1 linha)

postgres=# 


```


4. Identificando o horário de início das consultas

```text


postgres=# SELECT
    pid,
    usename,
    datname,
    state,
    query_start,
    query
FROM pg_stat_activity
WHERE state = 'active';
 pid  | usename  | datname  | state  |          query_start          |          
query          
------+----------+----------+--------+-------------------------------+----------
---------------
 3742 | postgres | postgres | active | 2026-12-04 15:36:25.696698-03 | SELECT   
              +
      |          |          |        |                               |     pid, 
              +
      |          |          |        |                               |     usena
me,           +
      |          |          |        |                               |     datna
me,           +
      |          |          |        |                               |     state
,             +
      |          |          |        |                               |     query
_start,       +
      |          |          |        |                               |     query
              +
      |          |          |        |                               | FROM pg_s
tat_activity  +
      |          |          |        |                               | WHERE sta
te = 'active';
(1 linha)

postgres=# 


```

O campo query_start informa quando a consulta atual começou.


5. Calculando o tempo de execução


```text


postgres=# SELECT
    pid,
    usename,
    datname,
    state,
    query_start,
    now() - query_start AS tempo_execucao,
    query
FROM pg_stat_activity
WHERE state = 'active';
 pid  | usename  | datname  | state  |          query_start          | tempo_exe
cucao |                   query                    
------+----------+----------+--------+-------------------------------+----------
------+--------------------------------------------
 3742 | postgres | postgres | active | 2026-12-04 15:38:35.453561-03 | 00:00:00 
      | SELECT                                    +
      |          |          |        |                               |          
      |     pid,                                  +
      |          |          |        |                               |          
      |     usename,                              +
      |          |          |        |                               |          
      |     datname,                              +
      |          |          |        |                               |          
      |     state,                                +
      |          |          |        |                               |          
      |     query_start,                          +
      |          |          |        |                               |          
      |     now() - query_start AS tempo_execucao,+
      |          |          |        |                               |          
      |     query                                 +
      |          |          |        |                               |          
      | FROM pg_stat_activity                     +
      |          |          |        |                               |          
      | WHERE state = 'active';
(1 linha)

postgres=# 


```


now() retorna a data e a hora atuais no início da transação.



query_start informa quando a consulta começou.



now() - query_start calcula o tempo decorrido.



AS tempo_execucao dá um nome ao resultado.



6. Teste com duas sessões simultaneamente.

Abrindo o Terminal 2 – Sessão B

```text
[wsantos@localhost ~]$ su
Senha: 
[root@localhost wsantos]# 

```


6.1 Executando uma consulta demorada na sessão A


```text

postgres=# SELECT pg_sleep(60);


```


O que é pg_sleep(60)?

É uma função do PostgreSQL que faz a execução aguardar 60 segundos.


6.2 Monitorando a sessão A pelo Terminal B

```text

[root@localhost wsantos]# sudo -u postgres psql
psql (17.11)
Digite "help" para obter ajuda.

postgres=# SELECT
    pid,
    usename,
    datname,
    application_name,
    state,
    query_start,
    now() - query_start AS tempo_execucao,
    query
FROM pg_stat_activity
WHERE state = 'active'
AND pid <> pg_backend_pid();
 pid | usename | datname | application_name | state | query_start | tempo_execuc
ao | query 
-----+---------+---------+------------------+-------+-------------+-------------
---+-------
(0 linha)

postgres=# 



```

6.3 Investigando sessões ociosas

Terminal 1
```text
postgres=# SELECT 1;
 ?column? 
----------
        1
(1 linha)

postgres=# 

```
Terminal 2

```text


postgres=# SELECT
    pid,
    usename,
    datname,
    state,
    state_change,
    query
FROM pg_stat_activity
WHERE state = 'idle';
 pid  | usename  | datname  | state |         state_change          |   query   
------+----------+----------+-------+-------------------------------+-----------
 3742 | postgres | postgres | idle  | 2026-12-04 15:57:42.980586-03 | SELECT 1;
(1 linha)

postgres=# 

```


Sessão A como idle.

Isso demonstra que uma conexão pode permanecer aberta sem estar executando consultas.


6.4 Investigando o estado idle in transaction


No Terminal 1

```text
postgres=# BEGIN;
BEGIN
postgres=*# 
```


```text

postgres=*# SELECT 1;
 ?column? 
----------
        1
(1 linha)

postgres=*# 

```


No Terminal 2

```text
postgres=# SELECT
    pid,
    usename,
    datname,
    state,
    state_change,
    query
FROM pg_stat_activity
WHERE state = 'idle in transaction';
 pid  | usename  | datname  |        state        |         state_change        
  |   query   
------+----------+----------+---------------------+-----------------------------
--+-----------
 3742 | postgres | postgres | idle in transaction | 2026-12-04 16:04:05.125443-0
3 | SELECT 1;
(1 linha)

postgres=# 


```
idle in transaction


O PostgreSQL identificou que existia uma transação iniciada, mas que naquele instante nenhuma consulta está sendo executada.

Isso pode ser prejudicial quando mantido por muito tempo, pois pode reter bloqueios e impedir a limpeza de versões antigas de registros.



No terminal 1


```text

postgres=*# COMMIT;
COMMIT
postgres=# 
```
Transação encerrada.

No terminal 2 após o COMMIT;

```text

postgres=# SELECT
    pid,
    usename,
    datname,
    state,
    state_change,
    query
FROM pg_stat_activity
WHERE state = 'idle in transaction';
 pid | usename | datname | state | state_change | query 
-----+---------+---------+-------+--------------+-------
(0 linha)

postgres=# 
```

Transação encerrada, por isso em nova consulta o status mudou 'idle in transaction' (0 linha).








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


# Atividade 3 - Identificando consultas demoradas e bloqueios


1. Identificando consultas em execução

1.1 Abrindo o terminal e acessando o PostgreSQL
   
```text
[root@localhost wsantos]# su
[root@localhost wsantos]# su - postgres
[postgres@localhost ~]$ psql -d appdb
psql (17.11)
Digite "help" para obter ajuda.
appdb=# 


```

1.2 Filtrando somente as sessões que estão executando consultas naquele momento.


```text
appdb=# SELECT
    pid,
    usename,
    datname,
    state,
    query,
    query_start
FROM pg_stat_activity
WHERE state = 'active';
 pid  | usename  | datname | state  |          query          |          query_s
tart          
------+----------+---------+--------+-------------------------+-----------------
--------------
 8460 | postgres | appdb   | active | SELECT                 +| 2026-12-07 12:11
:15.740938-03
      |          |         |        |     pid,               +| 
      |          |         |        |     usename,           +| 
      |          |         |        |     datname,           +| 
      |          |         |        |     state,             +| 
      |          |         |        |     query,             +| 
      |          |         |        |     query_start        +| 
      |          |         |        | FROM pg_stat_activity  +| 
      |          |         |        | WHERE state = 'active'; | 
(1 linha)


```
PID 8460: identificador da sua sessão.



Usuário postgres: usuário conectado.



Banco appdb: banco utilizado.



Estado active: havia uma consulta sendo executada.


- pid: identifica o processo.



- usename: mostra o usuário conectado.



- datname: informa o banco utilizado.



- state: mostra a situação da sessão.



- query: apresenta a consulta executada.



- query_start: informa quando a consulta começou.




2. Calculando o tempo de execução



```text
appdb=# SELECT
    pid,
    usename,
    state,
    now() - query_start AS tempo_execucao,
    query
FROM pg_stat_activity
WHERE state = 'active';
 pid  | usename  | state  | tempo_execucao |                   query            
        
------+----------+--------+----------------+------------------------------------
--------
 8460 | postgres | active | 00:00:00       | SELECT                             
       +
      |          |        |                |     pid,                           
       +
      |          |        |                |     usename,                       
       +
      |          |        |                |     state,                         
       +
      |          |        |                |     now() - query_start AS tempo_ex
ecucao,+
      |          |        |                |     query                          
       +
      |          |        |                | FROM pg_stat_activity              
       +
      |          |        |                | WHERE state = 'active';
(1 linha)

appdb=# 


```

Resultado:

pid  | state  | tempo_execucao
8460 | active | 00:00:00

Isso indica que a consulta estava sendo executada há menos de um segundo.


Subtraindo o horário em que a consulta começou do horário atual.

O resultado apresenta o tempo decorrido desde o início da consulta.

SQL: now() - query_start



3. Identificando esperas.Procurando sessões que estão aguardando algum evento.

```text
appdb=# SELECT
    pid,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE wait_event IS NOT NULL;
 pid  | state | wait_event_type |     wait_event      | query 
------+-------+-----------------+---------------------+-------
 1048 |       | Activity        | AutovacuumMain      | 
 1049 |       | Activity        | LogicalLauncherMain | 
 1040 |       | Activity        | CheckpointerMain    | 
 1047 |       | Activity        | WalWriterMain       | 
 1041 |       | Activity        | BgwriterHibernate   | 
(5 linhas)

appdb=#

```
Cinco processos internos do PostgreSQL:
- AutovacuumMain
- LogicalLauncherMain
- CheckpointerMain
- WalWriterMain
- BgwriterHibernate
Todos apresentaram eventos do tipo Activity.

Exemplo:
- Lock: aguardando um bloqueio.
- IO: aguardando uma operação de entrada ou saída.
- Client: aguardando comunicação com o cliente.

  
4. Criando um bloqueio

   Abrir dois terminais independentes.

4.1 Terminal 1 – Sessão responsável pelo bloqueio

```text
appdb=# BEGIN;

LOCK TABLE app.pessoas
IN ACCESS EXCLUSIVE MODE;
BEGIN
LOCK TABLE
appdb=*#

```
Por que utilizei ACCESS EXCLUSIVE?

Porque esse modo de bloqueio impede até mesmo a leitura normal da tabela por outras sessões enquanto estiver mantido.


4.2 Terminal 2 – Sessão que ficará aguardando

a. Abrindo o terminal 2 e acessando o PostgreSQL

```text
[wsantos@localhost ~]$ psql -h localhost -U postgres -d appdb
Senha para o usuário postgres: 
psql (17.11)
Digite "help" para obter ajuda.

appdb=#

```

b. Executando um comando SQL no terminal 2

```text

appdb=# SELECT * FROM app.pessoas;

```

A consulta fica aguardando porque a primeira sessão mantém um bloqueio incompatível com a leitura.

   
5. Investigando quem está bloqueando
   

 a.  No terminal 1

```text

   appdb=*# SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    pg_blocking_pids(pid) AS bloqueado_por,
    query
FROM pg_stat_activity
WHERE datname = 'appdb';
 pid  | usename  | state  | wait_event_type | wait_event | bloqueado_por |      
              query                    
------+----------+--------+-----------------+------------+---------------+------
---------------------------------------
 8460 | postgres | active |                 |            | {}            | SELEC
T                                     +
      |          |        |                 |            |               |     p
id,                                   +
      |          |        |                 |            |               |     u
sename,                               +
      |          |        |                 |            |               |     s
tate,                                 +
      |          |        |                 |            |               |     w
ait_event_type,                       +
      |          |        |                 |            |               |     w
ait_event,                            +
      |          |        |                 |            |               |     p
g_blocking_pids(pid) AS bloqueado_por,+
      |          |        |                 |            |               |     q
uery                                  +
      |          |        |                 |            |               | FROM 
pg_stat_activity                      +
      |          |        |                 |            |               | WHERE
 datname = 'appdb';
 9199 | postgres | active | Lock            | relation   | {8460}        | SELEC
T * FROM app.pessoas;
(2 linhas)

appdb=*# 

```
Essa consulta permite observar:
- Qual PID está executando a operação.
- Qual sessão está aguardando.
- Qual PID está causando o bloqueio.

PID 8460
Responsável pelo bloqueio

- Estado: active
- Bloqueio: AccessExclusiveLock
- Mantinha o bloqueio da tabela app.pessoas.

  PID 9199
Sessão aguardando

- Estado: active
- Evento: Lock
- Espera: relation
- Bloqueado por: {8460}


Observndo esta parte do resultado:

```text

9199 | postgres | active | Lock | relation | {8460}

```

O PostgreSQL informou que o processo 9199 estava aguardando um recurso mantido pelo processo 8460.




b. No terminal 1 - Investigar os bloqueios diretamente:

```text
appdb=*# SELECT
    l.pid,
    a.usename,
    l.locktype,
    l.mode,
    l.granted,
    l.relation::regclass AS tabela
FROM pg_locks l
LEFT JOIN pg_stat_activity a
    ON a.pid = l.pid
WHERE l.relation = 'app.pessoas'::regclass;
 pid  | usename  | locktype |        mode         | granted |   tabela    
------+----------+----------+---------------------+---------+-------------
 8460 | postgres | relation | AccessExclusiveLock | t       | app.pessoas
 9199 | postgres | relation | AccessShareLock     | f       | app.pessoas
(2 linhas)

appdb=*# 

```

- pid: processo responsável pelo bloqueio.
- locktype: tipo de recurso bloqueado.
- mode: modalidade do bloqueio.
- granted: indica se o bloqueio foi concedido.
- tabela: identifica a tabela envolvida.

Interpretando o resultado:

PID 8460 – AccessExclusiveLock

Conseguiu obter o bloqueio exclusivo da tabela.

PID 9199 – AccessShareLock

Precisava obter um bloqueio de leitura para executar o SELECT, mas não conseguiu porque o primeiro processo mantinha um bloqueio incompatível.
Se granted for true, o bloqueio foi concedido. Se for false, a sessão está aguardando a concessão do bloqueio.






6. Encerrando a transação e liberando o bloqueio.

a. Terminal 1

```text

appdb=*# ROLLBACK;
ROLLBACK
appdb=#

```

Isso encerra a transação e libera o bloqueio.


b.  Terminal 2 - A consulta que estava aguardando continuo e terminou.

```text
appdb=# SELECT * FROM app.pessoas;
SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    pg_blocking_pids(pid) AS bloqueado_por,
    query
FROM pg_stat_activity
 id |      nome      |          email           | data_nascimento 
----+----------------+--------------------------+-----------------
  2 | Maria Teste    | joao.teste@email.com     | 1992-05-10
  1 | Outro João     | outro.joao@email.com     | 1991-02-02
  7 | Bruno Silva    | bruno.silva@email.com    | 1988-07-22
  8 | Carla Oliveira | carla.oliveira@email.com | 2000-11-05
  9 | Daniel Santos  | daniel.santos@email.com  | 1992-01-30
  6 | Ana Souza      | ana.souza.novo@email.com | 1995-03-15
 15 | Teste Operador | teste.operador@email.com | 1990-01-01
(7 linhas)


```




**1. Qual sessão está aguardando?**

A sessão com PID 9199 estava aguardando a liberação do bloqueio da tabela `app.pessoas`, pois precisava executar uma consulta SELECT.

**2. Qual sessão está mantendo o bloqueio?**

A sessão com PID 8460 estava mantendo o bloqueio, utilizando o modo `AccessExclusiveLock`.

**3. Como identificar a relação entre as duas sessões?**

Utilizando a função `pg_blocking_pids(pid)` em conjunto com a view `pg_stat_activity`. No exercício, a função retornou o PID 8460 como responsável pelo bloqueio da sessão 9199.

Também utilizei a view `pg_locks` para verificar os tipos de bloqueios e identificar se eles haviam sido concedidos.

**4. O que acontece quando a transação responsável pelo bloqueio é encerrada?**

Quando executei o comando ROLLBACK no Terminal 1, a transação foi encerrada e o bloqueio foi liberado. Com isso, a consulta que estava aguardando no Terminal 2 conseguiu ser executada normalmente.

**5. Por que transações abertas por muito tempo podem prejudicar o funcionamento do banco?**

Porque podem manter bloqueios por períodos prolongados, impedindo que outras sessões executem determinadas operações. Isso pode provocar consultas bloqueadas, lentidão e acúmulo de sessões aguardando a liberação dos recursos.



# Atividade 4 - Entendendo MVCC e as tuplas mortas,


1.Acessando o PostgreSQL e conferindo se estou no banco correto

```text
[postgres@localhost ~]$ psql -d appdb
psql (17.11)
Digite "help" para obter ajuda.

appdb=# SELECT current_database();
 current_database 
------------------
 appdb
(1 linha)

appdb=# 


```

2. Criando a tabela de testes
 
 a. Criando a tabela
```text

   appdb=# CREATE TABLE app.mvcc_teste (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100),
    cidade VARCHAR(100)
);
CREATE TABLE
appdb=# 

```
O que estou criando?
- id: identificador automático.
- nome: nome do registro.
- cidade: cidade do registro.



b. Confirmando a criação:

```text

appdb=# \d app.mvcc_teste
                                         Tabela "app.mvcc_teste"
 Coluna |          Tipo          | Ordenação | Pode ser nulo |                  
 Padrão                   
--------+------------------------+-----------+---------------+------------------
--------------------------
 id     | integer                |           | not null      | nextval('app.mvcc
_teste_id_seq'::regclass)
 nome   | character varying(100) |           |               | 
 cidade | character varying(100) |           |               | 
Índices:
    "mvcc_teste_pkey" PRIMARY KEY, btree (id)

appdb=# 


```

3. Consultando as estatísticas iniciais

   ```text
appdb=# SELECT
    relname,
    n_live_tup,
    n_dead_tup,
    n_tup_ins,
    n_tup_upd,
    n_tup_del,
    vacuum_count,
    autovacuum_count
FROM pg_stat_user_tables
WHERE schemaname = 'app'
AND relname = 'mvcc_teste';
  relname   | n_live_tup | n_dead_tup | n_tup_ins | n_tup_upd | n_tup_del | vacu
um_count | autovacuum_count 
------------+------------+------------+-----------+-----------+-----------+-----
---------+------------------
 mvcc_teste |          0 |          0 |         0 |         0 |         0 |     
       0 |                0
(1 linha)

appdb=# 

```


- Coluna	Significado
- relname	Nome da tabela
- n_live_tup	Estimativa de tuplas vivas
- n_dead_tup	Estimativa de tuplas mortas
- n_tup_ins	Quantidade de inserções
- n_tup_upd	Quantidade de atualizações
- n_tup_del	Quantidade de exclusões
- vacuum_count	Quantidade de VACUUM manuais
- autovacuum_count	Quantidade de VACUUM automáticos

4. Realizando operações de INSERT

a. inserindo 200 registros

```text

appdb=# INSERT INTO app.mvcc_teste (nome, cidade)
SELECT
    'Cliente ' || n,
    'Rio de Janeiro'
FROM generate_series(1, 200) AS n;
INSERT 0 200
appdb=# 

```



### O que significa cada parte



INSERT INTO app.mvcc_teste (nome, cidade)

INSERT INTO: comando para inserir novos registros.

app.mvcc_teste: indica que a tabela mvcc_teste está dentro do schema app.

(nome, cidade): define quais colunas vão receber os valores (se houver uma coluna id automática, como SERIAL ou IDENTITY, o banco preenche sozinho).

SELECT ...

Em vez de escrever 200 comandos VALUES (...) na mão, você usa um SELECT para gerar os dados que serão inseridos na tabela.

'Cliente ' || n

'Cliente ': texto fixo (note o espaço no final para não ficar grudado).

||: operador de concatenação no PostgreSQL (junta texto com número/texto).

n: o número gerado a cada linha. Na linha 1 vira 'Cliente 1', na linha 2 vira 'Cliente 2', e assim por diante.

'Rio de Janeiro'

Valor fixo que será repetido na coluna cidade para todas as 200 linhas geradas.

FROM generate_series(1, 200) AS n;

generate_series(1, 200): função nativa do PostgreSQL que cria uma lista virtual de números inteiros começando em 1 e terminando em 200 (200 linhas no total).

 AS n: dá o apelido n para essa coluna de números gerados, permitindo usá-la lá em cima em 'Cliente ' || n.

;: encerra a instrução SQL.



b. Confirindo os registros:


```text
appdb=# SELECT COUNT(*) FROM app.mvcc_teste;
 count 
-------
   200
(1 linha)

appdb=# 


```

5. Realizando operações de UPDATE

a. Atualizando 100 registros:

```text

appdb=# UPDATE app.mvcc_teste
SET cidade = 'Niterói'
WHERE id <= 100;
UPDATE 100
appdb=# 

```

b. Conferindo

```text
appdb=# SELECT
    COUNT(*) AS total,
    COUNT(*) FILTER (WHERE cidade = 'Niterói') AS atualizados,
    COUNT(*) FILTER (WHERE cidade = 'Rio de Janeiro') AS nao_atualizados
FROM app.mvcc_teste;
 total | atualizados | nao_atualizados 
-------+-------------+-----------------
   200 |         100 |             100
(1 linha)

appdb=# 

```
O PostgreSQL criou novas versões para os 100 registros atualizados.


6. Realizando operações de DELETE

a.Realizando a operação

```text
 appdb=# DELETE FROM app.mvcc_teste
WHERE id BETWEEN 151 AND 200;
DELETE 50
appdb=#

```


b, Conferindo

```text
appdb=# SELECT COUNT(*) FROM app.mvcc_teste;
 count 
-------
   150
(1 linha)

appdb=#

```

7. Consultando as estatísticas após as operações

a. Observando as informações da tabela

```text

appdb=# SELECT
    relname,
    n_live_tup,
    n_dead_tup,
    n_tup_ins,
    n_tup_upd,
    n_tup_del,
    vacuum_count,
    autovacuum_count
FROM pg_stat_user_tables
WHERE schemaname = 'app'
AND relname = 'mvcc_teste';
  relname   | n_live_tup | n_dead_tup | n_tup_ins | n_tup_upd | n_tup_del | vacu
um_count | autovacuum_count 
------------+------------+------------+-----------+-----------+-----------+-----
---------+------------------
 mvcc_teste |        150 |         50 |       200 |       100 |        50 |     
       0 |                1
(1 linha)

appdb=# 

 ```


b. Solicitando uma atualização das estatísticas de atividade


```text
appdb=# SELECT pg_stat_clear_snapshot();
 pg_stat_clear_snapshot 
------------------------
 
(1 linha)

appdb=#

```


c. Executando novamente a consulta anterior


```text
appdb=# SELECT
    relname,
    n_live_tup,
    n_dead_tup,
    n_tup_ins,
    n_tup_upd,
    n_tup_del,
    vacuum_count,
    autovacuum_count
FROM pg_stat_user_tables
WHERE schemaname = 'app'
AND relname = 'mvcc_teste';
  relname   | n_live_tup | n_dead_tup | n_tup_ins | n_tup_upd | n_tup_del | vacu
um_count | autovacuum_count 
------------+------------+------------+-----------+-----------+-----------+-----
---------+------------------
 mvcc_teste |        150 |         50 |       200 |       100 |        50 |     
       0 |                1
(1 linha)

appdb=# 

```

8. Executando VACUUM


```text
appdb=# VACUUM (VERBOSE, ANALYZE) app.mvcc_teste;
INFO:  limpeza "appdb.app.mvcc_teste"
INFO:  terminada a limpeza de "appdb.app.mvcc_teste": varreduras de índice: 1
páginas: 0 removidas, 3 restantes, 3 varridas (100.00% do total)
tuplas: 0 removidas, 150 permanecem, 0 estão mortas, mas ainda não são removíveis
ponto limite removível: 814, que tinha 0 XIDs antigos quando a operação terminou
congeladas: 0 páginas da tabela (0.00% do total) tiveram 0 tuplas congeladas
varredura de índice necessária: 1 páginas da tabela (33.33% do total) tiveram 50 identificadores de itens mortos removidos
índice "mvcc_teste_pkey": páginas: 2 no total, 0 excluídas recentemente, 0 excluídas no momento, 0 reutilizáveis
taxa média de leitura: 0.000 MB/s, taxa média de escrita: 2.037 MB/s
uso de buffer: 33 acertos, 0 erros, 5 sujos
uso do WAL: 5 registros, 4 imagens de página inteira, 21677 bytes
uso do sistema: CPU: usuário: 0.00 s, sistema: 0.00 s, decorrido: 0.02 s
INFO:  analisando "app.mvcc_teste"
INFO:  "mvcc_teste": varridas 3 de 3 páginas, contendo 150 linhas ativas e 0 linhas mortas; 150 linhas na amostra, total estimado de linhas 150
VACUUM
appdb=# 


```
O que esse comando faz?
- VACUUM: identifica versões antigas que já podem ser removidas e disponibiliza espaço para reutilização.
- VERBOSE: apresenta informações detalhadas da operação.
- ANALYZE: atualiza as estatísticas utilizadas pelo planejador de consultas.

  
9. Consultando as estatísticas depois do VACUUM


```text
appdb=# SELECT
    relname,
    n_live_tup,
    n_dead_tup,
    n_tup_ins,
    n_tup_upd,
    n_tup_del,
    vacuum_count,
    autovacuum_count
FROM pg_stat_user_tables
WHERE schemaname = 'app'
AND relname = 'mvcc_teste';
  relname   | n_live_tup | n_dead_tup | n_tup_ins | n_tup_upd | n_tup_del | vacu
um_count | autovacuum_count 
------------+------------+------------+-----------+-----------+-----------+-----
---------+------------------
 mvcc_teste |        150 |          0 |       200 |       100 |        50 |     
       1 |                1
(1 linha)

appdb=# 


```




- 200 inserções contabilizadas.
- 100 atualizações contabilizadas.
- 50 exclusões contabilizadas.
- 150 registros vivos.
- Redução das tuplas mortas após o VACUUM.
- Atualização do contador de VACUUM manual.

10. Conferindo os registros finais

a. 1º Conferência

```text

appdb=# SELECT *
FROM app.mvcc_teste
ORDER BY id
LIMIT 10;
 id |    nome    | cidade  
----+------------+---------
  1 | Cliente 1  | Niterói
  2 | Cliente 2  | Niterói
  3 | Cliente 3  | Niterói
  4 | Cliente 4  | Niterói
  5 | Cliente 5  | Niterói
  6 | Cliente 6  | Niterói
  7 | Cliente 7  | Niterói
  8 | Cliente 8  | Niterói
  9 | Cliente 9  | Niterói
 10 | Cliente 10 | Niterói
(10 linhas)

appdb=# 

```


b. 2º Conferência


```text
appdb=# SELECT
    COUNT(*) AS total_registros,
    COUNT(*) FILTER (WHERE cidade = 'Niterói') AS clientes_niteroi,
    COUNT(*) FILTER (WHERE cidade = 'Rio de Janeiro') AS clientes_rio
FROM app.mvcc_teste;
 total_registros | clientes_niteroi | clientes_rio 
-----------------+------------------+--------------
             150 |              100 |           50
(1 linha)

appdb=# 

```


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



# Atividade 5 - Conhecendo VACUUM e ANALYZE


1. Acessando o banco

a. Acessando
```text
[postgres@localhost ~]$ psql -d appdb
psql (17.11)
Digite "help" para obter ajuda.

appdb=# 

```

b. Conferindo a tabela

```text
appdb=# SELECT * FROM app.mvcc_teste;
 id  |    nome     |     cidade     
-----+-------------+----------------
 101 | Cliente 101 | Rio de Janeiro
 102 | Cliente 102 | Rio de Janeiro
 103 | Cliente 103 | Rio de Janeiro
 104 | Cliente 104 | Rio de Janeiro
 105 | Cliente 105 | Rio de Janeiro
 106 | Cliente 106 | Rio de Janeiro
 107 | Cliente 107 | Rio de Janeiro
 108 | Cliente 108 | Rio de Janeiro
 109 | Cliente 109 | Rio de Janeiro
 110 | Cliente 110 | Rio de Janeiro
 111 | Cliente 111 | Rio de Janeiro
 112 | Cliente 112 | Rio de Janeiro
 113 | Cliente 113 | Rio de Janeiro
 114 | Cliente 114 | Rio de Janeiro
 115 | Cliente 115 | Rio de Janeiro
 116 | Cliente 116 | Rio de Janeiro
 117 | Cliente 117 | Rio de Janeiro
 118 | Cliente 118 | Rio de Janeiro
 119 | Cliente 119 | Rio de Janeiro
 120 | Cliente 120 | Rio de Janeiro
 121 | Cliente 121 | Rio de Janeiro
--Mais--

```

2. Produzindo registros para o teste

a. Inserir 1.000 registros identificados com o prefixo VACUUM_TESTE.

```text
appdb=# INSERT INTO app.mvcc_teste (nome, cidade)
SELECT
    'VACUUM_TESTE_' || g,
    'Cidade_' || g
FROM generate_series(1, 1000) AS g;
INSERT 0 1000
appdb=# 
 ```

O que fizemos?
- generate_series(1, 1000): gera uma sequência de 1 até 1.000.
- g: representa cada número dessa sequência.
- ||: concatena textos.
- INSERT INTO: insere os registros na tabela.

Passo a passo:

Imagine que eu pedi para o PostgreSQL fazer uma "fábrica" de 1.000 linhas em vez de digitar uma por uma:

    A fábrica de números (FROM generate_series(1, 1000) AS g):

        generate_series(1, 1000) cria uma lista de números inteiros de 1 até 1000.

        AS g dá o nome g para cada número dessa lista (na primeira passada g vale 1, na segunda vale 2, ..., até 1000).

    A montagem do texto para cada linha (SELECT ...):

        'VACUUM_TESTE_' || g: o símbolo || junta (concatena) o texto fixo 'VACUUM_TESTE_' com o número g.

            Quando g = 1 → vira 'VACUUM_TESTE_1'

            Quando g = 2 → vira 'VACUUM_TESTE_2'

            ... até 'VACUUM_TESTE_1000'

        'Cidade_' || g: junta 'Cidade_' com o mesmo número g.

            Quando g = 1 → vira 'Cidade_1'

            Quando g = 2 → vira 'Cidade_2'

            ... até 'Cidade_1000'

    A gravação na tabela (INSERT INTO app.mvcc_teste (nome, cidade)):

        INSERT INTO app.mvcc_teste diz onde gravar: na tabela mvcc_teste dentro do schema app.

        (nome, cidade) diz em quais colunas cada valor vai entrar (o primeiro valor vai para nome e o segundo para cidade).
  b Conferindo a tabela

```text

  appdb=# SELECT COUNT(*)
FROM app.mvcc_teste
WHERE nome LIKE 'VACUUM_TESTE_%';
 count 
-------
  1000
(1 linha)

appdb=# 

```

Resultado: 1.000 registros.


2.1 Consultando as estatísticas antes das alterações

```text

appdb=# SELECT
    relname,
    n_live_tup,
    n_dead_tup,
    last_vacuum,
    last_analyze
FROM pg_stat_user_tables
WHERE schemaname = 'app'
AND relname = 'mvcc_teste';
  relname   | n_live_tup | n_dead_tup |          last_vacuum          |         
last_analyze          
------------+------------+------------+-------------------------------+---------
----------------------
 mvcc_teste |       1150 |          0 | 2026-12-08 13:27:22.617477-03 | 2026-12-
08 13:27:22.641289-03
(1 linha)

appdb=#

```
Essas informações são importantes:

- Coluna -	Significado
- relname - 	Nome da tabela.
- n_live_tup - 	Estimativa de tuplas vivas.
- n_dead_tup - Estimativa de tuplas mortas.
- last_vacuum -	Data do último VACUUM manual.
- last_analyze - Data do último ANALYZE manual.


2.2 Executando UPDATE

Atualizando os primeiros 500 registros que acabei de inserir.

```text

appdb=# UPDATE app.mvcc_teste
SET cidade = 'Cidade_ATUALIZADA'
WHERE nome LIKE 'VACUUM_TESTE_%'
AND substring(nome FROM 14)::integer <= 500;
UPDATE 500
appdb=# 

```

Esse comando atualiza a coluna cidade para 'Cidade_ATUALIZADA' apenas nas linhas da tabela app.mvcc_teste que seguem o padrão 'VACUUM_TESTE_...' e cujo número final vai de 1 até 500 (ou seja, os 500 primeiros registros gerados no teste anterior).

### O que significa cada parte

- UPDATE app.mvcc_teste
  - UPDATE: comando SQL para alterar dados de registros já existentes.
  - app.mvcc_teste: tabela mvcc_teste dentro do schema app.
- SET cidade = 'Cidade_ATUALIZADA'
  - SET: indica qual coluna será modificada e qual será o novo valor.
  - Aqui, todas as linhas escolhidas pelo filtro receberão o texto 'Cidade_ATUALIZADA' na coluna cidade.
- WHERE nome LIKE 'VACUUM_TESTE_%'
  - WHERE: define o filtro de quais linhas serão alteradas.
  - nome LIKE 'VACUUM_TESTE_%': busca apenas linhas onde o nome começa exatamente com 'VACUUM_TESTE_'. O % é um curinga que aceita qualquer sequência de caracteres depois (como 1, 50, 500, 1000).
- AND substring(nome FROM 14)::integer <= 500
  - AND: exige que esta segunda condição também seja verdadeira junto com a anterior.
  - substring(nome FROM 14): recorta o texto da coluna nome a partir da 14ª letra/caractere até o final.
    - Conte os caracteres de 'VACUUM_TESTE_': V(1) A(2) C(3) U(4) U(5) M(6) _(7) T(8) E(9) S(10) T(11) E(12) _(13)
    - O 14º caractere já é o começo do número (por exemplo, em 'VACUUM_TESTE_1', recorta '1'; em 'VACUUM_TESTE_500', recorta '500').
  - ::integer: converte esse pedaço de texto (que era text) para número inteiro (integer). Isso é importante porque, em texto, '1000' viria antes de '500' na ordem alfabética; como número inteiro, 1000 é maior que 500.
  - <= 500: filtra apenas os números menores ou iguais a 500 (de 1 a 500).
- ;: encerra o comando SQL.

### O que acontece na prática e no MVCC

- Linhas de VACUUM_TESTE_1 até VACUUM_TESTE_500: a coluna cidade passa de 'Cidade_1' ... 'Cidade_500' para 'Cidade_ATUALIZADA'.
- Linhas de VACUUM_TESTE_501 até VACUUM_TESTE_1000: ficam intocadas ('Cidade_501' ... 'Cidade_1000').
- Efeito MVCC: como é um UPDATE, o PostgreSQL cria novas versões para essas 500 linhas atualizadas e deixa as 500 versões antigas como tuplas mortas (dead tuples) para posterior limpeza/reaproveitamento pelo VACUUM.


2.3 Executando DELETE

Excluindo 250 registros do conjunto de testes


```text
appdb=# DELETE FROM app.mvcc_teste
WHERE nome LIKE 'VACUUM_TESTE_%'
AND substring(nome FROM 14)::integer <= 250;
DELETE 250
appdb=# 

```

Esse comando exclui 250 linhas da tabela app.mvcc_teste que seguem o padrão 'VACUUM_TESTE_...' e cujo número final vai de 1 até 250. O retorno DELETE 250 confirma que 250 registros foram removidos.

### O que significa cada parte

- DELETE FROM app.mvcc_teste
  - DELETE FROM: comando SQL para excluir linhas de uma tabela.
  - app.mvcc_teste: tabela mvcc_teste dentro do schema app.
- WHERE nome LIKE 'VACUUM_TESTE_%'
  - WHERE: define o filtro de quais linhas serão removidas.
  - nome LIKE 'VACUUM_TESTE_%': seleciona apenas linhas onde o nome começa exatamente com 'VACUUM_TESTE_' (% aceita qualquer sequência após o prefixo).
- AND substring(nome FROM 14)::integer <= 250
  - AND: exige que esta condição também seja verdadeira junto com a anterior.
  - substring(nome FROM 14): recorta o texto de nome a partir do 14º caractere (logo após 'VACUUM_TESTE_') até o final.
  - ::integer: converte o pedaço recortado para número inteiro (integer) para comparação numérica.
  - <= 250: filtra apenas os números menores ou iguais a 250 (de 1 a 250).
- ;: encerra o comando SQL.
- DELETE 250: retorno do psql indicando que 250 linhas foram excluídas.

### O que acontece na prática e no MVCC

- Linhas de VACUUM_TESTE_1 até VACUUM_TESTE_250: deixam de aparecer nas consultas normais.
- Linhas de VACUUM_TESTE_251 até VACUUM_TESTE_1000: permanecem na tabela.
- Efeito MVCC: as 250 linhas removidas viram tuplas mortas (dead tuples) até serem limpas/reaproveitadas pelo VACUUM.



2.4 Consultando novamente as estatísticas

```text
appdb=# SELECT
    relname,
    n_live_tup,
    n_dead_tup,
    last_vacuum,
    last_analyze
FROM pg_stat_user_tables
WHERE schemaname = 'app'
AND relname = 'mvcc_teste';
  relname   | n_live_tup | n_dead_tup |          last_vacuum          |         
last_analyze          
------------+------------+------------+-------------------------------+---------
----------------------
 mvcc_teste |        900 |          0 | 2026-12-08 13:27:22.617477-03 | 2026-12-
08 13:27:22.641289-03
(1 linha)

appdb=# 



```

2.5 Executando VACUUM


a. Executando


```text
appdb=# VACUUM (VERBOSE) app.mvcc_teste;
INFO:  limpeza "appdb.app.mvcc_teste"
INFO:  terminada a limpeza de "appdb.app.mvcc_teste": varreduras de índice: 0
páginas: 0 removidas, 13 restantes, 13 varridas (100.00% do total)
tuplas: 0 removidas, 900 permanecem, 0 estão mortas, mas ainda não são removíveis
ponto limite removível: 821, que tinha 0 XIDs antigos quando a operação terminou
congeladas: 0 páginas da tabela (0.00% do total) tiveram 0 tuplas congeladas
varredura de índice não necessária: 0 páginas da tabela (0.00% do total) tiveram 0 identificadores de itens mortos removidos
índice "mvcc_teste_pkey": páginas: 8 no total, 0 excluídas recentemente, 1 excluídas no momento, 0 reutilizáveis
taxa média de leitura: 0.000 MB/s, taxa média de escrita: 0.000 MB/s
uso de buffer: 54 acertos, 0 erros, 0 sujos
uso do WAL: 0 registros, 0 imagens de página inteira, 0 bytes
uso do sistema: CPU: usuário: 0.00 s, sistema: 0.00 s, decorrido: 0.01 s
VACUUM
appdb=# 


```

Por que utilizei VERBOSE?

Porque ele apresenta informações detalhadas sobre o processo de manutenção, permitindo observar o trabalho realizado pelo PostgreSQL.



b. Consultndo novamente:

```text

appdb=# SELECT
    relname,
    n_live_tup,
    n_dead_tup,
    last_vacuum,
    last_analyze
FROM pg_stat_user_tables
WHERE schemaname = 'app'
AND relname = 'mvcc_teste';
  relname   | n_live_tup | n_dead_tup |          last_vacuum          |         
last_analyze          
------------+------------+------------+-------------------------------+---------
----------------------
 mvcc_teste |        900 |          0 | 2026-12-09 16:43:21.515497-03 | 2026-12-
08 13:27:22.641289-03
(1 linha)

appdb=# 

```

2.6 Executando ANALYZE

a. Atualizando as estatísticas utilizadas pelo planejador de consultas.


```text

appdb=# ANALYZE VERBOSE app.mvcc_teste;
INFO:  analisando "app.mvcc_teste"
INFO:  "mvcc_teste": varridas 13 de 13 páginas, contendo 900 linhas ativas e 0 linhas mortas; 900 linhas na amostra, total estimado de linhas 900
ANALYZE
appdb=# 


```

b. Consultndo novamente:

```text
appdb=# SELECT
    schemaname,
    tablename,
    attname,
    null_frac,
    n_distinct,
    most_common_vals
FROM pg_stats
WHERE schemaname = 'app'
AND tablename = 'mvcc_teste';
 schemaname | tablename  | attname | null_frac | n_distinct |               most
_common_vals               
------------+------------+---------+-----------+------------+-------------------
---------------------------
 app        | mvcc_teste | id      |         0 |         -1 | 
 app        | mvcc_teste | nome    |         0 |         -1 | 
 app        | mvcc_teste | cidade  |         0 | -0.5588889 | {Cidade_ATUALIZADA
,Niterói,"Rio de Janeiro"}
(3 linhas)

appdb=# 


```


- attname: nome da coluna.



- null_frac: proporção estimada de valores nulos.



- n_distinct: estimativa de valores distintos.






- most_common_vals: valores mais frequentes.



2.7 Executando VACUUM ANALYZE


```text

appdb=# VACUUM (VERBOSE, ANALYZE) app.mvcc_teste;
INFO:  limpeza "appdb.app.mvcc_teste"
INFO:  terminada a limpeza de "appdb.app.mvcc_teste": varreduras de índice: 0
páginas: 0 removidas, 13 restantes, 13 varridas (100.00% do total)
tuplas: 0 removidas, 900 permanecem, 0 estão mortas, mas ainda não são removíveis
ponto limite removível: 822, que tinha 0 XIDs antigos quando a operação terminou
congeladas: 0 páginas da tabela (0.00% do total) tiveram 0 tuplas congeladas
varredura de índice não necessária: 0 páginas da tabela (0.00% do total) tiveram 0 identificadores de itens mortos removidos
índice "mvcc_teste_pkey": páginas: 8 no total, 0 excluídas recentemente, 1 excluídas no momento, 1 reutilizáveis
taxa média de leitura: 0.000 MB/s, taxa média de escrita: 3.119 MB/s
uso de buffer: 47 acertos, 0 erros, 4 sujos
uso do WAL: 1 registros, 0 imagens de página inteira, 72 bytes
uso do sistema: CPU: usuário: 0.00 s, sistema: 0.00 s, decorrido: 0.01 s
INFO:  analisando "app.mvcc_teste"
INFO:  "mvcc_teste": varridas 13 de 13 páginas, contendo 900 linhas ativas e 0 linhas mortas; 900 linhas na amostra, total estimado de linhas 900
VACUUM
appdb=# 

```

Esse comando realiza as duas operações:
1. VACUUM: limpa as tuplas mortas e libera espaço para reutilização.
2. ANALYZE: atualiza as estatísticas utilizadas pelo planejador.
   

   3. Comparando o tamanho físico da tabela

```text

      appdb=# SELECT
    pg_size_pretty(
        pg_relation_size('app.mvcc_teste')
    ) AS tamanho_tabela,
    pg_size_pretty(
        pg_total_relation_size('app.mvcc_teste')
    ) AS tamanho_total;
 tamanho_tabela | tamanho_total 
----------------+---------------
 104 kB         | 224 kB
(1 linha)

appdb=# 

```

- pg_relation_size: mostra o tamanho físico da tabela.



- pg_total_relation_size: mostra o tamanho da tabela incluindo índices e estruturas TOAST.



Vou organizar as respostas seguindo exatamente as sete perguntas do enunciado, com linguagem de aluno, mas utilizando os conceitos técnicos corretos do PostgreSQL 17. Você pode aproveitar este material na sua apostila e no diário de bordo.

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



# Atividade 6 - Conhecendo o autovacuum

1. Investigando a minha instância PostgreSQL

```text
[root@localhost wsantos]# su - postgres
[postgres@localhost ~]$ psql -d appdb
psql (17.11)
Digite "help" para obter ajuda.

appdb=#

```

2. Verificar se o autovacuum está habilitado

a. autovacuum: indica se o mecanismo está habilitado.

```text
appdb=# SHOW track_counts;
 track_counts 
--------------
 on
(1 linha)

appdb=# 

```

b. track_counts: permite acompanhar estatísticas de atividade das tabelas. É necessário para o funcionamento normal do autovacuum.

```text
appdb=# SHOW track_counts;
 track_counts 
--------------
 on
(1 linha)

appdb=# 

```

3. Consultarndo os parâmetros de configuração


```text
appdb=# SELECT
    name,
    setting,
    unit,
    source
FROM pg_settings
WHERE name LIKE 'autovacuum%'
   OR name = 'track_counts'
ORDER BY name;
                 name                  |  setting  | unit | source  
---------------------------------------+-----------+------+---------
 autovacuum                            | on        |      | default
 autovacuum_analyze_scale_factor       | 0.1       |      | default
 autovacuum_analyze_threshold          | 50        |      | default
 autovacuum_freeze_max_age             | 200000000 |      | default
 autovacuum_max_workers                | 3         |      | default
 autovacuum_multixact_freeze_max_age   | 400000000 |      | default
 autovacuum_naptime                    | 60        | s    | default
 autovacuum_vacuum_cost_delay          | 2         | ms   | default
 autovacuum_vacuum_cost_limit          | -1        |      | default
 autovacuum_vacuum_insert_scale_factor | 0.2       |      | default
 autovacuum_vacuum_insert_threshold    | 1000      |      | default
 autovacuum_vacuum_scale_factor        | 0.2       |      | default
 autovacuum_vacuum_threshold           | 50        |      | default
 autovacuum_work_mem                   | -1        | kB   | default
 track_counts                          | on        |      | default
(15 linhas)

appdb=# 


```


Essa consulta mostra os parâmetros relacionados ao autovacuum, seus valores atuais, unidades e origem da configuração.

- autovacuum: liga ou desliga o serviço automático de autovacuum no servidor (por padrão vem ligado / on). Manter ligado é essencial para limpar tuplas mortas e evitar problemas graves como transaction ID wraparound.

- autovacuum_max_workers: define o máximo de processos worker rodando ao mesmo tempo no servidor para fazer limpeza e análise (o padrão é 3). Se houver muitas tabelas precisando de limpeza de uma só vez, esse limite controla quantas trabalham em paralelo.

- autovacuum_naptime: define o tempo de espera mínimo entre as rodadas de verificação do autovacuum launcher em cada banco de dados (o padrão é 1min / 60 segundos). Ou seja, o coordenador acorda de tempos em tempos para checar o que precisa de manutenção.

- autovacuum_vacuum_threshold: quantidade fixa mínima de tuplas mortas exigida antes de disparar o VACUUM (padrão: 50).

- autovacuum_vacuum_scale_factor: fração/percentual do tamanho da tabela somado ao valor fixo acima para calcular o limite (padrão: 0.2, ou seja, 20% do total de linhas).

    Fórmula do limite de tuplas mortas para VACUUM:
    autovacuum_vacuum_threshold + (autovacuum_vacuum_scale_factor × total_de_linhas)

- autovacuum_analyze_threshold: quantidade fixa mínima de linhas inseridas, atualizadas ou excluídas (INSERT + UPDATE + DELETE) antes de disparar o ANALYZE (padrão: 50).

- autovacuum_analyze_scale_factor: fração/percentual do tamanho da tabela somado ao valor fixo acima para calcular o limite de alterações do ANALYZE (padrão: 0.1, ou seja, 10% do total de linhas).

    Fórmula do limite de alterações para ANALYZE:
    autovacuum_analyze_threshold + (autovacuum_analyze_scale_factor × total_de_linhas)


  4. Identificando os processos do autovacuum

```text

appdb=# SELECT
    pid,
    backend_type,
    datname,
    state,
    query
FROM pg_stat_activity
WHERE backend_type LIKE 'autovacuum%'
ORDER BY backend_type;
 pid  |    backend_type     | datname | state | query 
------+---------------------+---------+-------+-------
 1048 | autovacuum launcher |         |       | 
(1 linha)

appdb=# 


```

Essa consulta me permite identificar:
- O processo autovacuum launcher.
- Os processos autovacuum worker, quando estiverem executando.

5. Consultando as estatísticas das tabelas


```text

appdb=# SELECT
    schemaname,
    relname,
    n_live_tup,
    n_dead_tup,
    n_mod_since_analyze,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze
FROM pg_stat_user_tables
ORDER BY relname;
 schemaname |  relname   | n_live_tup | n_dead_tup | n_mod_since_analyze |      
    last_vacuum          |        last_autovacuum        |         last_analyze 
         |       last_autoanalyze        
------------+------------+------------+------------+---------------------+------
-------------------------+-------------------------------+----------------------
---------+-------------------------------
 app        | mvcc_teste |        900 |          0 |                   0 | 2026-
12-09 16:51:39.224628-03 | 2026-12-09 16:38:05.317469-03 | 2026-12-09 16:51:39.2
37425-03 | 2026-12-09 16:37:05.310652-03
 app        | pessoas    |          0 |          0 |                   0 |      
                         |                               |                      
         | 
(2 linhas)

appdb=# 


```


- n_live_tup:	Estimativa de tuplas vivas.
- n_dead_tup:	Estimativa de tuplas mortas.
- n_mod_since_analyze:	Alterações desde o último ANALYZE.
- last_autovacuum: Data da última manutenção automática VACUUM.
- last_autoanalyze:	Data da última manutenção automática ANALYZE.

Essa view é especialmente importante porque permite acompanhar o histórico de manutenção das tabelas.


6. Investigando configurações específicas por tabela e consultando as opções configuradas nas tabelas do meu banco.


```text

appdb=# SELECT
    schemaname,
    tablename,
    reloptions
FROM pg_tables
JOIN pg_class
    ON pg_class.relname = pg_tables.tablename
WHERE schemaname = 'app';
 schemaname | tablename  | reloptions 
------------+------------+------------
 app        | pessoas    | 
 app        | mvcc_teste | 
(2 linhas)

appdb=# 


```
A coluna reloptions apresenta configurações específicas, caso existam.


7. Respostas:

1. Qual é a finalidade do autovacuum?

Automatizar a manutenção do PostgreSQL, removendo tuplas mortas, permitindo o reaproveitamento do espaço e atualizando as estatísticas utilizadas pelo otimizador de consultas.

2. Qual é a responsabilidade do autovacuum launcher?

Monitorar periodicamente os bancos de dados e identificar quais precisam de manutenção, iniciando os processos workers quando necessário.

3. Qual é a responsabilidade do autovacuum worker?

Executar as operações de manutenção nas tabelas identificadas, realizando VACUUM e ANALYZE conforme a necessidade.

4. Como o PostgreSQL identifica tabelas que precisam de manutenção?

Por meio das estatísticas de alterações nas tabelas, comparando a quantidade de tuplas modificadas com os limites calculados pelos parâmetros threshold e scale factor.

5. O autovacuum executa somente VACUUM?

Não. Também executa ANALYZE automaticamente, atualizando as estatísticas utilizadas pelo planejador de consultas.

6. É possível configurar parâmetros diferentes para tabelas específicas?

Sim. É possível configurar parâmetros individuais por meio do comando ALTER TABLE SET, permitindo ajustar a manutenção conforme as características de cada tabela.

7. O que pode acontecer quando o autovacuum não consegue acompanhar o volume de alterações?

Pode ocorrer acúmulo de tuplas mortas, aumento do espaço ocupado, degradação do desempenho das consultas e problemas relacionados ao limite de transações, podendo comprometer a disponibilidade do banco.



# Atividade 7 - Investigando os logs e eventos de manutenção


1. Acessando o PostgreSQL

```text
[postgres@localhost ~]$ psql -d appdb
psql (17.11)
Digite "help" para obter ajuda.

appdb=# SELECT version();
                                                  version                       
                            
--------------------------------------------------------------------------------
----------------------------
 PostgreSQL 17.11 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 11.5.0 20240719 
(Red Hat 11.5.0-14), 64-bit
(1 linha)

appdb=# SELECT current_database();
 current_database 
------------------
 appdb
(1 linha)

appdb=# 




```

2. Pesquisando os parâmetros de logging


```text

appdb=# SELECT
    name,
    setting,
    unit,
    context,
    source,
    pending_restart
FROM pg_settings
WHERE name IN (
    'log_autovacuum_min_duration',
    'log_min_duration_statement',
    'log_connections',
    'log_disconnections'
)
ORDER BY name;
            name             | setting | unit |      context      |       source
       | pending_restart 
-----------------------------+---------+------+-------------------+-------------
-------+-----------------
 log_autovacuum_min_duration | 600000  | ms   | sighup            | default     
       | f
 log_connections             | off     |      | superuser-backend | default     
       | f
 log_disconnections          | off     |      | superuser-backend | default     
       | f
 log_min_duration_statement  | -1      | ms   | superuser         | configuratio
n file | f
(4 linhas)

appdb=# 


```

- setting: valor atual.
- unit: unidade utilizada, quando aplicável.
- context: indica quando e como o parâmetro pode ser alterado.
- source: origem da configuração.
- pending_restart: indica se existe alteração pendente de reinicialização.


3. Consultando os parâmetros individualmente


a. log_autovacuum_min_duration
   Controla o registro das operações realizadas pelo autovacuum.

   
```text
appdb=# SHOW log_autovacuum_min_duration;
 log_autovacuum_min_duration 
-----------------------------
 10min
(1 linha)

appdb=#

```

b. log_min_duration_statement
Registra consultas que ultrapassam determinado tempo de execução.

```text

appdb=# SHOW log_min_duration_statement;
 log_min_duration_statement 
----------------------------
 -1
(1 linha)

appdb=# 


```

c. log_connections

Controla o registro de informações sobre conexões recebidas pelo servidor.
- on: registra informações de conexão.
- off: não registra essas informações.
```text

appdb=# SHOW log_connections;
 log_connections 
-----------------
 off
(1 linha)

appdb=# 


```

d. log_disconnections
Controla o registro do encerramento das sessões.
- on: registra desconexões.
- off: não registra essas informações.
  
```text

appdb=# SHOW log_disconnections;
 log_disconnections 
--------------------
 off
(1 linha)

appdb=# 


```

4. Verificando onde os logs são armazenados

a. logging_collector
   
```text

   appdb=# SHOW logging_collector;
 logging_collector 
-------------------
 on
(1 linha)

appdb=# 

```

b. log_directory

```text

appdb=# SHOW log_directory;
 log_directory 
---------------
 log
(1 linha)

appdb=# 


```

c. log_filename

```text

appdb=# SHOW log_filename;
   log_filename    
-------------------
 postgresql-%a.log
(1 linha)

appdb=# 

```

d. log_destination

```text

appdb=# SHOW log_destination;
 log_destination 
-----------------
 stderr
(1 linha)

appdb=# 

```

e. data_directory

```text

appdb=# SHOW data_directory;
     data_directory     
------------------------
 /var/lib/pgsql/17/data
(1 linha)

appdb=# 

```

Quando log_directory contém um caminho relativo, ele é interpretado em relação ao diretório de dados.


5. Saindo do PostgreSQL e acessando os logs

```text
   
appdb=# \q
[postgres@localhost ~]$ ls -lh /var/lib/pgsql/17/data/log/
total 28K
-rw-------. 1 postgres postgres 1,8K dez  7 12:31 postgresql-Fri.log
-rw-------. 1 postgres postgres 5,3K set 30 21:55 postgresql-Mon.log
-rw-------. 1 postgres postgres  420 dez  8 12:40 postgresql-Sat.log
-rw-------. 1 postgres postgres    0 nov  9 18:38 postgresql-Sun.log
-rw-------. 1 postgres postgres 1,8K dez  4 15:15 postgresql-Thu.log
-rw-------. 1 postgres postgres 2,1K dez  9 15:55 postgresql-Tue.log
-rw-------. 1 postgres postgres 1,7K dez  9 16:55 postgresql-Wed.log
[postgres@localhost ~]$ 


```


Esse comando apresenta:
- nome dos arquivos;
- tamanho;
- permissões;
- data de modificação.


6. Visualizando o conteúdo de um arquivo:

```text

[postgres@localhost ~]$ less /var/lib/pgsql/17/data/log/postgresql-Fri.log
[postgres@localhost ~]$ 

```

Dentro do less

```text

2026-12-04 15:15:22.751 -03 [975] LOG:  processo trabalhador em segundo plano "logical replication launcher" (PID 1541) terminou com código de retorno 1
2026-12-04 15:15:22.846 -03 [1050] LOG:  desligando
2026-12-04 15:15:22.939 -03 [1050] LOG:  checkpoint starting: shutdown immediate
2026-12-04 15:15:24.746 -03 [1050] LOG:  checkpoint complete: wrote 0 buffers (0.0%); 0 WAL file(s) added, 0 removed, 0 recycled; write=1.592 s, sync=0.009 s, total=1.900 s; sync files=0, longest=0.000 s, average=0.000 s; distance=0 kB, estimate=0 kB; lsn=0/1EB4770, redo lsn=0/1EB4770
2026-12-04 15:15:24.888 -03 [975] LOG:  sistema de banco de dados está desligado
2026-12-04 15:19:18.447 -03 [984] LOG:  iniciando PostgreSQL 17.11 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 11.5.0 20240719 (Red Hat 11.5.0-14), 64-bit
2026-12-04 15:19:18.452 -03 [984] LOG:  escutando no endereço IPv6 "::1", porta 5432
2026-12-04 15:19:18.452 -03 [984] LOG:  escutando no endereço IPv4 "127.0.0.1", porta 5432
2026-12-04 15:19:18.460 -03 [984] LOG:  escutando no soquete Unix "/run/postgresql/.s.PGSQL.5432"
2026-12-04 15:19:18.472 -03 [984] LOG:  escutando no soquete Unix "/tmp/.s.PGSQL.5432"
2026-12-04 15:19:18.515 -03 [1042] LOG:  sistema de banco de dados foi desligado em 2026-12-04 15:15:24 -03
2026-12-04 15:19:18.550 -03 [984] LOG:  sistema de banco de dados está pronto para aceitar conexões
2026-12-04 15:24:18.618 -03 [1040] LOG:  checkpoint starting: time
2026-12-04 15:24:18.692 -03 [1040] LOG:  checkpoint complete: wrote 3 buffers (0.0%); 0 WAL file(s) added, 0 removed, 0 recycled; write=0.020 s, sync=0.021 s, total=0.077 s; sync files=2, longest=0.019 s, average=0.011 s; distance=0 kB, estimate=0 kB; lsn=0/1EB4878, redo lsn=0/1EB4820
2026-12-07 12:31:57.449 -03 [9162] FATAL:  role "wsantos" não existe
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
(END)



```



Comandos usados:
- G: vai para o final do arquivo.
- g: vai para o início.
- /ERROR: procura erros.
- /autovacuum: procura registros de autovacuum.
- q: sai.



7 Procurando eventos de manutenção

a. Procurando mensagens de autovacuum:

```text
[postgres@localhost ~]$ grep -i "autovacuum" /var/lib/pgsql/17/data/log/*.log
[postgres@localhost ~]$ 

```


b. Procurando mensagens de VACUUM:

```text
[postgres@localhost ~]$ grep -i "vacuum" /var/lib/pgsql/17/data/log/*.log
[postgres@localhost ~]$ 

```

c. Procurando erros:

```text

[postgres@localhost ~]$ grep -i "ERROR" /var/lib/pgsql/17/data/log/*.log
[postgres@localhost ~]$ 


```


d. Procurando falhas mais graves:

```text

[postgres@localhost ~]$ grep -iE "FATAL|PANIC" /var/lib/pgsql/17/data/log/*.log
/var/lib/pgsql/17/data/log/postgresql-Fri.log:2026-12-07 12:31:57.449 -03 [9162] FATAL:  role "wsantos" não existe
/var/lib/pgsql/17/data/log/postgresql-Mon.log:2026-09-28 21:44:32.713 -03 [5615] FATAL:  role "wsantos" não existe
/var/lib/pgsql/17/data/log/postgresql-Mon.log:2026-09-28 21:46:18.406 -03 [5633] FATAL:  autenticação do tipo senha falhou para o usuário "postgres"
/var/lib/pgsql/17/data/log/postgresql-Mon.log:2026-09-28 21:51:51.210 -03 [5866] FATAL:  autenticação do tipo senha falhou para o usuário "postgres"
/var/lib/pgsql/17/data/log/postgresql-Mon.log:2026-09-28 21:54:01.013 -03 [5911] FATAL:  A autenticação do tipo peer falhou para o usuário "postgres"
/var/lib/pgsql/17/data/log/postgresql-Mon.log:2026-09-28 21:56:42.244 -03 [6026] FATAL:  autenticação do tipo senha falhou para o usuário "postgres"
/var/lib/pgsql/17/data/log/postgresql-Mon.log:2026-09-30 21:55:42.884 -03 [8978] FATAL:  autenticação do tipo senha falhou para o usuário "postgres"
[postgres@localhost ~]$ 

```


e. Procurnado mensagens relacionadas a conexões:


```text


[postgres@localhost ~]$ grep -iE "connection|disconnection|authentication" /var/lib/pgsql/17/data/log/*.log
[postgres@localhost ~]$ 

```


Interpretando os resultados:
- Mensagens de autovacuum indicam operações de manutenção automática registradas.
- Mensagens de VACUUM podem indicar manutenção manual ou automática.
- ERROR indica erros durante operações.
- FATAL indica uma falha que impede a continuação de determinada operação ou conexão.
- PANIC indica uma falha grave do servidor.
- Mensagens de conexão ajudam a investigar abertura e encerramento de sessões.



7. Consultando os logs pelo journalctl

 a. Investigando o serviço PostgreSQL.  
 
```text
[postgres@localhost ~]$ journalctl -u postgresql-17 --no-pager -n 50
Hint: You are currently not seeing messages from other users and the system.
      Users in groups 'adm', 'systemd-journal', 'wheel' can see all messages.
      Pass -q to turn off this notice.
No journal files were opened due to insufficient permissions.
[postgres@localhost ~]$

```

O comando não conseguiu abrir nenhum arquivo de log porque o usuário postgres não tem permissão de leitura neles.


b. Saindo do usuário postgres (exit) para voltar ao meu usuário root.


```text

[postgres@localhost ~]$ su
Senha: 
[root@localhost pgsql]#

```

c. Investigando o serviço PostgreSQL com usuário root.

```text
[root@localhost pgsql]# journalctl -u postgresql-17 --no-pager -n 50
dez 04 15:19:17 localhost.localdomain systemd[1]: Starting PostgreSQL 17 database server...
dez 04 15:19:18 localhost.localdomain postgres[984]: 2026-12-04 15:19:18.447 -03 [984] LOG:  redirecionando saída do log para processo coletor de log
dez 04 15:19:18 localhost.localdomain postgres[984]: 2026-12-04 15:19:18.447 -03 [984] DICA:  Saída futura do log aparecerá no diretório "log".
dez 04 15:19:18 localhost.localdomain systemd[1]: Started PostgreSQL 17 database server.
[root@localhost pgsql]# 

```

d. Procurando erros:


```text
[root@localhost pgsql]# journalctl -u postgresql-17 --no-pager | grep -iE "error|fatal|panic"
[root@localhost pgsql]# 


```

e. Procurando mensagens de inicialização e encerramento.


```text

[root@localhost pgsql]# journalctl -u postgresql-17 --no-pager | grep -iE "starting|started|stopping|stopped"
dez 04 15:19:17 localhost.localdomain systemd[1]: Starting PostgreSQL 17 database server...
dez 04 15:19:18 localhost.localdomain systemd[1]: Started PostgreSQL 17 database server.
[root@localhost pgsql]# 


```

f. Visualizando mensagens recentes continuamente.

```text

[root@localhost pgsql]# journalctl -u postgresql-17 -f
dez 04 15:19:17 localhost.localdomain systemd[1]: Starting PostgreSQL 17 database server...
dez 04 15:19:18 localhost.localdomain postgres[984]: 2026-12-04 15:19:18.447 -03 [984] LOG:  redirecionando saída do log para processo coletor de log
dez 04 15:19:18 localhost.localdomain postgres[984]: 2026-12-04 15:19:18.447 -03 [984] DICA:  Saída futura do log aparecerá no diretório "log".
dez 04 15:19:18 localhost.localdomain systemd[1]: Started PostgreSQL 17 database server.

```

Comando usado para sair da visualização contínua, pressionado Ctrl + C.

8. Investigando se o autovacuum está funcionando


```text

[root@localhost pgsql]# sudo -u postgres psql
psql (17.11)
Digite "help" para obter ajuda.
postgres=# SHOW autovacuum;
 autovacuum 
------------
 on
(1 linha)

postgres=# 


```

9. Agora consultando as estatísticas das tabelas:

```text

postgres=# SELECT
    schemaname,
    relname,
    n_live_tup,
    n_dead_tup,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze
FROM pg_stat_user_tables
ORDER BY relname;
 schemaname | relname | n_live_tup | n_dead_tup | last_vacuum | last_autovac
uum | last_analyze | last_autoanalyze 
------------+---------+------------+------------+-------------+-------------
----+--------------+------------------
(0 linha)

postgres=# 


   
```

Entendendo as colunas:

Coluna	Significado
- schemaname:	Schema da tabela.
- relname:	Nome da tabela.
- n_live_tup:	Estimativa de tuplas vivas.
- n_dead_tup:	Estimativa de tuplas mortas.
- last_vacuum:	Último VACUUM manual registrado.
- last_autovacuum:	Último autovacuum registrado.
- last_analyze:	Último ANALYZE manual registrado.
- last_autoanalyze:	Último ANALYZE automático registrado.
  

10. Verificando as configurações de logging e autovacuum


```text
postgres=# SELECT
    name,
    setting,
    unit,
    context
FROM pg_settings
WHERE name LIKE 'autovacuum%'
   OR name IN (
       'log_autovacuum_min_duration',
       'log_min_duration_statement',
       'log_connections',
       'log_disconnections'
   )
ORDER BY name;
                 name                  |  setting  | unit |      context    
  
---------------------------------------+-----------+------+-----------------
--
 autovacuum                            | on        |      | sighup
 autovacuum_analyze_scale_factor       | 0.1       |      | sighup
 autovacuum_analyze_threshold          | 50        |      | sighup
 autovacuum_freeze_max_age             | 200000000 |      | postmaster
 autovacuum_max_workers                | 3         |      | postmaster
 autovacuum_multixact_freeze_max_age   | 400000000 |      | postmaster
 autovacuum_naptime                    | 60        | s    | sighup
 autovacuum_vacuum_cost_delay          | 2         | ms   | sighup
 autovacuum_vacuum_cost_limit          | -1        |      | sighup
 autovacuum_vacuum_insert_scale_factor | 0.2       |      | sighup
 autovacuum_vacuum_insert_threshold    | 1000      |      | sighup
 autovacuum_vacuum_scale_factor        | 0.2       |      | sighup
 autovacuum_vacuum_threshold           | 50        |      | sighup
 autovacuum_work_mem                   | -1        | kB   | sighup
 log_autovacuum_min_duration           | 600000    | ms   | sighup
 log_connections                       | off       |      | superuser-backen
d
 log_disconnections                    | off       |      | superuser-backen
d
 log_min_duration_statement            | -1        | ms   | superuser
(18 linhas)

```

11. Consultando no banco correto

A view pg_stat_user_tables apresenta estatísticas das tabelas do banco ao qual eu estou conectado. Ela não reúne automaticamente as tabelas de todos os bancos da instância.

Como sminhas tabelas de laboratório estão no appdb, precisei consultar esse banco.



```text
postgres=# \q
[root@localhost pgsql]# sudo -u postgres psql -d appdb
psql (17.11)
Digite "help" para obter ajuda.

appdb=# SELECT current_database();
 current_database 
------------------
 appdb
(1 linha)

appdb=# SELECT
    schemaname,
    relname,
    n_live_tup,
    n_dead_tup,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze
FROM pg_stat_user_tables
ORDER BY relname;
 schemaname |  relname   | n_live_tup | n_dead_tup |          last_vacuum   
       |        last_autovacuum        |         last_analyze          |    
   last_autoanalyze        
------------+------------+------------+------------+------------------------
-------+-------------------------------+-------------------------------+----
---------------------------
 app        | mvcc_teste |        900 |          0 | 2026-12-09 16:51:39.224
628-03 | 2026-12-09 16:38:05.317469-03 | 2026-12-09 16:51:39.237425-03 | 202
6-12-09 16:37:05.310652-03
 app        | pessoas    |          0 |          0 |                        
       |                               |                               | 
(2 linhas)

appdb=# 


```


# Atividade 8 - Conhecendo as estatísticas de I/O e utilização do banco


1. Entrando no usuário postgres

```text
[root@localhost wsantos]# su - postgres
[postgres@localhost ~]$ 

```

Explicação:
- su: significa switch user, ou seja, trocar de usuário.
- -: carrega o ambiente de login do usuário escolhido.
- postgres: é o usuário administrativo do PostgreSQL no Linux.


2. Abrindo o banco appdb

```text

[postgres@localhost ~]$ psql -d appdb
psql (17.11)
Digite "help" para obter ajuda.

appdb=# 

```

Explicação:

- psql: é o terminal interativo do PostgreSQL.
- -d: indica qual banco de dados queremos acessar.
- appdb: é o nome do banco que você já utiliza nas atividades.

O appdb=# indica que estou conectado ao banco.


2.1. Confirmando o ambiente

```text
appdb=# SELECT current_database();
 current_database 
------------------
 appdb
(1 linha)

appdb=# 

```

Explicação:
- SELECT: solicita a consulta de uma informação.
- current_database(): é uma função que retorna o nome do banco atualmente conectado.
- ;: encerra o comando SQL.


2.2 Consultando a versão do PostgreSQL


```text

appdb=# SELECT version();
                                                  version                   
                                
----------------------------------------------------------------------------
--------------------------------
 PostgreSQL 17.11 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 11.5.0 20240
719 (Red Hat 11.5.0-14), 64-bit
(1 linha)

appdb=# 

```
A função version() retorna informações sobre a versão do PostgreSQL em execução.



3. Entendendo a coleta de estatísticas, consultando as estatísticas, precisamos saber se o PostgreSQL está coletando as informações necessárias.


```text

 PostgreSQL 17.11 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 11.5.0 20240
719 (Red Hat 11.5.0-14), 64-bit
(1 linha)

appdb=# SHOW track_counts;
 track_counts 
--------------
 on
(1 linha)

appdb=# 

```

O que é track_counts?

É uma configuração que controla a coleta de estatísticas de atividade do banco.

Quando está on, o PostgreSQL coleta contagens utilizadas em estatísticas como as de tabelas e bancos de dados.



3.1 Verificando o tempo gasto em operações de I/O.

```text
appdb=# SHOW track_io_timing;
 track_io_timing 
-----------------
 off
(1 linha)

appdb=# ]

```
Essa configuração controla a coleta de informações sobre o tempo gasto em operações de I/O.



3.2 Conferindo o tamanho dos blocos

```text

appdb=# SHOW block_size;
 block_size 
------------
 8192
(1 linha)

appdb=# 

```

O comando SHOW consulta configurações do PostgreSQL.

block_size informa o tamanho de cada bloco em bytes.


4. Conhecendo a estrutura da view

   
Uma view é uma visão dos dados disponibilizados pelo banco de dados.

Ela funciona como uma consulta previamente organizada que apresenta informações de acordo com sua finalidade. No nosso caso, pg_stat_io é uma view de monitoramento do PostgreSQL.

Ela permite observar estatísticas de operações de entrada e saída realizadas por diferentes processos internos.

 ```text
  
appdb=# \d pg_stat_io
                         Visão "pg_catalog.pg_stat_io"
     Coluna     |           Tipo           | Ordenação | Pode ser nulo | P
adrão 
----------------+--------------------------+-----------+---------------+--
------
 backend_type   | text                     |           |               | 
 object         | text                     |           |               | 
 context        | text                     |           |               | 
 reads          | bigint                   |           |               | 
 read_time      | double precision         |           |               | 
 writes         | bigint                   |           |               | 
 write_time     | double precision         |           |               | 
 writebacks     | bigint                   |           |               | 
 writeback_time | double precision         |           |               | 
 extends        | bigint                   |           |               | 
 extend_time    | double precision         |           |               | 
 op_bytes       | bigint                   |           |               | 
 hits           | bigint                   |           |               | 
 evictions      | bigint                   |           |               | 
 reuses         | bigint                   |           |               | 
 fsyncs         | bigint                   |           |               | 
 fsync_time     | double precision         |           |               | 
 stats_reset    | timestamp with time zone |           |               | 

appdb=# 


```
Entendendo o comando:

- \d: comando interno do psql utilizado para descrever objetos do banco.
- pg_stat_io: nome da view que queremos investigar.
O resultado apresentará as colunas disponíveis, seus tipos e a estrutura da view.

  
4.1 Consultando todas as informações da view


 ```text

appdb=# SELECT *
FROM pg_stat_io;
    backend_type     |    object     |  context  | reads | read_time | writes | write_time | writebacks | writeback_time | extends | extend_time | op_bytes | 
 hits  | evictions | reuses | fsyncs | fsync_time |          stats_reset          
---------------------+---------------+-----------+-------+-----------+--------+------------+------------+----------------+---------+-------------+----------+-
-------+-----------+--------+--------+------------+-------------------------------
 client backend      | relation      | bulkread  |     0 |         0 |      0 |          0 |          0 |              0 |         |             |     8192 | 
     0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 client backend      | relation      | bulkwrite |     0 |         0 |      0 |          0 |          0 |              0 |       0 |           0 |     8192 | 
     0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 client backend      | relation      | normal    |   674 |         0 |      0 |          0 |          0 |              0 |      30 |           0 |     8192 | 
 23487 |         0 |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 client backend      | relation      | vacuum    |     0 |         0 |      0 |          0 |          0 |              0 |       0 |           0 |     8192 | 
    74 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 client backend      | temp relation | normal    |     0 |         0 |      0 |          0 |            |                |       0 |           0 |     8192 | 
     0 |         0 |        |        |            | 2026-12-03 16:08:39.763678-03
 autovacuum launcher | relation      | bulkread  |     0 |         0 |      0 |          0 |          0 |              0 |         |             |     8192 | 
     0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 autovacuum launcher | relation      | normal    |     1 |         0 |      0 |          0 |          0 |              0 |         |             |     8192 | 
   338 |         0 |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 autovacuum worker   | relation      | bulkread  |     0 |         0 |      0 |          0 |          0 |              0 |         |             |     8192 | 
     0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 autovacuum worker   | relation      | normal    |   181 |         0 |      0 |          0 |          0 |              0 |       1 |           0 |     8192 | 
357381 |         0 |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 autovacuum worker   | relation      | vacuum    |     0 |         0 |      0 |          0 |          0 |              0 |       0 |           0 |     8192 | 
    93 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 background worker   | relation      | bulkread  |     0 |         0 |      0 |          0 |          0 |              0 |         |             |     8192 | 
     0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 background worker   | relation      | bulkwrite |     0 |         0 |      0 |          0 |          0 |              0 |       0 |           0 |     8192 | 
     0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 background worker   | relation      | normal    |     0 |         0 |      0 |          0 |          0 |              0 |       0 |           0 |     8192 | 
     0 |         0 |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 background worker   | relation      | vacuum    |     0 |         0 |      0 |          0 |          0 |              0 |       0 |           0 |     8192 | 
     0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 background worker   | temp relation | normal    |     0 |         0 |      0 |          0 |            |                |       0 |           0 |     8192 | 
     0 |         0 |        |        |            | 2026-12-03 16:08:39.763678-03
 walsender           | relation      | bulkread  |     0 |         0 |      0 |          0 |          0 |              0 |         |             |     8192 | 
     0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 walsender           | relation      | bulkwrite |     0 |         0 |      0 |          0 |          0 |              0 |       0 |           0 |     8192 | 
     0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 walsender           | relation      | normal    |     0 |         0 |      0 |          0 |          0 |              0 |       0 |           0 |     8192 | 
     0 |         0 |        |      0 |          0 | 2026-12-03 16:08:39.763678-03
 walsender           | relation      | vacuum    |     0 |         0 |      0 |          0 |          0 |              0 |       0 |           0 |     8192 | 
     0 |         0 |      0 |        |            | 2026-12-03 16:08:39.763678-03
 walsender           | temp relation | normal    |     0 |         0 |      0 |          0 |            |                |       0 |           0 |     8192 | 
     0 |         0 |        |        |            | 2026-12-03 16:08:39.763678-03
 slotsync worker     | relation      | bulkread  |     0 |         0 |      0 |          0 |          0 |              0 |         |             |     8192 | 
--Mais--

 ```


Explicar cada parte do comando executado:

SELECT

É a instrução SQL utilizada para consultar informações.

*

O asterisco significa que queremos todas as colunas disponíveis.

FROM

Indica de onde os dados serão consultados.

pg_stat_io

É a view que contém as estatísticas de I/O.

Portanto, a leitura completa é:

"Selecione todas as colunas da view pg_stat_io."

Entendendo as principais colunas
### Entendendo as principais colunas (`pg_stat_io`)

| Coluna | O que significa |
| :--- | :--- |
| `backend_type` | Tipo de processo que realizou a operação. |
| `object` | Tipo de objeto envolvido na operação. |
| `context` | Contexto em que ocorreu o I/O. |
| `reads` | Quantidade de operações de leitura. |
| `read_time` | Tempo gasto nas leituras, em milissegundos. |
| `writes` | Quantidade de operações de escrita. |
| `write_time` | Tempo gasto nas escritas, em milissegundos. |
| `writebacks` | Quantidade de solicitações de gravação de páginas modificadas. |
| `extends` | Quantidade de operações de extensão de arquivos de relação. |
| `hits` | Quantidade de blocos encontrados nos buffers compartilhados. |
| `evictions` | Quantidade de blocos removidos dos buffers. |
| `reuses` | Quantidade de blocos reutilizados durante operações de I/O. |
| `fsyncs` | Quantidade de operações de sincronização. |
| `fsync_time` | Tempo gasto nas sincronizações. |
| `op_bytes` | Tamanho em bytes de cada unidade de operação. |




4.2 Consultando as estatísticas de forma organizada


 ```text
appdb=# SELECT
    backend_type,
    object,
    context,
    reads,
    writes,
    extends,
    hits,
    evictions,
    reuses,
    fsyncs
FROM pg_stat_io
ORDER BY backend_type, object, context;
    backend_type     |    object     |  context  | reads | writes | extends |  hits  | evictions | reuses | fsyncs 
---------------------+---------------+-----------+-------+--------+---------+--------+-----------+--------+--------
 autovacuum launcher | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 autovacuum launcher | relation      | normal    |     1 |      0 |         |    338 |         0 |        |      0
 autovacuum worker   | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 autovacuum worker   | relation      | normal    |   181 |      0 |       1 | 359747 |         0 |        |      0
 autovacuum worker   | relation      | vacuum    |     0 |      0 |       0 |     93 |         0 |      0 |       
 background worker   | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 background worker   | relation      | bulkwrite |     0 |      0 |       0 |      0 |         0 |      0 |       
 background worker   | relation      | normal    |     0 |      0 |       0 |      0 |         0 |        |      0
 background worker   | relation      | vacuum    |     0 |      0 |       0 |      0 |         0 |      0 |       
 background worker   | temp relation | normal    |     0 |      0 |       0 |      0 |         0 |        |       
 background writer   | relation      | normal    |       |      0 |         |        |           |        |      0
 checkpointer        | relation      | normal    |       |    145 |         |        |           |        |     88
 client backend      | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 client backend      | relation      | bulkwrite |     0 |      0 |       0 |      0 |         0 |      0 |       
 client backend      | relation      | normal    |   676 |      0 |      30 |  23501 |         0 |        |      0
 client backend      | relation      | vacuum    |     0 |      0 |       0 |     74 |         0 |      0 |       
 client backend      | temp relation | normal    |     0 |      0 |       0 |      0 |         0 |        |       
 slotsync worker     | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 slotsync worker     | relation      | bulkwrite |     0 |      0 |       0 |      0 |         0 |      0 |       
 slotsync worker     | relation      | normal    |     0 |      0 |       0 |      0 |         0 |        |      0
 slotsync worker     | relation      | vacuum    |     0 |      0 |       0 |      0 |         0 |      0 |       
 slotsync worker     | temp relation | normal    |     0 |      0 |       0 |      0 |         0 |        |       
 standalone backend  | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 standalone backend  | relation      | bulkwrite |     0 |      0 |       0 |      0 |         0 |      0 |       
 standalone backend  | relation      | normal    |     0 |      0 |       0 |      0 |         0 |        |      0
 standalone backend  | relation      | vacuum    |     0 |      0 |       0 |      0 |         0 |      0 |       
 startup             | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 startup             | relation      | bulkwrite |     0 |      0 |       0 |      0 |         0 |      0 |       
 startup             | relation      | normal    |     0 |      0 |       0 |      0 |         0 |        |      0
 startup             | relation      | vacuum    |     0 |      0 |       0 |      0 |         0 |      0 |       
 walsender           | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 walsender           | relation      | bulkwrite |     0 |      0 |       0 |      0 |         0 |      0 |       
 walsender           | relation      | normal    |     0 |      0 |       0 |      0 |         0 |        |      0
 walsender           | relation      | vacuum    |     0 |      0 |       0 |      0 |         0 |      0 |       
 walsender           | temp relation | normal    |     0 |      0 |       0 |      0 |         0 |        |       
(35 linhas)

appdb=# 


 ```

4.3 Consultando a estrutura



```text
appdb=# \d pg_stat_database
                           Visão "pg_catalog.pg_stat_database"
          Coluna          |           Tipo           | Ordenação | Pode ser nulo | Padrão 
--------------------------+--------------------------+-----------+---------------+--------
 datid                    | oid                      |           |               | 
 datname                  | name                     |           |               | 
 numbackends              | integer                  |           |               | 
 xact_commit              | bigint                   |           |               | 
 xact_rollback            | bigint                   |           |               | 
 blks_read                | bigint                   |           |               | 
 blks_hit                 | bigint                   |           |               | 
 tup_returned             | bigint                   |           |               | 
 tup_fetched              | bigint                   |           |               | 
 tup_inserted             | bigint                   |           |               | 
 tup_updated              | bigint                   |           |               | 
 tup_deleted              | bigint                   |           |               | 
 conflicts                | bigint                   |           |               | 
 temp_files               | bigint                   |           |               | 
 temp_bytes               | bigint                   |           |               | 
 deadlocks                | bigint                   |           |               | 
 checksum_failures        | bigint                   |           |               | 
 checksum_last_failure    | timestamp with time zone |           |               | 
 blk_read_time            | double precision         |           |               | 
 blk_write_time           | double precision         |           |               | 
 session_time             | double precision         |           |               | 
 active_time              | double precision         |           |               | 
 idle_in_transaction_time | double precision         |           |               | 
 sessions                 | bigint                   |           |               | 
 sessions_abandoned       | bigint                   |           |               | 
 sessions_fatal           | bigint                   |           |               | 
 sessions_killed          | bigint                   |           |               | 
 stats_reset              | timestamp with time zone |           |               | 

appdb=# 


 ```

Enquanto pg_stat_io permite investigar as operações de I/O por processo, objeto e contexto, pg_stat_database apresenta estatísticas gerais de cada banco de dados.

Ela ajuda a responder perguntas como:
- Quantos blocos foram lidos?
- Quantos blocos estavam no cache?
- Quantas transações foram confirmadas?
- Quantas transações foram desfeitas?
- Quantas linhas foram inseridas?
- Quantos deadlocks aconteceram?

### Entendendo os blocos lidos

A coluna **`blks_read`** contabiliza a quantidade de blocos que precisaram ser solicitados ao sistema operacional para leitura.

**Exemplo:**
- `blks_read`: `150`

Isso significa que foram contabilizadas 150 leituras de blocos para aquele banco.

> **Atenção:** não podemos afirmar que foram 150 acessos físicos ao disco. O sistema operacional pode ter atendido essas solicitações utilizando seu próprio cache.

### 4.4. Entendendo os blocos encontrados em cache

A coluna **`blks_hit`** contabiliza os blocos encontrados nos *buffers* compartilhados do PostgreSQL.

**Exemplo:**
- `blks_hit`: `950`

Isso significa que foram registrados 950 acertos nos *buffers* compartilhados. Quanto mais blocos são encontrados nos *buffers*, menos solicitações de leitura precisam ser feitas ao sistema operacional.

Podemos calcular uma proporção chamada **cache hit ratio**:

$$\text{Cache hit ratio} = \frac{\text{blks\_hit}}{\text{blks\_hit} + \text{blks\_read}} \times 100$$

Ela indica a proporção de blocos encontrados nos *buffers* compartilhados entre os blocos contabilizados como encontrados ou lidos.

> Não é um indicador absoluto de desempenho: precisa ser analisado junto com o volume de dados, o tipo de consulta e o comportamento do sistema.

### 4.5. Entendendo as transações

Duas colunas importantes:

- **`xact_commit`:** conta as transações confirmadas.
- **`xact_rollback`:** conta as transações desfeitas.

Imagine:
- Uma operação executada com sucesso e confirmada aumenta o contador de *commits*.
- Uma transação desfeita por `ROLLBACK` aumenta o contador de *rollbacks*.

O PostgreSQL utiliza transações para garantir a consistência das operações.

### Entendendo os conflitos e deadlocks

- **`conflicts`:** contabiliza conflitos de recuperação em servidores *standby* que provocam cancelamentos de consultas.
- **`deadlocks`:** contabiliza situações em que duas ou mais transações ficam aguardando recursos bloqueados umas pelas outras, formando um ciclo de dependência.

**Exemplo conceitual:**
- Transação A espera por um recurso que está bloqueado pela transação B.
- Transação B espera por um recurso que está bloqueado pela transação A.
- Nenhuma consegue continuar.

Isso caracteriza um *deadlock*. O PostgreSQL detecta essa situação e aborta uma das transações para permitir que o sistema prossiga.

> **Importante:** um valor zero em `conflicts` ou `deadlocks` significa apenas que não foram contabilizadas ocorrências no período registrado.


4.4 Consultando as estatísticas do appdb

```text

appdb=# SELECT
    datname,
    numbackends,
    xact_commit,
    xact_rollback,
    blks_read,
    blks_hit,
    tup_returned,
    tup_fetched,
    tup_inserted,
    tup_updated,
    tup_deleted,
    conflicts,
    deadlocks,
    blk_read_time,
    blk_write_time
FROM pg_stat_database
WHERE datname = current_database();
 datname | numbackends | xact_commit | xact_rollback | blks_read | blks_hit | tup_returned | tup_fetched | tup_inserted | tup_updated | tup_deleted | conflict
s | deadlocks | blk_read_time | blk_write_time 
---------+-------------+-------------+---------------+-----------+----------+--------------+-------------+--------------+-------------+-------------+---------
--+-----------+---------------+----------------
 appdb   |           1 |        4197 |             1 |       546 |   174398 |      1859319 |       37279 |         1240 |         623 |         300 |         
0 |         0 |             0 |              0
(1 linha)

appdb=# 


```

Entendendo os comandos novos.

WHERE

É uma cláusula utilizada para filtrar os resultados.

datname

É a coluna que identifica o nome do banco.

current_database()

É a função que retorna o banco ao qual estamos conectados.

Portanto:

WHERE datname = current_database()

Significa:

"Mostre somente as estatísticas do banco em que estou conectado."

Isso é importante porque pg_stat_database apresenta informações de vários bancos do mesmo servidor.


5. Criando a tabela de teste

```text

appdb=# CREATE TABLE app.io_teste_atividade8 (
    id SERIAL PRIMARY KEY,
    descricao VARCHAR(100),
    valor NUMERIC(10,2)
);
CREATE TABLE
appdb=# 

```

Entendendo o comando:
- CREATE TABLE: cria uma tabela.
- app.io_teste_atividade8: nome da tabela dentro do schema app.
- id SERIAL: cria um identificador numérico com incremento automático.
- PRIMARY KEY: define o identificador único de cada registro.
- descricao VARCHAR(100): armazena texto de até 100 caracteres.
- valor NUMERIC(10,2): armazena números com até duas casas decimais.

5.1 Conferindo a estrutura

```text
appdb=# \d app.io_teste_atividade8
                                           Tabela "app.io_teste_atividade8"
  Coluna   |          Tipo          | Ordenação | Pode ser nulo |                       Padrão                        
-----------+------------------------+-----------+---------------+-----------------------------------------------------
 id        | integer                |           | not null      | nextval('app.io_teste_atividade8_id_seq'::regclass)
 descricao | character varying(100) |           |               | 
 valor     | numeric(10,2)          |           |               | 
Índices:
    "io_teste_atividade8_pkey" PRIMARY KEY, btree (id)

5.2 Conferindo se a tabela está vazia

```text

appdb=# SELECT COUNT(*) FROM app.io_teste_atividade8;
 count 
-------
     0
(1 linha)

appdb=# 

```

5.3 Inserindo 5.000 registros  a tabela

```text


appdb=# INSERT INTO app.io_teste_atividade8 (descricao, valor)
SELECT
    'Registro ' || n,
    n * 10.50
FROM generate_series(1, 5000) AS n;
INSERT 0 5000
appdb=# 

```
Entendendo o comando:
- INSERT INTO: insere dados na tabela.
- generate_series(1, 5000): gera uma sequência de números de 1 até 5.000.
- 'Registro ' || n: junta o texto Registro ao número gerado.
- n * 10.50: calcula o valor de cada registro.

  
5.4 Conferindo se a tabela foi preenchida

```text
appdb=# SELECT COUNT(*) FROM app.io_teste_atividade8;
 count 
-------
  5000
(1 linha)

appdb=# 


```


5.5 Fazendo consultas de leitura

a. Consultando os dez primeiros registros:

```text
appdb=# SELECT *
FROM app.io_teste_atividade8
LIMIT 10;
 id |  descricao  | valor  
----+-------------+--------
  1 | Registro 1  |  10.50
  2 | Registro 2  |  21.00
  3 | Registro 3  |  31.50
  4 | Registro 4  |  42.00
  5 | Registro 5  |  52.50
  6 | Registro 6  |  63.00
  7 | Registro 7  |  73.50
  8 | Registro 8  |  84.00
  9 | Registro 9  |  94.50
 10 | Registro 10 | 105.00
(10 linhas)

appdb=# 


```

b. Consultndo um intervalo.

```text
appdb=# SELECT *
FROM app.io_teste_atividade8
WHERE id BETWEEN 100 AND 200;
 id  |  descricao   |  valor  
-----+--------------+---------
 100 | Registro 100 | 1050.00
 101 | Registro 101 | 1060.50
 102 | Registro 102 | 1071.00
 103 | Registro 103 | 1081.50
 104 | Registro 104 | 1092.00
 105 | Registro 105 | 1102.50
 106 | Registro 106 | 1113.00
 107 | Registro 107 | 1123.50
 108 | Registro 108 | 1134.00
 109 | Registro 109 | 1144.50
 110 | Registro 110 | 1155.00
 111 | Registro 111 | 1165.50
 112 | Registro 112 | 1176.00
 113 | Registro 113 | 1186.50
 114 | Registro 114 | 1197.00
 115 | Registro 115 | 1207.50
 116 | Registro 116 | 1218.00
 117 | Registro 117 | 1228.50
 118 | Registro 118 | 1239.00
 119 | Registro 119 | 1249.50
 120 | Registro 120 | 1260.00
 121 | Registro 121 | 1270.50
 122 | Registro 122 | 1281.00
 123 | Registro 123 | 1291.50
 124 | Registro 124 | 1302.00
 125 | Registro 125 | 1312.50
 126 | Registro 126 | 1323.00
 127 | Registro 127 | 1333.50
 128 | Registro 128 | 1344.00
 129 | Registro 129 | 1354.50
 130 | Registro 130 | 1365.00
 131 | Registro 131 | 1375.50
 132 | Registro 132 | 1386.00
 133 | Registro 133 | 1396.50
 134 | Registro 134 | 1407.00
 135 | Registro 135 | 1417.50
 136 | Registro 136 | 1428.00
 137 | Registro 137 | 1438.50
 138 | Registro 138 | 1449.00
--Mais--

```

c. Repitindo primeira consulta:


```text
appdb=# SELECT *
FROM app.io_teste_atividade8
LIMIT 10;
 id |  descricao  | valor  
----+-------------+--------
  1 | Registro 1  |  10.50
  2 | Registro 2  |  21.00
  3 | Registro 3  |  31.50
  4 | Registro 4  |  42.00
  5 | Registro 5  |  52.50
  6 | Registro 6  |  63.00
  7 | Registro 7  |  73.50
  8 | Registro 8  |  84.00
  9 | Registro 9  |  94.50
 10 | Registro 10 | 105.00
(10 linhas)

appdb=# 

```

Por que repetir?

A primeira consulta pode precisar buscar blocos que ainda não estão no cache do PostgreSQL. Na repetição, é possível que esses blocos já estejam disponíveis na memória compartilhada (shared_buffers), aumentando os hits.

Isso demonstra a diferença entre uma leitura que precisa buscar o bloco e outra que consegue encontrá-lo no cache.



d. Atualizando registros


```text
appdb=# UPDATE app.io_teste_atividade8
SET valor = valor + 50
WHERE id BETWEEN 100 AND 200;
UPDATE 101
appdb=# 

```

UPDATE 101: Isso acontece porque o intervalo entre 100 e 200, incluindo os dois extremos, contém 101 registros.


e. Conferindo se os valores foram aumentados em 50

```text
appdb=# SELECT *
FROM app.io_teste_atividade8
WHERE id BETWEEN 100 AND 105;
 id  |  descricao   |  valor  
-----+--------------+---------
 100 | Registro 100 | 1100.00
 101 | Registro 101 | 1110.50
 102 | Registro 102 | 1121.00
 103 | Registro 103 | 1131.50
 104 | Registro 104 | 1142.00
 105 | Registro 105 | 1152.50
(6 linhas)

appdb=# 

```

f. Excluindo registros


```text
appdb=# DELETE FROM app.io_teste_atividade8
WHERE id BETWEEN 100 AND 150;
DELETE 51
appdb=# 
```

g. Conferindo a quantidade restante:

```text
appdb=# DELETE FROM app.io_teste_atividade8
WHERE id BETWEEN 100 AND 150;
DELETE 51
appdb=# SELECT COUNT(*)
FROM app.io_teste_atividade8;
 count 
-------
  4949
(1 linha)

appdb=# 

```

No PostgreSQL, o DELETE não significa que os dados desapareceram fisicamente do arquivo imediatamente. Por causa do mecanismo MVCC, as versões antigas das linhas ficam marcadas como tuplas mortas, podendo ser tratadas posteriormente pelo VACUUM.


6. Consultando novamente as estatísticas de I/O

```text
appdb=# SELECT
    backend_type,
    object,
    context,
    reads,
    writes,
    extends,
    hits,
    evictions,
    reuses,
    fsyncs
FROM pg_stat_io
ORDER BY backend_type, object, context;
    backend_type     |    object     |  context  | reads | writes | extends |  hits  | evictions | reuses | fsyncs 
---------------------+---------------+-----------+-------+--------+---------+--------+-----------+--------+--------
 autovacuum launcher | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 autovacuum launcher | relation      | normal    |     1 |      0 |         |    338 |         0 |        |      0
 autovacuum worker   | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 autovacuum worker   | relation      | normal    |   185 |      0 |       2 | 505483 |         0 |        |      0
 autovacuum worker   | relation      | vacuum    |     0 |      0 |       0 |    165 |         0 |      0 |       
 background worker   | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 background worker   | relation      | bulkwrite |     0 |      0 |       0 |      0 |         0 |      0 |       
 background worker   | relation      | normal    |     0 |      0 |       0 |      0 |         0 |        |      0
 background worker   | relation      | vacuum    |     0 |      0 |       0 |      0 |         0 |      0 |       
 background worker   | temp relation | normal    |     0 |      0 |       0 |      0 |         0 |        |       
 background writer   | relation      | normal    |       |      0 |         |        |           |        |      0
 checkpointer        | relation      | normal    |       |    269 |         |        |           |        |    141
 client backend      | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 client backend      | relation      | bulkwrite |     0 |      0 |       0 |      0 |         0 |      0 |       
 client backend      | relation      | normal    |   684 |      0 |      88 |  46009 |         0 |        |      0
 client backend      | relation      | vacuum    |     0 |      0 |       0 |     74 |         0 |      0 |       
 client backend      | temp relation | normal    |     0 |      0 |       0 |      0 |         0 |        |       
 slotsync worker     | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 slotsync worker     | relation      | bulkwrite |     0 |      0 |       0 |      0 |         0 |      0 |       
 slotsync worker     | relation      | normal    |     0 |      0 |       0 |      0 |         0 |        |      0
 slotsync worker     | relation      | vacuum    |     0 |      0 |       0 |      0 |         0 |      0 |       
 slotsync worker     | temp relation | normal    |     0 |      0 |       0 |      0 |         0 |        |       
 standalone backend  | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 standalone backend  | relation      | bulkwrite |     0 |      0 |       0 |      0 |         0 |      0 |       
 standalone backend  | relation      | normal    |     0 |      0 |       0 |      0 |         0 |        |      0
 standalone backend  | relation      | vacuum    |     0 |      0 |       0 |      0 |         0 |      0 |       
 startup             | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 startup             | relation      | bulkwrite |     0 |      0 |       0 |      0 |         0 |      0 |       
 startup             | relation      | normal    |     0 |      0 |       0 |      0 |         0 |        |      0
 startup             | relation      | vacuum    |     0 |      0 |       0 |      0 |         0 |      0 |       
 walsender           | relation      | bulkread  |     0 |      0 |         |      0 |         0 |      0 |       
 walsender           | relation      | bulkwrite |     0 |      0 |       0 |      0 |         0 |      0 |       
 walsender           | relation      | normal    |     0 |      0 |       0 |      0 |         0 |        |      0
 walsender           | relation      | vacuum    |     0 |      0 |       0 |      0 |         0 |      0 |       
 walsender           | temp relation | normal    |     0 |      0 |       0 |      0 |         0 |        |       
(35 linhas)

appdb=# 

```

Comparndo com a consulta inicial:
- reads: operações de leitura.
- writes: operações de escrita.
- extends: operações de extensão de arquivos de relações.
- hits: blocos encontrados no cache.
- evictions: blocos retirados do cache.
- reuses: reutilizações de buffers.
- fsyncs: operações de sincronização dos dados com o armazenamento.



7. Consultando novamente as estatísticas do banco

```text

appdb=# SELECT
    datname,
    numbackends,
    xact_commit,
    xact_rollback,
    blks_read,
    blks_hit,
    tup_returned,
    tup_fetched,
    tup_inserted,
    tup_updated,
    tup_deleted,
    conflicts,
    deadlocks,
    blk_read_time,
    blk_write_time
FROM pg_stat_database
WHERE datname = current_database();
 datname | numbackends | xact_commit | xact_rollback | blks_read | blks_hit | tup_returned | tup_fetched | tup_inserted | tup_updated | tup_deleted | conflict
s | deadlocks | blk_read_time | blk_write_time 
---------+-------------+-------------+---------------+-----------+----------+--------------+-------------+--------------+-------------+-------------+---------
--+-----------+---------------+----------------
 appdb   |           1 |        5782 |             1 |       558 |   254913 |      2576351 |       49615 |         6280 |         726 |         351 |         
0 |         0 |             0 |              0
(1 linha)

appdb=# 

```

Comparndo com os valores iniciais que foi registrado.

O que observar:
- xact_commit: quantidade de transações confirmadas.
- blks_read: blocos solicitados para leitura.
- blks_hit: blocos encontrados no cache.
- tup_inserted: tuplas inseridas.
- tup_updated: tuplas atualizadas.
- tup_deleted: tuplas excluídas.
- deadlocks: quantidade de deadlocks registrados.

8. Calculando a taxa de acerto do cache

```text
appdb=# SELECT
    datname,
    blks_read,
    blks_hit,
    ROUND(
        100.0 * blks_hit /
        NULLIF(blks_hit + blks_read, 0),
        2
    ) AS cache_hit_ratio
FROM pg_stat_database
WHERE datname = current_database();
 datname | blks_read | blks_hit | cache_hit_ratio 
---------+-----------+----------+-----------------
 appdb   |       558 |   255209 |           99.78
(1 linha)

appdb=# 

```

Esse cálculo mostra a porcentagem de blocos encontrados no cache em relação ao total de blocos contabilizados entre leituras e acertos.

Por exemplo, uma taxa elevada indica que muitos blocos foram encontrados no cache compartilhado do PostgreSQL.



1. O que é I/O em um banco de dados?

I/O significa Input/Output, ou entrada e saída de dados. No PostgreSQL, representa operações de leitura e gravação de informações entre a memória e o sistema de armazenamento. Essas operações acontecem durante consultas, inserções, atualizações, exclusões e processos internos do banco.

2. Qual é a diferença entre uma leitura realizada no cache e uma leitura realizada no disco?

A leitura no cache acontece quando o PostgreSQL encontra o bloco de dados na memória compartilhada (shared_buffers), evitando solicitar uma nova leitura ao sistema operacional. Já quando o bloco não está no cache, o PostgreSQL solicita sua leitura ao sistema operacional. Essa leitura pode ser atendida pelo cache do próprio sistema operacional ou pelo dispositivo de armazenamento físico.

3. O que significa quando um bloco é encontrado no cache?

Significa que o PostgreSQL encontrou o bloco de dados na memória compartilhada, sem precisar solicitar uma nova leitura ao sistema operacional. Essa ocorrência é contabilizada como um hit e pode reduzir o tempo necessário para acessar os dados.

4. Como as estatísticas de I/O ajudam a identificar problemas de desempenho?

Elas permitem acompanhar operações de leitura, escrita, acertos no cache, gravações e sincronizações. Com essas informações, o administrador pode investigar possíveis gargalos, identificar padrões de acesso e avaliar se o banco está realizando muitas leituras ou aproveitando adequadamente a memória.

5. Por que as estatísticas de I/O não devem ser analisadas isoladamente?

Porque o desempenho do banco depende de vários fatores, como consultas executadas, índices, quantidade de dados, memória disponível, armazenamento e volume de acessos. Uma estatística isolada não explica necessariamente a causa de um problema. É preciso relacionar os indicadores com o comportamento geral do banco.




# Atividade 9 - Conhecendo as versões e o processo de atualização do PostgreSQL


1. Identificando a versão do servidor.

```text

[root@localhost wsantos]# sudo -u postgres psql -d appdb
psql (17.11)
Digite "help" para obter ajuda.

appdb=# SELECT version();
                                                  version                                                   
------------------------------------------------------------------------------------------------------------
 PostgreSQL 17.11 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 11.5.0 20240719 (Red Hat 11.5.0-14), 64-bit
(1 linha)

appdb=# SHOW server_version;
 server_version 
----------------
 17.11
(1 linha)

appdb=# SELECT current_database();
 current_database 
------------------
 appdb
(1 linha)

appdb=# \q
[root@localhost wsantos]# 

```


2. Identificando os pacotes instalados

```text

[root@localhost wsantos]# rpm -qa | grep -i postgresql
postgresql17-libs-17.11-1PGDG.rhel9.8.x86_64
postgresql17-17.11-1PGDG.rhel9.8.x86_64
postgresql17-server-17.11-1PGDG.rhel9.8.x86_64
[root@localhost wsantos]# 

```
O que significa cada parte?


a. rpm

É o gerenciador de pacotes RPM, utilizado no Rocky Linux e em outras distribuições da família Red Hat.

Um pacote RPM é um arquivo que contém programas, bibliotecas e informações necessárias para instalar um software.

b. -q

Significa query, ou consulta.

Estamos pedindo ao RPM para consultar informações sobre os pacotes.

c. -a

Significa all, ou todos.

rpm -qa Significa:

"Consulte todos os pacotes instalados no sistema."


d. |

Esse símbolo é chamado de pipe.

Ele envia a saída de um comando para outro comando.

e. grep

É uma ferramenta utilizada para procurar textos.

f. -i

Significa ignorar diferenças entre letras maiúsculas e minúsculas.

Assim, PostgreSQL, postgresql e POSTGRESQL podem ser encontrados.

g. postgresql

É o texto que estamos procurando.
O que estamos fazendo na prática?
Estamos perguntando ao Rocky Linux:

"Quais pacotes relacionados ao PostgreSQL estão instalados neste computador?"


Cada linha representa um pacote diferente.
- postgresql17: ferramentas e cliente.
- postgresql17-server: servidor do banco de dados.
- postgresql17-libs: bibliotecas necessárias.
- postgresql17-contrib: extensões e funcionalidades adicionais.

Entendendo cada parte do pacote:


```text

postgresql17-server-17.11-1PGDG.rhel9.x86_64

```

Parte	Significado


postgresql17-server	Nome do pacote


17.11	Versão do software


1PGDG	Identificação da compilação


rhel9	Família de distribuição compatível

x86_64	Arquitetura de 64 bits

O termo PGDG identifica o empacotamento do PostgreSQL Global Development Group.


3. Entendendo os pacotes individualmente


```text
[root@localhost wsantos]# dnf list installed '*postgresql*'
Pacotes instalados
postgresql17.x86_64                                                            17.11-1PGDG.rhel9.8                                                     @pgdg17
postgresql17-libs.x86_64                                                       17.11-1PGDG.rhel9.8                                                     @pgdg17
postgresql17-server.x86_64                                                     17.11-1PGDG.rhel9.8                                                     @pgdg17
[root@localhost wsantos]# 

```

O que é dnf?

É o gerenciador de pacotes do Rocky Linux.

Ele permite:
- Instalar programas.
- Remover programas.
- Atualizar programas.
- Consultar pacotes.
- Consultar repositórios.
  
Entendendo os parâmetros:
- list: solicita uma listagem.
- installed: filtra os pacotes instalados.
- '*postgresql*': procura nomes que contenham PostgreSQL.
As aspas protegem os caracteres * para que o próprio DNF interprete o padrão.




Qual a diferença entre RPM e DNF?

O RPM consulta diretamente o banco local de pacotes instalados. O DNF oferece uma camada de gerenciamento que também trabalha com repositórios e dependências.

Pense assim:
- RPM: consulta e administra pacotes individualmente.
- DNF: administra pacotes e resolve dependências entre eles.


4. Identificando o repositório de origem

   
```text
[root@localhost wsantos]# dnf repolist --enabled
id do repo                                            nome do repo
appstream                                             Rocky Linux 9 - AppStream
baseos                                                Rocky Linux 9 - BaseOS
epel                                                  Extra Packages for Enterprise Linux 9 - x86_64
epel-cisco-openh264                                   Extra Packages for Enterprise Linux 9 openh264 (From Cisco) - x86_64
extras                                                Rocky Linux 9 - Extras
pgdg-common                                           PostgreSQL common RPMs for RHEL / Rocky Linux / AlmaLinux 9.8 - x86_64
pgdg14                                                PostgreSQL 14 for RHEL / Rocky Linux / AlmaLinux 9.8 - x86_64
pgdg15                                                PostgreSQL 15 for RHEL / Rocky Linux / AlmaLinux 9.8 - x86_64
pgdg16                                                PostgreSQL 16 for RHEL / Rocky Linux / AlmaLinux 9.8 - x86_64
pgdg17                                                PostgreSQL 17 for RHEL / Rocky Linux / AlmaLinux 9.8 - x86_64
pgdg18                                                PostgreSQL 18 for RHEL / Rocky Linux / AlmaLinux 9.8 - x86_64
[root@localhost wsantos]# 

```

Explicação

- dnf: gerenciador de pacotes.
- repolist: lista os repositórios.
- --enabled: mostra os repositórios habilitados.

Um repositório é como uma biblioteca de programas disponíveis para instalação e atualização.

O Rocky Linux pode disponibilizar PostgreSQL por seus próprios repositórios. Também existe o repositório oficial de pacotes do projeto PostgreSQL, conhecido como PGDG.

O PGDG permite utilizar versões específicas do PostgreSQL independentemente da versão padrão disponibilizada pela distribuição.


5. Procurando repositórios relacionados ao PostgreSQL, inclusive os desabilitados.


```text
[root@localhost wsantos]# dnf repolist all | grep -i postgres
pgdg-common                      PostgreSQL common RPMs for RHEL /  habilitado
pgdg-common-debuginfo            PostgreSQL common RPMs for RHEL /  desabilitado
pgdg-common-source               PostgreSQL common SRPMs for RHEL / desabilitado
pgdg-common-testing              PostgreSQL common testing RPMs for desabilitado
pgdg-common-testing-source       PostgreSQL common testing SRPMs fo desabilitado
pgdg14                           PostgreSQL 14 for RHEL / Rocky Lin habilitado
pgdg14-debuginfo                 PostgreSQL 14 for RHEL / Rocky Lin desabilitado
pgdg14-source                    PostgreSQL 14 for RHEL / Rocky Lin desabilitado
pgdg14-updates-testing           PostgreSQL 14 for RHEL / Rocky Lin desabilitado
pgdg14-updates-testing-debuginfo PostgreSQL 14 for RHEL / Rocky Lin desabilitado
pgdg14-updates-testing-source    PostgreSQL 14 for RHEL / Rocky Lin desabilitado
pgdg15                           PostgreSQL 15 for RHEL / Rocky Lin habilitado
pgdg15-debuginfo                 PostgreSQL 15 for RHEL / Rocky Lin desabilitado
pgdg15-source                    PostgreSQL 15 for RHEL / Rocky Lin desabilitado
pgdg15-updates-testing           PostgreSQL 15 for RHEL / Rocky Lin desabilitado
pgdg15-updates-testing-debuginfo PostgreSQL 15 for RHEL / Rocky Lin desabilitado
pgdg15-updates-testing-source    PostgreSQL 15 for RHEL / Rocky Lin desabilitado
pgdg16                           PostgreSQL 16 for RHEL / Rocky Lin habilitado
pgdg16-debuginfo                 PostgreSQL 16 for RHEL / Rocky Lin desabilitado
pgdg16-source                    PostgreSQL 16 for RHEL / Rocky Lin desabilitado
pgdg16-updates-testing           PostgreSQL 16 for RHEL / Rocky Lin desabilitado
pgdg16-updates-testing-debuginfo PostgreSQL 16 for RHEL / Rocky Lin desabilitado
pgdg16-updates-testing-source    PostgreSQL 16 for RHEL / Rocky Lin desabilitado
pgdg17                           PostgreSQL 17 for RHEL / Rocky Lin habilitado
pgdg17-debuginfo                 PostgreSQL 17 for RHEL / Rocky Lin desabilitado
pgdg17-source                    PostgreSQL 17 for RHEL / Rocky Lin desabilitado
pgdg17-updates-testing           PostgreSQL 17 for RHEL / Rocky Lin desabilitado
pgdg17-updates-testing-debuginfo PostgreSQL 17 for RHEL / Rocky Lin desabilitado
pgdg17-updates-testing-source    PostgreSQL 17 for RHEL / Rocky Lin desabilitado
pgdg18                           PostgreSQL 18 for RHEL / Rocky Lin habilitado
pgdg18-debuginfo                 PostgreSQL 18 for RHEL / Rocky Lin desabilitado
pgdg18-source                    PostgreSQL 18 for RHEL / Rocky Lin desabilitado
pgdg18-updates-testing           PostgreSQL 18 for RHEL / Rocky Lin desabilitado
pgdg18-updates-testing-debuginfo PostgreSQL 18 for RHEL / Rocky Lin desabilitado
pgdg18-updates-testing-source    PostgreSQL 18 for RHEL / Rocky Lin desabilitado
pgdg19-updates-testing           PostgreSQL 19 for RHEL / Rocky Lin desabilitado
pgdg19-updates-testing-debuginfo PostgreSQL 19 for RHEL / Rocky Lin desabilitado
pgdg19-updates-testing-source    PostgreSQL 19 for RHEL / Rocky Lin desabilitado
pgdg20-updates-testing           PostgreSQL 20 for RHEL / Rocky Lin desabilitado
pgdg20-updates-testing-debuginfo PostgreSQL 20 for RHEL / Rocky Lin desabilitado
pgdg20-updates-testing-source    PostgreSQL 20 for RHEL / Rocky Lin desabilitado
[root@localhost wsantos]# 

```
Por que verificar isso?

Porque o DNF consulta os repositórios habilitados para encontrar atualizações. Se o repositório correto não estiver habilitado, ele pode não encontrar a versão esperada.



6. Investigando os arquivos de configuração dos repositórios


a. 1º Investigação

```text
[root@localhost wsantos]# ls -l /etc/yum.repos.d/
total 52
-rw-r--r--. 1 root root  1052 jun 23  2026 epel-cisco-openh264.repo
-rw-r--r--. 1 root root  1333 jun 23  2026 epel.repo
-rw-r--r--. 1 root root  1432 jun 23  2026 epel-testing.repo
-rw-r--r--. 1 root root 14406 jul 16 17:49 pgdg-redhat-all.repo
-rw-r--r--. 1 root root  6610 ago 14 07:17 rocky-addons.repo
-rw-r--r--. 1 root root  1165 ago 14 07:17 rocky-devel.repo
-rw-r--r--. 1 root root  2387 ago 14 07:17 rocky-extras.repo
-rw-r--r--. 1 root root  3417 ago 14 07:17 rocky.repo
-rw-r--r--. 1 root root  1425 ago 14 07:17 rocky-security.repo
[root@localhost wsantos]# 

```

Vamos entender:
- ls: lista arquivos e diretórios.
- -l: apresenta informações detalhadas.
- /etc/yum.repos.d/: diretório onde ficam os arquivos de configuração dos repositórios.


b. 2º Investigação


```text
[root@localhost wsantos]# grep -i -n -E 'postgres|pgdg' /etc/yum.repos.d/*.repo
/etc/yum.repos.d/pgdg-redhat-all.repo:2:# PGDG Red Hat Enterprise Linux / Rocky Linux / AlmaLinux repositories	#
/etc/yum.repos.d/pgdg-redhat-all.repo:5:# PGDG Red Hat Enterprise Linux / Rocky Linux / AlmaLinux stable common
/etc/yum.repos.d/pgdg-redhat-all.repo:6:# repository for all PostgreSQL versions
/etc/yum.repos.d/pgdg-redhat-all.repo:8:[pgdg-common]
/etc/yum.repos.d/pgdg-redhat-all.repo:9:name=PostgreSQL common RPMs for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:10:baseurl=https://download.postgresql.org/pub/repos/yum/common/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:13:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:16:# We provide extra packages to support some of the RPMs in the PostgreSQL RPM
/etc/yum.repos.d/pgdg-redhat-all.repo:19:[pgdg-rhel9-extras]
/etc/yum.repos.d/pgdg-redhat-all.repo:20:name=Extra packages to support some RPMs in the PostgreSQL RPM repo for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:21:baseurl=https://download.postgresql.org/pub/repos/yum/extras/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:24:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:27:[pgdg-rhel9-extras-testing]
/etc/yum.repos.d/pgdg-redhat-all.repo:28:name=Extra packages to support some RPMs in the PostgreSQL RPM repo for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:29:baseurl=https://download.postgresql.org/pub/repos/yum/testing/extras/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:32:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:35:# PGDG Red Hat Enterprise Linux / Rocky Linux / AlmaLinux stable repositories:
/etc/yum.repos.d/pgdg-redhat-all.repo:37:[pgdg18]
/etc/yum.repos.d/pgdg-redhat-all.repo:38:name=PostgreSQL 18 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:39:baseurl=https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:42:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:45:[pgdg17]
/etc/yum.repos.d/pgdg-redhat-all.repo:46:name=PostgreSQL 17 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:47:baseurl=https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:50:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:53:[pgdg16]
/etc/yum.repos.d/pgdg-redhat-all.repo:54:name=PostgreSQL 16 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:55:baseurl=https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:58:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:61:[pgdg15]
/etc/yum.repos.d/pgdg-redhat-all.repo:62:name=PostgreSQL 15 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:63:baseurl=https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:66:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:69:[pgdg14]
/etc/yum.repos.d/pgdg-redhat-all.repo:70:name=PostgreSQL 14 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:71:baseurl=https://download.postgresql.org/pub/repos/yum/14/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:74:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:77:# PGDG RHEL / Rocky Linux / AlmaLinux Updates Testing common repositories.
/etc/yum.repos.d/pgdg-redhat-all.repo:79:[pgdg-common-testing]
/etc/yum.repos.d/pgdg-redhat-all.repo:80:name=PostgreSQL common testing RPMs for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:81:baseurl=https://download.postgresql.org/pub/repos/yum/testing/common/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:84:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:87:# PGDG RHEL / Rocky Linux / AlmaLinux Updates Testing repositories. (These packages should not be used in production)
/etc/yum.repos.d/pgdg-redhat-all.repo:88:# Available for PostgreSQL 14 and above.
/etc/yum.repos.d/pgdg-redhat-all.repo:90:[pgdg20-updates-testing]
/etc/yum.repos.d/pgdg-redhat-all.repo:91:name=PostgreSQL 20 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:92:baseurl=https://download.postgresql.org/pub/repos/yum/testing/20/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:95:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:98:[pgdg19-updates-testing]
/etc/yum.repos.d/pgdg-redhat-all.repo:99:name=PostgreSQL 19 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:100:baseurl=https://download.postgresql.org/pub/repos/yum/testing/19/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:103:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:106:[pgdg18-updates-testing]
/etc/yum.repos.d/pgdg-redhat-all.repo:107:name=PostgreSQL 18 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:108:baseurl=https://download.postgresql.org/pub/repos/yum/testing/18/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:111:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:114:[pgdg17-updates-testing]
/etc/yum.repos.d/pgdg-redhat-all.repo:115:name=PostgreSQL 17 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:116:baseurl=https://download.postgresql.org/pub/repos/yum/testing/17/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:119:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:122:[pgdg16-updates-testing]
/etc/yum.repos.d/pgdg-redhat-all.repo:123:name=PostgreSQL 16 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:124:baseurl=https://download.postgresql.org/pub/repos/yum/testing/16/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:127:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:130:[pgdg15-updates-testing]
/etc/yum.repos.d/pgdg-redhat-all.repo:131:name=PostgreSQL 15 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:132:baseurl=https://download.postgresql.org/pub/repos/yum/testing/15/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:135:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:138:[pgdg14-updates-testing]
/etc/yum.repos.d/pgdg-redhat-all.repo:139:name=PostgreSQL 14 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:140:baseurl=https://download.postgresql.org/pub/repos/yum/testing/14/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:143:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:146:# PGDG Red Hat Enterprise Linux / Rocky Linux / AlmaLinux SRPM testing common repository
/etc/yum.repos.d/pgdg-redhat-all.repo:148:[pgdg-common-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:149:name=PostgreSQL common SRPMs for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Source
/etc/yum.repos.d/pgdg-redhat-all.repo:150:baseurl=https://dnf-srpms.postgresql.org/srpms/common/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:153:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:156:# PGDG RHEL / Rocky Linux / AlmaLinux Extras SRPM repository
/etc/yum.repos.d/pgdg-redhat-all.repo:158:[pgdg-rhel9-extras-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:159:name=SRPMs of the Extras packages to support some RPMs in the PostgreSQL RPM repo RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:160:baseurl=https://dnf-srpms.postgresql.org/srpms/extras/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:163:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:166:# PGDG RHEL / Rocky Linux / AlmaLinux testing common SRPM repository for all PostgreSQL versions
/etc/yum.repos.d/pgdg-redhat-all.repo:168:[pgdg-common-testing-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:169:name=PostgreSQL common testing SRPMs for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:170:baseurl=https://dnf-srpms.postgresql.org/srpms/testing/common/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:173:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:176:# PGDG RHEL / Rocky Linux / AlmaLinux Extras Testing SRPM repository
/etc/yum.repos.d/pgdg-redhat-all.repo:178:[pgdg-rhel9-extras-testing-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:179:name=SRPMs of the Extras packages to support some RPMs in the PostgreSQL RPM repo RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:180:baseurl=https://dnf-srpms.postgresql.org/srpms/testing/extras/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:183:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:186:# PGDG Source RPMs (SRPMS) and their testing repositories:
/etc/yum.repos.d/pgdg-redhat-all.repo:188:[pgdg20-updates-testing-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:189:name=PostgreSQL 20 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Source updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:190:baseurl=https://dnf-srpms.postgresql.org/srpms/testing/20/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:193:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:196:[pgdg19-updates-testing-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:197:name=PostgreSQL 19 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Source updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:198:baseurl=https://dnf-srpms.postgresql.org/srpms/testing/19/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:201:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:204:[pgdg18-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:205:name=PostgreSQL 18 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Source
/etc/yum.repos.d/pgdg-redhat-all.repo:206:baseurl=https://dnf-srpms.postgresql.org/srpms/18/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:209:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:212:[pgdg18-updates-testing-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:213:name=PostgreSQL 18 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Source updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:214:baseurl=https://dnf-srpms.postgresql.org/srpms/testing/18/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:217:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:220:[pgdg17-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:221:name=PostgreSQL 17 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Source
/etc/yum.repos.d/pgdg-redhat-all.repo:222:baseurl=https://dnf-srpms.postgresql.org/srpms/17/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:225:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:228:[pgdg17-updates-testing-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:229:name=PostgreSQL 17 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Source updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:230:baseurl=https://dnf-srpms.postgresql.org/srpms/testing/17/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:233:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:236:[pgdg16-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:237:name=PostgreSQL 16 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Source
/etc/yum.repos.d/pgdg-redhat-all.repo:238:baseurl=https://dnf-srpms.postgresql.org/srpms/16/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:241:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:244:[pgdg16-updates-testing-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:245:name=PostgreSQL 16 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Source updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:246:baseurl=https://dnf-srpms.postgresql.org/srpms/testing/16/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:249:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:252:[pgdg15-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:253:name=PostgreSQL 15 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Source
/etc/yum.repos.d/pgdg-redhat-all.repo:254:baseurl=https://dnf-srpms.postgresql.org/srpms/15/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:257:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:260:[pgdg15-updates-testing-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:261:name=PostgreSQL 15 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Source updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:262:baseurl=https://dnf-srpms.postgresql.org/srpms/testing/15/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:265:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:268:[pgdg14-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:269:name=PostgreSQL 14 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Source
/etc/yum.repos.d/pgdg-redhat-all.repo:270:baseurl=https://dnf-srpms.postgresql.org/srpms/14/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:273:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:276:[pgdg14-updates-testing-source]
/etc/yum.repos.d/pgdg-redhat-all.repo:277:name=PostgreSQL 14 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Source updates testing
/etc/yum.repos.d/pgdg-redhat-all.repo:278:baseurl=https://dnf-srpms.postgresql.org/srpms/testing/14/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:281:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:286:[pgdg-common-debuginfo]
/etc/yum.repos.d/pgdg-redhat-all.repo:287:name=PostgreSQL common RPMs for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Debuginfo
/etc/yum.repos.d/pgdg-redhat-all.repo:288:baseurl=https://dnf-debuginfo.postgresql.org/debug/common/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:291:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:296:[pgdg18-debuginfo]
/etc/yum.repos.d/pgdg-redhat-all.repo:297:name=PostgreSQL 18 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Debuginfo
/etc/yum.repos.d/pgdg-redhat-all.repo:298:baseurl=https://dnf-debuginfo.postgresql.org/debug/18/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:301:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:304:[pgdg17-debuginfo]
/etc/yum.repos.d/pgdg-redhat-all.repo:305:name=PostgreSQL 17 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Debuginfo
/etc/yum.repos.d/pgdg-redhat-all.repo:306:baseurl=https://dnf-debuginfo.postgresql.org/debug/17/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:309:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:312:[pgdg16-debuginfo]
/etc/yum.repos.d/pgdg-redhat-all.repo:313:name=PostgreSQL 16 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Debuginfo
/etc/yum.repos.d/pgdg-redhat-all.repo:314:baseurl=https://dnf-debuginfo.postgresql.org/debug/16/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:317:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:320:[pgdg15-debuginfo]
/etc/yum.repos.d/pgdg-redhat-all.repo:321:name=PostgreSQL 15 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Debuginfo
/etc/yum.repos.d/pgdg-redhat-all.repo:322:baseurl=https://dnf-debuginfo.postgresql.org/debug/15/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:325:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:328:[pgdg14-debuginfo]
/etc/yum.repos.d/pgdg-redhat-all.repo:329:name=PostgreSQL 14 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Debuginfo
/etc/yum.repos.d/pgdg-redhat-all.repo:330:baseurl=https://dnf-debuginfo.postgresql.org/debug/14/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:333:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:337:# Available for PostgreSQL 14 and above.
^[[A/etc/yum.repos.d/pgdg-redhat-all.repo:339:[pgdg20-updates-testing-debuginfo]
/etc/yum.repos.d/pgdg-redhat-all.repo:340:name=PostgreSQL 20 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Debuginfo
/etc/yum.repos.d/pgdg-redhat-all.repo:341:baseurl=https://dnf-debuginfo.postgresql.org/testing/debug/20/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:344:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:347:[pgdg19-updates-testing-debuginfo]
/etc/yum.repos.d/pgdg-redhat-all.repo:348:name=PostgreSQL 19 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Debuginfo
/etc/yum.repos.d/pgdg-redhat-all.repo:349:baseurl=https://dnf-debuginfo.postgresql.org/testing/debug/19/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:352:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:355:[pgdg18-updates-testing-debuginfo]
/etc/yum.repos.d/pgdg-redhat-all.repo:356:name=PostgreSQL 18 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Debuginfo
/etc/yum.repos.d/pgdg-redhat-all.repo:357:baseurl=https://dnf-debuginfo.postgresql.org/testing/debug/18/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:360:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:363:[pgdg17-updates-testing-debuginfo]
/etc/yum.repos.d/pgdg-redhat-all.repo:364:name=PostgreSQL 17 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Debuginfo
/etc/yum.repos.d/pgdg-redhat-all.repo:365:baseurl=https://dnf-debuginfo.postgresql.org/testing/debug/17/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:368:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:371:[pgdg16-updates-testing-debuginfo]
/etc/yum.repos.d/pgdg-redhat-all.repo:372:name=PostgreSQL 16 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Debuginfo
/etc/yum.repos.d/pgdg-redhat-all.repo:373:baseurl=https://dnf-debuginfo.postgresql.org/testing/debug/16/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:376:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:379:[pgdg15-updates-testing-debuginfo]
/etc/yum.repos.d/pgdg-redhat-all.repo:380:name=PostgreSQL 15 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Debuginfo
/etc/yum.repos.d/pgdg-redhat-all.repo:381:baseurl=https://dnf-debuginfo.postgresql.org/testing/debug/15/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:384:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
/etc/yum.repos.d/pgdg-redhat-all.repo:387:[pgdg14-updates-testing-debuginfo]
/etc/yum.repos.d/pgdg-redhat-all.repo:388:name=PostgreSQL 14 for RHEL / Rocky Linux / AlmaLinux 9.8 - $basearch - Debuginfo
/etc/yum.repos.d/pgdg-redhat-all.repo:389:baseurl=https://dnf-debuginfo.postgresql.org/testing/debug/14/redhat/rhel-9.8-$basearch
/etc/yum.repos.d/pgdg-redhat-all.repo:392:gpgkey=file:///etc/pki/rpm-gpg/PGDG-RPM-GPG-KEY-RHEL
[root@localhost wsantos]# grep -i -n -E 'postgres|pgdg' /etc/yum.repos.d/*.repo

```

Vamos desmontar:
- grep: pesquisa textos.
- -i: ignora maiúsculas e minúsculas.
- -n: apresenta o número da linha.
- -E: permite utilizar expressões regulares.
- 'postgres|pgdg': procura PostgreSQL ou PGDG.
- *.repo: examina os arquivos com extensão .repo.

Aqui estamos procurando informações sobre a configuração dos repositórios.

O que você aprende com isso?

Aprende a investigar a origem dos programas instalados e entender de onde o Linux recebe atualizações.


7. Identificando a origem do pacote do servidor

a. 1º Investigação

 ```text
[root@localhost wsantos]# dnf info installed postgresql17-server
Pacotes instalados
Nome         : postgresql17-server
Versão       : 17.11
Lançamento   : 1PGDG.rhel9.8
Arquitetura  : x86_64
Tamanho      : 30 M
Origem       : postgresql17-17.11-1PGDG.rhel9.8.src.rpm
Repositório  : @System
A partir do  : pgdg17
Resumo       : The programs needed to create and run a PostgreSQL server
URL          : https://www.postgresql.org/
Licença      : PostgreSQL
Descrição    : PostgreSQL is an advanced Object-Relational database management system (DBMS).
             : The postgresql17-server package contains the programs needed to create
             : and run a PostgreSQL server, which will in turn allow you to create
             : and maintain PostgreSQL databases.

[root@localhost wsantos]# 

 ```

 Esse comando consulta os dados do pacote instalado.



b. 2º Investigação

 ```text

 [root@localhost wsantos]# rpm -qi postgresql17-server
Name        : postgresql17-server
Version     : 17.11
Release     : 1PGDG.rhel9.8
Architecture: x86_64
Install Date: sáb 29 ago 2026 08:43:05
Group       : Unspecified
Size        : 31279126
License     : PostgreSQL
Signature   : RSA/SHA256, ter 11 ago 2026 18:20:39, Key ID 40bca2b408b40d20
Source RPM  : postgresql17-17.11-1PGDG.rhel9.8.src.rpm
Build Date  : ter 11 ago 2026 16:39:04
Build Host  : pgrpms-rhel-9-8-x86-64-pgbuild
Vendor      : PostgreSQL Global Development Group
URL         : https://www.postgresql.org/
Summary     : The programs needed to create and run a PostgreSQL server
Description :
PostgreSQL is an advanced Object-Relational database management system (DBMS).
The postgresql17-server package contains the programs needed to create
and run a PostgreSQL server, which will in turn allow you to create
and maintain PostgreSQL databases.
[root@localhost wsantos]# 

 ```
Uma imformação importante:
- Vendor informa quem fornece o pacote.
- Version informa a versão do software.
- Release identifica a compilação do pacote.
- Architecture identifica a arquitetura suportada.
  
 O parâmetro -qi significa:
- -q: consultar.
- -i: apresentar informações detalhadas.
Esse comando consulta os metadados do pacote que estão registrados no RPM.


Por que usamos dois comandos?

Porque queremos comparar o que o DNF conhece sobre o pacote com as informações registradas diretamente no banco RPM.


8. Identificando o serviço PostgreSQL

a. 1º Investigação

 ```text

[root@localhost wsantos]# systemctl status postgresql-17
● postgresql-17.service - PostgreSQL 17 database server
     Loaded: loaded (/usr/lib/systemd/system/postgresql-17.service; enabled; preset: disabled)
     Active: active (running) since Fri 2026-12-04 15:19:18 -03; 3 weeks 4 days ago
       Docs: https://www.postgresql.org/docs/17/static/
   Main PID: 984 (postgres)
      Tasks: 7 (limit: 27496)
     Memory: 23.5M (peak: 41.4M)
        CPU: 1min 19.880s
     CGroup: /system.slice/postgresql-17.service
             ├─ 984 /usr/pgsql-17/bin/postgres -D /var/lib/pgsql/17/data/
             ├─1026 "postgres: logger "
             ├─1040 "postgres: checkpointer "
             ├─1041 "postgres: background writer "
             ├─1047 "postgres: walwriter "
             ├─1048 "postgres: autovacuum launcher "
             └─1049 "postgres: logical replication launcher "

dez 04 15:19:17 localhost.localdomain systemd[1]: Starting PostgreSQL 17 database server...
dez 04 15:19:18 localhost.localdomain postgres[984]: 2026-12-04 15:19:18.447 -03 [984] LOG:  redirecionando saída do log para processo coletor de log
dez 04 15:19:18 localhost.localdomain postgres[984]: 2026-12-04 15:19:18.447 -03 [984] DICA:  Saída futura do log aparecerá no diretório "log".
dez 04 15:19:18 localhost.localdomain systemd[1]: Started PostgreSQL 17 database server.
[root@localhost wsantos]# 

 ```

O systemctl é a ferramenta responsável pelo gerenciamento de serviços no Linux.

O status solicita o estado atual.

O postgresql-17 é o nome do serviço.

O que significa?
Informação	Significado

Loaded	Serviço reconhecido pelo sistema

Active	Estado atual

running	Serviço em execução

enabled	Configurado para iniciar automaticamente


b. 2º Investigação

 ```text

[root@localhost wsantos]# systemctl is-enabled postgresql-17
enabled
[root@localhost wsantos]# 

 ```

 Esse comando responde se o serviço está habilitado para iniciar automaticamente com o Rocky Linux.



c. 3º Investigação

 ```text
[root@localhost wsantos]# systemctl list-unit-files | grep postgresql
postgresql-17.service                      enabled         disabled
[root@localhost wsantos]# 

```

Procurando os arquivos de definição dos serviços PostgreSQL.


8. Verificando atualizações disponíveis

a. 1º Investigação (com erro)

```text

[root@localhost wsantos]# systemctl list-unit-files | grep postgresql
postgresql-17.service                      enabled         disabled
[root@localhost wsantos]# sudo dnf check-update 'postgresql17*'
PostgreSQL 14 for RHEL / Rocky Linux / AlmaLinux 9.8 - x86_64                                                                 562  B/s | 146  B     00:00    
Errors during downloading metadata for repository 'pgdg14':
  - Status code: 404 for https://download.postgresql.org/pub/repos/yum/14/redhat/rhel-9.8-x86_64/repodata/repomd.xml (IP: 151.101.67.52)
Erro: Falha ao baixar os metadados do repo. 'pgdg14': Cannot download repomd.xml: Cannot download repodata/repomd.xml: All mirrors were tried

```


b. 2º Investigação

```text
[root@localhost wsantos]# sudo dnf --disablerepo=pgdg14 check-update 'postgresql17*'
Rocky Linux 9 - BaseOS                                                                                                        7.0 kB/s | 4.3 kB     00:00    
Rocky Linux 9 - BaseOS                                                                                                        8.5 MB/s |  17 MB     00:01    
Rocky Linux 9 - AppStream                                                                                                     5.4 kB/s | 4.8 kB     00:00    
Rocky Linux 9 - AppStream                                                                                                      10 MB/s |  19 MB     00:01    
Rocky Linux 9 - Extras                                                                                                        4.1 kB/s | 3.1 kB     00:00    

postgresql17.x86_64                                                            17.12-1PGDG.rhel9.8                                                      pgdg17
postgresql17-libs.x86_64                                                       17.12-1PGDG.rhel9.8                                                      pgdg17
postgresql17-server.x86_64                                                     17.12-1PGDG.rhel9.8                                                      pgdg17
[root@localhost wsantos]# 

```
O que esse comando faz?

Significado:

sudo	Executa com privilégios administrativos.

dnf  	Gerenciador de pacotes do Rocky Linux.

--disablerepo=pgdg14	 Ignora o repositório PGDG 14 apenas nesta execução.

check-update   	Verifica se existem atualizações disponíveis.

'postgresql17*'	 Procura pacotes cujo nome começa com postgresql17.


Perguntas e respostas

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
