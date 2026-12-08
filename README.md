![Ovia Inc — ParadeDB logo, from the upstream repository's own assets](docs/logo/paradedb-logo-light-large.svg)

## Ovia Inc — ParadeDB fork

This repository is a fork of [paradedb/paradedb](https://github.com/paradedb/paradedb), held in the Ovia Inc collection for evaluation. Modifications by Ovia Inc: this header (Ovia section, story, and reference note), added December 2026 as part of the daily rotation. Upstream code and content are otherwise unchanged from the fork point, except where a later commit says so. All credit for the project belongs to the upstream authors and contributors; the licence is AGPL-3.0, as recorded in the upstream repository, and that licence governs any build use.

## OVIA Inc Studio Lab

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: systems that answer, learn, create, immerse, secure and last, all of it managed end to end.

ParadeDB sits on the business intelligence and data shelf of that work. Search and retrieval usually arrive as a separate service beside the application database; ParadeDB puts full-text search, vector retrieval, and aggregations inside Postgres itself, in standard SQL, with ACID transactions. For agent and records work, that shape matters: the data an agent retrieves, and the search that finds it, can live in one database instead of two systems to keep in step.

### What this is

ParadeDB upgrades Postgres with a custom index, delivered as the pg_search extension, for fast full-text and vector search with BM25 scoring, filters, facets, aggregations, and joins. It integrates Rust libraries for search and analytics inside Postgres: Tantivy powers full-text and vector search, Apache DataFusion handles OLAP processing, and pgrx bridges Postgres and Rust. The upstream project also ships integrations for common ORMs and frameworks, agent skills, and an MCP integration, all recorded in the upstream body below.

### Story

The upstream repository opened on GitHub in June 2023, built on a simple refusal: a separate search cluster for data that already lives in Postgres. The project grew from that refusal into a Postgres extension that carries search, vector retrieval, and analytics in the database itself. We forked paradedb/paradedb in November 2026 during a collection intake, because the data shelf held database access tooling and retrieval approaches, but no seat for search inside the database. ParadeDB is that seat: the reference shape against which the studio judges whether a records or agent workload needs a separate search service at all.

### What we evaluate

- BM25 full-text quality and hybrid search behaviour against a separate search service baseline.
- The SQL shape in practice: filters, facets, aggregations, and joins expressed in standard SQL, with transactions intact.
- Deployment shape: the Docker route, self-hosted deployment options, and the managed cloud, weighed for records work.
- The agent surface upstream ships: agent skills and the MCP integration, read as context engineering material.
- Licence discipline: AGPL-3.0 governs the code, so any build use is a deliberate decision, not a default.

## Languages

The upstream project ships no translated README editions in its root, so the French and Spanish editions of the Ovia section follow here. The upstream body below stands in its original English.

### OVIA en français

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines : des systèmes qui répondent, apprennent, créent, immergent, sécurisent et durent, le tout géré de bout en bout. ParadeDB figure sur l'étagère de l'intelligence d'affaires et des données : une extension Postgres, pg_search, qui apporte la recherche plein texte avec notation BM25, la recherche vectorielle et les agrégations dans Postgres même, en SQL standard, avec les transactions ACID. Nous l'évaluons pour décider si une charge de travail sur les dossiers ou les agents a réellement besoin d'un service de recherche séparé. La licence est AGPL-3.0 et régit tout usage de construction.

### OVIA en español

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier dominio: sistemas que responden, aprenden, crean, sumergen, aseguran y perduran, todo gestionado de principio a fin. ParadeDB está en el estante de inteligencia de negocios y datos: una extensión de Postgres, pg_search, que aporta búsqueda de texto completo con puntuación BM25, búsqueda vectorial y agregaciones dentro del propio Postgres, en SQL estándar, con transacciones ACID. Lo evaluamos para decidir si una carga de trabajo de registros o de agentes necesita realmente un servicio de búsqueda separado. La licencia es AGPL-3.0 y rige todo uso de construcción.

## Modifications and sync

Modifications by Ovia Inc are documentation only: this header at the top of the README. No upstream code was changed in this pass, and no fork code was diverged. Sync status at this pass, verified December 8, 2026 by cross-repository compare: diverged, ahead 1 commit and behind upstream by 198 commits, with the fork point at the November 16, 2026 snapshot. No sync was applied in this pass; a reviewed sync is the recommendation, to be decided deliberately rather than merged blind.

## Related repositories in the collection

- [mcp-toolbox-ovia-inc](https://github.com/Oviainc/mcp-toolbox-ovia-inc), the database access layer for agents
- [pageindex-ovia-inc](https://github.com/Oviainc/pageindex-ovia-inc), the vectorless retrieval seat
- [mem0-ovia-inc](https://github.com/Oviainc/mem0-ovia-inc), the agent memory seat
- [ai-services](https://github.com/Oviainc/ai-services), the flagship studio site and service line

---

<h1 align="center">
  <a href="https://paradedb.com">
    <picture align=center>
      <source media="(prefers-color-scheme: dark)" srcset="docs/logo/paradedb-logo-dark-large.svg">
      <source media="(prefers-color-scheme: light)" srcset="docs/logo/paradedb-logo-light-large.svg">
      <img alt="The ParadeDB logo." src="docs/logo/paradedb-logo-light-large.svg">
    </picture>
  </a>
  <br>
</h1>

<p align="center">
  <b>Just use Postgres</b><br/>
  One Postgres for your application data, full-text search, vector retrieval, and aggregations.
</p>

<h3 align="center">
  <a href="https://paradedb.com">Website</a> &bull;
  <a href="https://www.paradedb.com/docs/start/introduction">Docs</a> &bull;
  <a href="https://paradedb.com/slack">Community</a> &bull;
  <a href="https://paradedb.com/blog/">Blog</a> &bull;
  <a href="https://www.paradedb.com/docs/project/changelog">Changelog</a>
</h3>

<p align="center">
  <a href="https://hub.docker.com/r/paradedb/paradedb"><img src="https://img.shields.io/docker/pulls/paradedb/paradedb" alt="Docker Pulls"></a>&nbsp;
  <a href="https://github.com/paradedb/paradedb?tab=AGPL-3.0-1-ov-file#readme"><img src="https://img.shields.io/github/license/paradedb/paradedb?color=blue" alt="License"></a>&nbsp;
  <a href="https://paradedb.com/slack"><img src="https://img.shields.io/badge/Community-Join%20Slack-purple?logo=slack" alt="Community"></a>&nbsp;
  <a href="https://x.com/paradedb"><img src="https://img.shields.io/twitter/follow/paradedb" alt="Follow @paradedb"></a>
</p>

---

## Installation

To run ParadeDB locally with Docker and open a `psql` session:

```bash
curl -fsSL https://paradedb.com/install.sh | sh
```

When you're ready to deploy, get started on [ParadeDB Cloud](https://www.paradedb.com/docs/operate/deploy/cloud) for a fully managed experience, or explore our [self-hosted deployment options](https://www.paradedb.com/docs/operate/deploy/overview).

## What is ParadeDB?

[ParadeDB](https://paradedb.com) upgrades Postgres with a custom index for fast full-text and vector search, BM25 scoring, filters, facets, aggregations, and joins. Built as a Postgres extension, it keeps your application data and search engine in one database with standard SQL and ACID transactions.

- [x] [Full-Text Search](https://www.paradedb.com/docs/concepts/full-text/overview)
  - [x] [BM25 Scoring](https://www.paradedb.com/docs/reference/full-text/score)
  - [x] [Top K](https://www.paradedb.com/docs/reference/full-text/top-k)
  - [x] [Highlighting](https://www.paradedb.com/docs/reference/full-text/highlight)
  - [x] [Tokenizers & Token Filters](https://www.paradedb.com/docs/reference/tokenizers/overview)
- [x] [Vector Search](https://www.paradedb.com/docs/reference/vector/overview)
- [x] [Hybrid Search](https://www.paradedb.com/docs/reference/hybrid/overview)
- [x] [Filtering](https://www.paradedb.com/docs/reference/filtering/overview)
- [x] [Aggregates](https://www.paradedb.com/docs/reference/aggregates/overview)
  - [x] [Columnar Storage](https://www.paradedb.com/docs/reference/indexing/columnar)
  - [x] [Bucket & Metrics](https://www.paradedb.com/docs/reference/aggregates/overview)
  - [x] [Facets](https://www.paradedb.com/docs/reference/aggregates/facets)
- [x] [JOINs](https://www.paradedb.com/docs/reference/joins/overview)

Star and watch this repository to follow along. See our [current projects](https://github.com/paradedb/paradedb/projects?query=is%3Aopen) and [long-term roadmap](https://www.paradedb.com/docs/project/roadmap).

## How It Works

ParadeDB integrates battle-tested Rust libraries for search and analytics inside Postgres, contributing upstream whenever possible. Our primary dependencies are:

- [pgrx](https://github.com/pgcentralfoundation/pgrx), bridges Postgres and Rust
- [Tantivy](https://github.com/quickwit-oss/tantivy), powers full-text and vector search
- [Apache DataFusion](https://github.com/apache/datafusion), handles OLAP processing

For a deeper dive, see our [architecture docs](https://www.paradedb.com/docs/concepts/architecture) or [CMU Database Group talk](https://db.cs.cmu.edu/events/building-blocks-paradedb-philippe-noel/).

## Integrations

ParadeDB integrates with the tools you already use, with more on the way.

### ORMs & Frameworks

- [Drizzle](https://github.com/paradedb/drizzle-paradedb)
- [Django](https://github.com/paradedb/django-paradedb)
- [SQLAlchemy](https://github.com/paradedb/sqlalchemy-paradedb)
- [Rails](https://github.com/paradedb/rails-paradedb)
- [EF Core](https://github.com/paradedb/efcore-paradedb)
- More coming (Prisma, and others)

### AI Agents

- [Agent Skills](https://github.com/paradedb/agent-skills)
- [MCP Integration](https://www.paradedb.com/docs/start/ai-agents)
- [Cursor Plugin](https://cursor.com/marketplace/parade-db)

### PaaS Providers

- [Railway](https://www.paradedb.com/docs/operate/deploy/cloud-platforms/railway)
- [Render](https://www.paradedb.com/docs/operate/deploy/cloud-platforms/render)
- [Fly.io](https://www.paradedb.com/docs/operate/deploy/cloud-platforms/fly)
- [Dokku](https://www.paradedb.com/docs/operate/deploy/cloud-platforms/dokku)
- [DigitalOcean](https://www.paradedb.com/docs/operate/deploy/cloud-platforms/digitalocean)

## Community & Support

- [Slack](https://paradedb.com/slack), ask questions, share what you're building
- [GitHub Discussions](https://github.com/paradedb/paradedb/discussions), longer-form Q&A
- [GitHub Issues](https://github.com/paradedb/paradedb/issues/new/choose), bug reports and feature requests
- [Email](mailto:sales@paradedb.com), enterprise support and commercial licensing

## Contributing

We welcome contributions of all sizes! Check out our [good first issues](https://github.com/paradedb/paradedb/labels/good%20first%20issue) to get started. For larger contributions, we recommend discussing them with us in [Slack](https://paradedb.com/slack) first. See our [Contributing Guide](/CONTRIBUTING.md) and [Code of Conduct](/CODE_OF_CONDUCT.md) for details.

## License

ParadeDB Community is licensed under the [GNU Affero General Public License v3.0](LICENSE).

[ParadeDB Enterprise](https://www.paradedb.com/docs/operate/deploy/enterprise) is commercially licensed and included with [ParadeDB Cloud](https://www.paradedb.com/docs/operate/deploy/cloud). To self-host ParadeDB Enterprise, [contact sales](mailto:sales@paradedb.com).
