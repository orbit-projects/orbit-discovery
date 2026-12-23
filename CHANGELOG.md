# Changelog

All notable changes to `orbit-discovery` are documented here.

## Unreleased

### Changed

- Removed the undeclared Core process-host extra from `orbit-discovery[process]`. The optional
  bridge now depends only on the Protobuf runtime and accepts any host implementing the exported
  `ProcessInvoker` protocol.
- Added dependency auditing to the development workflow.
