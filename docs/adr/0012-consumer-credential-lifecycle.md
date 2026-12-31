# Ciclo de vida das credenciais e Security Store

**Status**: Accepted

**Problem**: O Core remoto necessita identificar consumidores, controlar seus scopes e revogar credenciais sem expor segredos. O índice de conhecimento SQLite é derivado e reconstruível; não deve abrigar registros de segurança duráveis.

**Options**: (1) configuração externa estática; (2) SQLite dedicado gerenciado por CLI local; (3) banco externo ou serviço administrativo remoto.

**Decision**: Utilizar SQLite dedicado e persistente como Security Store, independente do índice derivado e do Knowledge Repo. O operador provisiona consumidores, scopes e credenciais por CLI administrativa local na VPS; não haverá endpoints públicos de gerenciamento. Gerar tokens aleatórios de alta entropia, exibir o segredo uma única vez e persistir apenas seu hash seguro e metadados de verificação. Expiração obrigatória, com padrão configurável de 90 dias. Revogação e mudanças de permissões devem vigorar na próxima requisição, sem reiniciar o Core. Permitir rotação com sobreposição temporária de credenciais do mesmo consumidor, limitada a 24 horas por padrão configurável, sem estender a expiração original da credencial antiga.

**Consequences**: Reindexar o conhecimento não altera identidades, scopes ou revogações. A perda do Security Store exige recuperação independente do Corpus. CLI e serviço deverão coordenar seu acesso ao armazenamento e validar credenciais atualizadas em cada requisição. A operação do proprietário inclui proteger a persistência, criar backups seguros e distribuir tokens sem registrá-los em logs ou no Git. Após restauração do Security Store, invalidar as credenciais restauradas e emitir novas, evitando reativação de tokens revogados após o backup (ADR 0014). Detalhes do armazenamento serão especificados.
