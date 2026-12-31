# VansOverlay Plugin Base — Technical Analysis

## Source provenance and handling

- Supplied archive: `VansOverlay-Plugin-Base.7z`
- Archive SHA-256: `ddd48102e186631675f0aa4e714b1046a86001ac1feefd8eabc3b95bea9acc22` (the hash is for the included prebuilt SPRX, not the archive).
- Project README identifies the overlay core as VansOverlay, extracted from the VansOverlay core used in ReVans.
- The archive contains source, shaders, a prebuilt SPRX, Dear ImGui, OpenGNM headers/source, and a Noto Sans font.
- No standalone license for the VansOverlay project itself was present in the archive. This library therefore records technical findings and source-file references, but does not mirror the third-party source tree or prebuilt binary. Dear ImGui and Noto Sans have separate license files in the supplied archive.

This is a static source review. The source itself explicitly labels its GNM path **UNTESTED on a console**. The included SPRX is a build artifact, not proof that the overlay was observed running in GTA V or on a PS4.

## Why this reference matters to HAVIK

This is the closest supplied reference so far to HAVIK's exact problem: a GoldHEN PRX, ImGui-generated draw data, OpenGNM, game display-buffer discovery, GNM command recording, and interception of the game's submit/flip path.

It fills in concrete implementation details missing from HAVIK's current PRX:
- OpenGNM command-buffer initialization and draw-state setup.
- GPU-visible direct-memory allocation for command buffers, vertex/index data, constants, and textures.
- Shader blob loading and GNM shader registration.
- ImGui font-atlas texture creation and texture binding.
- Clip-rectangle conversion to framebuffer scissor rectangles.
- Per-frame resource slots with GPU completion labels.
- GoldHEN plugin entry points and import-slot interception structure.

It is a research reference, not a drop-in backend. Its assumptions must be independently checked against HAVIK's exact GTA V build, OpenOrbis headers, GoldHEN SDK, PS4 Pro mode, and current OpenGNM revision.

## Project layout in the supplied archive

| File | Role observed in source |
|---|---|
| `source/main.cpp` | Plugin metadata and entry points; starts the hook thread. |
| `source/ov_hooks.cpp` | Function-pointer typedefs, import resolution, pad hooks, VideoOut registration hook, GNM submit/flip hooks, and flip dispatch. |
| `source/ov_gnm.cpp` | Direct-memory arenas, shader loading, texture upload, ImGui draw recording, render-target discovery, command-buffer splice, and flip submission. |
| `source/ov_util.cpp` | Logging, notifications, crash logging, symbol resolution, and import-slot patcher. |
| `source/ov_platform.cpp` | OpenGNM platform glue and PS4/PS4 Pro (Neo) mode lookup. |
| `source/menu.cpp` | Minimal ImGui test menu and controller navigation. |
| `source/ov.h` | Shared renderer and hook interfaces. |
| `shaders/ui_vs.pssl`, `ui_ps.pssl`, `ui_shaders.h` | UI shader source and embedded shader binaries. |
| `third_party/opengnm/` | Vendored OpenGNM headers and C implementation. |
| `third_party/imgui/` | Vendored Dear ImGui source. |
| `build_linux.sh` | Build requiring OpenOrbis and GoldHEN SDK environment variables. |

## Hook interface observed in the source

The following are the function-pointer types declared by this project. Treat them as the project's assumed ABI, not as independently verified prototypes for every GTA V/firmware combination.

- GNM submit-and-flip:
  `int(uint32_t count, void** dcb, uint32_t* dcbSizes, void** ccb, uint32_t* ccbSizes, uint32_t voHandle, uint32_t dispIdx, uint32_t flipMode, int64_t flipArg)`
- Workload submit-and-flip: the same arguments, preceded by `uint64_t workload`.
- GNM submit without flip:
  `int(uint32_t count, void** dcb, uint32_t* dcbSizes, void** ccb, uint32_t* ccbSizes)`
- Workload submit: the same arguments, preceded by `uint64_t workload`.
- VideoOut buffer registration:
  `int(int handle, int start, void* const* addrs, int num, const void* attr)`
- VideoOut flip:
  `int(int handle, int index, uint32_t mode, int64_t arg)`

The source resolves symbols named `sceGnmSubmitAndFlipCommandBuffers`, its workload variant, `sceGnmSubmitCommandBuffers`, its workload variant, `sceVideoOutRegisterBuffers`, and `sceVideoOutSubmitFlip`, plus controller read functions.

## Renderer path actually implemented in the supplied source

### 1. Display-buffer capture and render-target discovery

- `hkRegBuf` calls the original registration function first, then passes the returned buffer-address array to `OvGnm::RegisterBuffers`.
- `RegisterBuffers` stores up to 16 display-buffer pointers and reads width, height, format, and tiling fields from a presumed attribute array.
- `ObserveSubmit` scans GTA's submitted DCBs for a PM4 `SET_CONTEXT_REG` write to `CB_COLOR0_BASE` and caches six render-target register values when the base matches a registered display-buffer address.
- A fallback path scans flip command buffers for a candidate 1080p-class 32-bit color target, requires the same candidate on two flips for an index, and rejects a target also associated with a different display index.

Important: this is not a generic VideoOut attribute parser. The `attr[0]`, `attr[1]`, `attr[3]`, and `attr[4]` interpretation is an assumption in this source and needs header/ABI verification before any reuse. The fallback is resolution/format-specific and must not be treated as universal buffer discovery.

### 2. GPU memory and per-frame resources

- The renderer allocates direct memory and maps it for CPU and GPU access.
- It uses separate Garlic (write-combined GPU memory) and Onion (write-back CPU memory) arenas.
- It creates a 12-slot frame ring.
- Each slot owns a GNM DCB, combined command-buffer storage, a constant buffer, a 512 KiB vertex region, a 256 KiB index region, and a GPU completion label.
- The frame slot is reused only after checking its completion label. However, the source waits in a polling loop for up to approximately 30 ms inside `Present` if the selected slot is still busy. That conflicts with HAVIK's requirement for a short, non-blocking flip hook and must not be copied as-is.

### 3. Shaders and font texture

- Vertex and pixel shader blobs are embedded in `shaders/ui_shaders.h`.
- `LoadShaders` parses the shader-file wrapper, copies shader ISA into GPU-visible memory, copies shader metadata/tables, and sets the GNM shader addresses.
- The font atlas is built by ImGui and uploaded once through the persistent texture path.
- Texture upload calculates a GNM texture layout, copies pixel data, flushes Garlic memory, and creates a texture descriptor.
- The draw path binds the texture and sampler based on each ImGui command's texture ID.

### 4. ImGui draw-data conversion

- `RecordUi` copies each ImGui command list's CPU vertex and index arrays into the current frame slot's GPU-visible memory.
- It creates a vertex-buffer descriptor for each list.
- It converts each command's clip rectangle into framebuffer coordinates, clamps it to the display bounds, sets the screen scissor, binds the command texture, and issues an indexed draw.
- This is a useful concrete example of the CPU-vector-to-GPU-buffer lifetime boundary required by HAVIK.

Review items before adopting the code:
- The source silently breaks out of list copying when a ring-buffer capacity is exceeded; it should instead report an explicit frame failure and avoid submitting partial UI.
- The draw loop skips all user callbacks, including custom callbacks; this behavior must be explicit in HAVIK's backend contract.
- The implementation should be checked for correct handling of `VtxOffset` and all index/base-vertex semantics supported by the exact ImGui version.
- Clip rectangles should account for `DisplayPos` as well as framebuffer scale when supporting non-zero display origins; the supplied conversion multiplies clip coordinates by scale directly.
- The source uses fixed-size per-frame buffers. HAVIK should validate required sizes before copying and instrument overflow counters.
- The source's texture descriptor interpretation and null-texture fallback need explicit validation for HAVIK's ImGui version.

## Critical architectural distinction: this source splices, it does not independently submit

The supplied README describes recording an overlay DCB and placing it before the game's prepareFlip packet. The implementation confirms this:

1. It records HAVIK/VansOverlay's own GNM draw commands into a separate DCB.
2. It scans the tail of the game's final DCB for a hard-coded 256-byte prepareFlip NOP packet (header `0xC03E1000`).
3. It copies the original DCB prefix, then its own DCB, then the original tail into a combined buffer.
4. It replaces the final DCB pointer/size in copied arrays and calls the original submit-and-flip function with those arrays.

Therefore, this is **not** the same design as submitting an entirely separate GNM command buffer to the queue before calling the original flip. It is a separate overlay command buffer whose commands are merged into a replacement copy of the game's final command buffer. That distinction matters for HAVIK's chosen architecture.

The packet signature, 16 KiB tail scan, command-buffer ordering, and assumptions about the last DCB are highly title/build/driver dependent. The source's own comment says the approach is untested on a console. Do not copy the packet signature or assume this splice is safe on GTA V 1.57 without independent evidence.

## Flip-hook behavior and non-blocking requirement

The source's `DoFlip`:
- Runs ImGui menu-frame construction from inside the flip hook path.
- Calls `OvGnm::Prepare` and `OvMenu::Frame` there.
- Calls `OvGnm::Present` there.
- `Present` can initialize GPU resources, upload the font texture, scan command buffers, allocate/copy memory, and wait up to about 30 ms for a frame-ring slot.

This directly conflicts with HAVIK's intended rule that the flip hook should only consume already-prepared draw data and remain short/non-blocking. The useful idea is to separate UI preparation from GPU submission; the supplied implementation does not fully achieve that separation.

## Import-hook implementation: high-risk assumptions

The hook installer:
- Resolves exported functions with `sceKernelDlsym`.
- Scans module segments for import-slot values matching resolved system function pointers.
- Patches writable pages and chains prior slot targets.
- Restricts scanning to the module whose segment contains hard-coded base address `0x400000`.
- Contains a second GOT-cluster fallback with hard-coded relative offsets (`0`, `-8`, `-0xa70`, `-0xa38`) and a thunk-slot check at `+0x58`.

These hard-coded address/layout assumptions are not reusable offsets for HAVIK. They are fragile implementation details from this particular base and must not be transplanted. The source also has conflict-avoidance logic for slots restored by another plugin; that is a useful operational concern, but the patcher still requires a complete independent safety review.

## Additional concerns found during static review

1. **Console status is unverified:** `ov_gnm.cpp` explicitly says the GPU path is untested on a console. A compiled SPRX does not establish successful in-game rendering.
2. **Blocking in the flip path:** the frame-ring wait and resource initialization violate HAVIK's non-blocking hook requirement.
3. **UI work in the flip hook:** ImGui frame creation and menu drawing happen inside the hook rather than in a worker/preparation phase.
4. **Fallback render-target discovery:** the fallback assumes 1080p-class dimensions and selected 32-bit formats.
5. **Render-target register cache:** a single cached register set is used; resizing, multiple targets, format changes, or different display configurations need handling.
6. **Command-buffer splice assumptions:** fixed packet header/size and final-DCB location are not established as stable for GTA V 1.57.
7. **Resource synchronization:** the label/fence design is valuable, but the blocking wait is not acceptable for HAVIK. A non-blocking skip/defer policy is preferable until a safe scheduling model is proven.
8. **Plugin lifetime:** the entry point detaches its hook thread and `module_stop` only logs; unload coordination and hook restoration need separate review before reuse.
9. **Logging:** the file logger takes a spin lock and performs file writes. It must not be called from a latency-sensitive flip hook. Use preallocated event flags/ring logging and drain from a worker.
10. **Build environment:** `build_linux.sh` requires both `OO_PS4_TOOLCHAIN` and `GOLDHEN_SDK`, compiles OpenGNM and ImGui sources, and links `-lGoldHEN_Hook`, GNM, VideoOut, Pad, and UserService libraries.

## Recommended HAVIK takeaways

### Reuse as design guidance
- A dedicated OpenGNM backend module separate from menu/UI code.
- A clearly owned per-frame GPU resource ring.
- GPU completion labels and explicit resource lifetime tracking.
- One-time font atlas upload and persistent texture descriptors.
- Vertex/index staging into GPU-visible memory before submission.
- Per-command texture binding and scissor rectangles.
- A simple diagnostic rectangle milestone before enabling full ImGui.

### Do not copy without independent verification
- The import patcher and its GOT offsets.
- The prepareFlip packet signature and command-buffer splice.
- Assumed VideoOut attribute-array indexes.
- The 1080p fallback buffer scanner.
- The flip-hook call sequence and its blocking waits.
- The renderer's exact shader blobs or binary artifacts.

### Suggested adaptation sequence for HAVIK
1. Verify symbol exports/import slots and exact function prototypes against the current OpenOrbis/GoldHEN headers and GTA V 1.57 module.
2. Instrument successful VideoOut registration and submit/flip observations without drawing.
3. Capture actual buffer metadata and validate it against the observed GNM color-target registers.
4. Establish a non-blocking GPU resource ring and an explicit completion/skip policy.
5. Prove the selected overlay ordering model with a solid rectangle. Keep the separate-submit model and DCB-splice model as distinct alternatives until one is validated.
6. Add font texture upload and ImGui vertex/index staging.
7. Move ImGui frame construction, menu logic, input, logging, and allocations out of the flip hook; publish immutable prepared draw packets to the renderer.
8. Only after console evidence exists, integrate HAVIK's existing UI without changing its design.

## Supplied archive contents

The archive included a prebuilt `build/VansOverlay-Plugin-Base.sprx`, but no console log, test report, or video demonstrating it on hardware. Treat it as an opaque build artifact, not as verified evidence. It is not copied into this research library.

## Reference links

- OpenGNM upstream: https://github.com/PS4-OpenGNM/opengnm
- GoldHEN Plugins SDK: https://github.com/GoldHEN/GoldHEN_Plugins_SDK
- OpenOrbis PS4 Toolchain: https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain
- HAVIK repository: https://github.com/j4yc5b/HAVIK

Research date: 2026-12-31. Findings are based on static inspection of the user-supplied archive; no console execution was performed.
