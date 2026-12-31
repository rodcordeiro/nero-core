# SPEC-NERO-MCP-REMOTE-CORE — MCP remoto seguro

**Status:** Draft técnico para aprovação (consenso D01–D55 aprovado; implementação não iniciada).  
**Baseline:** branch docs/mcp-remote, PR #15, commit 98b398d22fe1ef9a4c493d5a2346d22fbbc767ee.  
**Decisões:** CONTEXT.md, ADRs [0009](../adr/0009-remote-mcp-transport.md), [0010](../adr/0010-shared-knowledge-repo-concurrency.md), [0011](../adr/0011-remote-consumer-access-control.md), [0012](../adr/0012-consumer-credential-lifecycle.md), [0013](../adr/0013-remote-mcp-defense-in-depth.md) e [0014](../adr/0014-remote-mcp-deployment-observability-recovery.md). Preservar ADRs 0001–0008, especialmente Corpus externo e finalização stateless.  
**Contraparte:** SPEC-NERO-MCP-DEPLOYMENT no repositório privado de infraestrutura do operador. Esta SPEC pública não contém configuração particular da VPS.  
**Convenção:** requisitos normativos são expressos por DEVE/NÃO DEVE; nomes de campos, códigos, tabela de scopes, defaults e escolhas técnicas abaixo refinam o consenso para implementação e estão sujeitos à aprovação desta SPEC. IDs US, R e AC permanecem estáveis para decomposição posterior.

## 1. Problema e solução

O Core atual executa em STDIO, iniciado pelo consumidor local, usa um Knowledge Repo configurado, Markdown canônico e índice SQLite derivado. Não há autenticação HTTP nem isolamento de permissões por consumidor. Expor um adaptador HTTP sem adaptar confiança, escrita, Git e concorrência permitiria acesso indevido ao Corpus, perda de atualização, abuso de recursos e exposição de credenciais.

A solução é um segundo modo de execução Streamable HTTP, stateless quando a compatibilidade for demonstrada, com autenticação Bearer individual, autorização por scopes explícitos, auditoria obrigatória, Security Store independente, coordenação de operações e proteção de filesystem. Um Nero Instance pertence a um operador, serve um Knowledge Repo e é seu único escritor ativo. STDIO continua disponível sem quebra de contrato. QA e PRD são instâncias independentes; deployment e valores reais ficam fora do Core.

### Baseline e seams existentes

- mcp/src/Nero.Knowledge.Base.Mcp/Program.cs e Hosting/McpHost.cs: Generic Host, registro de services singleton e WithStdioServerTransport/WithToolsFromAssembly. Program distingue comandos locais via KnowledgeCliCommandRunner.
- csproj: net8.0, ModelContextProtocol 1.4.0, Microsoft.Data.Sqlite 8.0.10, Microsoft.Extensions.Hosting 8.0.1. Existe pacote ModelContextProtocol.AspNetCore compatível com a linha 1.4.0; validar APIs exatas e versões corrigidas na implementação, sem copiar exemplos de versão diferente.
- Presentation/Mcp/Tools/NeroKnowledgeTools.cs (18 tools) e NeroAdminTools.cs (14); classes Application/Services implementam use cases, Infrastructure/Indexing e Persistence mantêm Markdown/índice. Não duplicar regras de domínio entre transports.
- KnowledgeWritePolicy oferece direct, draft (raiz efetiva _drafts) e read_only; appsettings atual default direct e scaffold. KnowledgePathSecurity e verificações de prefixo existentes precisam de revisão case-sensitive em Linux; ToolFailureDiagnostics, ComplianceScanner e ComplianceReadRedactor são seams a preservar/fortalecer.
- AdminGitService/GitSyncSecurity/IGitCommandRunner: status, fetch, pull ff-only, commit com paths explícitos e scan staged diff, push com confirmação. Fetch altera metadados Git mesmo sem mudar Corpus. AdminStatusService usa Git e retorna paths absolutos. NeroLinkKnowledge grava aresta no SQLite, não no Markdown. FinalizeBatch mantém contrato de até 100 paths explícitos com compliance, reindex, validação e evidência, sem entidade de lote.
- ProjectUpdateWriterService reescreve index/context/inventory; inventory é upsert. DomainWriterService atualiza/inativa domínio. Locks exclusivos por chamada não previnem sobreposição de edições baseadas em leitura antiga. As consultas existentes podem usar SQLite desatualizado; revisão não pode ser inferida pelo índice.
- Testes xUnit existentes: McpHostSmokeTests, NeroKnowledgeToolsTests, NeroAdminToolsTests, RegisterValidateSearchLoopTests, AdminBatchFinalizationServiceTests, KnowledgePathSecurityTests, AdminGitSyncSecurityTests, KnowledgeCliCommandRunnerTests e suites de writers/índice. CI atual restaura e testa; nenhum publish.
- **Bloqueador de release descoberto na SPEC:** suporte oficial ao .NET 8 terminou em 10/11/2026; não publicar serviço exposto em runtime sem suporte. Requisito técnico: migrar host e testes para .NET 10 LTS (ou LTS suportada aprovada à data da execução), versões atualizadas do ASP.NET Core/SQLite/SDK compatíveis; manter comportamento STDIO, CLI e Schema. Upgrade de runtime/dependências é item explícito de aprovação da SPEC, não executado nesta etapa. Sem migração comprovada, gate de publicação fechado. Fonte: https://learn.microsoft.com/lifecycle/products/microsoft-net-and-net-core e https://dotnet.microsoft.com/platform/support/policy.

## 2. Atores e histórias de usuário

1. As an operator, I want to choose local or remote transport, so that existing local workflows remain usable.
2. As a remote consumer, I want to connect to an authenticated MCP endpoint, so that I can use the shared knowledge securely.
3. As an operator, I want independent consumer identities, so that I can attribute actions and revoke a single application.
4. As an operator, I want to grant only necessary permissions, so that each agent can exercise least privilege.
5. As a remote consumer, I want to discover only operations I may use, so that I do not attempt disallowed actions.
6. As an operator, I want direct attempts at hidden operations rejected, so that discovery cannot be bypassed.
7. As an operator, I want the remote server to start without write privileges, so that configuration errors cannot modify knowledge.
8. As a reader, I want searchable knowledge and context, so that I can obtain useful information without mutation.
9. As a writer, I want explicitly authorized records and drafts, so that I can contribute without changing the server policy.
10. As a writer, I want a document's current version, so that I can prepare an edit against the right state.
11. As a writer, I want stale updates rejected, so that another consumer's changes cannot be lost.
12. As a writer, I want clear conflict evidence and next steps, so that I can reconcile and retry deliberately.
13. As a maintainer, I want explicit index maintenance and batch finalization, so that search reflects committed knowledge changes without implicit work per write.
14. As an auditor, I want validation, compliance and trust reports, so that I can identify gaps without modifying the Corpus.
15. As an operator, I want Git disabled by default and destination-limited when enabled, so that agents cannot push arbitrary content or targets.
16. As an authorized Git operator, I want safety checks and confirmation preserved, so that synchronization does not bypass existing protections.
17. As an operator, I want local credential provisioning, so that secrets administration cannot be reached over public MCP.
18. As an operator, I want newly issued tokens shown once, so that the server does not retain recoverable credentials.
19. As an operator, I want token expiration and bounded rotation, so that credentials can be replaced without unnecessary exposure.
20. As an operator, I want revocation and scope changes effective next request, so that stale credentials cannot continue to operate.
21. As an operator, I want isolated persistent security records, so that reindexing cannot destroy identities or authorization.
22. As a consumer, I want bounded requests and execution, so that one agent cannot indefinitely starve another.
23. As a consumer, I want safe cancellation and explicit uncertain outcomes, so that I can verify a failed request before retrying.
24. As an operator, I want concurrent reads and coordinated mutations, so that isolated requests observe coherent data.
25. As an operator, I want invalid traffic and spoofed proxy metadata rejected, so that network headers cannot bypass protections.
26. As an operator, I want filesystem and secret confinement, so that an input cannot expose another file or instance.
27. As an operator, I want sensitive content redacted or blocked, so that MCP results and diagnostics cannot leak known secrets.
28. As an operator, I want all invocations and security events auditable, so that I can investigate incidents without collecting raw sensitive content.
29. As an operator, I want tool calls suspended when audit persistence fails, so that operations cannot proceed unobserved.
30. As an operator, I want internal liveness, readiness and metrics, so that service health can be assessed without exposing knowledge.
31. As an operator, I want independently restorable stores and invalidated restored tokens, so that backups cannot reactivate revoked credentials.
32. As a release maintainer, I want a public reproducible generic image, so that QA and PRD can use the same artifact without embedding private data.
33. As a release maintainer, I want QA evidence for each target client and security control, so that publication is gated by observed compatibility.
34. As an existing local user, I want old STDIO schemas and CLI behavior preserved, so that adopting remote access does not force an authentication migration.
35. As an operator, I want no automatic replay after lost responses, so that uncertain mutations do not get duplicated.

## 3. Requisitos e implementação

### R01 — Processo, transporte e composição

- Default de execução sem parâmetro continua STDIO; seleção tipada por Nero__Transport = stdio | http. Modos mutuamente exclusivos por processo; parâmetro inválido falha, nunca fallback de HTTP para STDIO.
- Separar registro comum dos serviços e registro do transporte no Hosting, mantendo Application/Infrastructure independentes de HTTP. Em HTTP usar host ASP.NET Core e SDK oficial ModelContextProtocol.AspNetCore; configuração do SDK deve ser validada contra versão escolhida. Não implementar JSON-RPC, streaming ou protocolo próprio.
- Endpoint /mcp único, Streamable HTTP, JSON-RPC UTF-8 e negotiation do SDK; initialize, notifications/initialized, tools/list, tools/call, ping e capacidades efetivamente implementadas. Respostas JSON/SSE, GET/DELETE e status de método conforme versão MCP negociada; no stateless não criar Mcp-Session-Id nem expor sessões artificiais. Cliente sem capacidades requeridas ou SDK com incompatibilidade demonstrada bloqueia release e reabre ADR 0009, não habilita SSE legado ou stateful silenciosamente.
- Autenticar todas as requisições /mcp, inclusive handshake, notificações e métodos suportados; identidade por requisição, não por conexão, inicialização ou sessão. Sem OAuth discovery/issuance: modo Bearer estático é estratégia explícita própria, não OAuth 2.1. HTTP protegido nunca se comporta como execução local.
- /mcp é a única superfície pública prevista. Health e métricas em listener/porta de management separado, interno, sem roteamento público; CLI não inicia listener. STDIO preserva stdout JSON-RPC, stderr diagnósticos, execução CLI e formatos atuais. Security Store/HTTP não são pré-requisitos para STDIO.
- A revisão de produto publica imagem Linux genericamente reutilizável, sem montar ou acessar Corpus real no build. Não alterar Schema, estrutura de Knowledge Repo ou configuração local além das extensões documentadas.

### R02 — Configuração e fail-closed

Parâmetros declarados nesta SPEC são contrato inicial; binding .NET tipado e validado antes de aceitar tráfego, com defaults conservadores. Variáveis existentes KnowledgeRoot__Path, KnowledgeDatabase__Path e KnowledgeWrite__Mode continuam; HTTP deve exigir paths explícitos, absolutos e independentes, não usar scaffold/default local. KnowledgeWrite__Mode em HTTP assume read_only quando omitido (não herdar direct do appsettings). Escrita direct/draft só por opção explícita; modo inválido falha. Read-only do container é distinto de read_only do Corpus. Não permitir escrita por override do cliente.

| Chave lógica (.NET usa __ na env) | Default/validação HTTP |
| --- | --- |
| Nero:Transport | stdio; http explícito |
| Nero:Http:Port / ManagementPort | 8080 / 8081; portas distintas, sem publicar host |
| Nero:Http:ManagementBindAddresses | loopback por padrão; IPs locais exatos adicionais para monitor autorizado, sem wildcard; HTTP MCP e management em listeners distintos |
| Nero:Http:AllowedHosts | lista explícita não vazia; hosts exatos, sem wildcard |
| Nero:Http:AllowedOrigins | vazia = nenhuma origem de navegador; lista de origins HTTPS exatas, sem wildcard |
| Nero:Http:TrustedProxyAddresses | explícita, não vazia em implantação atrás de proxy; endereços exatos, sem confiar na rede compartilhada |
| KnowledgeRoot:Path / KnowledgeDatabase:Path | explícitos; DB separado do Corpus ou sob diretório protegido do índice; nunca acessível por tools como documento |
| KnowledgeWrite:Mode | read_only; direct/draft explícitos |
| Nero:Security:DatabasePath | obrigatório, fora do Corpus e do índice; criado somente via init explícito |
| Nero:Security:TokenLifetimeDays | 90; inteiro positivo, expirável, sem infinito |
| Nero:Security:RotationOverlapHours | 24; não negativo, limitado pela expiração original |
| Nero:Audit:Directory / RetentionDays | diretório persistente obrigatório e separado; 90 dias positivos |
| Nero:Git:Enabled / AllowedRemote / AllowedUrl / AllowedBranch / SecretFile | false; quando true exige allowlist exata de remote, URL normalizada e branch; arquivo de secret dedicado quando necessário |
| Nero:Limits:RequestsPerConsumerPerMinute / Burst | 60/min; burst 15; compartilhado por credenciais do consumidor |
| Nero:Limits:MaxRequestBodyBytes / MaxResponseBytes | 1 MiB / 4 MiB (UTF-8); aplicar sem cortar JSON/SSE ou conteúdo sem indicação |
| Nero:Limits:MaxConcurrentCalls / MaxConcurrentPerConsumer / MaxQueuedCalls | 8 / 2 / 16; contabilizar custo e liberar recursos em todos os caminhos |
| Nero:Limits:QueueWaitSeconds | 15 |
| Nero:Limits:ReadTimeoutSeconds / WriteTimeoutSeconds / MaintenanceTimeoutSeconds / GitTimeoutSeconds | 30 / 120 / 300 / 300 |
| Nero:Limits:ShutdownDrainSeconds | 330; compatível com maior operação e stop_grace_period |
| Nero:Observability:MetricsEnabled | true em HTTP; endpoint apenas management |

Defaults de limites são decisões técnicas propostas D53, não medições; todos configuráveis e calibrados em QA; documentar faixa positiva e relações coerentes (concorrência por consumidor <= global, timeouts de proxy/cliente coerentes, grace >= maior timeout + margem). Medir memória, disco e latência; pool/fila limitados; parâmetros não podem desativar auth, auditoria ou enforcement. Registrar configuração efetiva sanitizada, nunca secrets, paths confidenciais ou valores de ambiente reais. Se configuração ou Security Store ausente/corrompido, falhar startup ou readiness sem aceitar tools; não recriar store implicitamente.

### R03 — Modelo e validação de identidade

- Consumer Credential é Bearer opaco, exclusivo da Nero Instance; cliente envia em header Authorization a cada requisição, nunca query, cookie, body ou tool argument. Requisição sem token, malformada, duplicada, expirada, revogada ou consumidor desabilitado: 401 genérico, sem indicar existência ou causa específica externamente; challenge Bearer padrão sem alegar OAuth. Não incluir token em exceção, log, telemetry, CLI argv, git ou audit.
- Proposta de formato: identificador público de credencial UUID + separador inequívoco + segredo gerado por CSPRNG com mínimo de 256 bits, codificação URL-safe. Validação de formato/comprimento antes de consulta; armazenar somente SHA-256 do segredo de alta entropia (não senha humana), comparação constant-time, identificador para lookup; IDs/hash não autorizam acesso. Não logar token/hash. Carregar identidade/scopes atuais de DB em cada requisição, sem cache que sobreviva alteração; scope/revogação atual validados novamente antes de iniciar operação enfileirada. Operações já iniciadas seguem cancelamento seguro, não prometer desfazer efeito já confirmado.
- UTC em toda persistência e auditoria. Expira quando now >= expires_at; revoked_at != null ou consumidor disabled impedem autorização. Rotação transacional: nova credencial independente; antiga tem accept_until = min(expires_at original, now + overlap); revogação imediata explícita, sem renovar prazo antigo. Não permitir cadeia de rotações que deixe credenciais antigas indefinidamente válidas; máximo uma credencial atual e uma predecessora em transição por consumidor; nova rotação encerra predecessoras anteriores. Tokens não são compartilhados entre QA/PRD.
- Storage SQLite dedicado, acesso concorrente CLI/servidor com transações curtas, foreign_keys on por conexão, constraints e busy timeout limitado; migrations versionadas próprias, nunca usar migration/reindex do Corpus. Não registrar valores sensíveis em SQL logs. Backups consistentes; não copiar DB viva isoladamente de WAL. Ausência de DB, falha de consulta ou schema incompatível bloqueia acesso; não aceitar token por fallback.

**Modelo lógico v1 (nomes e invariantes):**

| Tabela | Campos / constraints |
| --- | --- |
| consumers | id UUID PK; slug normalizado único, nome de exibição limitado; enabled boolean; created_at, updated_at UTC |
| consumer_scopes | consumer_id FK, scope string catálogo fechado; PK composta; alteração em transação, sem wildcard/roles implícitas |
| credentials | id UUID PK; consumer_id FK; secret_hash BLOB 32 bytes; created_at, expires_at, revoked_at nullable, accept_until nullable; predecessor_id nullable FK; estado derivado por datas e enabled do consumidor; índice por consumer_id |
| security_metadata | schema version via migration, instance_id UUID estável, recovery/initialization state explícito; sem credencial recuperável |

Usuários não são contas humanas multi-tenant. Sem password, refresh token, endpoint de token ou sessão persistida. Alterar scopes de consumidor aplica a todas as suas credenciais; CLI valida catálogo e idempotência de desabilitar/revogar. Slug/IDs estáveis; não reutilizar identidade desabilitada para outro consumidor. Deleção física de consumidor/credencial fora do escopo; manter rastreabilidade, com política de limpeza futura.

### R04 — CLI local administrativa

Estender dispatch do KnowledgeCliCommandRunner (ou seam equivalente) antes de startup do host. Exigir operador autorizado pelo OS/container, arquivos protegidos; não registrar comandos em MCP. Comandos existentes reindex, validate, dump-graph, check-orphans continuam. Comandos que leem/mutam Corpus/índice externamente exigem parada coordenada do Nero HTTP; CLI de segurança pode operar em paralelo via SQLite transacional. Contratos novos:

| Comando conceitual | Resultado / regras |
| --- | --- |
| security init | cria schema/instance uma vez, idempotente sem reativar/apagar estado; requer destino explícito |
| consumer create SLUG --name NAME --scopes LIST | consumer_id, slug e scopes; rejeita duplicidade/unknown scope; não emite token automaticamente |
| consumer list / consumer show ID | metadados e scopes, sem hashes ou segredos |
| consumer set-scopes ID --scopes LIST | substituição explícita atômica, permite lista vazia; efeito próxima chamada |
| consumer disable ID / consumer enable ID | altera enabled; disable revoga credenciais ativas, enable não reativa credenciais revogadas; emitir nova se necessário |
| token create CONSUMER --expires-in DAYS | emite segredo apenas uma vez no stdout local, metadados/ID; expiração obrigatória; se ativo existente usar rotate; não emitir para disabled |
| token list CONSUMER | ID, validade, estado, data de rotação/revogação, sem token/hash |
| token rotate CREDENTIAL_ID --overlap-hours HOURS --expires-in DAYS | criação + prazo anterior em uma transação; nova credencial exibida uma vez |
| token revoke CREDENTIAL_ID | revogação imediata idempotente; nenhum valor secreto |
| security invalidate-restored-credentials | procedimento offline pós-restore, invalida TODOS os tokens restaurados atomicamente, marca recuperação; exige revisão manual de consumidores/scopes e novas emissões |

Exit codes propostos: 0 sucesso, 1 erro operacional, 2 input/configuração inválida, 3 conflito ou estado incompatível. Erros seguros em stderr. Emissão única é exceção explícita de stdout administrativo; não usar logs de container/CI, redirecionamento persistente ou shell history para guardar segredo; operador transfere por secret manager/local protegido. Se emissão perdida, revogar e emitir outra, nunca recuperar. Auditar todas as ações de segurança (CLI inclusive, actor operador local sem atribuir identidade humana não verificada) com IDs e resultado; comandos de alteração de segurança dependem de auditoria (exceto reparação offline de storage/log por operador). CLI e host devem observar revogação sem reinício; teste de processo real.

### R05 — Catálogo de autorização e gates

Criar catálogo único explícito com classificação e scopes requeridos, operação read/mutation, policy de write/Git, timeout/outcome, usando filtro server-side de listagem e chamada do SDK ou mecanismo equivalente. Não confiar em readOnlyHint, descrições, nome prefixado ou client. Em HTTP, qualquer tool fora do catálogo é negada e ausente no list; teste de inventário assembly falha se nova tool sem mapeamento. Se vários scopes na linha, TODOS necessários. Gates globais são adicionais. STDIO conserva comportamento atual sem token e sem exigir revisão obrigatória; não usar fallback local para HTTP. Endpoints de management não representam tools.

| Tool(s) atuais ou proposta (+) | Scope(s) | Classe / gate adicional |
| --- | --- | --- |
| nero_search_knowledge, nero_get_project_context, nero_get_domain_context, nero_find_related_knowledge | knowledge:read | read |
| nero_get_document (+) | knowledge:read | read; documento canônico permitido e revisão |
| nero_register_project, nero_register_domain, nero_register_business_rule, nero_register_decision, nero_register_pattern, nero_register_validation_rule, nero_register_snapshot, nero_register_troubleshooting | knowledge:write | mutation; direct/draft conforme regras atuais e sem overwrite remoto implícito |
| nero_update_project_index, nero_update_project_context, nero_update_project_inventory, nero_update_domain, nero_inactivate_domain | knowledge:write | mutation; direct/draft + revisão esperada R06 |
| nero_link_knowledge | knowledge:write | mutation no índice, direct integrado; negar em read_only/draft (alteração lógica não é manutenção, não materializa draft) |
| nero_admin_reindex | knowledge:maintain | mutation do índice, inclusive em read_only; não altera Corpus |
| nero_admin_finalize_batch | knowledge:maintain + knowledge:audit | mutation do índice; resultado inclui compliance/validação; mantém ADR 0008 |
| nero_admin_trust_audit, nero_admin_validate, nero_admin_compliance_scan, nero_admin_check_index_consistency, nero_admin_project_health, nero_admin_ecosystem_health | knowledge:audit | read somente se não houver escrita implícita no índice ou filesystem; separar inicialização/migration de leitura |
| nero_admin_status | knowledge:audit | read; sem chamadas/metadata Git enquanto gate Git desligado ou sem git:read; campos Git omitidos/neutralizados no HTTP, paths relativos/redacted |
| nero_admin_git_status | git:read | read; Git enabled |
| nero_admin_git_fetch | git:sync | mutation de metadados Git; Git enabled; read_only pode permitir fetch explicitamente pois não altera Corpus, nunca pull |
| nero_admin_git_pull | git:sync | mutation; Git enabled; direct apenas, ff-only, worktree limpo |
| nero_admin_create_commit | git:commit | mutation; Git enabled; direct apenas, paths allowlisted, clean index, scan staged diff |
| nero_admin_git_push | git:push | mutation/external; Git enabled; direct apenas, confirmação e destino permitido |

32 tools atuais cobertas, mais 1 proposta. Scopes não implicam outros; por exemplo consumidor writer pode ser configurado sem read, mas não obtém revisão ou conteúdo sem knowledge:read; operador deve conceder ambos para fluxo editável. Gates de disponibilidade excluem tools das listagens; execução direta revalida auth, scope, modo, Git e disponibilidade sem side effects. Tools desconhecidas ou sem permissão retornam erro equivalente (não revelar catálogo oculto). Read_only protege Corpus e operações lógicas de escrita; manutenção explícita de índice continua possível. Draft preserva regras existentes, sem promoção automática e sem alterar canonical; não afirmar que reindex indexa drafts. Sem alterar escopo global por requisição.

### R06 — Document Revision e concorrência otimista

- Nova tool HTTP proposta nero_get_document(logicalPath, targetMode opcional restrito a canonical/effective conforme configuração) restitui path lógico permitido, exists, content sanitizado (ou omitido se bloqueado), revision opaca, editable, e evidência de motivo seguro. Não é leitura genérica de filesystem: somente Markdown do Schema, namespaces global/domains/projects e alvo draft efetivo autorizado quando modo draft; path normalizado, sem prefixo físico, Symlink e traversal negados. Acrescentar suporte aditivo ao STDIO somente se não exigir alteração de contratos existentes. Para edição, snapshot de bytes e revision lidos sob mesma proteção; nunca produzir revisão de dados derivados do índice. Para alvo ausente permitido (inventory upsert, draft create), exists=false, revision=absent, sem conteúdo; não revelar file fora de allowlist. Se conteúdo identificado como sensível/quarentenado ou redigido, editable=false; não permitir reescrever a partir de representação parcial.
- Revision = identificador opaco de SHA-256 dos bytes atuais do documento, com separação por path lógico normalizado; representação versionada (ex. sha256:<hex>), não ID de commit ou freshness index. A ausência usa sentinel explícita absent. Retornar somente para consumidor autorizado de leitura ou como evidência de sua própria escrita sem expor outros documentos.
- Para 5 tools de atualização acima, adicionar expectedRevision obrigatória no contrato HTTP; argumentos STDIO antigos permanecem aceitos (parâmetro aditivo opcional ou facade HTTP distinta sem quebrar schema antigo). Revisão se refere ao alvo efetivo definido por write policy; para draft, expectedRevision refere-se à revisão do alvo draft efetivo (absent se inexistente); quando criar draft a partir da origem canônica, exigir adicionalmente expectedSourceRevision da origem, obtida no mesmo snapshot de leitura (sourceRevision); verificar ambas dentro do lock, sem sobrescrever edição existente. Editar só documento elegível e comparar revision imediatamente antes de mutação dentro do lock exclusivo; mismatch/ausente/inválido resulta em REVISION_CONFLICT/REVISION_REQUIRED/INVALID_ARGUMENT sem escrita, sem reindex, sem commit; retorno de conflito sem corrente conteúdo, revisão atual apenas se knowledge:read (ou instruir consultar novamente).
- Atualizações só produzem revisão nova após escrita concluída, com path lógico e status; no caso de no-op, revisão pode permanecer. Inventory pode criar com absent; index/context/domínio exigem existência conforme contratos atuais. Registro de notas/entidades mantém criação e no-op idempotente existentes; se operação de registro iria substituir documento já existente no modo remoto, rejeitar conflito e indicar tool de atualização apropriada ou intervenção local. Nunca converter registro em overwrite silencioso. Operação multiarquivo de register project precisa verificar precondições antes de efeitos e evidenciar resultado por path em falha parcial; não inventar transação distribuída.
- Preservar semânticas de linksSemanticos/sourceFor: omitido preserva, lista substitui, [] limpa conforme contrato. Não introduzir merge automático, editor arbitrário ou resolução last-write-wins remota.

### R07 — Coordenação, cancelamento e resultado

- Um coordenador assíncrono reader/writer no boundary dos use cases da Nero Instance para HTTP: múltiplas leituras quando não há mutação ativa/pendente; escritor espera leitores atuais, dá preferência ao escritor enfileirado e bloqueia novos leitores até concluir. Cobrir Corpus, índice, Git worktree e finalização inteira, inclusive link SQLite e fetch. Não permitir que implementação interna de uma operação read reindexe ou migre implicitamente; inicializar DB antes de readiness ou em manutenção exclusiva. Não reacquirir lock por etapas internas de finalize. Um lock por instância, não por consumidor, token, tool ou documento.
- Nero HTTP é único escritor; não executar outra réplica, STDIO apontando para mesmo root ou CLI/cron externo mutante simultaneamente. Operador coordena parada para manutenção externa, backup consistente e restore. Proteger exclusividade de instância por mecanismo local fail-closed (lease/lock de processo vinculado ao volume) com liberação em shutdown; não substituir política operacional por lock distribuído.
- Writer faz validação, compliance e revisão antes dos efeitos; publicação de Markdown por troca atômica de arquivo no mesmo filesystem quando possível, cleanup de temporários e preservação de conteúdo anterior em falha. Índice reindex transacional/atômico: leitores não observam índice parcial. Finalize executa gate compliance -> reindex -> validate -> evidence sob exclusividade; conserva falhas parciais e semântica ADR 0008. Nenhuma reindexação automática após writers.
- Deadline cobre fila separada e execução por classe; propagar CancellationToken a IO, SQL e subprocessos, limpar filas e locks em finally; processos Git cancelados de forma segura sem deixar trabalho em background. Cancelamento antes do ponto de efeito = nenhum efeito; após ponto de commit/ação externa, não alegar rollback impossível: concluir/inspecionar estado, retornar status parcial ou OUTCOME_UNKNOWN com correlationId, paths/resultados seguros e instrução de verificação. Desconexão HTTP não significa automaticamente desfazer mutação; honrar cancelamento MCP conforme versão e timeout de servidor. Sem retry automático de mutações no SDK, Core, proxy ou deploy. Leituras podem ser repetidas pelo cliente após rate limit; não presumir garantia exactly-once.
- Audit start persistido antes da execução e finish após; se resposta perdida, operador pode correlacionar start/finish por correlationId ou ID de requisição seguro, e verificar estado via tools permitidas (document revision, status/commit/validação). Sem endpoint público de consulta de audit, sem persistência de payloads completos.

### R08 — Segurança HTTP, filesystem e Git

- Validar host exato após resolução controlada do proxy e Origin HTTPS exata quando presente; se Origin ausente, permitir consumidor nativo autenticado, nunca confiar no Origin como autenticação. Origin null, inválida, fora da lista ou duplicada: negar. CORS desabilitado por padrão; aceitar somente origins/métodos necessários quando explicitamente configurado. Correlacionar trusted proxy pelo peer real de socket, não header fornecido pelo cliente; HTTP mode proxy exige peer autorizado para /mcp, ForwardLimit 1 na topologia prevista, confiar só no Traefik expressamente identificado. Não confiar em toda rede Docker nem habilitar forwarded headers irrestritos. Exigir esquema externo HTTPS vindo do proxy confiável; bloquear chamada direta de outro container. Handle hosts duplicados ou falsos, redirects sem loops, content type/protocol version/limits via SDK. Portas internas de health/metrics não aceitam tools. Rate limit por IP no proxy e por consumer ID no Core, sem quota por token alternado. Antes da autenticação o proxy limita abuso; Core limita custo de parsing/headers, fila, body/response, concorrência e timeout com erros seguros/Retry-After quando aplicável. Não criar partições ilimitadas por token inválido.
- Validar paths com regras do SO (Ordinal em Linux, comparador apropriado Windows), limite de root real e separador, recusar path absoluto, traversal, UNC, symlinks/junctions/reparse points (incluindo root/prefixos e links pendentes), alias/case sibling, diretórios fora do Schema e paths de .git, .nero, audit, secrets/config/DB. Conferir novamente antes de IO sensível, evitar TOCTOU com escritor único, permissões de volumes e operações seguras; sem livre leitura de arquivos, executável ou shell. Se root/DB/security/audit paths se sobrepõem de forma insegura, falhar configuração. Separar volumes com ACL Unix e modos restritos. Rejeitar entradas/output que infrinjam limites; não truncar resposta estruturada silenciosamente.
- Reutilizar ComplianceScanner, ComplianceReadRedactor e diagnósticos; bloquear hits classificados como impeditivos antes de escrita/commit; respeitar taxonomia/quarentena existente. Na leitura e resultados, mascarar campos detectados, não revelar Markdown quarentenado, valores crus, credenciais, parâmetros, frases de confirmação, paths absolutos, URL com userinfo, stacktrace, stdout/stderr Git bruto ou PII. Para retorno estruturado, sanitizar campos existentes mantendo forma quando possível ou omitir/bloquear com código seguro; ajustar doc de contratos HTTP vs STDIO. Não prometer detecção perfeita; testes incluem conhecidos padrões e superfícies. Reservar payloads sensíveis fora de logs inclusive debug/HTTP request logging.
- Git enabled = false por padrão; quando true: require allowlist exata de remote name, URL real normalizada (verificar pushurl, refspec e branch destino; não aceitar redirecionamento ou remote arbitrário), branch autorizada e credencial dedicada de privilégio mínimo entregue por secret file montado; sem valor por tool. Bloquear protocolos/path de remote indevidos, config/hooks não confiáveis, prompts interativos, submodule/exec/URL reescrita que escape allowlist; comandos estruturados com args sem shell. Preservar ff-only, clean tree/index e explicit paths/namespace, scan staged diff, confirmação explícita de push conforme existente e non-force; Git status não vaza URL privada, output, paths absolutos ou diff. Validar fetch/pull/commit/push separadamente, não permitir mudar remote/branch por tool. Mutações de worktree e commit/push só direct; fetch explícito pode alterar metadados, sob lock.

### R09 — Erros de transporte, de tool e evidência

Preservar JSON-RPC e comportamento do SDK. Erros de transporte antes de execução não se disfarçam de sucesso MCP.

| Situação | Contrato HTTP/JSON-RPC |
| --- | --- |
| auth inválida/ausente | HTTP 401 + challenge Bearer genérico |
| host/origin/peer não autorizados | HTTP 403 ou rejeição segura pelo servidor/proxy, sem execução |
| body demasiado grande | HTTP 413; sem parse/exec, inclusive chunked |
| content type/método/protocol inválido | status/erro definido pelo SDK conforme padrão (400/405/415 aplicáveis); sem tool |
| quota/concorrência/fila esgotada | HTTP 429 + Retry-After quando possível antes do dispatch; se já em tool, erro RESOURCE_LIMIT/QUEUE_TIMEOUT |
| readiness/audit/security store indisponível | HTTP 503 antes do dispatch, tool error seguro se detectado após dispatch |
| tool escondida/desconhecida ou scope negado | erro MCP de tool indiscriminado TOOL_NOT_AVAILABLE, sem catálogo ou efeitos |
| argumentos/revisão inválida | tool MCP isError true, INVALID_ARGUMENT/REVISION_REQUIRED |
| revisão divergente | tool MCP isError true, REVISION_CONFLICT |
| policy write/Git/allowlist/compliance | tool MCP isError true, POLICY_DENIED/COMPLIANCE_BLOCKED, sem valor sensível |
| timeout/cancelamento | TIMEOUT/CANCELLED se sem efeito confirmado; PARTIAL_RESULT/OUTCOME_UNKNOWN se efeito possível |
| resultado excede limite | RESULT_LIMIT sem JSON truncado; informar opção de restringir consulta, nunca replay automático de mutação |
| falha operacional | INTERNAL_ERROR ou SERVICE_UNAVAILABLE, sem stacktrace |

Proposta de shape de erro de tool em structuredContent (e text seguro compatível quando necessário): code estável, message, correlationId, retryable boolean (false para mutações incertas/conflitos até reconciliação), optional details com path lógico, revision, stage, action segura, outcome (not_applied/applied/partial/unknown). Não alterar shape de sucesso STDIO; HTTP preservar nomes úteis e acrescentar campos aditivos, sem absolutos. Em autorização negada não divulgar parâmetros/scope faltante detalhado a consumidor não autorizado; auditoria registra motivo categórico. HTTP status de execução de tool segue MCP (não usar REST 409 para erro semântico do JSON-RPC), erro semântico distinguível pelo code. Limites de response devem preservar evidência mínima para operação já aplicada; se cálculo excede, status aplicado/incerto sem duplicar efeitos.

### R10 — Auditoria, saúde e métricas

- Audit Event JSONL UTF-8 durável, separado de logs técnicos, arquivo/volume com permissões operador/serviço, UTC e rotação diária (também por tamanho configurável); retenção 90 dias configurável, não apagar arquivo ativo, preservar registros no backup. Append serializado e resiliente entre processos CLI/host; garantir integridade de linha em cada append, flush durável para registros obrigatórios, evitar interleaving por locking de arquivo transacional; se append não comprovado, fail-closed. Não prometer atomicidade entre SQLite/Git, filesystem e audit file: start antes de efeitos, finish depois, pendências de crash detectáveis e reconciliáveis sem inventar resultado. CLI/audit falha também registrada sanitizada em logs técnicos; não registrar raw.
- Campos mínimos: schemaVersion, eventId, timestampUtc, correlationId gerado no server, eventType (invocation_started, invocation_finished, auth_failed, authorization_denied, rate_limited, configuration/security lifecycle, audit_unavailable/recovered quando possível), actorType e consumerId/credentialId quando conhecidos, operation/toolName allowlisted ou unknown, outcome, errorCode, durationMs, transport, stage (opcional). Para proxy IP, não gravar dados pessoais desnecessários; se necessário usar referência anonimizada/mascarada. Nenhum parâmetro, resultado, token/hash, URL, path absoluto, payload bruto ou header Authorization; IDs de requisição do cliente não devem ser usados como texto livre. Traefik audita rejeições de borda separadamente sem headers/payloads. Evitar que spam de autenticação encha disco por rate limiting e tamanho/retention; evento perdido por indisponibilidade não é sucesso.
- Toda tool call admitida ou negada, falha auth/authorization e alteração CLI de segurança gera evento; quando não consegue persistir evento obrigatório, interromper aceitação de novas tools e readiness=503; se falha após efeito, marcar outcome desconhecido e instruir operador, não repetir. Readiness separada da liveness: /health/live retorna 200 quando processo responde; /health/ready retorna 200 só com config válida, root/índice acessíveis, Security Store schema pronto, audit gravável e handler pronto. Não executar scan/reindex/push pesado em health probe; índices stale por writer são estado de workflow esperado, não bloquear manutenção; corrupção ou indisponibilidade operacional real torna not-ready. Em startup inicializar índice ou exigir reindex/validate offline antes de aceitar tráfego; readiness não prova compliance integral do Corpus. Health body genérico, zero detalhes de storage/credenciais. Management endpoint não público.
- Prometheus /metrics interno: contadores de request por status/família, invocações/outcome por nome de tool controlado, auth failures/denied/rate_limited, audit failures, conflitos de revisão, timeouts, reindex count/error/duration; histogramas de latency/queue wait/exec; gauges active/queued, readiness, index last successful time/age, audit writability. Labels cardinalidade finita (transport, outcome, class, tool allowlist, error category), sem consumer/token, path, query, request IDs, payload. Service technical logs estruturados stderr/stdout apropriado ao modo, correlationId, categoria e duration seguros; não misturar STDIO protocol.
- Encerrar serviço com readiness false, negar novas operações, cancelar fila e drenar execuções até limites; flush auditoria e liberar locks. Restore de Security Store é operação offline com bloqueio de startup até invalidação de tokens restaurados e revisão dos scopes, novo provisionamento; detalhar runbook na SPEC de deployment.

### R11 — Distribuição pública e versionamento

- Dockerfile Linux multi-stage com SDK/runtime ASP.NET Core LTS suportado e versões corrigidas, build/test/publish reproduzível, usuário não-root UID/GID documentados, root filesystem read-only no runtime, capabilities drop ALL/no-new-privileges, tmpfs somente quando necessário, volumes explicitamente segregados. Git executável apenas no runtime se necessário às tools atuais; sem credenciais no build args, layers, image labels ou logs. Docker ignore/context allowlist exclui Corpus, .git metadata desnecessário, Security Store, auditoria, .env, secrets, volumes e configuração privada; inspecionar imagem final e camadas antes de publicar.
- Imagem pública GHCR do Core genérico apenas; associar ao repo, OCI labels versão/source/revision, pacote visível publicamente somente após verificação de conteúdo; GitHub Actions GITHUB_TOKEN com permissões mínimas contents:read/packages:write no job de publicação, sem PAT permanente. PRs executam testes/build/scan sem publish, release tag única e versionada não sobrescrita (falhar se já existe). Fixar ações/dependências e imagem base por versões/digest conforme política, gerar digest de release e evidência de scan. Deploy pin por digest (tag legível opcional), promover mesmo digest QA -> PRD após gate. Nunca depender de latest. rollback digest/config conhecidos e compatibilidade de Security Store; sem downgrade cego de DB.
- Core fornece exemplo Compose e env de placeholders genéricos, documentação de flags, CLI, configuração de clients (sem secrets reais), política de operação, matriz scopes, guias de TLS/proxy e restore. Não inclui configuração da VPS ou alterações em Traefik operacional. Testes de imagem em ambiente Linux com config explícita e volumes temporários.

## 4. Critérios de aceite e estratégia de testes

Usar seam mais alta: novo teste de integração host ASP.NET Core real (WebApplicationFactory ou fixture equivalente + MCP client/HTTP bruto para negativas), Security Store/Corpus/SQLite temporários reais, process CLI real onde necessário; testes Linux do container para path/TLS/proxy/permission, testes STDIO host/CLI já existentes. Não mockar internos por padrão. Git existente usa IGitCommandRunner em testes unitários de args; para integração usar repo Git local/bare controlado, sem enviar dados externos. Teste de clock/lifecycle determinístico com TimeProvider e filesystem real; orchestration race com barriers e deadlines determinísticos. Fixtures sintéticas, nenhuma credencial real.

| ID | Critério verificável | Seam |
| --- | --- | --- |
| AC01 | Default STDIO e CLI atuais executam sem Security Store e contratos/schemas anteriores permanecem compatíveis; todos testes existentes passam | processo/host + suite |
| AC02 | HTTP /mcp inicializa, lista e executa tool autorizada no transporte negotiated; sem sessão criada no stateless; capacidades verdadeiras, compat e negativa de método/format observadas | MCP client/HTTP |
| AC03 | token ausente/malformado/inválido/expirado/revogado/consumer disabled retorna 401 uniforme, zero execução; spoof de identity header não autoriza | HTTP + store |
| AC04 | dois consumidores com scopes disjuntos listam somente tools permitidas, chamada direta negada, sem side effects; inventário 32+1 integral e deny-by-default | MCP tools/list/call + catálogo |
| AC05 | read_only HTTP default mesmo com appsettings direct; scopes não substituem gate; write direct/draft e maintain/audit testados; draft não altera canonical; link negado onde previsto | MCP + hash arquivos/DB |
| AC06 | revision boa permite update, duas leituras mesma revision e duas atualizações resultam em uma aplicada e outra REVISION_CONFLICT sem alteração; missing/absent/invalid revision, inventory upsert, domain inactivation, draft/include omission links testados | dois clients + Corpus |
| AC07 | registro remoto não sobrescreve documento existente; revision é do snapshot canônico, não índice stale; leitura redigida não editável | MCP + fixtures |
| AC08 | leitores simultâneos, escritor exclusivo espera leitores e impede novas leituras; finalize mantém lock integral; cancelamento fila libera recursos e nenhum deadlock/starvation | integração concorrente |
| AC09 | finalize com expectedPaths 1..100 preserva preconditions, scan, reindex único, validade/compliance, evidência e partial result; writers não reindexam; índice reconstruível sem mexer security | MCP + DB reais |
| AC10 | Git opt-in, destino/branch/URL/credential allowlist, non-force, diff scan, dirty guards e confirmação; status/mixed metadata não escapam autorização; fetch classificado mutation; git read_only não altera Corpus | Git fixtures/HTTP |
| AC11 | CLI create/list/disable/enable/set-scopes, create/rotate/revoke token; raw token emitido só uma vez, DB/hash/log/dump sem plaintext, validade e overlap nos limites UTC; next request sem restart | processos CLI + HTTP |
| AC12 | DB perdido/corrompido/schema errado não criado implicitamente e não autentica; reindex não modifica Security Store; restore invalidado e reissued token funciona, antigo não | integração store |
| AC13 | body/response/headers/quota por consumer+rotated tokens, global/per-consumer concurrency e bound queue limitados; 413/429 e retry guidance; sem JSON truncado | HTTP + carga controlada |
| AC14 | cancelamento antes de efeito não escreve; durante/depois efeito deixa arquivo/índice consistente e outcome explícito; resposta perdida sem replay; audit start/finish reconciliável | integração fault injection em seams de IO/cancelamento |
| AC15 | host/origin allowlist nativo sem Origin autenticado permitido; inválidos recusados; outro container não injeta forwarded headers nem alcança /mcp como proxy; HTTP externo TLS somente | proxy real + HTTP |
| AC16 | traversal absoluto, sibling-case Linux, UNC, symlink intermediário/final/pendente, .git/.nero/DB/audit/secret fora de boundary bloqueados; Windows STDIO regressão | testes path + container Linux |
| AC17 | fixtures de secrets/PII/quarentena em entradas, respostas, git output, exceptions e debug não aparecem crus nos resultados/audit/log/metrics; campos estruturados seguros | MCP + capturas sintéticas |
| AC18 | evento de cada tool/negação e CLI, JSONL parseável e ordenado por registro; retenção/rotação concorrentes, audit disco cheio/permission -> 503 e sem nova execução; failure após commit -> unknown/partial, liveness separado | store real + fault/clock |
| AC19 | health/metrics internos e sanitizados, readiness transita em falha/restabelecimento, liveness continua; métricas têm labels limitados e nenhuma identidade/payload | HTTP management |
| AC20 | imagem não-root e read-only rootfs, cap_drop/no-new-privileges, somente mounts necessários, sem secret/Corpus em layers; processo roda em LTS suportada, build/test/scan e digest versionado | CI/container |
| AC21 | shutdown drena operações, nega novas, libera lease, não corrompe arquivos/SQLite; rollback procedimento respeita stores/migrations | container integration |
| AC22 | QA: versões registradas de Codex, Cursor, OpenBot conectam com Bearer e stateless, scopes diferentes, chamada leitura, escrita/revisão e bloqueio; sem bypass/fallback inseguro; evidência sem segredos | clientes reais + gate deployment |

Correções exclusivamente de segurança podem alterar retorno remoto, nunca remover comportamento STDIO sem decisão específica. Sem testes enfraquecidos; documentar alterações aditivas dos contratos. Validação mínima antes de release: dotnet restore/test/build, testes de host STDIO e HTTP, integração CLI, Linux container, scan dependências/imagem, Docker Compose config no exemplo e prova E2E em QA. AC22 é gate de publicação, não declaração de compatibilidade atual.

## 5. Fora do escopo

- OAuth/OIDC, login humano, refresh token, portal administrativo/API de credenciais, multi-tenant, múltiplos Knowledge Repos por instância, escolha de root por requisição, replicas/lock distribuído.
- REST paralelo para tools, SSE legado, sessão stateful automática, recursos/prompt/capabilities novas além da necessária revisão documental; se SDK/client não suporta fluxo aprovado, reabrir decisão.
- Editor arbitrário de arquivos, executar shell, acesso a filesystem fora do Schema, Git force/rebase/amend/hook bypass, merge automático ou promoção automática de draft, sync genérico de outros repos.
- Idempotency key completa ou fila persistente/replay, reindex automático, alteração de Schema do Corpus, compatibilidade retroativa de novos recursos em clientes antigos além do STDIO preservado.
- Credenciais reais, Corpus de exemplo com dados particulares, detalhes da VPS, deployment operacional, publicação efetiva da imagem ou configuração de cliente neste PR documental. Upgrade amplo de outras dependências sem motivação, novos serviços externos, dashboards de produto e SLOs contratuais.

## 6. Sequência e dependências de entrega (não são tickets)

1. Confirmar runtime LTS e versão SDK, regression STDIO, composição do host e transport seam; integração HTTP local sem abertura pública.
2. Security Store, CLI, identidade, catálogo e gates; auditoria fail-closed e configuração.
3. Revision/read snapshot, coordenação, timeouts, cancelamento, compliance/Git/path hardening, erros e limites; tests negativos e concorrência.
4. Management, métricas, documentação e imagem/CI de release; gates Linux/scan/publish. Só depois imagem candidata pode ser usada por deployment QA.
5. CONTRAPARTE valida Compose e clientes; aprovar PRD apenas após ACs e runbooks, revisão de scopes e backups validados. Nenhum ticket/issue nesta etapa.

## 7. Rastreabilidade D01–D55

| Decisões | Requisitos / AC |
| --- | --- |
| D01–D08 | R01,R02,R05,R07,R08,R11; AC01–AC02,AC05,AC08,AC15,AC22 |
| D09–D17 | R01,R03,R05,R07,R10; AC02–AC05,AC08,AC10,AC18 |
| D18–D23 | R03,R04; AC03,AC11–AC12 |
| D24–D28 | R05,R07,R08; AC04–AC05,AC08–AC10 |
| D29–D30 | R03,R05; AC04,AC11 |
| D31–D35,D41,D44 | R02,R07,R08,R09; AC13–AC16 |
| D36–D40 | R05,R08,R10,R11; AC10,AC16–AC20 |
| D42–D47 | R01,R10,R11 + SPEC deployment; AC19–AC22 |
| D48–D51 | R03,R04,R10 + SPEC deployment; AC12,AC18,AC21 |
| D52–D53 | R02,R11; AC13–AC15,AC20–AC22 |
| D54 | R06,R07,R09; AC06–AC08,AC14 |
| D55 | R11; AC20 |

Detalhes propostos para aprovação: .NET 10 LTS como pré-condição de segurança; nomes e schema lógico de configuração/CLI; token SHA-256 de alta entropia, limite de credenciais em rotação, scopes exatos das tools (inclusive combinação em finalize_batch, link em direct e status sanitizado), nero_get_document/revision/erro, audit JSONL start/finish, management port, valores operacionais, digest release. São refinamentos técnicos, não decisões D adicionais. Cabe à aprovação desta SPEC aceitar ou ajustar antes da decomposição. Compatibilidade com clients, APIs do SDK e limites será comprovada em QA, sem fallback que enfraqueça D01–D55.

## 8. Referências técnicas

- MCP Streamable HTTP: https://modelcontextprotocol.io/specification/2025-06-18/basic/transports (negociar versão suportada pelo SDK/clients).
- SDK C# (conceitos e testes; verificar versão exata): https://github.com/modelcontextprotocol/csharp-sdk/blob/main/docs/concepts/transports/transports.md ; https://www.nuget.org/packages/ModelContextProtocol.AspNetCore/1.4.0
- ASP.NET Core proxy/forwarded headers: https://learn.microsoft.com/aspnet/core/host-and-deploy/proxy-load-balancer
- OWASP Secrets Management: https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html
- GitHub Container Registry: https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry
