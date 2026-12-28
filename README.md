# Apache Calcite SQL resources

A curated index of official Apache Calcite SQL documentation, source, APIs, and project resources.

## SQL documentation

- [Documentation overview](https://calcite.apache.org/docs/index.html) — framework overview and starting point.
- [SQL language reference](https://calcite.apache.org/docs/reference.html) — supported SQL statements, expressions, types, and functions.
- [Babel SQL reference](https://calcite.apache.org/docs/babel_reference.html) — additional syntax recognized by Calcite's Babel parser.
- [Tutorial](https://calcite.apache.org/docs/tutorial.html) — build a Calcite-backed SQL application and use the CSV adapter.
- [HOWTO](https://calcite.apache.org/docs/howto.html) — practical guidance for using Calcite and its adapters.
- [Relational algebra](https://calcite.apache.org/docs/algebra.html) — relational expressions and algebra APIs.
- [Model](https://calcite.apache.org/docs/model.html) — JSON model configuration for schemas, tables, and views.
- [Adapters](https://calcite.apache.org/docs/adapter.html) — connecting Calcite SQL to external data sources.

## Code and APIs

- [Apache Calcite source](https://github.com/apache/calcite) — SQL parser, validator, planner, adapters, and tests. Useful paths include `core/src/main/java/org/apache/calcite/sql/` and `core/src/test/`.
- [Calcite website and documentation source](https://github.com/apache/calcite-site).
- [Aggregated Javadocs](https://calcite.apache.org/javadocAggregate/).
- [Maven Central: `org.apache.calcite:calcite-core`](https://central.sonatype.com/artifact/org.apache.calcite/calcite-core).
- [Calcite Avatica](https://github.com/apache/calcite-avatica) — JDBC driver and remote access components associated with Calcite.

## Project resources

- [Apache Calcite home](https://calcite.apache.org/).
- [Downloads and releases](https://calcite.apache.org/downloads/).
- [Calcite issue tracker](https://issues.apache.org/jira/browse/CALCITE).

## Maintenance

A weekly GitHub Actions workflow checks the catalog's outbound links and reports confirmed dead links in its run. It does not discover new resources or rewrite catalog entries; update entries only when they can be verified against official sources.

Catalog initially curated: 2026-12-28.
