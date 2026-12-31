# PS4 Graphics Research Library

Curated research for the HAVIK PS4 Dear ImGui renderer. This is a reference library, not a ready-to-link SDK bundle.

## Folders

- [opengnm](opengnm/ANALYSIS.md) — OpenOrbis-compatible GNM API, hardware smoke tests, and GPU command helpers.
- [opengnm-psbc](opengnm-psbc/ANALYSIS.md) — SPIR-V to PS4/PS5 GNM shader-binary compiler.
- [ps4-pro-neo](ps4-pro-neo/README.md) — PS4 Pro GFX8/NEO shader target details and hardware validation checklist.
- [goldhen-plugins](goldhen-plugins/ANALYSIS.md) — PRX SDK lifecycle, build, and plugin-project references.
- [freegnm-examples](freegnm-examples/ANALYSIS.md) — isolated PS4 graphics and presentation examples.
- [liborbisrender](liborbisrender/ANALYSIS.md) — Dear ImGui + GNM/GNMX renderer architecture; licensing needs review.
- [openorbis-toolchain](openorbis-toolchain/ANALYSIS.md) — toolchain, VideoOut, and controller references.
- [xemofx](xemofx/ANALYSIS.md) — XeMoFX architecture and copied baseline notes.
- [vansoverlay-plugin-base](vansoverlay-plugin-base/ANALYSIS.md) — static analysis and HAVIK integration checklist for the supplied GoldHEN/OpenGNM ImGui overlay base. The original 7-Zip source tree is being imported under [source-archive](vansoverlay-plugin-base/source-archive/README.md) by GitHub Actions, preserving its internal folder structure.
- [HAVIK-INTEGRATION-PLAN.md](HAVIK-INTEGRATION-PLAN.md) — recommended implementation sequence.
- [havik-renderer-next-steps/RENDERER-IMPLEMENTATION.md](havik-renderer-next-steps/RENDERER-IMPLEMENTATION.md) — verified GNM draw path, missing shader generator, renderer responsibilities, and safe implementation order.

## Main findings

1. Dear ImGui core produces draw data; HAVIK still needs a PS4 renderer backend to upload vertices/indices, bind shaders/textures, issue GPU commands, and present the result.
2. OpenGNM is a promising OpenOrbis-compatible GNM layer. It is not a drop-in implementation of the GNMX C++ wrapper classes used by XeMoFX and liborbisrender.
3. OpenGNM's upstream packaging notes report real-PS4 GNM submit tests and visible triangle/cube examples; these are valuable isolated validation targets, not proof that HAVIK's in-game overlay works.
4. opengnm-psbc supplies a documented SPIR-V-to-GNM shader-binary path with separate PS4 base and PS4 Pro targets.
5. GoldHEN_Plugins_SDK is a useful PRX lifecycle/build reference; its source-build recommendation and logging caveat should be reviewed before integration.
6. freegnm-examples provides useful isolated tests, especially VideoOut-only presentation and basic GNM triangle rendering.
7. liborbisrender contains a relevant ImGui GNM renderer and Orbis platform backend, but its repository does not expose a clear standard license file. Treat it as read-only research until licensing is clarified.
8. Keep graphics initialization, synchronization, input polling, and rendering out of unrelated high-frequency game-native callbacks.
9. The GTA V 1.57 offset reference remains static-analysis data; see [GTA V Offsets/Validation Notes.md](../GTA%20V%20Offsets/Validation%20Notes.md) before treating any address as verified.

## Upstream repositories

- https://github.com/PS4-OpenGNM/opengnm
- https://github.com/PS4-OpenGNM/opengnm-psbc
- https://github.com/GoldHEN/GoldHEN_Plugins_SDK
- https://github.com/GoldHEN/GoldHEN_Plugins_Repository
- https://github.com/PS4-OpenGNM/opengnm-stack
- https://github.com/PS4-OpenGNM/freegnm-examples
- https://github.com/Faultz/liborbisrender
- https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain
- https://github.com/OnlyMoisties/XeMoFX

Research date: 2026-12-31. Upstream branches can change. Hardware-test statements are attributed to upstream documentation and have not been independently reproduced by this repository.
