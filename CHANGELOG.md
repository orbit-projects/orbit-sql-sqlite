# Changelog

Notable changes to `orbit-sql-sqlite` are recorded here.

## Unreleased

- Remove workspace-specific installation commands and implementation inventories from public guides.
- Roll back a transaction when cancellation arrives while the worker is executing `BEGIN`.
- Initial release notes for the async SQLite adapter, including serialized worker-thread access,
  bounded results, explicit transaction scopes, and cancellation-safe connection ownership.
- Documented the optional Core lifecycle integration and the limits of process-local and
  in-memory database use. SQLite remains a local or embedded provider, not a distributed store.
