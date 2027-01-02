# SOLACE menu feature audit — GTA V PS4 1.57

**Audit date:** 2027-01-02  
**SOLACE repository:** https://github.com/j4yc5b/SOLACE  
**Audited source:** [source/menu.cpp](https://github.com/j4yc5b/SOLACE/blob/main/source/menu.cpp)  
**Game target reported by project:** GTA V, CUSA00419, version 1.57, PS4 Pro  
**Status:** Source audit completed; gameplay feature handlers are not yet connected.

## 1. Important findings

### Verified in SOLACE source

- The current menu is a static tree of `MenuItem` arrays in `source/menu.cpp`.
- Menu item types are `MENU_BRANCH`, `MENU_TOGGLE`, `MENU_SLIDER`, and `MENU_ACTION`.
- The generic action dispatcher currently recognizes only a small set of UI/configuration actions. Other action entries show a `not connected yet` notification.
- Submenu toggles and sliders currently change menu-local storage; they do not automatically change GTA gameplay state.
- The current navigation supports a maximum menu depth of two submenu levels after the root category (the root category plus two nested menu levels is the practical limit).
- The current project source has no discovered GTA native invocation/registration layer, and code searches for `GET_ENTITY_COORDS`, `PLAYER_PED_ID`, `NativeHandler`, `RegisterNative`, and `CallNative` returned no matches.
- The existing menu definitions contain many action labels for which no corresponding implementation exists yet.

### Static research only — not runtime validated

The [GTA V Offsets reference](https://github.com/j4yc5b/files/tree/main/GTA%20V%20Offsets) describes PS4 GTA V structures and internal functions. Its own validation notes state that the data is static-analysis research and has not been tested on-console. It must not be treated as a ready-made native wrapper library.

In particular, the reference includes research on:
- Local ped ownership and entity handles.
- Entity position and transform fields.
- Vehicle and ped structure fields.
- Model information and model hashes.
- Native registration/context structures.

These findings may guide future research, but they do not by themselves establish a safe callable API, correct runtime pointer chain, or complete model-loading/spawn lifecycle.

## 2. Menu inventory and implementation status

| Root category | Current submenu groups | Current implementation status |
|---|---|---|
| Player | Character, Model Changer, Animals, Movement, Health, Appearance, Animations, Scenarios, Activities, Player Options | Mostly menu definitions; actions are not connected to verified GTA handlers. |
| Network | Players, Session, Display, Connection Information | Primarily UI display toggles/actions; no verified network feature handlers. |
| Spawner | Vehicles, Peds, Objects | Category entries exist, but spawn actions are not connected. |
| Vehicle | Vehicle Spawner, Performance Upgrades, Handling Editor, Body Customization, Wheels and Tires, Paint and Colors, Lights and Neon, Plates and Windows, Doors and Windows, Maintenance, Garage and Presets, Movement, Damage and Protection | Menu definitions only until each operation has verified requirements and a handler. |
| Teleport | Waypoint, Saved Locations, Last Location, Map Marker, Interiors | Actions are not connected to verified coordinate/teleport handlers. |
| World | Time, Weather, Environment Effects, Map Information | Menu definitions only; no verified world/time/weather handlers. |
| Miscellaneous | FPS, Coordinates, Notifications, HUD, Camera Hints | Menu-local toggles unless a dedicated implementation is added. |
| Scripts | Installed Scripts, Script Settings, Reload Script List, Enable Scripts | Script manager backend not established in this source. |
| Settings | Interface, Controller, Notifications, Save/Load Configuration, Reset All Settings | Configuration actions and selected reset actions are UI-side; other toggles need explicit behavior. |
| Search | Search Menu Options, Clear Search | Search view state exists, but search entry/keyboard path needs a full input-flow review. |
| Favorites | Favorite Options | Favorite storage exists; the root action is not yet connected to a working view action. |
| Recent | Recently Used Options | Recent history storage exists; the root action is not yet connected to a working view action. |

## 3. Changes made in the audit pass

Commit: `60593e95efc7e698e9d1a2d4bca2b1a9df74b0fe`

- Removed the duplicate `Clear Notifications` action from Miscellaneous. The action remains in Settings → Notifications, where it belongs.
- Fixed the reset handler so the actual `Reset All Settings` menu label reaches the existing reset routine.
- Connected `Reset Interface Layout` to reset menu positioning, drag mode, and submenu scroll/selection visuals.
- Connected `Reset Controller Settings` to clear the controller submenu's stored option state and reset navigation/hold tracking.
- No renderer, GNM, flip-hook, pad-hook, or rendering code was changed.

These changes are source edits, not proof that every gameplay feature is implemented.

## 4. Required implementation checklist for every gameplay button

Before coding a button, record:

1. **Exact game identity:** title ID, version, executable/module hash, firmware context, and platform mode.
2. **Native/function evidence:** exact hash or function RVA, expected signature, calling convention, argument/return types, and evidence source.
3. **Data requirements:** required globals, offsets, pointer chains, structure fields, model hashes, and validity checks.
4. **Dependencies:** native registration/invocation mechanism, model streaming, script-thread context, entity ownership, permissions, and cleanup requirements as applicable.
5. **Preconditions:** verify player/entity/model handles, pointer validity, finite coordinates, model validity, and any game-state constraints.
6. **Failure behavior:** fail closed, release resources, do not dereference unvalidated pointers, and report a concise error.
7. **Runtime validation:** test only against the exact target build; record the test result and logs.
8. **Regression review:** inspect adjacent code and keep renderer/input hooks untouched unless the feature truly requires a separately reviewed change.

### Spawn-specific sequence

For a future vehicle, pedestrian, or prop spawn implementation:

1. Validate the requested model identifier and model type.
2. Capture the local player's coordinates immediately before the spawn operation.
3. Confirm the coordinate result is valid and finite.
4. Request/load the model using a verified streaming mechanism and bounded timeout.
5. Spawn at the captured player coordinates for the initial implementation.
6. Validate the returned entity handle and entity existence.
7. Release the model streaming reference as required.
8. Log and notify success/failure without blocking the render/flip path.

A later change can calculate a position slightly ahead of the player, after the initial spawn path is confirmed stable.

## 5. Known blockers — do not guess

- No native invoker/registration implementation was found in the current SOLACE source audit.
- The static offset reference is not a substitute for verified function signatures, native hashes, or a tested invocation path.
- Model loading, entity creation, and entity cleanup are not implemented in the current menu source.
- The existing `MenuItem` actions dispatch by label string. As the feature set grows, consider stable action identifiers instead of relying on display labels; do this as a separate, compile-tested refactor.
- The submenu tree currently has a fixed maximum depth. Any additional nested category must respect that limit or be accompanied by a separately tested navigation/data-model change.
- Search/favorites/recent state has code present, but the root menu actions and their view/navigation integration require a focused audit.

## 6. Next work order

1. Inspect and document the native invocation mechanism from a trustworthy PS4 GTA V source or implement one only after its ABI and context requirements are verified.
2. Start with low-risk local read-only features (for example, player coordinates and current vehicle information) before entity creation or mutation.
3. Add model streaming and spawn lifecycle only after the exact functions, signatures, and model validation path are proven.
4. Wire each menu action to a stable action ID and a dedicated handler with explicit precondition checks.
5. Keep renderer and controller hook changes out of gameplay feature commits.
6. Build after each focused batch and inspect Actions logs before testing on-console.


## 7. Build verification for this audit pass

- SOLACE source commit: `60593e95efc7e698e9a1d2a4bca2b1a9df74b0fe`
- GitHub Actions run: [#173](https://github.com/j4yc5b/SOLACE/actions/runs/53308762534)
- Result: **completed successfully**; the `build-solace` job and all listed steps succeeded, including compilation, SPRX packaging, artifact upload, and prerelease creation.
- Artifact: `SOLACE-SPRX`, 1,667,680 bytes.
- SPRX SHA-256 from the build log: `49ad263cc7490b909ef8e1718f01139e216925cb20392959d799e6fb40ef6545`.
- Runtime behavior has not been tested on-console in this pass.


## 8. Follow-up source audit — 2027-01-02

**Audited live SOLACE main branch:** commit `60593e95efc7e698e9a1d2a4bca2b1a9df74b0fe`  
**Follow-up code change:** commit `c0082fd77bdb912538f72fb2aaca34d14c092bbe` (build verification pending at time of note).

### Confirmed source structure

The live `source/menu.cpp` contains both legacy seven-page presentation state (`PAGE_COUNT`, `kLabels`, `g_values`) and the active 12-category `MenuItem` tree (`kVisualCategories`, `RootMenuItems`, `CurrentMenuItems`). The active controller path in `OvMenu::OnPad` navigates the 12-category tree. Keep this distinction in future audits; do not mistake the legacy seven-page arrays for the active root menu.

### Verified defects fixed in follow-up commit

1. **Configuration load path mismatch:** `SaveConfig()` writes to `/data/Solace/Configs/Solace_N.cfg`, while `LoadConfig()` previously attempted `/data/Solace/Solace_N.cfg` twice and then `/data/Solace_N.cfg`. It never attempted the path written by SaveConfig. The follow-up changes LoadConfig to read the matching `/data/Solace/Configs/Solace_N.cfg` path first, then preserves the legacy `/data/Solace_N.cfg` fallback. This is source-verified; runtime save/load still requires console testing.
2. **Repeated vehicle class submenu:** `Vehicle -> Vehicle Spawner -> Browse Vehicle Classes` reused the exact `kSpawnerVehicle` list already exposed by `Spawner -> Vehicles`. The repeated branch was removed from Vehicle Spawner. Vehicle class browsing remains under Spawner -> Vehicles; Vehicle -> Vehicle Spawner now contains its distinct spawn workflow actions/toggles.

### Remaining wiring blockers

- The action dispatcher still only handles the explicit local configuration/notification actions. Other gameplay actions remain unconnected.
- Menu toggles and sliders in the active tree still use local menu state; they do not imply GTA game-state changes.
- The source still has no confirmed GTA native invocation/registration layer.
- The offset reference remains static-analysis research. No address or function should be called from SOLACE until the exact eboot identity, ABI/signature, runtime context, and pointer checks are independently established.
- Several action labels are still feature placeholders (vehicle model search/random/favorite/last spawn, ped/object categories, teleport, weather, vehicle maintenance/customization, network actions, and script management). Do not convert them to fake success notifications.

### Regression boundaries

- Follow-up commit changes only `source/menu.cpp`.
- No renderer, GNM, flip hook, submit hook, video-out buffer registration, or controller hook source was modified.
- Build and on-console runtime validation must be recorded separately. Successful compilation does not establish gameplay behavior.


### Follow-up build verification — run #174

- SOLACE source commit: `c0082fd77bdb912538f72fb2aaca34d14c092bbe`
- GitHub Actions run: https://github.com/j4yc5b/SOLACE/actions/runs/53309350262
- Result: **completed successfully**.
- Build job: `build-solace`, all steps succeeded, including project layout validation, toolchain/SDK setup, compile/package, artifact upload, and prerelease creation.
- SPRX size: 1,667,632 bytes.
- SPRX SHA-256: `e1ecc56fa2981fb7c5b825dfa89a4a61d96b5112db798ca93ca48318bdb43562`.
- No `error:` or `warning:` strings were present in the retrieved job log.
- Renderer and hook source files were not changed.
- **Not runtime validated:** configuration save/load and the revised submenu still require PS4 testing.


## User-reported PS4 validation status — 2027-01-02

**Correction to earlier wording:** The phrase "static research, not console-verified" was too broad and should not be used as a blanket description of the user's GTA V 1.57 research.

The user reports extensive personal testing on their PS4 and believes the researched offsets/natives work; prior project context records that the user tested approximately 100 offsets from `j4yc5b/files` and reported that they worked. Treat this as **USER-REPORTED PS4 TESTED** evidence, not as untested static-only research.

Use these evidence labels going forward:

- **USER-REPORTED PS4 TESTED:** The user says they personally tested the item on their PS4. Preserve their claim and do not downgrade it to "untested" merely because the repository file itself is a static reference.
- **SOURCE-VERIFIED:** The current SOLACE source contains the relevant implementation and its definitions/signatures can be traced.
- **RESEARCH-ONLY:** Present in reference material, but the user has not reported testing that particular item.
- **RUNTIME-RETEST NEEDED:** The specific item or integration has not yet been confirmed in the current SOLACE build, or a changed implementation needs a fresh test.

Important distinction: user-reported testing of approximately 100 offsets does not establish that every row in every CSV/archive was tested, nor that every menu action in the current SOLACE build is wired to those offsets/natives. Do not infer coverage beyond what the user reports. Where possible, annotate individual entries with the user's test evidence and keep exact implementation/integration status separate.

### Native invocation / code integration

The research repository includes a prior native-call reference draft in the user's library, including PS4 GTA V 1.57 hash constants and example vehicle spawn routines. Do not assume that draft is integrated into the current SOLACE source. Before using it, inspect the exact file and compare the ABI, vector layout, argument widths, return conventions, script-thread requirements, and native registration/lookup mechanism against the current source and the user's PS4-tested implementation. Never rewrite known-good tested code merely to make it look different.


## 6. Native connection investigation — 2027-01-02

### What is actually disconnected

SOLACE is already loaded as a GoldHEN PRX inside the game process: `module_start` creates the plugin hook thread, and the current renderer/controller imports are patched from inside that process. This is not an external PC-to-console attach problem.

The missing layer is a **gameplay-call bridge**. In `source/menu.cpp`, controller selection reaches `HandleSafeMenuAction`; that function currently handles configuration/UI actions only. Other action labels return `not connected yet`. The menu's controller callback is reached from the pad import hooks in `source/ov_hooks.cpp`, while drawing occurs from the flip path. Neither path should directly execute GTA gameplay calls.

### Additional GTA V 1.57 research leads

The existing `GTA V Offsets/Reference.md` contains the following candidate RVAs and structures:

- `0x03E0F910`: native-registration bucket table (`ptr[256]`).
- `0x03E0F8D8`: script-thread array pointer; `0x03E0F8E0` is the count and `0x03E0F8E2` the capacity.
- `0x03E102A0`: active script-thread pointer during dispatch.
- `0x01E220D0`: script-thread dispatch routine; `0x01E221E0`: bytecode interpreter.
- `0x01E248E0`: native identifier/handler registration wrapper; `0x025B0050`: native-registry insertion routine.
- Native-call context research describes return storage at +0x00, argument count at +0x08, eight-byte argument slots at +0x10, vector-output count at +0x18, vector destinations at +0x20, and vector scratch at +0x40.
- The reference points to a CSV containing 6,743 native-handler records.

These are **RESEARCH-ONLY** until the exact CUSA00419 1.57 executable, segment mapping, runtime pointers, and relevant handler ABI are confirmed. The user has reported extensive PS4 testing of offsets/natives generally; do not automatically mark these specific entries USER-REPORTED PS4 TESTED without a specific test report.

### Required implementation shape

1. Keep the current GNM renderer and flip hooks unchanged.
2. Treat menu input as a request only: enqueue a typed, bounded action request from the controller callback.
3. Execute queued work only from a separately verified GTA script-runtime context. First inspect the target dispatch routine's exact ABI and call timing; do not assume the active-thread pointer is valid at arbitrary times.
4. Start with a read-only runtime probe. Identify the actual game module and segment ranges, confirm the candidate RVA maps into the expected readable/writable segment, and log only validated pointers/counts. Never dereference a candidate RVA before range checks.
5. After the probe is confirmed on the target console, add a narrowly allowlisted vehicle-appearance API. Do not expose arbitrary native-hash calls to menu items.
6. Each visual customization action must validate the current vehicle handle, check native prerequisites and supported mod slots, apply only supported appearance changes, and report actual success/failure.
7. Build and inspect Actions logs at each milestone. A successful compile is not proof of runtime native connectivity.

### Important correction to the earlier audit

The earlier statement that the research repository had no native-dispatch information was incomplete. It contains substantial static analysis of the native registry, script-thread runtime, and call-context layout. However, it does **not** supply a complete drop-in native invoker, verified runtime address mapping, or a verified script-thread hook ABI for SOLACE. The `NativeCall` template declaration in the Library `message.txt` draft has no definition and cannot be linked as-is.

**Current implementation status:** research path identified; no native bridge or source-code change has been made in this investigation.
