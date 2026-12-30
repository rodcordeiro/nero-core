# Transporte MCP remoto e execução local

**Status**: Accepted

**Problem**: O Core opera via STDIO e depende do processo iniciado pelo cliente. O proprietário precisa disponibilizar o mesmo serviço remotamente pela internet a seus próprios agentes e aplicações, sem perder a execução local.

**Options**: (1) substituir STDIO por HTTP; (2) manter STDIO e acrescentar Streamable HTTP selecionável; (3) restringir acesso remoto a rede privada.

**Decision**: Manter STDIO e acrescentar Streamable HTTP como modos de transporte selecionáveis por configuração. O modo remoto será implantado via Docker Compose, acessível publicamente apenas por HTTPS e autenticação, atrás do Traefik existente na VPS. O escopo inicial é de consumidores controlados pelo mesmo proprietário (Codex, Cursor, OpenBot e outros clientes MCP compatíveis). Consulta, escrita e manutenção remotas dependem de permissões do consumidor; a escolha do mecanismo de autenticação e a matriz de permissões serão decididas em rodadas posteriores.

**Consequences**: Instalações locais permanecem compatíveis e o serviço remoto deixa de depender do ciclo de vida de um cliente. A exposição pública introduz uma fronteira de confiança que exige autenticação, autorização e validação de origem, com testes de integração e de compatibilidade dos clientes. O modo HTTP não deverá ser publicado antes de cumprir os controles de segurança definidos. Este ADR não confirma suporte efetivo dos clientes nem autoriza, por si só, operações Git remotas.
