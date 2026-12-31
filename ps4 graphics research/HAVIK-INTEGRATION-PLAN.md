# HAVIK graphics integration plan

This is a proposed sequence based on the research notes, not a claim that the backend is already implemented.

## Target architecture

    GTA V presentation lifecycle
              |
        HAVIK frame coordinator
              |
        existing input state
              |
        ImGui platform/input backend
              |
        ImGui::NewFrame -> HAVIK UI -> ImGui::Render
              |
             ImDrawData
              |
        HAVIK OpenGNM renderer backend
        - vertex/index upload
        - shader and texture binding
        - scissor/blend/render state
        - GNM draw command submission
              |
        synchronization + presentation

## Phase 0 — Preserve the baseline

- Keep the known-good main branch and PRX build path recoverable.
- Keep XeMoFX as a separate source reference.
- Record the exact OpenOrbis toolchain revision.
- Do not replace the current UI/renderer until the new backend has a separate test.

## Phase 1 — Prove OpenGNM integration

- Add OpenGNM as a pinned dependency or reproducible source checkout.
- Build the generic backend in CI and run host tests.
- Build the Orbis backend with the same OpenOrbis toolchain as HAVIK.
- Add a small PS4-target link-smoke target that resolves expected GNM/VideoOut symbols.
- Verify headers and archive exist before linking HAVIK.

Success means the library compiles for the intended target and link-smoke resolves. It does not yet prove drawing.

## Phase 2 — Prove presentation separately

- Study videoout-linear first to isolate buffer registration and flip behavior.
- Study the OpenGNM triangle example to verify render-target creation, shader loading, command submission, and GPU completion.
- Keep diagnostics visible.
- Do not combine game hooks, ImGui, and GPU initialization in this first test.

Success means a controlled test produces a stable visible frame on the target console.

## Phase 3 — Implement Dear ImGui renderer backend

Implement an independent backend against OpenGNM's GNM C API. It must handle display size/framebuffer scale, dynamic vertex/index buffers and lifetime, orthographic projection, vertex/pixel shader binaries, resource tables, texture/font atlas upload, clip rectangles/scissor, alpha blending, render-target state, supported callbacks, and GPU synchronization before reusing buffers.

Use liborbisrender only as a conceptual reference unless its license is clarified. Do not copy its unlicensed implementation.

Success means a standalone ImGui test screen renders correctly and survives repeated frames without resource corruption.

## Phase 4 — Controller/platform backend

- Reuse HAVIK's existing controller state source.
- Translate D-pad, Cross, Circle, L1/R1, and analog input into ImGui navigation events.
- Poll input once per frame and preserve existing menu open/close behavior.
- Treat text input/OSK as a later task.

## Phase 5 — Integrate with GTA V

- Identify a safe, stable point in the game's presentation lifecycle.
- Keep heavy renderer work out of unrelated high-frequency native callbacks.
- Respect original command buffers, framebuffer ownership, and synchronization.
- Add explicit initialization, per-frame, shutdown, and failure paths.
- Test against the exact game build and console firmware.

## Immediate priority

Phase 1 plus the isolated Phase 2 tests. This establishes a real foundation before implementing the ImGui GPU backend and avoids confusing a PRX that loads with a renderer that actually displays pixels.
