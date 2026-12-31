# HAVIK CI troubleshooting — 2026-12-31

## Current verified state

- Build run #112 (commit `2b189301`): PRX compile, PRX output verification/upload, OpenGNM link test, and host UI smoke test all passed.
- Run #112's release-publishing job failed after downloading the PRX artifact.
- The release job error was:
  `failed to run git: fatal: not a git repository (or any of the parent directories): .git`
- Root cause: `publish-release` invoked `gh release create` in a fresh runner workspace without checking out the repository. The GitHub CLI needs repository context to infer the target repository.
- Fix committed to `renderer-foundation` as `193966f55ed32c568140d529b47bbe70169d4741`: added `actions/checkout@v4` with `fetch-depth: 0` before downloading the verified PRX artifact in the `publish-release` job.
- Build run #113 was automatically queued for the fix commit. Its result must be checked before claiming a release exists.

## Earlier compile failures now resolved

Runs #109 and #110 failed because `source/main.cpp` still referenced `HavikInput::State::togglePressed` after the input state was changed. The compiler reported:

```
source/main.cpp:102:19: error: no member named 'togglePressed' in 'HavikInput::State'
```

The subsequent controller-input correction removed the stale field reference. Run #112 then compiled the PRX successfully and passed the OpenGNM link and host UI smoke jobs.

## Shader pipeline

In shader validation run #55, the PS4 Pro GFX8/NEO shader compiler job completed successfully, including SPIR-V validation, NEO compilation, and shader-header checks. The standalone ImGui GNM and triangle package jobs were still running at the time of this note; their final results and artifacts must be checked separately.

## Important interpretation

A successful PRX build and host-side renderer tests verify compilation/linking and CPU-side UI draw-packet behavior. They do not prove that the menu renders in GTA V or that the standalone GNM package has been tested on a physical PS4 Pro.
## Newly completed smoke packages

Shader validation run #55 completed successfully for all three jobs. Verified artifacts:

- ImGui GNM smoke PKG: run 52967208474, artifact 18331465898 (6,058,271 bytes).
- PS4 Pro GNM triangle smoke PKG: run 52967208474, artifact 18330348106 (6,058,284 bytes).
- PS4 Pro shader prototypes: run 52967208474, artifact 18331425892 (6,784 bytes).

These packages were built and uploaded successfully; physical-console execution has not been confirmed.
