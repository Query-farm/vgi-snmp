<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query SNMP Devices — GET, Walk & MIB Tables — in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-snmp/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-snmp/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-snmp/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-snmp?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/snmp/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-snmp</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Routers, switches, servers, printers and UPS units all speak SNMP. This worker turns
them into SQL tables: `GET` specific instances, walk a subtree, or read a MIB table such
as `ifXTable` or `hrStorageTable` **as typed rows with one column per MIB column**. It
supports SNMP v1, v2c and v3 (USM authentication and privacy), and keeps credentials out
of your queries with host-scoped DuckDB secrets.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/snmp/">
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

ATTACH 'snmp' AS snmp (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-snmp@v0.2.0 vgi-snmp-worker'
);

-- Identify a device by its system group
SELECT object, value
FROM snmp.main.snmp_get(
  '192.0.2.10',
  'sysName.0',
  'sysDescr.0',
  'sysLocation.0'
)
ORDER BY object;

-- Uptime in days from sysUpTime (hundredths of a second)
SELECT round(value_int / 8640000.0, 1) AS uptime_days
FROM snmp.main.snmp_get('192.0.2.10', 'sysUpTime.0', community := 'monitor');

-- One row per device: its name and its platform, the sysObjectID OID named
-- offline with snmp_oid_name (for example 'NET-SNMP-
-- MIB::netSnmpAgentOIDs.10' for a Linux Net-SNMP agent)
SELECT max(value) FILTER (WHERE object = 'sysName') AS sys_name,
  snmp.main.snmp_oid_name(
    max(value) FILTER (WHERE object = 'sysObjectID')
  ) AS platform
FROM snmp.main.snmp_get('192.0.2.20', 'sysName.0', 'sysObjectID.0');
```

## Credentials

Keep credentials out of queries with a DuckDB secret of type `snmp`. Its `SCOPE` names
one agent (`'snmp://10.0.0.1:161'`), every port on a host (`'snmp://10.0.0.1'`) or
everything (`'snmp://'`); the agent's own secret wins over the host's. A `SCOPE` may
hold several of these. Partial-address prefixes such as `'snmp://10.0.0.'` match
nothing: DuckDB 2.0.1 ends a scope that is only `scheme://host` at the host boundary.

```sql
-- v2c community for two lab agents.
CREATE SECRET lab (TYPE snmp, SCOPE ('snmp://10.0.0.1', 'snmp://10.0.0.2'), COMMUNITY 'lab-ro');

-- SNMPv3 authPriv for the core router. The version defaults to 3 once a user is set.
CREATE SECRET core (TYPE snmp, SCOPE 'snmp://10.1.0.1',
    USER 'monitor', AUTH_PROTOCOL 'sha256', AUTH_KEY 'auth-passphrase',
    PRIV_PROTOCOL 'aes', PRIV_KEY 'priv-passphrase');
```

| Secret field | Values |
|---|---|
| `community` | v1/v2c community |
| `user` | SNMPv3 user (security name) |
| `auth_protocol` | `none`, `md5`, `sha`, `sha224`, `sha256`, `sha384`, `sha512` (default `sha` when `auth_key` is set) |
| `auth_key` | authentication passphrase |
| `priv_protocol` | `none`, `des`, `3des`, `aes` (= `aes128`), `aes192`, `aes256`, `aes192blmt`, `aes256blmt` (default `aes` when `priv_key` is set) |
| `priv_key` | privacy passphrase |

Without a matching secret, the worker reads `SNMP_COMMUNITY`, `SNMP_USER`,
`SNMP_AUTH_PROTOCOL`, `SNMP_AUTH_KEY`, `SNMP_PRIV_PROTOCOL` and `SNMP_PRIV_KEY` from its
environment. A `community := '...'` argument overrides both. Credentials are never logged
or stored in scan state.

## Documentation

- **[Orchard: Query SNMP Devices — GET, Walk & MIB Tables —](https://query.farm/products/orchard/connectors/snmp/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/snmp/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make check        # everything CI runs: ruff, mypy, pydoclint, pytest, SQL tests over stdio/launch/http, vgi-lint
make test-unit    # fast unit tests
make test-sql     # test/sql/*.test through DuckDB (TRANSPORT=stdio|launch|http)
make lint-explain # metadata report (vgi-lint), settings in vgi-lint.toml
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
