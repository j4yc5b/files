# HAVIK renderer implementation notes — 2026-12-31

This document records findings checked against the HAVIK repository, the library references, and the pinned OpenGNM documentation. It is an engineering plan, not a claim that an in-game renderer is already working.

## Current verified state

- The PRX build workflow has a successful run at commit `bd628f2407220d868c67d25f4c5fb4ea16e3635f`.
- That build success verifies compilation and packaging only. It does not verify on-screen rendering.
- The source baseline on branch `ci-fix-stage1-link` contains the stage-1 ImGui UI, draw-data adapter, and OpenGNM link probe.
- The current `main` tree was inspected on 2026-12-31 and contains only `.github/workflows/shader-prototype.yml`. The source baseline is therefore not present on main at this point. Do not silently force-push or overwrite either branch; restore or transplant the source files in a reviewed change.
- The UI source is currently a scaffold. It builds a Dear ImGui frame and panels, but does not have a connected game presentation backend.
- The user's console target is PS4 Pro, so shader binaries must target GFX8/NEO.

## Confirmed OpenGNM rendering API path

The pinned OpenGNM documentation describes the following pipeline:

1. Initialize GPU default state.
2. Set render target, viewport, and scissor.
3. Bind vertex and pixel shader stage registers.
4. Configure primitive and resource bindings.
5. Emit draw commands.
6. Submit command buffers through the GNM driver.
7. Synchronize GPU work and present through the appropriate VideoOut/game presentation path.

Relevant API families include:
- `sceGnmDrawCmdInitDefaultHardwareState`
- `sceGnmDrawCmdSetRenderTarget`
- `sceGnmDrawCmdSetScreenScissor`
- `sceGnmDrawCmdSetViewport`
- `sceGnmDrawCmdSetVsShader`
- `sceGnmDrawCmdSetPsShader`
- `sceGnmDrawCmdSetPrimitiveType`
- `sceGnmDrawCmdDrawIndexAuto`
- GNM command submission and completion APIs

The generic OpenGNM backend is useful for host tests but does not prove PS4 GPU output. The Orbis backend forwards to firmware libraries. Keep these test claims separate.

## Required ImGui backend responsibilities

A proper renderer backend must, at minimum:

- Convert ImGui vertex/index data into GPU-visible buffers with correct alignment and lifetime.
- Load and validate the GNM vertex and pixel shader binaries.
- Create and bind the font-atlas texture and sampler.
- Set a correct orthographic projection and viewport.
- Apply per-command clip rectangles through scissor state.
- Configure alpha blending and the render-target format correctly.
- Preserve/restore or correctly compose with the game's graphics state.
- Avoid reusing GPU buffers before completion is signalled.
- Handle multiple draw lists and command offsets, not just the first list.
- Have explicit initialization, frame, failure, and shutdown states.

Do not infer the correct framebuffer, buffer registration, flip timing, or synchronization from a successful link test. Those require isolated validation and target-hardware testing.

## Shader workflow failure found on 2026-12-31

The latest failed run at that point was:
https://github.com/j4yc5b/HAVIK/actions/runs/52949106485

The format-table and shader-statistics generation steps passed. The compiler then failed because `src/compiler/glsl_types.h` includes the generated `builtin_types.h`, which the workflow had not created.

The pinned compiler contains `src/compiler/builtin_types_h.py`; its CLI accepts the output path and imports `builtin_types.py` from the same directory. The workflow was updated in commit `813744ec5899f570ec9a0e256440ee81a7f1905d` to run:

```sh
python3 src/compiler/builtin_types_h.py src/compiler/builtin_types.h
test -s src/compiler/builtin_types.h
```

This is a targeted generator fix. It is not yet validated by a completed subsequent Actions run.

## Safe implementation order

1. Restore or transplant the actual PRX source baseline into the active development line without deleting the shader workflow.
2. Finish the pinned host shader-compiler build and validate the GFX8/NEO vertex and fragment binaries.
3. Build an isolated, minimal GNM presentation test from the upstream triangle/videoout examples.
4. Validate that test on the PS4 Pro before adding the Dear ImGui backend.
5. Implement the ImGui renderer as a separate module with host-side tests for draw-list traversal, clipping, offsets, and buffer sizing.
6. Integrate controller navigation into the per-frame coordinator only after the renderer has a stable frame lifecycle.
7. Integrate with GTA V's presentation lifecycle last, preserving original game state and providing a fallback when initialization fails.

## UI design constraints to preserve

- HAVIK branding, not reference-project branding.
- Compact landscape menu with left navigation rail, centered/top header, and two content columns.
- Dark translucent panels, restrained purple accent, compact typography, subtle borders.
- Controller-first navigation and modular category panels.
- No fake toggles: display only controls backed by verified implementations.
- Keep renderer, UI, controller, and feature modules separate.

## Sources

- OpenGNM shader binding guide: https://ps4-opengnm.github.io/opengnm/guides/shaders/
- OpenGNM rendering pipeline: https://ps4-opengnm.github.io/opengnm/guides/rendering-pipeline/
- OpenGNM backend comparison: https://ps4-opengnm.github.io/opengnm/backends/
- OpenGNM draw command buffer reference: https://ps4-opengnm.github.io/opengnm/reference/drawcommandbuffer/
- OpenGNM driver submission reference: https://ps4-opengnm.github.io/opengnm/reference/driver/
- opengnm-psbc: https://github.com/PS4-OpenGNM/opengnm-psbc
- Existing HAVIK integration plan: ../HAVIK-INTEGRATION-PLAN.md

Research date: 2026-12-31. Upstream documentation and hardware claims should be rechecked against the exact pinned revisions before implementation.


## Follow-up shader compiler failure — 2026-12-31

The next Actions run, `52950023876`, passed the format-table, shader-statistics, and GLSL builtin-type generation steps. Compilation then stopped at:

```text
src/vulkan/util/vk_util.h:35:10: fatal error: vk_struct_type_cast.h: No such file or directory
```

The pinned Mesa-derived compiler revision contains `src/vulkan/util/vk_struct_type_cast_gen.py`. Its `src/vulkan/util/meson.build` declares a custom target that runs this generator against `vk_api_xml`, writes `vk_struct_type_cast.h`, and passes the beta setting. The pinned tree contains both `src/vulkan/registry/vk.xml` and the generator script. The workflow was updated in commit `af75ebf57de124f6b4882f721e543332e3f794b0` to run the equivalent explicit command:

```sh
python3 src/vulkan/util/vk_struct_type_cast_gen.py \\
  --xml src/vulkan/registry/vk.xml \\
  --out src/vulkan/util/vk_struct_type_cast.h \\
  --beta false
test -s src/vulkan/util/vk_struct_type_cast.h
```

This follows the pinned Mesa build definition; the new Actions run must still confirm that the generator and subsequent compiler build succeed. Continue fixing only the next observed failure, and avoid adding generated files to the repository unless the compiler build requires tracked sources.


## Follow-up AMD packet-header failure — 2026-12-31

The next run (`52950273615`) passed all five explicit generated-header checks, including `vk_struct_type_cast.h`. The compiler advanced further and then stopped because `src/amd/common/sid.h` includes the generated `amd_cp_packets_gfx11.h` and `amd_cp_packets_gfx12.h` headers.

The pinned revision's `src/amd/common/meson.build` defines these as custom targets. It invokes `src/amd/packets/parse_cp_pm4_table_data_json.py` with both GFX11 and GFX12 packet JSON/opcode inputs, then the target architecture and `packets_h` mode. The workflow now mirrors that generator contract for both outputs:

```sh
python3 src/amd/packets/parse_cp_pm4_table_data_json.py \\
  src/amd/packets/cp_pm4_table_data_gfx11.json \\
  src/amd/packets/pm4_it_opcodes_gfx11.h \\
  src/amd/packets/cp_pm4_table_data_gfx12.json \\
  src/amd/packets/pm4_it_opcodes_gfx12.h \\
  gfx11 packets_h > src/amd/common/amd_cp_packets_gfx11.h

python3 src/amd/packets/parse_cp_pm4_table_data_json.py \\
  src/amd/packets/cp_pm4_table_data_gfx11.json \\
  src/amd/packets/pm4_it_opcodes_gfx11.h \\
  src/amd/packets/cp_pm4_table_data_gfx12.json \\
  src/amd/packets/pm4_it_opcodes_gfx12.h \\
  gfx12 packets_h > src/amd/common/amd_cp_packets_gfx12.h
```

The workflow addition is commit `336da87e74cdd0c0e8b32387f8577a436dad2888`. These commands mirror the pinned Mesa build definition; the next Actions run must still validate them and reveal whether further generated build inputs are missing.


## POSIX feature-test macro failure — 2026-12-31

Run `52950575505` compiled past the AMD packet-header stage and failed in `src/util/u_thread.h` because `pthread_barrier_t` was not exposed while the compiler flags defined `_XOPEN_SOURCE=500`. On glibc, the XSI/POSIX barrier declaration is exposed with the newer XSI feature level. The workflow now sets `-D_XOPEN_SOURCE=700` in the host compiler's shared flags. This is a host-build feature-test setting; it does not alter PS4 runtime code. Change commit: `ef6dc88312b00a2ad6d84f13711fe625b9d51cd3`. Await the next Actions run to validate the fix.


## POSIX string declaration failure — 2026-12-31

Run `52951203390` confirmed that changing `_XOPEN_SOURCE=500` to `700` resolved the earlier `pthread_barrier_t` error: the host compiler proceeded through many NIR translation units. It then stopped in `src/compiler/spirv/spirv_to_nir.c:265`:

```text
error: implicit declaration of function ‘strcasecmp’
```

The pinned source uses `strcasecmp()` but includes `<stdio.h>`, not the POSIX declaration header `<strings.h>`. The workflow's next targeted build-only patch inserts `#include <strings.h>` immediately after `#include <stdio.h>` in the checked-out pinned source, guarded by an exact-anchor assertion. This avoids globally forcing an unrelated header into every translation unit and does not modify the upstream repository or PS4 runtime code.

Fix commit: `d312567816691182d5e89c4f0a9e883f0fc93f44` on branch `shader-build-fixes`. The resulting Actions run must validate this patch; further failures should be addressed only from their actual compiler diagnostics.


## Follow-up: workflow patch escaping correction (2026-12-31)

The next run, #8 (`52951850656`), stopped in the workflow's patch step before building the compiler. The Python script had encoded the newline in its include anchor as a literal backslash-n, so the exact-match assertion failed. The generated Mesa headers and other dependency-generation steps still passed.

Corrected the workflow in HAVIK branch `shader-build-fixes` with commit `23f54d97250337e053593da7f17d4352725718d5`. The patch now splits the source into lines, finds exactly one `#include <stdio.h>` line, and inserts `#include <strings.h>` immediately after it. It retains the exact-match assertion and avoids brittle newline escaping.

Validation is pending in the newly triggered GitHub Actions run. No claim is made that the compiler or shader outputs now build successfully.


## Follow-up: shared POSIX string declarations (2026-12-31)

Run #9 (`52952107353`) passed the targeted include-insertion step and progressed into the host compiler build. It then failed in a second source file, `src/amd/common/ac_spm_config.c:82`, because `strcasecmp()` was also undeclared there. This confirms the missing declaration is not isolated to `spirv_to_nir.c`.

Updated HAVIK branch `shader-build-fixes` in commit `50f1bced9cfed74f385ef06eb39f5ba06a77c922`: the workflow now adds `-include strings.h` to the host C compiler flags, making the POSIX declaration available across all C translation units. Removed the one-file source patch step because the shared compiler flag supersedes it. This affects only the Linux-hosted shader compiler build, not the PS4 runtime binary. Validation is pending.


## Follow-up: global POSIX string declarations (2026-12-31)

The next compiler run passed the targeted source patch but failed in another translation unit, `src/amd/common/ac_spm_config.c`, which also calls `strcasecmp` without including `strings.h`. The earlier CFLAGS-level forced include was not present in the emitted compiler command, so it did not protect all translation units.

The workflow now adds `-include strings.h` to `SHARED_FLAGS`, which are included directly in the compiler command line for the pinned host compiler. This makes the POSIX declarations available consistently across C translation units (and harmlessly to the C++ units). The targeted source patch remains as a local source-level safeguard.

HAVIK workflow branch: `shader-build-fixes`
Fix commit: `133054cf6616127a232657bb5dee171992c6de51`
Validation still required: confirm the next Actions run gets past the host compiler build, then inspect shader conversion and GNM header verification. A successful host compiler build alone does not establish PS4 runtime rendering.


## Follow-up: RADV compiler-info pointer mismatch (2026-12-31)

The host compiler progressed beyond the POSIX declaration fixes and then failed in `src/amd/vulkan/radv_shader.c`. The pinned source declares `radv_device::compiler_info` as `const struct radv_compiler_info *`, but 14 uses in that translation unit took its address again (`&device->compiler_info`), producing a pointer-to-pointer where APIs expect a pointer. This also affected three local pointer initializations and several compiler helper calls.

The HAVIK shader workflow now applies an exact-count guarded build-time patch replacing all 14 occurrences with `device->compiler_info`. It only changes the temporary pinned compiler checkout in CI; it does not alter the upstream repository or HAVIK runtime code.

Fix commit: `e6d4706645eb43cd4836953dbca2fd63a34c8560` on `shader-build-fixes`.
Validation remains pending: the next Actions run must compile the host compiler, convert both shaders for PS4 Pro GFX8/NEO, and pass header verification before artifacts are considered valid.


## Follow-up: GNU asprintf declaration in host compiler build (2026-12-31)

Run #13 confirmed the RADV pointer correction worked: the compiler passed the previous `radv_shader.c` failure and compiled further. It then stopped in `src/util/anon_file.c:122` because `asprintf` was implicitly declared. The host build defined `_XOPEN_SOURCE=700`, which did not expose this GNU extension declaration in the runner's libc headers.

The workflow now adds `-D_GNU_SOURCE=1` to the shared host compiler flags while retaining the existing feature macro. This is a host-build compatibility setting only. Run #14 must verify whether compilation proceeds and expose any subsequent independent issue.
Fix commit: `d8955461e2644f98caa6a5f8beeedbac46304fa5` on `shader-build-fixes`.


## Follow-up: Linux sysconf feature detection in host compiler (2026-12-31)

Run #14 passed the generated-header steps and the guarded RADV pointer patch, then failed while compiling Mesa utility code:

```text
src/util/os_misc.c:410: error: #error unexpected platform in os_misc.c
src/util/os_misc.c:510: error: #error unexpected platform in os_sysinfo.c
```

The pinned utility sources use the `HAVE_SYSCONF` feature macro to select the POSIX `sysconf(_SC_PHYS_PAGES)` and `sysconf(_SC_PAGESIZE)` paths. The Ubuntu Actions runner provides these POSIX interfaces, but this hand-written host `config.mak` had not defined the feature macro, leaving the source to its unsupported-platform fallback. The workflow now adds `-DHAVE_SYSCONF=1` to the shared host compiler flags. This is appropriate for the Ubuntu host build only; it does not define a PS4 target capability or modify the runtime PRX.

Run #15 must verify that the compiler passes these utility files, then check the shader conversion, GFX8/NEO header validation, and artifact upload.
Fix commit: `637f163f196cd9cb900c395ce8c91e7273b752de` on `shader-build-fixes`.


## Follow-up: generated translation units and BLAKE3 host link (2026-12-31)

Run #15 passed all generated-header setup and compiled the static library, but the final host executable link failed. The key unresolved symbols were `nir_op_infos`, `nir_intrinsic_infos`, and BLAKE3 SIMD entry points (`*_sse2`, `*_avx2`, and `*_avx512`). This is a link-input problem rather than another compiler diagnostic.

Inspection of the pinned `src/compiler/nir/meson.build` confirms that NIR opcode and intrinsic metadata are generated C translation units and included in the NIR library. The hand-maintained Makefile calculates wildcard source lists before its generated sources exist, so those generated C files are absent from the object lists even though the generation rules run. The workflow now adds the generated NIR sources (`nir_opcodes.c`, `nir_intrinsics.c`, `nir_constant_expressions.c`, `nir_opt_algebraic.c`), SPIR-V sources (`spirv_info.c`, `vtn_gather_types.c`), and ACO source (`aco_opcodes.cpp`) explicitly to their corresponding source lists.

The pinned Mesa BLAKE3 Meson definition also shows that x86_64 builds normally include four Unix assembly sources. The custom Makefile included only the dispatch and portable C files, while the dispatch code still referenced SIMD routines. For this host-only compiler build, the workflow now defines `BLAKE3_NO_SSE2`, `BLAKE3_NO_SSE41`, `BLAKE3_NO_AVX2`, and `BLAKE3_NO_AVX512` in CFLAGS so dispatch uses the portable implementation instead of unresolved assembly symbols. This trades host compiler speed for a simpler, correctly linked portable build; it does not change PS4 runtime code or shader target selection.

Fix commit: `15a8ed1e4d4f31f66bb359913bc1842cf35ef4e7` on `shader-build-fixes`.
The next Actions run must validate the Makefile patch, host link, GFX8/NEO shader conversions, binary header checks, and artifact upload.


## Follow-up: generated GLSL builtin definitions and sRGB tables (2026-12-31)

Run #16 (`52955977970`) passed the generated-source inclusion step and compiled the static library, but the final link still failed. The remaining unresolved symbols identify two more generated translation units that were not included in the hand-maintained Makefile source lists:

- `glsl_type_builtin_*` definitions are emitted by `src/compiler/builtin_types_c.py` into `src/compiler/builtin_types.c`. The earlier workflow generated only the matching header, so declarations existed without their definitions.
- `util_format_*srgb*` tables are emitted by `src/util/format_srgb.py` into `src/util/format_srgb.c`. The workflow generated `u_format_table.c`, but that generator does not emit the separate sRGB conversion tables.

The workflow now runs both generators and adds their outputs explicitly to the Makefile's `COMPILER_COMMON_SRCS` and `UTIL_SRCS` lists. This follows the pinned source tree's generator scripts and keeps the generated files in the temporary CI checkout.

HAVIK workflow commit: `b71408952e11d8a25e5d8ed4a7b40d0f5d0f7105` on `shader-build-fixes`.

Run #17 must confirm the host compiler links, then validate both GFX8/NEO shader conversions, header checks, and artifact upload. No PS4 runtime rendering claim follows from a successful host build.


## Follow-up: AMD GFX10/GFX11 format-table link failure (2026-12-31)

Run #17 (`52956584973`) compiled the newly added GLSL builtin and sRGB translation units, but the final executable link failed on `gfx10_format_table` and `gfx11_format_table`. The symbols are emitted together by the pinned Mesa generator `src/amd/common/gfx10_format_table.py`; the matching Meson custom target supplies the format YAML and GFX10/GFX11 resource-register JSON files.

The workflow now mirrors that target:
```sh
python3 src/amd/common/gfx10_format_table.py \
  src/util/format/u_format.yaml \
  src/amd/registers/gfx10-rsrc.json \
  src/amd/registers/gfx11-rsrc.json \
  > src/amd/common/gfx10_format_table.c
```
It adds the generated C translation unit to `AMD_COMMON_SRCS`. This generator produces both required tables in one source file, so no separate GFX11 generator is needed.

HAVIK workflow commit: `0a55a737c3e3412c272489dde2d6154398e28117` on `shader-build-fixes`.

The next run must confirm the host compiler link and then complete shader conversion, GFX8/NEO header validation, and artifact upload.


## Run #17 — AMD generated format-table object omission

Run #17 (HAVIK commit b714089) passed dependency setup, Mesa generation, the generated-source patch step, and the compile of the previously missing GLSL builtin and sRGB sources. The final link still failed with undefined references to `gfx10_format_table` and `gfx11_format_table` from `ac_descriptors.o`.

The generated file `src/amd/common/gfx10_format_table.c` contains both tables. The build log's archive object list did not contain `gfx10_format_table.o`, so the failure is source/object-list inclusion, not a missing generator or missing table definitions. The workflow patch was hardened to append `src/amd/common/gfx10_format_table.o` directly to `AMD_COMMON_OBJS` after that object list is computed. This avoids relying on a late source-list append and wildcard expansion order.

The follow-up workflow change is on `shader-build-fixes` in HAVIK commit `4a7544d6899cb833a3e11d3d6dcdc02b803a1abd`. Verify the next run's archive command includes `src/amd/common/gfx10_format_table.o` and that the compile command creates it before treating this fix as validated.


### Run #19 — patch anchor mismatch and correction

Run #19 did not reach compilation. The workflow's generated-source patch failed because the pinned Makefile's AMD object assignment did not match the exact string expected by the patch (the anchor included a newline representation that did not match the fetched file). The generator itself succeeded. The workflow was corrected to append the generated object assignment at the end of the Makefile patch instead of relying on a fragile internal anchor:

```make
AMD_COMMON_OBJS += src/amd/common/gfx10_format_table.o
```

This append occurs after the Makefile's object-list definitions, so the variable is included when `LIBPSBC_OBJS` is expanded. Follow-up commit: `1385fbb571fd295f86e78638afe76e78e004144f`. Verify the next archive command includes `gfx10_format_table.o`.

## Run #20 — Makefile newline escaping regression

Run #20 (HAVIK commit `1385fbb571fd295f86e78638afe76e78e004144f`) passed dependency setup, generated Mesa inputs, the generated-source patch, and the guarded RADV patch. The host compiler did not start: GNU Make stopped at line 334 with:

```text
Makefile:334: *** missing separator. Stop.
```

The appended AMD object rule had been written with escaped backslash-n sequences in the Python string, so the temporary Makefile received literal `\n` text instead of actual line breaks. The workflow patch now uses real newline escapes in the Python source string, preserving the intended Makefile assignment:

```make
# Include the generated dual-GFX10/GFX11 format table in the AMD archive.
AMD_COMMON_OBJS += src/amd/common/gfx10_format_table.o
```

HAVIK correction commit: `aff89de6a1c6a649ca25df28579c66f15c72b7fa` on `shader-build-fixes`.

The next run must confirm the Makefile parses, that `gfx10_format_table.o` is actually compiled and included in the archive, and whether the host compiler links. Shader conversion, GFX8/NEO validation, and artifact upload remain unverified.

## Run #21 — Host compiler succeeds; shader source files were absent

Run #21 (HAVIK commit `aff89de6a1c6a649ca25df28579c66f15c72b7fa`) successfully built the pinned `opengnm-psbc` host compiler. The next step failed immediately because this branch contained only the workflow and no `shaders/imgui.vert` or `shaders/imgui.frag` files:

```text
glslangValidator: Error: unable to open input file
```

Added initial standalone Dear ImGui-style GLSL sources on `shader-build-fixes`:
- `shaders/imgui.vert`: position/UV/color vertex inputs, projection uniform block at binding 0, UV/color outputs.
- `shaders/imgui.frag`: sampled font texture multiplied by vertex color.

Commits:
- Vertex shader: `a7b5abf78d8699a2d7a925b83d50ab8628d6ddfe`
- Fragment shader: `00b2f0c94841982f90ac72c6266c169718a67a99`

Runs #22 and #23 were queued from those two pushes. They must confirm both GLSL files compile and convert to PS4 Pro GFX8/NEO shader binaries. These are initial shader interfaces; they still need to be matched against the eventual HAVIK renderer's actual vertex attribute, descriptor, and push-constant bindings before runtime use.

## Run #22 and Run #23 — PS4 Pro shader prototypes successfully built (2026-12-31)

Run #22 (52958552624, commit a7b5abf78d8699a2d7a925b83d50ab8628d6ddfe) failed at the shader compilation step because its checkout contained the vertex shader but not yet the fragment shader. This was a timing/order issue from two separate commits triggering two workflows; it was not a host compiler regression.

Run #23 (52958557571, commit 00b2f0c94841982f90ac72c6266c169718a67a99) checked out the commit containing both shader sources and passed every workflow step:
- Pinned opengnm-psbc host compiler built successfully.
- Both GLSL sources compiled to SPIR-V.
- Both SPIR-V modules converted to GNM shader binaries.
- Header verification confirmed GNM shader magic, vertex stage value 1, fragment stage value 2, and target mode 2 (GFX8/NEO).
- Artifact upload completed successfully with exactly two files: imgui.vert.sb (240 bytes) and imgui.frag.sb (356 bytes).

Artifact: https://github.com/j4yc5b/HAVIK/actions/runs/52958557571/artifacts/18326682710

The compiler emitted a warning that the pinned SPIR-V-to-NIR path reports SpvCapabilityShader as unsupported. Despite that warning, conversion returned success and the resulting GNM headers passed the workflow checks. Investigate this against the pinned compiler and actual shader behavior; it is not proof that the shaders execute correctly on hardware.

Scope limitation: this validates the host compiler, conversion pipeline, binary headers, and artifact upload only. It does not validate that shader interfaces match a live HAVIK renderer, that the GPU accepts or executes them, or that any menu appears in GTA V. Before runtime integration, match vertex formats, constant-buffer and texture descriptor bindings, texture/sampler setup, and render-target expectations to the actual backend.

## Renderer foundation branch — 2026-12-31

A separate development branch, `renderer-foundation`, was created from the known PRX source baseline `ci-fix-stage1-link`. This preserves the user's intentionally minimal `main` branch and keeps the experimental shader-only branch separate.

The renderer foundation branch now contains:
- The existing PRX source, UI, draw-data adapter, build workflow, OpenGNM API link probe, and host UI smoke test from the baseline.
- The PS4 Pro GFX8/NEO ImGui vertex and fragment shader sources.
- `source/havik_renderer_contract.h/.cpp`, which explicitly describes the ImDrawVert vertex layout expected by the shaders and builds the column-major orthographic projection matrix.
- `tests/renderer_contract_smoke.cpp`, which checks vertex offsets/stride, attribute formats, projection corner mapping, and invalid input handling.
- The PRX Makefile and host test workflow now compile and test the renderer contract module.

### SPIR-V Shader capability warning investigation

At pinned PSBC revision `28697f007862427ebec54388ec972ce6e3545912`, Mesa's `spirv_to_nir.c` distinguishes between capabilities implemented by the translator and capabilities advertised by the device. `SpvCapabilityShader` passes the implemented-capability check, but PSBC's standalone `radv_compiler_info` is zero-initialized and the wrapper did not populate `compiler_info.spirv_caps`. RADV passes that zeroed list to SPIR-V-to-NIR, which emits the warning and still marks the capability enabled. This explains why compilation succeeded despite the warning.

The renderer branch's shader workflow applies a narrow build-time patch to set only `compiler_info.spirv_caps.Shader = true`. It does not advertise optional capabilities. The workflow also validates SPIR-V modules and checks that the vertex locations, projection constant buffer at binding 0, and fragment set-0/binding-0 sampler match the renderer contract. The next Actions result must confirm that the patch compiles and the warning disappears; until then, this remains a pending validation.

### Current implementation boundary

The renderer contract is not a live GNM renderer. It validates the CPU-side interface between ImGui draw vertices, the GLSL shader inputs, and the projection constant. The existing GNM smoke source remains a compile/link API probe only. No game framebuffer, VideoOut registration, GPU command submission, or GTA V presentation hook has been added, because those require a separately validated ownership and synchronization path. Do not interpret a passing host test or PRX build as on-console rendering success.

Next hardware step: build and test an isolated standalone GNM triangle/presentation sample on the PS4 Pro before connecting any renderer to GTA V's existing presentation lifecycle.


## Standalone hardware smoke packages — build verified (2026-12-31)

The renderer-foundation branch now has two independently packaged hardware
diagnostics from successful workflow run
[52961995565](https://github.com/j4yc5b/HAVIK/actions/runs/52961995565):

- VideoOut linear smoke package artifact:
  [HAVIK-VideoOut-Linear-Smoke-PKG](https://github.com/j4yc5b/HAVIK/actions/runs/52961995565/artifacts/18328772186)
- OpenGNM submit/EOP smoke package artifact:
  [HAVIK-GNM-Hardware-Smoke-PKG](https://github.com/j4yc5b/HAVIK/actions/runs/52961995565/artifacts/18328366960)

Both package jobs completed successfully. The GNM test compiles and links
against the pinned OpenGNM Orbis backend, allocates GPU-visible memory, submits
a command buffer containing a zero-count draw and EOP label write, and
packages the executable. This is build evidence only; neither package has
been confirmed running on the user's PS4 Pro.

### Triangle test package correction

The first triangle workflow draft manually assembled a package with only the
executable and runtime modules. Inspection of the pinned FreeGNM triangle
Makefile and source showed that this would omit the shader binaries and app
assets loaded from `/app0`. The workflow was corrected to let the upstream
sample Makefile assemble the package and to assert that the three shader
binaries, icon, and app rights module exist before artifact upload.

The shader compile step now enables shell `pipefail` so failures from PSBC
cannot be hidden by a successful `tee`. The updated workflow at commit
`fc783e48bdf94c31956b53f3766cd5caaec42d99` is running as
[shader validation run 52962359153](https://github.com/j4yc5b/HAVIK/actions/runs/52962359153).
Its dependent triangle package job will only run if all shader compile,
conversion, and header checks pass.

### Current boundary

The GNM submit/EOP test is not a triangle renderer. The triangle package is
the first isolated test intended to exercise actual render-target setup,
shader loading, draw submission, synchronization, and presentation. A
successful CI package build still does not prove GPU execution or a visible
triangle on the PS4 Pro. After the triangle test is confirmed on hardware,
implement a dedicated ImGui GNM renderer backend and only then plan integration
with GTA V's existing frame lifecycle.


## GNM shader binding correction (2026-12-31)

A review of the pinned FreeGNM GNM UI renderer showed that its vertex shader
uses a uniform constant buffer at binding 0, supplied through the VS user-data
constant-buffer descriptor. The initial HAVIK ImGui vertex shader used a
Vulkan-style push-constant block instead. That was not the interface used by
the demonstrated GNM path.

The shader was corrected to:

- Keep vertex inputs at locations 0/1/2 (position, UV, packed color).
- Declare the projection matrix as a uniform block at binding 0.
- Keep the fragment sampler at set 0 / binding 0.
- Use the existing CPU orthographic matrix builder; the future renderer will
  upload that matrix through a GNM constant-buffer descriptor at the VS user
  data slot established by the pinned FreeGNM example.

The shader workflow now validates the projection constant-buffer binding
instead of looking for a push constant. This is an interface correction, not
yet a live renderer implementation; the new shader compile run must pass
before the corrected binary is used.


## Standalone Dear ImGui GNM renderer implementation (2026-12-31)

A first standalone GNM renderer implementation has been added at
`j4yc5b/HAVIK/smoke/imgui_gnm_smoke.cpp`. It uses the existing HAVIK
`HavikUI::Render`, `BuildProjection`, and `VisitDrawData` path and the
pinned FreeGNM helper routines for VideoOut/render-target setup and shader
binary loading.

The backend currently:

- Builds and uploads the ImGui RGBA font atlas as a linear GNM texture.
- Splits ImDrawVert position, UV, and packed color into three GPU-visible
  streams. Each list's base is padded so the R32G32 vertex streams remain
  eight-byte aligned even when a draw command uses a nonzero VtxOffset.
- Creates the GNM fetch shader from the compiled vertex shader's input
  semantics and binds the three vertex buffer descriptors.
- Uploads the orthographic matrix through the vertex constant buffer at
  binding 0 / VS user-data slot 6.
- Binds the font texture and sampler at fragment set 0 / binding 0 / PS
  user-data slot 0.
- Applies alpha blending, per-command scissor rectangles, 16-bit indices,
  render-target setup, an EOP completion label, and a VideoOut flip.

This is a standalone diagnostic app only. It does not hook GTA V, replace
GTA V's framebuffer, or submit flips over the game's buffers. It currently
supports the HAVIK font atlas texture and skips arbitrary custom texture IDs
and non-reset user callbacks.

### Build attempt and correction

Shader compilation and the independent triangle package both succeeded in
workflow run
[52963277173](https://github.com/j4yc5b/HAVIK/actions/runs/52963277173).
The new ImGui app compile then exposed two C++ API type mismatches: the
combined GNM acquire flags needed an explicit enum cast, and the submit
address arrays needed `void*` rather than `const uint32_t*`. Both are
corrected in the current branch. The corrected source is being rebuilt in
[run 52963951433](https://github.com/j4yc5b/HAVIK/actions/runs/52963951433).

Do not treat source completion or successful compilation as proof of visible
pixels. The package must build, then be tested on the PS4 Pro. Only after
that hardware test should the standalone backend be adapted to GTA V's
existing frame lifecycle.


## Latest PRX and draw-data validation (2026-12-31)

PRX workflow run
[52964147903](https://github.com/j4yc5b/HAVIK/actions/runs/52964147903)
completed successfully: the PRX build, OpenGNM link test, and UI host smoke
test all passed. The UI test reported 8 draw lists, 2,828 vertices, 5,568
indices, and 15 draw packets. It also passed the malformed-index, invalid
scale, total-count mismatch, invalid clip rectangle, missing backing-buffer,
and visitor-abort rejection cases.

The PRX artifact is
[HAVIK-Stage1-PRX](https://github.com/j4yc5b/HAVIK/actions/runs/52964147903/artifacts/18329147118).
This verifies the PRX build and host-side draw-data validation only. The
standalone ImGui GNM package is still a separate build and hardware test.


The standalone ImGui smoke package compiles the pinned FreeGNM helper sources
for memory allocation, shader loading, and VideoOut/render-target setup. The
FreeGNM MIT license is now included in the HAVIK repository at
`smoke/FREEGNM-LICENSE.txt` and packaged inside the app at
`assets/misc/FREEGNM-LICENSE.txt`.


## Standalone Dear ImGui renderer — CI compile/link/package passed

Workflow run
[52964147901](https://github.com/j4yc5b/HAVIK/actions/runs/52964147901)
completed successfully on `renderer-foundation`.

The `build-imgui-gnm-smoke` job passed all stages:
- FreeGNM support objects compiled.
- Dear ImGui v1.92.9 and HAVIK renderer sources compiled for `x86_64-ps4-elf`.
- The standalone renderer linked against the pinned OpenGNM Orbis backend.
- The app package was assembled and uploaded.

Artifact:
[HAVIK-PS4Pro-ImGui-GNM-Smoke-PKG](https://github.com/j4yc5b/HAVIK/actions/runs/52964147901/artifacts/18330006351)

The same run also passed the standalone triangle package build and uploaded
[HAVIK-PS4Pro-GNM-Triangle-Smoke-PKG](https://github.com/j4yc5b/HAVIK/actions/runs/52964147901/artifacts/18329693183).

This confirms the code compiles, links, and packages; it does not establish
that the app has been installed or rendered successfully on the PS4 Pro.
The follow-up commit `07411161a4b927dda94134dd2349ec74ea6813c3` narrows the
graphics-write wait to color target 0, because the ImGui smoke app does not
bind a depth target. That newer revision is being rebuilt before treating its
package as the current test candidate.


## First standalone ImGui GNM package built (2026-12-31)

Workflow run
[52964147901](https://github.com/j4yc5b/HAVIK/actions/runs/52964147901)
completed successfully for shader compilation, the triangle package, and the
standalone ImGui GNM renderer package. The ImGui app compiled all FreeGNM
support objects, Dear ImGui sources, HAVIK UI/draw-data sources, and the new
GNM backend; linked against OpenGNM; and produced a 6.4 MB PS4 package.

The first package artifact was
[HAVIK-PS4Pro-ImGui-GNM-Smoke-PKG](https://github.com/j4yc5b/HAVIK/actions/runs/52964147901/artifacts/18330006351).
It was a successful build proof but did not yet include the FreeGNM MIT
license file. A license copy was added to the repo and package manifest; the
compliant rebuild is running as
[shader workflow run 52964745823](https://github.com/j4yc5b/HAVIK/actions/runs/52964745823).

The same successful run also produced the standalone GNM triangle package:
[HAVIK-PS4Pro-GNM-Triangle-Smoke-PKG](https://github.com/j4yc5b/HAVIK/actions/runs/52964147901/artifacts/18329693183).

Neither package has been run on the PS4 Pro yet. A successful build confirms
compilation, linking, and packaging—not visible GPU output.


## Current color-target-only ImGui smoke build — CI passed

The newer workflow run
[52964262278](https://github.com/j4yc5b/HAVIK/actions/runs/52964262278)
completed successfully on commit
`07411161a4b927dda94134dd2349ec74ea6813c3`.

All three jobs passed:
- PS4 Pro GFX8/NEO shader compiler, SPIR-V validation, and GNM header checks.
- Standalone GNM triangle package build.
- Standalone Dear ImGui renderer compile, link, package assembly, and artifact upload.

Current ImGui package artifact:
[HAVIK-PS4Pro-ImGui-GNM-Smoke-PKG](https://github.com/j4yc5b/HAVIK/actions/runs/52964262278/artifacts/18329882601)

This revision fixes the graphics-write wait to target only color attachment 0,
because the app has no depth target. The package is ready for a PS4 Pro
hardware test. It has not yet been confirmed visible on the console and does
not render inside GTA V.


The standalone renderer package also contains the Dear ImGui MIT license
from the pinned v1.92.9 source tag. Both the FreeGNM and Dear ImGui licenses
are stored in `HAVIK/smoke/` and copied into the app package under
`assets/misc/`.


## Console-visible diagnostic package built (2026-12-31)

Workflow run
[52964856747](https://github.com/j4yc5b/HAVIK/actions/runs/52964856747)
successfully rebuilt the ImGui GNM app with startup, failure-stage, and
success PS4 notifications. The app package is
[HAVIK-PS4Pro-ImGui-GNM-Smoke-PKG](https://github.com/j4yc5b/HAVIK/actions/runs/52964856747/artifacts/18330136562),
6.4 MB. This package includes the FreeGNM license but predates adding the
Dear ImGui license to the package manifest. The final license-complete build
is running in
[52965081475](https://github.com/j4yc5b/HAVIK/actions/runs/52965081475).

The diagnostic app reports errors through PS4 notifications, so hardware
testing can identify which initialization/render stage failed without needing
a PC-side debug console.


## License-complete ImGui GNM smoke package built (2026-12-31)

Final workflow run
[52965081475](https://github.com/j4yc5b/HAVIK/actions/runs/52965081475)
passed all three jobs: PS4 Pro GFX8 shader compilation/validation, standalone
ImGui GNM package build, and standalone GNM triangle package build. The ImGui
package compiled all support objects and renderer sources, linked successfully,
packaged successfully, and uploaded as artifact
[HAVIK-PS4Pro-ImGui-GNM-Smoke-PKG](https://github.com/j4yc5b/HAVIK/actions/runs/52965081475/artifacts/18328998450)
(6,058,274 bytes). The package manifest now includes both the FreeGNM and Dear
ImGui MIT license files.

This is the current package to use for the first PS4 Pro hardware test. It is
a standalone renderer app, not the GTA V PRX overlay. The PS4 has not yet been
tested with it, so visible output remains unconfirmed.
