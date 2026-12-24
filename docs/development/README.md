# Orbit Discovery: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

The full test suite covers the optional process bridge with deterministic fake invokers. Install
this package's development and process extras before running the checks:

### Python package

```bash
python -m pip install -e '.[dev,process]' build
python -m pytest -q
python -m ruff check src tests
python -m ruff format --check src tests
python -m mypy
python -m pip_audit --skip-editable --progress-spinner off
python -m build
```

The development extra includes Protobuf typing stubs for the generated contract bindings. The
process extra installs only the Protobuf runtime required by generated contract bindings;
provider-neutral static discovery does not require Protobuf or a process host at runtime.

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

## Release readiness

Before publishing a release, verify the exact source revision, contract versions, extras, and
artifacts:

- Require hosted Python 3.11–3.14 CI, dependency audit, and wheel/source builds on the candidate
  commit. Inspect package metadata and confirm Protobuf is runtime-only for the optional process
  extra while static discovery remains usable without it.
- Preserve contract coverage for immutable bounded snapshots, host/IP and origin validation,
  metadata bounds/redaction, async cleanup, sanitized provider errors, and cancellation. Confirm
  callers still own candidate selection, health checks, and outbound connection policy.
- Review the `orbit.discovery.v1` schema and generated bindings for request/response compatibility.
  If the wire contract changes, update the schema, generated Python/Go code, compatibility notes,
  and host-facing evidence together.
- Verify that `ProcessServiceDiscovery` accepts a host through the public `ProcessInvoker` protocol
  and does not claim to start or authenticate a subprocess. Document that trusted loopback transport
  is not a sandbox and the host owns deadlines and shutdown.
- Check optional dependency groups, alpha metadata, changelog, Python support, and installation
  examples. Keep provider SDKs out of the shared package and distinguish static/fake evidence from
  adapter or live registry behavior.
- Confirm operations guidance requires validating discovered endpoints against application egress
  policy before connecting; discovery data does not itself prevent SSRF.

## Contribution expectations

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.
