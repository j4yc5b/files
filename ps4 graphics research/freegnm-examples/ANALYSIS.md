# freegnm-examples analysis

Upstream: https://github.com/PS4-OpenGNM/freegnm-examples
Inspected revision: ffd055563e5b849ebef1b276ba29e730199670f8
License: project MIT; third-party assets/libraries retain their own licenses.

## Why it matters

Small PS4 graphics programs isolate individual rendering stages. They are more useful as validation examples than as a complete overlay framework. Makefiles show OpenOrbis compilation, shader conversion, linking, and packaging. Several samples support USE_OPENGNM=1.

## Most useful examples

- videoout-linear: VideoOut buffer registration, CPU writes to linear buffers, and flip events. Best first presentation diagnostic.
- triangle: GNM draw, render target, shaders, command submission. Best first GPU diagnostic.
- eden-renderer-draw: shader/resource and draw-command experiments.
- eden-renderer-present: GPU-side decode/presentation and ordering reference.
- eden-composite-blit: texture upload, fullscreen shader pass, render target presentation.
- shader-test: shader compilation and validation.
- cube: textured geometry and a more complete resource example.

## Build requirements shown upstream

Clang, GNU Make, LLD, OpenOrbis PS4 Toolchain, glslc from shaderc, opengnm-psbc (or compatible psbc), plus OpenGNM headers/library when USE_OPENGNM=1.

The triangle Makefile uses x86_64-ps4-elf, the OpenOrbis sysroot, link.x, startup objects, and firmware libraries including -lkernel -lSceGnmDriver -lSceVideoOut. It also packages an installable application. HAVIK's PRX build is a different output path; these package rules do not automatically produce a PRX.

## Suggested test order

1. videoout-linear: isolate buffer registration and flip.
2. triangle: verify render target, shader binaries, command submission, and presentation.
3. shader-test: validate compiler/output.
4. Study renderer-draw and renderer-present.
5. Implement the ImGui GPU backend only after the lower layers are understood.

## Caveats

- Upstream warns that some examples may not work on PS4 Pro/NEO.
- Some samples are experiments for particular presentation bridges, not generic overlay code.
- Upstream hardware claims are not independent verification of HAVIK's game, firmware, or console.
- Preserve MIT and third-party notices if copying sample code/assets.

Most useful paths: videoout-linear/src/main.c; triangle/src/main.c; triangle/Makefile; eden-renderer-draw/src/main.cpp; eden-renderer-present/src/main.c; eden-composite-blit/src/main.c; shader-test/; README.md; LICENSE.

Sources: https://github.com/PS4-OpenGNM/freegnm-examples ; https://github.com/PS4-OpenGNM/freegnm-examples/blob/main/README.md ; https://github.com/PS4-OpenGNM/freegnm-examples/blob/main/triangle/src/main.c ; https://github.com/PS4-OpenGNM/freegnm-examples/blob/main/triangle/Makefile
