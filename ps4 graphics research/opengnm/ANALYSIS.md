# OpenGNM analysis

Upstream: https://github.com/PS4-OpenGNM/opengnm
Docs: https://ps4-opengnm.github.io/opengnm/
Inspected revision: 4b295ca54c82c83acf308d1c646a2dfa9ae57350
License: MIT; retain copyright and license notices when copying code.

## What it provides

OpenGNM is a clean rewrite of the PS4 GNM API surface for OpenOrbis. Its README describes 207 sceGnm functions, sceGpa surface-computation helpers, command-buffer packet construction, GCN fetch-shader assembly, and renderer setup helpers.

It has two backends:
- orbis: PS4 target; forwards GPU submission to firmware exports in libSceGnmDriver.
- generic: host testing; software PM4 emission/capture and tests without PS4 hardware.

The generic backend is useful for CI, but it does not prove actual PS4 GPU output.

## Upstream hardware validation reported in PS4_PACKAGING.md

The inspected upstream packaging runbook documents more than a compile-only result:
- A link-smoke ELF checks that the OpenGNM archive resolves with OpenOrbis kernel, GNM-driver, and VideoOut libraries.
- A hardware-smoke ELF submits a small draw command buffer, calls submit-done, and waits for an EOP label write.
- The runbook reports a visible triangle sample and a textured cube at 60 FPS on its test PS4, plus additional composition/presentation samples at lower frame rates.
- It also documents package creation, validation, staging, and failure-status diagnostics.

These are upstream-reported results from the dates recorded in that runbook. They have not been reproduced by HAVIK, do not establish compatibility with every firmware, and do not demonstrate an overlay inside GTA V. Use the standalone smoke tests to validate the graphics stack before game integration.

## Shader compiler companion

See [opengnm-psbc](../opengnm-psbc/ANALYSIS.md). It converts SPIR-V into GNM shader binaries. For a base PS4 renderer, explicitly select the documented GFX7 target; PS4 Pro uses the separate GFX8/NEO target. The compiler does not replace the renderer backend.

## Critical compatibility boundary

OpenGNM exposes the GNM C-style API and helper layer. It does not automatically provide Sony GNMX C++ classes such as sce::Gnmx::LightweightGfxContext, Gnmx::VsShader, or Gnmx::PsShader. XeMoFX and liborbisrender use GNMX-style classes. Adding OpenGNM include paths will not make those source files compile. A port must replace those calls with OpenGNM GNM APIs or another compatible backend.

## Build references

Host tests:

    cmake -B build -DCMAKE_BUILD_TYPE=Debug -DOPENGNM_PLATFORM=generic
    cmake --build build
    cd build && ctest --output-on-failure

OpenOrbis library:

    export OO_PS4_TOOLCHAIN=/path/to/OpenOrbis-PS4-Toolchain
    cp config.orbis.mak config.mak
    make
    make install DESTDIR=$OO_PS4_TOOLCHAIN

Upstream says PS4 consumers link with:

    -lopengnm -lkernel -lSceGnmDriver -lSceVideoOut

HAVIK must verify the matching headers, archive, and firmware libraries exist in its exact toolchain before changing linker flags.

## Most useful upstream paths

- include/gnm.h and include/gnm/: public API headers.
- include/gnm/drawcommandbuffer.h: command-buffer/draw helpers.
- include/gnm/commandbuffer.h: command-buffer management.
- include/gnm/rendertarget.h and include/gnm/texture.h: render targets and textures.
- include/gnm/shader.h and include/gnm/shaderbinary.h: shader structures and metadata.
- include/gnm_helpers.h: memory, VideoOut, target, and diagnostic helpers.
- config.orbis.mak: OpenOrbis build configuration.
- docs/guides/rendering-pipeline.md: full frame lifecycle.
- docs/guides/shaders.md: shader stages, metadata, and register setup.
- docs/backends.md: Orbis versus generic behavior.
- PS4_PACKAGING.md: smoke-build and packaging notes.

## Rendering lifecycle

1. Open VideoOut and determine display dimensions/format.
2. Allocate aligned GPU-visible memory.
3. Create a color render target.
4. Allocate and initialize a draw command buffer.
5. Set render target, viewport, scissor, shaders, and pipeline state.
6. Upload/bind vertex and index data and issue draw commands.
7. Submit the command buffer to GNM.
8. Synchronize GPU completion and present/flip the display buffer.

Do not copy constants blindly. Dimensions, alignment, format, tiling, memory protection, and synchronization must match the target.

## HAVIK value

High. This is the strongest documented GNM candidate for an OpenOrbis renderer. Start with a link-smoke test, then a standalone triangle/presentation test, before attempting ImGui. A successful static-library build does not prove console rendering.

Sources: https://github.com/PS4-OpenGNM/opengnm ; https://github.com/PS4-OpenGNM/opengnm/blob/main/config.orbis.mak ; https://github.com/PS4-OpenGNM/opengnm/blob/main/docs/guides/rendering-pipeline.md ; https://github.com/PS4-OpenGNM/opengnm/blob/main/docs/guides/shaders.md ; https://github.com/PS4-OpenGNM/opengnm/blob/main/PS4_PACKAGING.md
