# Documentation workflow

SynOEMData was initially created through a Markdown-only publication workflow.
That historical process no longer describes the repository: SynOEMData is now a
source-bearing OEM engineering fork with its own code, tests and module
descriptors.

## Current rules

1. Update documentation in the same change as the code or architecture decision
   it describes.
2. Record executed validation, failures and hardware limitations exactly.
3. Keep secrets, personal data, recordings, runtime state and supplier-confidential
   information out of the repository.
4. Do not copy documentation automatically from another checkout. Reconcile
   upstream changes explicitly and review the resulting diff.
5. Treat Synora and SynOEMData as independent repositories. A successful test in
   one is not evidence for the other.

The legacy `tools/sync-documentation.sh` helper is retained only as historical
evidence and must not be used for routine publication. It assumes machine-local
paths and a documentation-only destination that no longer exist.

## Validation boundary

`make architecture-check`, the deterministic contract baseline and the device
harness are appropriate software checks. Model, camera, NPU and deployment
qualification remain separate and must never be inferred from those checks.
