# Unreal_Dev

Unreal Engine 5 development repository for plugins, build pipelines, MCP experiments, and engine-related tools.

## Contents

| Path | Description |
| --- | --- |
| [`Plugins/HybridMessageRouter/`](Plugins/HybridMessageRouter/) | Two-tier UE5 messaging plugin combining centralized `FGameplayTag` pub/sub (`UHybridMessageSubsystem`) with direct intrusive signal-slot dispatch (`THybridSignal` / `THybridSlot`) and `TBridgedSignal`. |
| [`docs/pipelines/`](docs/pipelines/) | Shipping monolithic UE5 + Clang 18 build pipeline documentation covering IR-PGO, ThinLTO with LLD, layered obfuscation, Sentry symbol upload, and Jenkins automation, along with copy-ready templates. |
| `UnrealCheatSheet` | Git submodule reference (`0b880ef`). |

## Plugins

### HybridMessageRouter

Provides two complementary messaging tiers and a bridge between them:

- **Tier 1 (Tagged Message Bus)** — Centralized `UGameInstanceSubsystem` using `FGameplayTag` channels with hierarchical matching, priority ordering, message consumption, content filtering, and Blueprint integration.
- **Tier 2 (Direct Signal-Slot)** — Decentralized variadic template signals (`THybridSignal`) and intrusive slots (`THybridSlot`) with O(1) connect/disconnect operations.
- **Bridge (`TBridgedSignal`)** — Emits to Tier 2 direct slots first, then broadcasts through Tier 1.

See [`Plugins/HybridMessageRouter/README.md`](Plugins/HybridMessageRouter/README.md) for architecture details, installation steps, and API reference.

## Build Pipelines

The [`docs/pipelines/`](docs/pipelines/) directory contains a production guide and templates for building Shipping monolithic UE5 clients with Clang 18.1.x + LLD on Jenkins:

- [Guide: UE5 + Clang 18: PGO, ThinLTO, Obfuscation, and Sentry on Jenkins](docs/pipelines/ue5-clang18-pgo-lto-obfuscation-sentry-jenkins.md)
- Templates in [`docs/pipelines/templates/`](docs/pipelines/templates/): `BuildConfiguration.xml`, `MyGame.Target.cs`, `Jenkinsfile`, `merge-profdata.sh`, `upload-sentry-symbols.sh`, and `strip-shipping.sh`.

## License

This repository is licensed under the [MIT License](LICENSE).
