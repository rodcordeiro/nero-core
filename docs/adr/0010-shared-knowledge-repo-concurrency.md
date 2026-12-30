# Knowledge Repo único por instância e concorrência coordenada

**Status**: Accepted

**Problem**: Vários consumidores remotos poderão consultar e modificar o mesmo Corpus. As operações hoje incidem sobre Markdown canônico, índice SQLite derivado e worktree Git do Knowledge Repo configurado, o que introduz riscos de concorrência quando chamadas se sobrepõem.

**Options**: (1) um Knowledge Repo compartilhado por instância ou múltiplos por consumidor; (2) serializar toda operação ou permitir leituras concorrentes com coordenação de mutações.

**Decision**: Cada Nero Instance atende exatamente um Knowledge Repo configurado pelo operador, compartilhado entre consumidores autorizados do mesmo proprietário. Operar inicialmente uma réplica do Core por Knowledge Repo, com coordenação interna das mutações. Permitir leituras simultâneas; uma mutação aguarda o término das leituras em curso, adquire exclusividade e bloqueia novas leituras durante sua execução. O Nero é o único escritor do Knowledge Repo enquanto opera; manutenção externa exige parada coordenada. Preservar a separação entre o Corpus canônico e o índice derivado, writers sem reindexação automática e finalização explícita de lote stateless do ADR 0008.

**Consequences**: O modelo permanece simples e compatível com o Schema e a configuração de root atuais, mas não fornece isolamento multi-tenant. Operações de mutação terão de considerar interferência entre consumidores; timeouts serão configuráveis por classe de operação; cancelamento deve preservar a integridade das mutações. Não repetir mutações automaticamente após perda de resposta: disponibilizar evidências para o consumidor verificar o resultado antes de uma nova tentativa. A semântica de conflitos permanece em definição. O lock interno não protege arquivos alterados por processos externos, daí a exigência de parada coordenada. Acesso ao Corpus é compartilhado; permissões operacionais continuam distintas por consumidor.
