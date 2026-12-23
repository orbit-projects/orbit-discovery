# ADR 0001: Keep process hosting outside the discovery package

- Status: Proposed
- Date: 2026-12-23
- Decision owners: Orbit maintainers

## Context

`ProcessServiceDiscovery` adapts the versioned Protobuf discovery method to an asynchronous
invoker. The package declared `orbit-core[process-plugins]` as an optional dependency, but Core
does not publish that extra or the process-host implementation described by this package's docs.
The bridge itself does not import Core and its contract tests use local fake invokers.

## Decision

Keep process startup, authentication, transport, health, and shutdown outside `orbit-discovery`.
Expose the minimal invocation boundary as the public `ProcessInvoker` protocol. The `process`
extra supplies the Protobuf runtime needed to construct typed requests and responses; it does not
select or install a process host.

## Alternatives considered

- Depend on a Core process-host extra. It is not provided by Core, so declaring it creates an
  invalid installation contract and cannot supply the documented integration.
- Add subprocess supervision to `orbit-discovery`. This package owns service-discovery types and
  validation, not process management, credentials, transport, or plugin lifecycle.

## Consequences

Applications that use `ProcessServiceDiscovery` must provide an object implementing
`ProcessInvoker` and own its lifecycle. The discovery package remains usable with other compatible
hosts and has no runtime dependency on Core. Tests can validate the bridge with deterministic fakes;
they do not certify a concrete process host or transport. Consumers of the previously documented
Core extra must remove that dependency and supply a compatible host explicitly.
