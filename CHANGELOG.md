# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Document local workspace installation because `orbit-lock` is not available on public PyPI.
- Define an asynchronous provider-neutral lease contract with bounded resources and TTLs,
  serialized renew/release operations, and positive fencing tokens.
- Leave renewal scheduling, backend persistence, and provider lifecycle to applications and
  adapters. Protected storage must atomically reject stale fencing tokens for leases to guard writes.
