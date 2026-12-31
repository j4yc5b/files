# PS4 Pro shader targets and binary path

## GPU target distinction

| Console target | GPU generation | opengnm-psbc switch |
|---|---|---|
| Standard PS4 | GFX7 / Sea Islands | `-4` |
| PS4 Pro | GFX8 / Polaris / NEO | `-n` |
| PS5 | GFX10.3 / RDNA2 | Compiler's documented primary target; do not use for PS4 |

The compiler README explicitly documents both legacy PS4 targets. The target switch is not a cosmetic build label: it selects the GPU generation for which ACO emits machine code and the target mode stored in the GNM shader binary.

## Minimal shader compilation path

1. Write GLSL vertex and fragment shaders.
2. Compile each GLSL file to SPIR-V with a SPIR-V-capable compiler, for example `glslangValidator -V`.
3. Compile the vertex and fragment SPIR-V files with opengnm-psbc, explicitly selecting NEO for both.
4. Validate the generated GNM shader containers.
5. Load the binaries and their stage metadata in the PS4 renderer, then bind the VS and PS stages through the GNM API.

Illustrative commands (filenames are examples; match them to the actual HAVIK shader files):

```sh
glslangValidator -V shaders/imgui.vert -o build/imgui.vert.spv
glslangValidator -V shaders/imgui.frag -o build/imgui.frag.spv

opengnm-psbc -s vertex   -f build/imgui.vert.spv -o build/imgui.vert.neo.sb -n
opengnm-psbc -s fragment -f build/imgui.frag.spv -o build/imgui.frag.neo.sb -n
```

For a standard PS4 test build, compile a separate pair with `-4` and keep the outputs clearly named so they cannot be mixed up. Do not silently reuse NEO binaries for a base PS4 build or vice versa.

## GNM binary format facts

OpenGNM documents a GNM shader-file header containing:

- Magic value `0x72646853` (ASCII-like marker `Shdr`).
- Version fields.
- Shader stage/type.
- Header size.
- `targetgpumodes`, which distinguishes the target GPU mode.

The documented target-mode enum is:

- `GNM_TARGETGPUMODE_BASE = 0x1`
- `GNM_TARGETGPUMODE_NEO = 0x2`

The binary also contains stage-specific structures, input-usage metadata, shader code, and an embedded `OrbShdr` binary-info block. The binary-info block includes shader type, code length, hashes, and a CRC32 field.

This matters because checking only that an output file exists is insufficient. The CI validation should check the container magic, expected shader stage, NEO target mode, and the embedded binary integrity fields using the upstream parser/verification facilities where available.

## Shader stages for a basic ImGui renderer

The minimum graphics stages are:

- Vertex shader: transforms ImGui vertices and forwards UV/color data.
- Pixel/fragment shader: samples the font/user texture and applies vertex color/alpha.

OpenGNM's shader guide describes binding the stages using the GNM VS/PS stage setup functions. The renderer still has to configure vertex attributes, resource usage, texture descriptors, blend state, scissor rectangles, render target, and draw commands.

## What the shader compiler does not do

opengnm-psbc produces shader binaries. It does not by itself:

- Create a framebuffer or render target.
- Allocate or upload ImGui vertex/index buffers.
- Upload the font atlas or other textures.
- Configure alpha blending or scissor rectangles.
- Submit draw commands.
- Synchronize GPU memory or present/flip the display.
- Integrate the renderer into GTA V's frame lifecycle.

A successful shader build is one milestone in the renderer, not a visible overlay.

## CI recommendations

- Pin the opengnm-psbc revision instead of following an unpinned branch.
- Record the compiler version and complete command line in the Actions log.
- Compile both minimum stages with `-n` for the PS4 Pro artifact.
- Keep base-PS4 outputs separate if they are also built.
- Run the upstream shader-binary verifier.
- Add an explicit header check for the expected NEO target mode.
- Publish the exact generated shader files as CI artifacts for inspection.
- Fail the workflow if either shader is missing, empty, wrong-stage, malformed, or not marked NEO.

## Sources

- https://github.com/PS4-OpenGNM/opengnm-psbc
- https://github.com/PS4-OpenGNM/opengnm-psbc/blob/main/README.md
- https://ps4-opengnm.github.io/opengnm/guides/shaders/
- https://ps4-opengnm.github.io/opengnm/reference/shaderbinary/
- https://ps4-opengnm.github.io/opengnm-stack/getting-started/
