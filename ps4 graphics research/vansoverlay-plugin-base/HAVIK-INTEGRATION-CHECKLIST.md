# VansOverlay Base — HAVIK Integration Checklist

This checklist turns the static findings in [ANALYSIS.md](ANALYSIS.md) into evidence gates. It is not an assertion that any step has already passed.

## Gate A — ABI and import evidence

- [ ] Confirm the exact GTA V 1.57 import slots for GNM submit/flip and VideoOut registration.
- [ ] Confirm each function prototype against the exact headers/toolchain libraries in use.
- [ ] Record module name, import symbol, slot address, original target, and hook target.
- [ ] Confirm hook chaining behavior and safe behavior if another plugin owns or restores a slot.
- [ ] Do not transplant the supplied base's hard-coded GOT-cluster offsets.

## Gate B — display-buffer evidence

- [ ] Log the original registration call's handle, start index, count, and result.
- [ ] Decode the registration attributes from a verified structure definition, not guessed array indexes.
- [ ] Log each buffer address and the selected display index.
- [ ] Observe the GNM render-target base and compare it to the registered buffer address.
- [ ] Verify pitch, slice, format, tiling, width, and height.
- [ ] Reject ambiguous, intermediate, or unrecognized targets.

## Gate C — rectangle-only renderer

- [ ] Initialize a bounded GPU resource ring outside the flip hook.
- [ ] Record a minimal rectangle command buffer targeting the verified presentation buffer.
- [ ] Define the synchronization/order model explicitly.
- [ ] Never wait for a GPU fence in the flip hook; skip/defer a busy slot.
- [ ] Keep the rectangle path independent of ImGui.
- [ ] Log first successful overlay submission and all GNM error codes once per state transition.
- [ ] Obtain real PS4 Pro console evidence that the rectangle is visible.

## Gate D — ImGui backend

- [ ] Upload the font atlas once and retain the texture for its full GPU lifetime.
- [ ] Copy each frame's vertex/index data into GPU-visible storage before submission.
- [ ] Validate capacities before copying; never submit a partially copied frame.
- [ ] Handle index offsets and vertex offsets for the exact ImGui version.
- [ ] Bind font and user textures by explicit texture-ID mapping.
- [ ] Convert clip rectangles using DisplayPos and FramebufferScale, then clamp to framebuffer bounds.
- [ ] Define behavior for user callbacks and reset-render-state callbacks.
- [ ] Use per-frame completion labels/fences to protect all referenced resources.

## Gate E — hook isolation

- [ ] Build ImGui frames and process input on the worker/preparation side.
- [ ] Publish immutable prepared draw data to the renderer with a safe ownership handoff.
- [ ] Keep the flip hook short, non-blocking, and reentrancy-safe.
- [ ] No file I/O, notifications, allocations, locks, input polling, or thread waits in the flip hook.
- [ ] Drain diagnostic events from a worker thread.

## Required evidence report

For each gate, record:
- Files changed and commit SHA.
- Exact function signatures and source/header location.
- Representative log lines (not fabricated examples).
- GitHub Actions build/test result.
- PS4 Pro console result, clearly distinguished from host-only tests.

## Important source caveat

The supplied VansOverlay base says its GNM path is **untested on a console**. It uses a DCB splice before a prepareFlip packet, not an independent GNM queue submission. Its hard-coded packet and import-layout assumptions are not approved implementation details for HAVIK.
