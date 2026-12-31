# HAVIK renderer bring-up: VideoOut linear test

Date: 2026-12-31

## Why this test was added

The active `renderer-foundation` branch builds Dear ImGui and validates its
draw packets, but it still has no live GPU renderer or GTA V presentation
integration. A successful PRX build therefore cannot prove that pixels reach
the display.

A separate standalone VideoOut test was added at
`smoke/videoout_linear.c` in HAVIK. It is adapted from the MIT-licensed
`PS4-OpenGNM/freegnm-examples/videoout-linear` sample. It uses two linear
A8B8G8R8 buffers in direct memory, registers them with VideoOut, fills color
bars on the CPU, submits flips, and waits for flip events.

It is intentionally a separate application. Do not link it into the GTA V PRX:
opening a second VideoOut handle and submitting flips is not a safe substitute
for composing into the game's existing framebuffer/presentation lifecycle.

## Build workflow

HAVIK branch: `renderer-foundation`

Workflow: `.github/workflows/presentation-smoke.yml`

Package ID:
`IV0000-HVK00001_00-HAVIKVIDEOTEST00.pkg`

Artifact name:
`HAVIK-VideoOut-Linear-Smoke-PKG`

The first workflow attempt compiled and linked the standalone executable and
created `eboot.bin`, then failed because the OpenOrbis release archive did not
contain the expected `bin/data/modules/libc.prx` path. The workflow was
corrected to locate `libc.prx` within the SDK and require
`libSceFios2.prx` beside it before packaging. The corrected run must still
complete before the package is considered built.

## What a successful hardware run would establish

- The standalone app launches on the console.
- VideoOut opens and accepts registered linear buffers.
- CPU-written frames are displayed.
- Flip submission and flip-event pacing work for this standalone app.

It does not establish GNM draw execution, PS4 Pro GFX8 shader compatibility,
or rendering inside GTA V.

## Next renderer milestones

1. Verify this VideoOut package on the PS4 Pro.
2. Build and verify a separate OpenGNM hardware smoke package that exercises
   GNM command submission and EOP completion.
3. Build a real triangle/render-target test with PS4 Pro GFX8/NEO shaders.
4. Implement the ImGui GNM backend against validated buffer, shader, texture,
   scissor, blending, and synchronization APIs.
5. Integrate into GTA V's actual presentation lifecycle only after the
   standalone tests pass. Preserve the game's framebuffer ownership and never
   issue competing flips from the PRX.

## Sources

- https://github.com/PS4-OpenGNM/freegnm-examples/tree/main/videoout-linear
- https://github.com/PS4-OpenGNM/freegnm-examples/blob/main/videoout-linear/src/main.c
- https://github.com/PS4-OpenGNM/freegnm-examples/blob/main/README.md
- https://ps4-opengnm.github.io/opengnm/guides/rendering-pipeline/
- https://ps4-opengnm.github.io/opengnm/reference/helpers/

Research caveat: the freegnm-examples README says its examples have not all
been tested on PS4 Pro/NEO. Hardware verification on the user's target remains
necessary.
