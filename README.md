<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">VGI Discord Worker</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-discord/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-discord/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-discord/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-discord?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/discord/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-discord</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Read servers, channels, members and message history from Discord, and post messages
back, all from SQL. [VGI](https://query.farm/vgi) runs this worker as a separate process
and DuckDB calls its functions like built-ins; data moves as Apache Arrow batches.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/discord/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'discord' AS discord (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-discord'
);

-- The first four flags
SELECT name, bit
FROM discord.main.permission_flags
WHERE bit < 4
ORDER BY bit;

-- Thread channel types
SELECT type, name
FROM discord.main.channel_types
WHERE name LIKE '%THREAD'
ORDER BY type;

-- Check which bot the token belongs to
SELECT user_id, username, created_at FROM discord.main.me();
```

## Documentation

- **[Orchard: VGI Discord Worker](https://query.farm/products/orchard/connectors/discord/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/discord/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make check        # biome + tsc, unit tests, SQL tests over 3 transports, vgi-lint
make test-unit    # bun tests (pure helpers + worker subprocess against the mock API)
make test-sql     # SQL suite through haybarn-unittest against the mock API
VERIFIER=/path/to/verify_worker.py ci/verify-stock-duckdb.sh   # stock DuckDB 2.0.0
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
