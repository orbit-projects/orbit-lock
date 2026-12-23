# Orbit Lock: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
```

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

## Release readiness

Before publication, align the alpha version in `pyproject.toml`, `CHANGELOG.md`, and release notes.
Inspect the wheel and source distribution for the provider-neutral lease protocol, license, typing
marker, and dependency metadata. Verify clean installation on CPython 3.11–3.14 without a database,
Redis client, fake provider, or implicit polling dependency.

Review lease semantics against the README. Confirm acquisition is non-blocking, held resources
return `None`, TTL bounds remain 100 ms to 24 hours, and every successful lease carries a positive
fencing token. Resource names stay bounded and omitted from representations. Renewal is explicit;
when it raises `LeaseLostError`, callers must stop protected work. Provider calls propagate
cancellation, and provider shutdown remains application-owned after active leases are released.

Keep the safety boundary clear: lease expiry does not prove a client stopped, and a paused client
can resume after its lease expires. Fencing protects writes only when the target storage atomically
rejects stale tokens. Renewal, retry safety, and the work duration relative to TTL remain caller
responsibilities. Cancellation or transport failure after backend acquisition can orphan a lease
until backend TTL. Do not describe the contract alone as safe distributed mutual exclusion or
failover protection.

Separate provider-neutral contract tests from adapter and deployment evidence. Any release claim
about contention, lease expiry, renewal races, orphan cleanup, or fencing must name the concrete
provider and target storage, versions, topology/failover conditions, clock/pause assumptions, and
whether stale writes were atomically rejected. Redis-specific claims belong to `orbit-cache-redis`
and must preserve its failover and counter limitations. State unverified behavior explicitly.

## Contribution expectations

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.
