# Nero

Motor imparcial de knowledge base para agentes (MCP + skill + kit de guidelines/prompts). O corpus de domínio de cada pessoa ou time vive fora deste repositório.

## Language

### Product

**Nero**:
The shareable product: MCP server, `$nero` skill, and generic Kit in one repository. It contains no domain corpus.
_Avoid_: corporate skill fork (as product name), personal fork (as product name), template-only

**Core**:
The executable and orchestration layer: MCP, `$nero` skill workflow, schema enforcement, and admin/search tools.
_Avoid_: engine (ambiguous), backend-only

**Kit**:
Generic, brand-neutral guidelines, references, and playbooks that ship inside Nero to bootstrap agent instructions and project extraction.
_Avoid_: knowledge, corpus, employer-specific guidelines

**Knowledge Repo**:
A separate git repository owned by a person or group that holds the Markdown corpus Nero indexes. Bound to the MCP via configuration, never vendored into Nero.
_Avoid_: knowledge folder inside Nero, monorepo corpus, instance data

**Knowledge Scaffold**:
An empty tree under `examples/knowledge-scaffold/` that matches the Schema so a Knowledge Repo can be created by copy.
_Avoid_: sample domain data, demo projects with real names

### Boundaries

**Nero Instance**:
An independently operated Core serving exactly one configured Knowledge Repo shared by its authorized consumers.
_Avoid_: per-request Knowledge Repo, tenant (for the current single-owner model)

**Remote Consumer**:
An owner-controlled agent or application authorized to use a Nero Instance remotely. Each consumer may have different permissions; sharing the Corpus does not imply unrestricted access.
_Avoid_: anonymous client, independent tenant

**Consumer Credential**:
A secret presented by a Remote Consumer to establish its identity. Credentials are distinct between consumers; possession does not confer permissions beyond those granted to the identified consumer.
_Avoid_: shared master token, git credential

**Scope**:
A named permission authorizing a class of operations for a Remote Consumer. Sharing a Corpus or authenticating successfully does not imply possession of a Scope.
_Avoid_: user role, write mode, implied admin access

**Security Store**:
The durable operational record of Remote Consumers, their Scopes, credential verification data and credential lifecycle. It is independent of the Corpus and survives index rebuilds.
_Avoid_: knowledge index, Knowledge Repo, token vault (recoverable secrets)

**Credential Rotation**:
The replacement of a Consumer Credential with another for the same Remote Consumer, allowing a bounded overlap before the old credential ceases to be valid.
_Avoid_: creating a new consumer, permanent parallel credentials

**Schema**:
The fixed layout and document types for a Knowledge Repo (`global/`, `domains/`, `projects/`, frontmatter, promotion rules). Versioned only in Nero.
_Avoid_: flexible layout, per-user structure, schema-in-knowledge-repo

**Domain Skill**:
An optional skill about a specific product, library, or organization. Documented as an extension pattern in Nero; never shipped as content in the canonical Nero tree.
_Avoid_: shipping auth/webhook/components product skills inside Nero

**Pack**:
An optional complementary product that uses Nero primitives and lives entirely outside Core: a skill, templates, and the user's own corpus, with an optional sidecar MCP. Core remains deliverable with zero Packs installed.
_Avoid_: plugin inside Core, schema extension, role pack shipped in Nero, COG-style monolithic plugin

**Corpus**:
The set of domain Markdown documents (projects, decisions, business rules, snapshots, troubleshooting) inside a Knowledge Repo.
_Avoid_: Kit, Core, README of Nero

**Document Revision**:
An identifier of the version of a knowledge document observed by a consumer. Remote updates require the expected revision to match the current document so that stale edits cannot silently overwrite newer knowledge.
_Avoid_: MCP session ID, Git commit ID (not necessarily a document revision), index version

### Compliance

**Audit Event**:
A record of a tool invocation or security-relevant action that identifies its actor when known, the operation and its outcome without disclosing credentials or sensitive Corpus content.
_Avoid_: request dump, debug trace, raw payload

**Clean Genesis**:
The rule that Nero’s first shared commit contains only Core + Kit + Scaffold, with no employer brand names, packages, feeds, pipelines, or Corpus blobs in git history.
_Avoid_: commit-then-purge, filter-repo-after-share

**Upstream Divergence**:
Nero and any workplace knowledge-base repository do not sync code; only ideas may transfer, consciously and scrubbed.
_Avoid_: cherry-pick pipeline, shared submodule, automated port
