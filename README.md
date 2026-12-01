# Synora OEM Engineering Fork

Engineering fork for modularizing and validating the Synora V1 codebase toward
OEM composition without changing its established runtime contracts by default.

> **Status:** source-bearing architecture and refactoring fork, not a standalone
> OEM product and not a documentation-only mirror. The repository records an
> intermediate technical state and makes no production-readiness claim.

## Purpose

This workspace keeps a single Go module and the existing process entrypoints while making logical ownership explicit across six areas:

- Foundation
- Intelligence
- Vision
- Automation
- Integration
- Platform

The M1.2 work moved Vision into `internal/vision`, moved topology into `internal/intelligence/topology`, and introduced injectable lifecycle and network station-source boundaries. Existing worker protocols and runtime behavior are intentionally preserved.

## Current boundaries

- Module descriptors live under [`modules/`](modules/).
- The architecture checker compares those descriptors with the actual Go import graph.
- Voice has no production implementation.
- Automation has deterministic dry-run policy but no physical action adapter.
- Deployment remains Linux/systemd-specific.
- There is no dynamic plug-in loader, per-module Go module or vendor camera adapter.

See [`docs/architecture/11-module-boundaries.md`](docs/architecture/11-module-boundaries.md) for the implemented and target architecture.

## Validation

Run the architecture checks and the repository's central test target with:

```bash
make architecture-check
make test
```

These commands validate repository rules and available software paths. They do not qualify absent hardware, external models, live cameras or production deployment.

## Documentation

| Document | Purpose |
|---|---|
| [`11-module-boundaries.md`](docs/architecture/11-module-boundaries.md) | Current ownership and target boundaries |
| [`16-modularization-validation.md`](docs/architecture/16-modularization-validation.md) | Refactoring validation evidence |
| [`modules/manifest.json`](modules/manifest.json) | Machine-readable module registry |
| [`SYNORA_V1_PROGRESS_AUDIT.md`](SYNORA_V1_PROGRESS_AUDIT.md) | V1 progress and qualification boundary |
| [`SYNORA_DOCUMENTATION_WORKFLOW.md`](SYNORA_DOCUMENTATION_WORKFLOW.md) | Historical publishing workflow and current documentation rules |
| [`docs/README.md`](docs/README.md) | Documentation map and lifecycle |

## Provenance and limitations

This repository was derived from a Synora V1 working tree. It intentionally
contains source code, module descriptors, architecture checks and the fixtures
required by its deterministic test harnesses. It is developed independently
from the canonical Synora repository; shared paths may diverge and are never
updated by an implicit documentation sync. Build output, binaries, Python
bytecode, Node modules and large model or video artifacts are excluded.

The registry describes existing code. It does not claim that absent Voice, OEM adapter or dynamic loading capabilities are implemented.

## License

Original code in this workspace is available under the [PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use, including paid products or services built on the software, requires a separate license from the copyright holder.

Third-party components keep their own licenses. In particular, the bundled MediaMTX material under `tools/mediamtx/` remains under its upstream MIT license.
