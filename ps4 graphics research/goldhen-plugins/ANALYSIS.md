# GoldHEN plugin SDK and plugin repository analysis

Local archives already present at the repository root:
- `GoldHEN_Plugins_SDK-main.zip`
- `GoldHEN_Plugins_Repository-main.zip`

Upstream:
- https://github.com/GoldHEN/GoldHEN_Plugins_SDK (repository license: MIT)
- https://github.com/GoldHEN/GoldHEN_Plugins_Repository (repository license: GPL-3.0)

Keep the licenses separate: the SDK is MIT, while the plugin collection repository is GPL-3.0. Do not copy plugin-collection implementation files into HAVIK on the assumption that they share the SDK's MIT license. Review the specific file and its applicable license before reuse.

## Why this matters to HAVIK

The SDK is a directly relevant reference for the PRX/plugin side of the project. The upstream repository describes it as a PRX hook/patch SDK for Orbis OS and documents its headers, source, CRT files, Makefile, and static-library option.

The plugin repository is useful as a collection of real plugin project examples. Its build instructions show the relationship between OpenOrbis, LLVM, the GoldHEN SDK, and plugin build outputs. Its README recommends title-specific plugin configuration sections rather than putting every plugin in a global default section.

## Important build guidance from the SDK

- The SDK README recommends building the SDK source as part of the consuming project when possible. This allows compiler or OpenOrbis toolchain fixes to be applied consistently.
- The alternative is to build and link its static library, `libGoldHEN_Hook.a`.
- The documented source layout separates `source/`, `include/`, and `crt/`.
- The SDK README records a troubleshooting case where variadic print logging can cause crashes; it documents a printf-enabled build option for diagnosis. Treat this as a specific troubleshooting lead, not a general fix for unrelated crashes.

## What to inspect for HAVIK

1. Compare the SDK's PRX startup/CRT and module entry conventions with HAVIK's current entry point.
2. Compare its Makefile and linker settings with the current OpenOrbis GitHub Actions build.
3. Check which SDK functions HAVIK actually needs before adding the SDK wholesale.
4. Verify ABI, exported/imported symbols, and runtime dependencies against the exact OpenOrbis toolchain in CI.
5. Keep graphics/presentation work separate from plugin startup and shutdown.

## Boundaries

- The SDK is not a graphics renderer and does not supply a Dear ImGui GNM backend.
- A plugin that loads successfully is not proof that its renderer works.
- Do not replace HAVIK's current build setup solely because an upstream example uses a different build layout.
- Preserve the upstream MIT license and notices if SDK code is copied.

## Relevance

High for PRX lifecycle, build integration, and plugin structure. Medium for runtime hook architecture. It does not solve the missing ImGui-to-GNM draw backend.

Research date: 2026-12-31. Upstream source:
- https://github.com/GoldHEN/GoldHEN_Plugins_SDK
- https://github.com/GoldHEN/GoldHEN_Plugins_SDK/blob/main/README.md
- https://github.com/GoldHEN/GoldHEN_Plugins_Repository
