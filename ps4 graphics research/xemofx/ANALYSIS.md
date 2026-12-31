# XeMoFX analysis

Upstream: https://github.com/OnlyMoisties/XeMoFX
Local source snapshot: https://github.com/j4yc5b/files/tree/main/dear%20imgui%20helpers
The snapshot was copied from the HAVIK research branch and retains XeMoFX, Dear ImGui, and font license files.

## What it contributes

XeMoFX is an end-to-end reference for a PS4 game overlay with Dear ImGui, presentation integration, controller handling, textures, shaders, and configuration.

The copied source folder contains:
- src/main.cpp: plugin entry/lifecycle and initialization.
- src/Fx.cpp and src/Fx.h: graphics/presentation layer.
- src/Menu.cpp and src/Menu.h: menu construction and ImGui UI.
- src/Config.cpp and src/Config.h: configuration.
- src/Util.cpp and src/Util.h: shared utilities.
- Shaders/: shader source and generated shader header.
- third_party/imgui/: Dear ImGui core and license.
- third_party/fonts/: embedded font and OFL license.
- XeMoFX.vcxproj, build_fx.bat, post.bat: original build/package scripts.

## Build compatibility

The original project files target a Sony PS4 SDK / Visual Studio-oriented build and GNMX-style graphics types. Its scripts are not a drop-in replacement for HAVIK's OpenOrbis Linux Actions workflow. The copied source is a reference baseline, not a verified PRX artifact.

## What to reuse conceptually

- separation of plugin lifecycle, graphics/presentation, menu UI, configuration, and utility code;
- ImGui menu organization and style handling;
- shader/resource ownership and frame-context lifecycle;
- relationship between renderer and game presentation.

## Check before porting

GNMX classes/methods in Fx.cpp; shader binary/compiler compatibility; GPU memory allocation/alignment; framebuffer dimensions/format and render-target metadata; command-buffer ownership/synchronization; controller polling ownership; and whether the target game's flip path matches the assumed hook timing/signature.

## License/attribution

Keep XeMoFX attribution with copied XeMoFX code. Keep the Dear ImGui license with ImGui files and the font OFL notice with the embedded font. Do not remove upstream copyright headers or present copied code as original HAVIK code.

Sources: https://github.com/OnlyMoisties/XeMoFX ; https://github.com/j4yc5b/files/tree/main/dear%20imgui%20helpers
