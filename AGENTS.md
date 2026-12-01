# Synora OEM repository instructions

## Scope

This repository is a source-bearing OEM engineering fork, not a documentation
mirror. Read `README.md`, `SYNORA_DOCUMENTATION_WORKFLOW.md` and the relevant
architecture report before changing a module boundary.

## Change discipline

1. Keep module ownership consistent with `modules/manifest.json` and run
   `make architecture-check` after structural changes.
2. Run the smallest deterministic test target covering the change. Record actual
   failures and limitations; never convert missing hardware or models into a pass.
3. Update documentation with the implementation it describes.
4. Do not run `tools/sync-documentation.sh` for routine publication. It is a
   legacy helper whose documentation-only assumptions no longer apply.
5. Do not add credentials, private datasets, recordings, runtime state,
   background services or machine-specific absolute paths.
6. Reconcile changes from Synora explicitly. Never overwrite this fork from
   another working tree or claim cross-repository validation without rerunning it.
