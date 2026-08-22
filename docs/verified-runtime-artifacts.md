# Verified runtime artifacts

## Motivation

Some KMP applications depend on large runtime assets that should not be checked into the application repository and should not be downloaded implicitly by ordinary compile/test/assemble tasks.

Eyespie currently implements this locally for its MediaPipe image-embedding model. The useful reusable boundary is not MediaPipe-specific; it is an explicit, verified external runtime artifact contract.

## Desired contract

A reusable Bluebell Gradle convention/plugin should be able to declare an artifact with:

- logical name;
- source URI;
- expected byte size;
- SHA-256 digest;
- platform destination;
- whether it is required for a runnable application, release distribution, tests, or other scopes.

From that declaration, the plugin should expose explicit tasks such as:

- `stage<Artifact>` — network-enabled download/stage with integrity verification;
- `verify<Artifact>` — offline verification of a locally staged artifact;
- `prepareRuntime` — aggregate staging for a runnable development build;
- `verifyRuntime` — aggregate offline readiness check.

## Non-goals

The plugin should not:

- silently add network access to ordinary `build`, `check`, or `assemble` tasks;
- weaken application runtime validation when an artifact is absent or invalid;
- own model-specific inference APIs;
- make remote availability part of application startup.

## Eyespie proving case

Eyespie's current local implementation uses a pinned manifest plus a staging script and explicit Gradle task for its Android image embedder. Its repository-level `mise run android-runtime` command explicitly provisions the artifact before installing debug while preserving an offline `build`/`ci` contract.

The Eyespie implementation should remain local until the shared abstraction can reproduce the same provenance and offline guarantees without application-specific knowledge.
