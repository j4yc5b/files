# HAVIK PS4 controller input mapping

Research/update date: 2026-12-31

## Agreed controls

- **D-pad Down + Cross:** open the menu. This is an open-only command; it does not toggle the menu closed.
- **D-pad:** move through menu items.
- **Cross:** select/activate.
- **Circle tap:** go back / Escape.
- **Circle hold (~720 ms):** close the entire menu.
- **Square:** reserved for opening the PS4 system on-screen keyboard when a text field is active. The current PRX does not yet implement the PS4 IME dialog bridge; do not treat Square-as-Backspace as keyboard support.
- **L1 / R1:** previous / next category.
- **Triangle:** currently unused. It is not mapped to Tab.

## Implementation

`source/havik_input.cpp` edge-detects Down+Cross and only raises the open event when the menu is closed. Circle duration is counted in the 16 ms controller polling loop; at 45 polls it raises a one-shot close event. Circle remains mapped to ImGui Escape so a short press navigates backward. The PRX worker separately handles the full-menu close event.

## Square / system keyboard limitation

The PS4 on-screen keyboard requires an Orbis IME dialog integration and a way to return the entered UTF-8 text to the active ImGui text widget. A controller button mapping alone cannot summon the system keyboard. Implement and test that dialog bridge separately before advertising Square text entry as working.

## Triangle

Triangle has no assigned action and is intentionally ignored until a useful menu action is agreed.


## GTA V controller-open conflict (2026-12-31)

The PS4 notification captured during GTA V startup reported `0x80920004`. OpenOrbis defines this as `ORBIS_PAD_ERROR_ALREADY_OPENED`, which identifies the failure as the `scePadOpen()` call returning an already-open port error, rather than a disconnected controller.

The HAVIK input branch now handles that specific result by trying `scePadGetHandle(userId, ORBIS_PAD_PORT_TYPE_STANDARD, 0)` to retrieve the existing standard-controller handle. It tracks whether the handle was opened by HAVIK; a borrowed handle is not closed during shutdown, avoiding accidental closure of a handle owned by the host game.

This fallback is a hypothesis to validate on the PS4: OpenOrbis documents `scePadGetHandle`, but notes that its exact relationship to `scePadOpen()` is not fully reversed. The change is committed to `renderer-foundation`; it is not yet confirmed by a new Actions build or an in-game test.
