# Autenticação e autorização do consumidor remoto

**Status**: Accepted

**Problem**: No transporte STDIO, o processo é iniciado por um cliente local. No transporte HTTP público, o Core precisa identificar o consumidor de cada requisição, restringir capacidades e oferecer rastreabilidade sem revelar segredos ou conteúdo do Corpus.

**Options**: Tokens Bearer individuais ou OAuth 2.1 externo; autorização por scopes, roles fixas ou permissões por tool; autenticação no Core ou delegada ao proxy.

**Decision**: Cada Remote Consumer utiliza sua própria credencial Bearer. O Core valida a credencial em cada requisição protegida e aplica scopes granulares; o Traefik protege a borda e não substitui a autorização do Core. Tools não autorizadas não são listadas e não podem ser executadas. Operações Git remotas são desabilitadas por padrão e, quando explicitamente habilitadas, exigem permissões específicas além das proteções existentes. O modo de escrita HTTP inicia em read_only; a escrita requer habilitação explícita e autorização do consumidor. Auditar todas as chamadas de tools e eventos de segurança sem payloads sensíveis. Preservar políticas de escrita e segurança do Core; autorização do consumidor não pode contorná-las. O catálogo inicial de scopes é `knowledge:read`, `knowledge:write`, `knowledge:maintain`, `knowledge:audit`, `git:read`, `git:sync`, `git:commit` e `git:push`. O modo read_only protege o Corpus; manutenção do índice derivado exige permissão explícita e não autoriza alterações no Corpus.

**Consequences**: Identidades e privilégios podem ser diferenciados e ações atribuídas aos consumidores. O Core assume responsabilidade pela validação e fiscalização em todas as chamadas, inclusive chamadas diretas a tools não listadas. Bearer estático não equivale a implementar OAuth 2.1; compatibilidade com os clientes previstos precisa ser demonstrada antes da publicação. O ciclo de vida das credenciais é definido no ADR 0012. O mapeamento de cada tool aos scopes e detalhes de enforcement serão especificados. A auditoria não deve conter credenciais nem argumentos ou resultados sensíveis.
