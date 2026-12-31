# HAVIK PS4 controller input integration

Research date: 2026-12-31

## Verified OpenOrbis API

The OpenOrbis toolchain exposes the DualShock 4 input API through:

- `<orbis/Pad.h>`
- `<orbis/UserService.h>`
- `scePadInit()`
- `sceUserServiceGetInitialUser(&userId)`
- `scePadOpen(userId, ORBIS_PAD_PORT_TYPE_STANDARD, 0, nullptr)`
- `scePadReadState(handle, &padData)`
- `scePadClose(handle)`

Relevant references:

- [OpenOrbis Pad.h](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain/blob/master/include/orbis/Pad.h)
- [OpenOrbis pad data structures and button masks](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain/blob/master/include/orbis/_types/pad.h)
- [OpenOrbis Pad library documentation](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain/blob/master/docs/MD/PS4%20Libraries/Pad.md)
- [OpenOrbis UserService.h](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain/blob/master/include/orbis/UserService.h)

## Button masks

The SDK maps the DualShock 4 button bits as follows:

| Button | Mask |
|---|---:|
| Up | `0x0010` |
| Right | `0x0020` |
| Down | `0x0040` |
| Left | `0x0080` |
| L1 | `0x0400` |
| R1 | `0x0800` |
| Triangle | `0x1000` |
| Circle | `0x2000` |
| Cross | `0x4000` |
| Square | `0x8000` |
| Options | `0x0008` |

## Current HAVIK adapter

The `renderer-foundation` branch now contains:

- `source/havik_input.h`
- `source/havik_input.cpp`

The adapter opens the active user's standard controller, polls it, converts SDK button masks into HAVIK's own bitmask, and computes edge-triggered button presses. Its menu toggle is **D-pad Up + Cross**. D-pad directions, Cross, Circle, Square, Triangle, L1 and R1 are forwarded as ImGui keyboard navigation events. L1/R1 also change the selected HAVIK category.

The PRX worker waits briefly for GTA V startup, then initializes the input adapter and reports controller initialization, toggle detection, and read failures through PS4 notifications. The worker can be stopped and joined during plugin unload.

The PRX Makefile links `-lScePad` and `-lSceUserService`.

## Important limitation

This is controller polling and UI-frame input integration only. The current PRX still does not submit the generated ImGui draw data to GTA V's live presentation/framebuffer path. A successful compile or a notification confirming the toggle combo only proves input detection; it does not prove that the menu is visible in-game. Verify on the PS4 Pro before treating the input path as hardware-tested.

## Input behavior target

- **D-pad Up + Cross:** toggle menu open/closed.
- **D-pad:** navigate ImGui keyboard navigation.
- **Cross:** activate focused item.
- **Circle:** Escape/back behavior for focused ImGui popup/navigation.
- **Square:** Backspace.
- **Triangle:** Tab.
- **L1 / R1:** previous / next category.
