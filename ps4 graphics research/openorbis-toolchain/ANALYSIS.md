# OpenOrbis toolchain analysis

Upstream: https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain
Inspected revision: 0a1aaf9dd4a92695538bdeb09fb056d06dd11725

## Role

OpenOrbis provides the PS4 cross-compilation environment: compiler/toolchain files, headers, libraries, linker scripts, packaging utilities, and platform documentation. HAVIK's existing Actions workflow already uses OpenOrbis, so preserve this build environment.

## Build concepts

- Target triple and sysroot must match the installed OpenOrbis toolchain.
- Linker scripts and startup objects are platform-specific.
- Static libraries must target the same ABI/toolchain as the final PRX.
- Packaging tools must exist in the runner; the workflow should fail if expected output is missing.
- A successful compile/link does not prove safe initialization or in-game rendering.

## VideoOut reference

The upstream documentation describes opening VideoOut, registering buffers, submitting flips, and querying flip status/resolution. Relevant APIs include sceVideoOutOpen, sceVideoOutRegisterBuffers, sceVideoOutUnregisterBuffers, sceVideoOutSubmitFlip, sceVideoOutGetFlipStatus, and sceVideoOutGetResolutionStatus.

Use the exact structures/constants from the headers belonging to the toolchain version actually used. Older reverse-engineered documentation is explanatory, not a substitute for target headers.

## Pad/controller reference

The Pad documentation describes scePadInit, scePadOpen, scePadRead, scePadReadState, and scePadClose, along with button bits and analog state. HAVIK should use one input owner and translate that state into ImGui navigation. Avoid extra Pad hooks if the existing input layer already provides controller state.

## Useful paths

- docs/MD/Building Homebrew.md
- docs/MD/PS4 Libraries/VideoOut.md
- docs/MD/PS4 Libraries/Pad.md
- include/orbis/VideoOut.h (verify exact path in selected revision)
- include/orbis/Pad.h (verify exact path in selected revision)
- link.x
- bin/linux/ toolchain utilities
- Dockerfile, DOCKER.md, and Actions workflows

Sources: https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain ; https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain/blob/master/docs/MD/PS4%20Libraries/VideoOut.md ; https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain/blob/master/docs/MD/PS4%20Libraries/Pad.md ; https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain/blob/master/DOCKER.md
