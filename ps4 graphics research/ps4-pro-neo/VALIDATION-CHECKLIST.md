# PS4 Pro / NEO validation checklist

This checklist separates compiler validation from actual hardware rendering. Mark an item complete only when its evidence exists.

## A. Compiler and source setup

- [ ] Pin the exact opengnm-psbc source revision.
- [ ] Confirm the CI job built the host compiler executable.
- [ ] Record Mesa/NIR/ACO source revision and compiler version.
- [ ] Confirm the SPIR-V compiler generated both vertex and fragment modules.
- [ ] Compile both stages with the explicit `-n` NEO target switch.
- [ ] Preserve the full compile commands and compiler output in Actions logs.

## B. Shader-binary checks

- [ ] Both output files exist and are non-empty.
- [ ] Both files contain the expected GNM shader-file magic (`0x72646853`).
- [ ] Vertex output is identified as the vertex stage.
- [ ] Fragment/pixel output is identified as the pixel stage.
- [ ] Header target mode is `GNM_TARGETGPUMODE_NEO` (`0x2`).
- [ ] Embedded `OrbShdr` metadata and CRC validation pass.
- [ ] No GFX7/base-target output is accidentally packaged as the PS4 Pro shader.

A generic format verifier may confirm structure and CRC without proving that the target mode is NEO. Keep the target-mode assertion separate unless the verifier explicitly checks it.

## C. Renderer integration (still separate from shader compilation)

- [ ] PS4 renderer loads the two NEO shader binaries successfully.
- [ ] Vertex input layout matches the shader inputs.
- [ ] Font atlas texture is uploaded and bound.
- [ ] Alpha blending is configured for ImGui.
- [ ] Clip rectangles map correctly to the GPU scissor state.
- [ ] Draw commands submit without GPU errors.
- [ ] GPU completion is synchronized before reusing upload buffers.
- [ ] Render target and presentation path produce a stable frame.

## D. Hardware proof on the PS4 Pro

- [ ] Standalone minimal triangle test renders on the PS4 Pro.
- [ ] Standalone textured triangle test renders on the PS4 Pro.
- [ ] Standalone ImGui test renders on the PS4 Pro.
- [ ] Repeated frames remain stable; no flicker or corrupted geometry.
- [ ] Controller navigation is tested independently.
- [ ] GTA V integration is tested only after standalone rendering passes.
- [ ] Record console model, firmware, game version, test build SHA, and visible result.

## Interpretation

| Result | What it proves |
|---|---|
| Compiler executable builds | Host compiler source and dependencies compile |
| SPIR-V generation passes | GLSL-to-SPIR-V step works |
| NEO shader compile passes | Compiler emitted a NEO-target shader container |
| Container/CRC/target checks pass | Output structure and declared target are valid |
| PS4 Pro triangle renders | Basic GPU setup, shader binding, draw, and presentation work |
| PS4 Pro ImGui test renders | ImGui renderer backend works outside the game |
| GTA V overlay renders | In-game frame integration and presentation work |

## Upstream validation caveat

The opengnm-psbc README reports a VS+PS hardware rendering test on a real standard PS4 (FW 9.00, GFX7). The freegnm-examples repository warns that its examples were not tested on PS4 Pro/NEO. These upstream claims do not establish HAVIK's NEO hardware compatibility. The final proof must be a test on the target PS4 Pro.

## Sources

- https://github.com/PS4-OpenGNM/opengnm-psbc
- https://github.com/PS4-OpenGNM/freegnm-examples
- https://ps4-opengnm.github.io/opengnm/reference/shaderbinary/
- https://ps4-opengnm.github.io/opengnm/guides/shaders/
