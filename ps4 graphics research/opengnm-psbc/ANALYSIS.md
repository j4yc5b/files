# opengnm-psbc shader compiler analysis

Upstream: https://github.com/PS4-OpenGNM/opengnm-psbc
Inspected revision: 28697f007862427ebec54388ec972ce6e3545912
License: upstream README states MIT; retain its license and third-party notices.

## What it does

`opengnm-psbc` converts SPIR-V shader modules into PlayStation GNM shader binary containers consumed by GNM shader-binding functions. It is built on Mesa NIR and ACO compiler infrastructure and uses OpenGNM shader-format definitions.

The README documents:
- PS4 base target (GFX7) using `-4`.
- PS4 Pro target (GFX8/NEO) using `-n`.
- PS5 target (GFX10.3) as the default.
- Vertex, fragment/pixel, compute, geometry, tessellation-control, tessellation-evaluation, export, and local shader stages.
- A host-side shader-binary verification script.
- An OpenOrbis cross-compiled static library, `libpsbc.orbis.a`.

## Why it matters to HAVIK

The ImGui renderer cannot draw until it has valid PS4-compatible vertex and fragment shader binaries. This project provides a documented route from GLSL/HLSL (via SPIR-V) to the GNM binary format, rather than relying on shader binaries produced for a different platform.

It is a companion to OpenGNM, not a replacement for the renderer:
- OpenGNM supplies GNM API/command-buffer and shader-format support.
- psbc compiles shader programs into the binary format.
- HAVIK still needs to allocate/bind resources, set pipeline state, submit draw commands, and present frames.

## Useful commands

Host compiler build and binary-format verification:

```sh
make
python3 tests/verify_sb.py
```

PS4 base shader compilation example:

```sh
opengnm-psbc -s vertex -f input.spv -o output.sb -4
opengnm-psbc -s fragment -f input.spv -o output.sb -4
```

PS4 Pro uses the documented `-n` target option instead. Do not use the default target for a base PS4 shader without explicitly selecting GFX7.

OpenOrbis library build:

```sh
export OO_PS4_TOOLCHAIN=/path/to/OpenOrbis-PS4-Toolchain
make -f Makefile.orbis
```

## Constraints and validation

- Start with the renderer's vertex and fragment shaders; those are the minimum stages for a basic ImGui draw pipeline.
- Confirm the exact target GPU generation. Base PS4 and PS4 Pro use different targets.
- Preserve the compiler version and command line in CI so generated shader binaries are reproducible.
- Validate the generated binary structure with the upstream test, then validate actual shader binding and drawing on the target console.
- Upstream reports a real-PS4 VS+PS rendering test at 60 FPS on firmware 9.00. This is an upstream result, not a HAVIK test and not proof of compatibility with every firmware or game context.
- The shader compiler does not supply ImGui vertex/index buffers, texture upload, scissor/blend state, GPU synchronization, or game presentation integration.

## HAVIK priority

High. Add psbc to the renderer toolchain plan after the GNM library link-smoke test. Generate and validate a minimal vertex/fragment shader pair before attempting a complete ImGui backend.

Sources:
- https://github.com/PS4-OpenGNM/opengnm-psbc
- https://github.com/PS4-OpenGNM/opengnm-psbc/blob/main/README.md
- https://github.com/PS4-OpenGNM/opengnm/blob/main/PS4_PACKAGING.md
