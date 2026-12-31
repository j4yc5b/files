# PS4 Graphics Research Library

Curated research for the HAVIK PS4 Dear ImGui renderer. This is a reference library, not a ready-to-link SDK bundle.

## Folders

- [opengnm](opengnm/ANALYSIS.md) — OpenOrbis-compatible GNM API and GPU command helpers.
- [freegnm-examples](freegnm-examples/ANALYSIS.md) — isolated PS4 graphics and presentation examples.
- [liborbisrender](liborbisrender/ANALYSIS.md) — Dear ImGui + GNM/GNMX renderer architecture; licensing needs review.
- [openorbis-toolchain](openorbis-toolchain/ANALYSIS.md) — toolchain, VideoOut, and controller references.
- [xemofx](xemofx/ANALYSIS.md) — XeMoFX architecture and copied baseline notes.
- [HAVIK-INTEGRATION-PLAN.md](HAVIK-INTEGRATION-PLAN.md) — recommended implementation sequence.

## Main findings

1. Dear ImGui core produces draw data; HAVIK still needs a PS4 renderer backend to upload vertices/indices, bind shaders/textures, issue GPU commands, and present the result.
2. OpenGNM is a promising OpenOrbis-compatible GNM layer. It is not a drop-in implementation of the GNMX C++ wrapper classes used by XeMoFX and liborbisrender.
3. freegnm-examples provides useful isolated tests, especially VideoOut-only presentation and basic GNM triangle rendering.
4. liborbisrender contains a relevant ImGui GNM renderer and Orbis platform backend, but its repository does not expose a clear standard license file. Treat it as read-only research until licensing is clarified.
5. Keep graphics initialization, synchronization, input polling, and rendering out of unrelated high-frequency game-native callbacks.

## Upstream repositories

- https://github.com/PS4-OpenGNM/opengnm
- https://github.com/PS4-OpenGNM/opengnm-stack
- https://github.com/PS4-OpenGNM/freegnm-examples
- https://github.com/Faultz/liborbisrender
- https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain
- https://github.com/OnlyMoisties/XeMoFX

Research date: 2026-12-31. Upstream branches can change. Hardware-test statements are attributed to upstream documentation and have not been independently reproduced by this repository.
