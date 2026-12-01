# Contributing

Keep changes within one declared module boundary and update the corresponding
architecture evidence. Run `make architecture-check` plus the smallest
deterministic test target covering the change.

Do not treat results from Synora as results for this fork. Never add credentials,
resident data, recordings, model weights, runtime state or machine-specific
paths. Model and hardware qualification must remain separate from software
tests.
