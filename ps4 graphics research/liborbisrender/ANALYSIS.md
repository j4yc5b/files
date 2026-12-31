# liborbisrender analysis

Upstream: https://github.com/Faultz/liborbisrender
Inspected branch: master
License status: the inspected repository tree did not contain a root LICENSE file. Its README says 'as-is for educational and development purposes' but does not provide a standard license grant. Do not copy/vendor its implementation into HAVIK or this repository until the owner clarifies permission and licensing. This file records architectural observations and links only.

## Why it is relevant

The project describes a PS4 GNM/GNMX rendering context, a custom Dear ImGui renderer backend (imgui_impl_gnm), an Orbis platform backend (imgui_impl_orbis), flip/submit hooks, texture/shader utilities, and a PRX sample.

## Renderer backend: imgui_impl_gnm.cpp

The backend shows the work needed after ImGui generates ImDrawData:
- calculate an orthographic projection from ImGui display coordinates;
- bind vertex and pixel shaders;
- configure primitive, index, blend, depth, and render-target state;
- grow GPU-visible vertex/index buffers;
- concatenate ImGui command lists into those buffers;
- apply clip rectangles/scissors;
- bind texture resources and issue indexed draws.

This is the most relevant conceptual reference for HAVIK's missing renderer backend. However, it uses sce::Gnmx::LightweightGfxContext and GNMX types, so it cannot compile against OpenGNM merely by adding include paths.

## Platform backend: imgui_impl_orbis.cpp

The platform backend enables ImGui gamepad navigation and bridges PS4 controller/platform state into ImGui. It also has optional right-stick cursor and touchpad behavior, plus an OSK path. HAVIK can implement its own platform backend around its existing controller polling. Avoid polling the same controller through competing paths.

## Render context and hooks

The render context owns per-frame GPU state and coordinates rendering around presentation. The hook source demonstrates calling an overlay callback around the flip path. This is sensitive to ordering, reentrancy, command-buffer lifetime, and synchronization; do not copy hook logic without understanding those constraints.

## Dependencies/build

README lists liborbisutil, an Orbis MinHook fork, fmtlib, and StubMaker. The solution targets Visual Studio/Orbis configurations and Sony-style GNM/GNMX interfaces. This is not the same setup as HAVIK's OpenOrbis Linux Actions workflow.

## Useful files to study (links only)

- liborbisrender/source/renderer/imgui/backend/imgui_impl_gnm.cpp
- liborbisrender/source/renderer/imgui/backend/imgui_impl_orbis.cpp
- liborbisrender/source/renderer/render_context.cpp
- liborbisrender/source/renderer/hooks/sce_gnm.cpp
- liborbisrender/source/renderer/hooks/sce_video.cpp
- liborbisrender/source/renderer/utils/shaders.cpp
- liborbisrender/source/renderer/utils/texture.cpp
- sample/prx.cpp

HAVIK value: high architectural value, not a safe code dependency yet. Use it to understand renderer/platform/context separation; implement an independent GNM C-API backend unless licensing is clarified.

Sources: https://github.com/Faultz/liborbisrender ; https://github.com/Faultz/liborbisrender/blob/master/README.md ; https://github.com/Faultz/liborbisrender/blob/master/liborbisrender/source/renderer/imgui/backend/imgui_impl_gnm.cpp ; https://github.com/Faultz/liborbisrender/blob/master/liborbisrender/source/renderer/imgui/backend/imgui_impl_orbis.cpp ; https://github.com/Faultz/liborbisrender/blob/master/liborbisrender/source/renderer/hooks/sce_gnm.cpp
