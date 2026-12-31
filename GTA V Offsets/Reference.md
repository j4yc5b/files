# GTA V (PS4 1.57) offset reference

All addresses below are **RVAs** into the GTA V PS4 1.57 eboot unless marked otherwise.  
File offset = RVA + `0x4000` (file-backed segments only). `+0xNN` fields are relative to the named struct.  
Source: `https://github.com/j4yc5b/files` — static analysis only, no console test.

## 1. Quick-lookup module pointers (20)

| RVA | Meaning |
|---|---|
| `0x01E24280` | Script global address calculation |
| `0x03E0CFB8` | Script global block pointers |
| `0x03E0D1B8` | Script global slot counts |
| `0x03E0F910` | Native registration buckets |
| `0x03E0F8D8` | Script thread array pointer |
| `0x03278708` | Local ped owner pointer |
| `0x03EB2BE0` | Entity handle pool pointer |
| `0x031E33F8` | Gameplay camera pointer |
| `0x031E3300` | Final camera position XYZ, stored directly |
| `0x031E3330` | Final camera field of view, stored directly |
| `0x03132030` | Blip pointer table |
| `0x03EB3420` | Game timer in milliseconds |
| `0x03EB3424` | Frame counter |
| `0x03EB342C` | Frame time |
| `0x03E0CFB8` | Start of 64 block pointers, eight bytes per entry |
| `0x03E0D1B8` | Start of 64 live slot counts, four bytes per entry |
| `0x03E0D2C0` | Start of 64 block name entries, eight bytes per entry |
| `0x03E10180` | Start of 64 compatibility tags, four bytes per entry |
| `0x01E24280` | Address calculation for a packed global ID |
| `0x01E24240` | Checks an address against the allocated block ranges |

## 2. Struct field offsets (91)

| Struct | Field | Type | Meaning | Evidence RVA | Notes |
|---|---|---|---|---|---|
| LOCAL PED OWNER | `+0x08` | ptr | Local ped | `0x00AAB013` | PLAYER_PED_ID converts this pointer into a handle. |
| ENTITY | `+0x20` | ptr | Model information | `0x009A5C45` | The model lookup also checks a table and a validity bit. |
| ENTITY | `+0x28` | u8 | Entity kind | `0x009B2BFE` | The observed branches test 4 for a ped and 3 for a vehicle. |
| ENTITY | `+0x48` | ptr | Vehicle appearance | `0x00B269A7` | Only established on vehicle instances. |
| ENTITY | `+0x60` | f32 x 4 | Right basis | `0x009B3277` | Second vector output of GET_ENTITY_MATRIX. |
| ENTITY | `+0x70` | f32 x 4 | Forward basis | `0x009B327C` | First vector output. |
| ENTITY | `+0x80` | f32 x 4 | Up basis | `0x009B3281` | Third vector output. |
| ENTITY | `+0x90` | f32 x 3 | Position XYZ | `0x009B3289` | Fourth output. Native coordinates can switch to the vehicle first. |
| ENTITY | `+0x250` | f32 | Health | `0x009B3047` | The getter truncates the float to an integer after a type check. |
| ENTITY | `+0x254` | f32 | Maximum health | `0x009B3097` | Both entity and ped handlers use this field. |
| MODEL INFORMATION | `+0x18` | u32 | Model hash | `0x01E29810` | Used for the lookup and read from the validated model. |
| MODEL INFORMATION | `+0x34C` | i32 | Default wheel type | `0x00590DD7` | Vehicle model fallback. |
| MODEL INFORMATION | `+0x548` | u32 | Vehicle class bits | `0x00B2A56B` | The getter keeps the low five bits. |
| PED | `+0x1020` | u64 | Ped type bits | `0x00A947A6` | Bits 47 through 53. The getter sign-extends the seven-bit field. |
| PED | `+0x1030` | ptr | Task state owner | `0x00A75016` | Additional lookup when the last-vehicle option is requested. |
| PED | `+0x13CB` | u8 | Vehicle transform flag | `0x009B2C04` | Mask 0x40 controls the vehicle substitution in the coordinate and velocity getters. |
| PED | `+0x148C` | f32 | Armour | `0x00A91977` | The getter truncates to integer. |
| PED | `+0x14B0` | ptr | Vehicle reference | `0x00A75006` | May be null. The last-vehicle option also consults task state. |
| VEHICLE | `+0x3F0` | subobject | Engine health helper input | `0x00B23181` | The helper follows the pointer at subobject +0x408. |
| VEHICLE | `+0x7F8` | ptr | Engine health owner | `0x00B23181` | Computed from +0x3F0 and +0x408. Dereference this field before adding +0x8E0. |
| VEHICLE | `+0x800` | f32 | Body health | `0x00B2B651` | GET_VEHICLE_BODY_HEALTH |
| VEHICLE | `+0x804` | f32 | Petrol tank health | `0x00B23381` | GET_VEHICLE_PETROL_TANK_HEALTH |
| VEHICLE | `+0x9F0` | f32 | Dirt level | `0x00B21239` | GET_VEHICLE_DIRT_LEVEL |
| VEHICLE | `+0x1380` | i32 | Door lock status | `0x00B21CA7` | GET_VEHICLE_DOOR_LOCK_STATUS |
| ENGINE HEALTH OWNER | `+0x8E0` | f32 | Engine health | `0x0125AFF7` | The helper reads this through the vehicle +0x7F8 pointer. |
| VEHICLE APPEARANCE | `+0x20` | ptr | Vehicle visual data | `0x00B1F2BB` | Plate, livery and custom paint fields live on this object. |
| VEHICLE APPEARANCE | `+0x3F4` | u16 | Mod kit | `0x00B268DE` |  |
| VEHICLE APPEARANCE | `+0x3F6` | u8 | Primary colour index | `0x00B1D9AD` |  |
| VEHICLE APPEARANCE | `+0x3F7` | u8 | Secondary colour index | `0x00B1D9BB` |  |
| VEHICLE APPEARANCE | `+0x3F8` | u8 | Pearlescent colour index | `0x00B2225D` |  |
| VEHICLE APPEARANCE | `+0x3F9` | u8 | Wheel colour index | `0x00B2226B` |  |
| VEHICLE APPEARANCE | `+0x3FF` | u8 | Window tint | `0x00B2796E` |  |
| VEHICLE APPEARANCE | `+0x400` | i8 | Wheel type | `0x00B269AB` | Computed from +0x40 and +0x3C0. Values outside 0 through 12 take the model fallback. |
| VEHICLE VISUAL DATA | `+0xA4` | u32 | Custom primary colour | `0x00B7CB80` | The getter extracts red, green and blue from bits 16, 8 and 0. |
| VEHICLE VISUAL DATA | `+0xA8` | u32 | Custom secondary colour | `0x00B7CBA0` | Packed RGB. |
| VEHICLE VISUAL DATA | `+0x130` | i32 | Livery | `0x0133E2D2` | The getter returns -1 if the visual data pointer is null. |
| VEHICLE VISUAL DATA | `+0x134` | i32 | Second livery | `0x0133E3C2` |  |
| VEHICLE VISUAL DATA | `+0x154` | i32 | Plate style index | `0x00B1F392` |  |
| VEHICLE VISUAL DATA | `+0x168` | u8 x 8 | Plate symbol codes | `0x00B7DF70` | Encoded symbols. The decoder returns a shared text buffer. |
| VEHICLE PLATE AND TINT DATA | `+0x30` | u16 | Window tint count | `0x00B279AD` |  |
| VEHICLE PLATE AND TINT DATA | `+0x160` | u16 | Plate style count | `0x00B1F2ED` |  |
| GAMEPLAY CAMERA | `+0x1F0` | basis | Rotation source | `0x00994141` | Converted by 0x00B42230 using the supplied rotation order. |
| GAMEPLAY CAMERA | `+0x220` | f32 | Position X | `0x009940E9` |  |
| GAMEPLAY CAMERA | `+0x224` | f32 | Position Y | `0x009940F1` |  |
| GAMEPLAY CAMERA | `+0x228` | f32 | Position Z | `0x009940DE` |  |
| GAMEPLAY CAMERA | `+0x250` | f32 | Field of view | `0x009941C1` |  |
| SCRIPT ENTITY HANDLE POOL | `+0x00` | ptr | Entry array | `0x01EE51B0` | Entity pointer is entry +8. |
| SCRIPT ENTITY HANDLE POOL | `+0x08` | ptr | Tag byte array | `0x01EE51A2` | The resolver compares the tag to the low eight handle bits. |
| SCRIPT ENTITY HANDLE POOL | `+0x10` | i32 | Slot limit | `0x01EE519A` | The slot index comes from the handle shifted right by eight. |
| SCRIPT ENTITY HANDLE POOL | `+0x14` | u32 | Entry stride in bytes | `0x01EE51AC` |  |
| BLIP | `+0x04` | u32 | Existence check | `0x00098DC5` | Zero fails the full validity test. |
| BLIP | `+0x08` | u16 | Handle tag | `0x00098E31` | Compared with the high 16 bits. |
| BLIP | `+0x0A` | u8 | Record format flag | `0x00094B20` | Zero uses compact coordinates and a fallback style. |
| BLIP | `+0x0C` | f32 x 2 | Compact XY | `0x00094B51` | Applies when the format byte is zero. Z returns zero. |
| BLIP | `+0x10` | f32 x 3 | Full XYZ | `0x00094B26` | Applies when the format byte is nonzero. |
| BLIP | `+0x24` | u8 | Exclusion flags | `0x00098DE3` | The existence test checks masks 0x10 and 0x20. |
| BLIP | `+0x40` | i32 | Sprite index | `0x00096CF0` | Full record or fallback style. |
| BLIP | `+0x48` | i32 | Colour | `0x00096550` | Full record or fallback style. |
| BLIP | `+0x58` | f32 | Rotation source | `0x00096D90` | Raw field before any wrapper conversion. |
| BLIP | `+0x5E` | u8 | Type bits | `0x0008DBAD` | The helper shifts the unsigned byte right by one. |
| BLIP | `+0x61` | u8 | Alpha | `0x00095280` |  |
| SCRIPT THREAD | `+0x08` | u32 | Thread ID | `0x00AB1391` | Zero is excluded by the active-thread count. |
| SCRIPT THREAD | `+0x0C` | u32 | Program lookup key | `0x01E22137` | Compared to program +0x58. |
| SCRIPT THREAD | `+0x10` | i32 | Thread state | `0x01E220F2` | WAIT uses 1. Termination sets 2. |
| SCRIPT THREAD | `+0x14` | i32 | Bytecode program counter | `0x01E23EA5` | Byte offset into paged script code. |
| SCRIPT THREAD | `+0x18` | i32 | Frame slot index | `0x01E23EA8` |  |
| SCRIPT THREAD | `+0x1C` | i32 | Stack slot index | `0x01E24177` |  |
| SCRIPT THREAD | `+0x20` | f32 | Timer A | `0x01E263B4` | TIMERA converts to integer. |
| SCRIPT THREAD | `+0x24` | f32 | Timer B | `0x01E263D4` | TIMERB converts to integer. |
| SCRIPT THREAD | `+0x28` | f32 | WAIT countdown | `0x01E24A3C` | Input milliseconds are scaled by 0.001. |
| SCRIPT THREAD | `+0xB0` | ptr | Script stack | `0x01E22189` | Eight-byte cells. |
| SCRIPT THREAD | `+0xD4` | text | Inline script name | `0x00AB13F1` | The field address itself is returned. |
| SCRIPT THREAD | `+0x128` | u32 | Script name hash | `0x00AB1421` | GET_HASH_OF_THIS_SCRIPT_NAME |
| SCRIPT PROGRAM | `+0x10` | ptr | Bytecode page table | `0x01E22238` |  |
| SCRIPT PROGRAM | `+0x18` | u32 | Global block compatibility tag | `0x01E206D6` | Compared against the active block metadata. |
| SCRIPT PROGRAM | `+0x1C` | u32 | Bytecode size in bytes | `0x01E23EFB` |  |
| SCRIPT PROGRAM | `+0x28` | u32 | Packed global descriptor | `0x01E20611` | Index above bit 17. Low 18 bits hold the slot count. |
| SCRIPT PROGRAM | `+0x2C` | u32 | Native entry count | `0x01E20736` |  |
| SCRIPT PROGRAM | `+0x38` | ptr | Global initializer pages | `0x01E20689` | A full source chunk holds 0x4000 eight-byte slots. |
| SCRIPT PROGRAM | `+0x40` | ptr | Native table | `0x01E20745` | Identifiers are resolved to handler pointers on load. |
| SCRIPT PROGRAM | `+0x58` | u32 | Program registry key | `0x01E22173` |  |
| SCRIPT PROGRAM | `+0x5C` | i32 | Program reference count | `0x01E20E38` |  |
| SCRIPT PROGRAM | `+0x60` | ptr | Program name source | `0x01E206E8` | The loader passes this to the block name assignment. |
| SCRIPT PROGRAM | `+0x68` | ptr | String page table | `0x01E203F0` | The STRING opcode indexes 0x4000-byte pages. |
| SCRIPT PROGRAM | `+0x70` | u32 | String data length | `0x01E20455` | Inferred from the 0x4000-byte page calculation. |
| NATIVE CALL CONTEXT | `+0x00` | ptr | Return storage | `0x009F63E0` | Null when no return slots are requested. |
| NATIVE CALL CONTEXT | `+0x08` | u32 | Argument count | `0x01E22931` | The context starts at frame -0xD0. The count is stored at -0xC8. |
| NATIVE CALL CONTEXT | `+0x10` | ptr | Argument slots | `0x01E26A08` | Eight bytes per slot. |
| NATIVE CALL CONTEXT | `+0x18` | u32 | Vector output count | `0x01E26A10` |  |
| NATIVE CALL CONTEXT | `+0x20` | ptr array | Original vector destinations | `0x01E26A14` |  |
| NATIVE CALL CONTEXT | `+0x40` | 16 B each | Vector scratch data | `0x01E26A2F` |  |

## 3. Internal functions (57)

| Group | Function | Start RVA | File offset | Notes |
|---|---|---|---|---|
| SCRIPT GLOBALS AND PROGRAMS | Resolve packed global ID | `0x01E24280` | `0x01E28280` | Unchecked pointer calculation. No direct call found in the traced code. |
| SCRIPT GLOBALS AND PROGRAMS | Test address against live globals | `0x01E24240` | `0x01E28240` | Scans 64 block pointers with their live slot counts. |
| SCRIPT GLOBALS AND PROGRAMS | Test stack or global address | `0x01E240E0` | `0x01E280E0` | Checks a thread stack before testing the global blocks. |
| SCRIPT GLOBALS AND PROGRAMS | Allocate and copy global block | `0x01E20600` | `0x01E24600` | Reads the packed descriptor and installs the new base pointer. |
| SCRIPT GLOBALS AND PROGRAMS | Release program reference | `0x01E20B50` | `0x01E24B50` | Clears block lists when the shared reference count reaches zero. |
| SCRIPT GLOBALS AND PROGRAMS | Relocate and initialize program | `0x01E20260` | `0x01E24260` | One of two observed paths to the block allocator. |
| SCRIPT GLOBALS AND PROGRAMS | Find or load program | `0x01E20CC0` | `0x01E24CC0` | The second observed path to the block allocator. |
| SCRIPT GLOBALS AND PROGRAMS | Read SGV metadata | `0x01E26720` | `0x01E2A720` | Checks the sgv0 file tag, then reads 12-byte records. |
| SCRIPT GLOBALS AND PROGRAMS | Find SGV record by name | `0x01E26840` | `0x01E2A840` | Compares a name hash against record +8. Returns -1 on a miss. |
| SCRIPT GLOBALS AND PROGRAMS | Resolve SGV record index | `0x01E26950` | `0x01E2A950` | Uses the packed ID at record +4. This input is a record index. |
| SCRIPT GLOBALS AND PROGRAMS | Initialize script storage | `0x01E26FE0` | `0x01E2AFE0` | Initializes the registry and the name, thread and SGV containers. |
| INTERPRETER AND THREADS | Dispatch script thread | `0x01E220D0` | `0x01E260D0` | Provides the global table, program, stack and context to the interpreter. |
| INTERPRETER AND THREADS | Run bytecode interpreter | `0x01E221E0` | `0x01E261E0` | The opcode table dispatch is at 0x01E22268. |
| INTERPRETER AND THREADS | Format bytecode instruction | `0x01E21C00` | `0x01E25C00` | Uses the embedded opcode names and operand format strings. |
| INTERPRETER AND THREADS | Read current thread from TLS | `0x01E21B60` | `0x01E25B60` |  |
| INTERPRETER AND THREADS | Read dispatch thread pointer | `0x01E21B80` | `0x01E25B80` |  |
| INTERPRETER AND THREADS | Read thread-local script flag | `0x01E21B90` | `0x01E25B90` |  |
| INTERPRETER AND THREADS | Set thread state to terminated | `0x01E21BB0` | `0x01E25BB0` | Writes state 2 after the optional callback. |
| INTERPRETER AND THREADS | Address a frame slot | `0x01E24170` | `0x01E28170` | Checks frame-relative position against the stack index. |
| INTERPRETER AND THREADS | Address a stack slot | `0x01E24190` | `0x01E28190` | Uses a slot index directly. |
| INTERPRETER AND THREADS | Read thread array count | `0x01E25820` | `0x01E29820` |  |
| INTERPRETER AND THREADS | Get thread pointer by index | `0x01E25830` | `0x01E29830` | The routine does not check the index. |
| INTERPRETER AND THREADS | Count active script threads | `0x00B3D850` | `0x00B41850` | Excludes zero IDs and state 2. |
| INTERPRETER AND THREADS | Fill thread diagnostic record | `0x01E25850` | `0x01E29850` |  |
| INTERPRETER AND THREADS | Get populated diagnostic record | `0x01E259D0` | `0x01E299D0` | 36 bytes per entry. Valid indices are 0 through 255. |
| NATIVE DISPATCH | Register native identifier and handler | `0x01E248E0` | `0x01E288E0` | 6,685 pairs reach this wrapper. |
| NATIVE DISPATCH | Insert into native registry | `0x025B0050` | `0x025B4050` | 58 additional registrations go directly here. |
| NATIVE DISPATCH | Resolve a program native table | `0x01E20730` | `0x01E24730` | Uses the identifiers in the loaded script program. |
| NATIVE DISPATCH | Initialize native registry | `0x01E24700` | `0x01E28700` |  |
| NATIVE DISPATCH | Release native registry buckets | `0x01E24730` | `0x01E28730` |  |
| NATIVE DISPATCH | Register built-in handlers | `0x01E26100` | `0x01E2A100` | 26 direct registrations. |
| NATIVE DISPATCH | Register extra handlers | `0x01E26A60` | `0x01E2AA60` | 32 direct registrations. |
| NATIVE DISPATCH | Prepare vector argument | `0x01E26A00` | `0x01E2AA00` | Converts three eight-byte cells to a temporary vector. |
| SCENE AND MAP HELPERS | Resolve entity handle | `0x01EE5180` | `0x01EE9180` | Index, tag and entry checks precede the object pointer load. |
| SCENE AND MAP HELPERS | Get or allocate entity handle | `0x01EE4FD0` | `0x01EE8FD0` | PLAYER_PED_ID reaches this through 0x00B41D30. |
| SCENE AND MAP HELPERS | Resolve entity model hash | `0x009A5C00` | `0x009A9C00` |  |
| SCENE AND MAP HELPERS | Look up model by hash | `0x01E29800` | `0x01E2D800` |  |
| SCENE AND MAP HELPERS | Find vehicle for ped | `0x00A74FD0` | `0x00A78FD0` |  |
| SCENE AND MAP HELPERS | Get gameplay camera pointer | `0x0037E940` | `0x00382940` |  |
| SCENE AND MAP HELPERS | Get final camera orientation source | `0x0037E240` | `0x00382240` |  |
| SCENE AND MAP HELPERS | Get final camera position | `0x0037E590` | `0x00382590` |  |
| SCENE AND MAP HELPERS | Get final camera field of view | `0x0037E610` | `0x00382610` |  |
| SCENE AND MAP HELPERS | Read display safe zone size | `0x0007E6D0` | `0x000826D0` |  |
| SCENE AND MAP HELPERS | Resolve blip handle | `0x00098E10` | `0x0009CE10` | Checks a 16-bit index and tag. |
| SCENE AND MAP HELPERS | Check blip existence | `0x00098D90` | `0x0009CD90` | Additional state and flag tests. |
| SCENE AND MAP HELPERS | Get blip by slot | `0x0008D750` | `0x00091750` |  |
| SCENE AND MAP HELPERS | Read compact or full blip coordinates | `0x00094B20` | `0x00098B20` |  |
| SCENE AND MAP HELPERS | Find next matching blip | `0x009D6BD0` | `0x009DABD0` |  |
| SCENE AND MAP HELPERS | Query current waypoint state | `0x0009D000` | `0x000A1000` |  |
| SCENE AND MAP HELPERS | Read version data | `0x0002D190` | `0x00031190` | Reads common:/data/version.txt. |
| VEHICLE HELPERS | Read engine health | `0x0125AFF0` | `0x0125EFF0` | The input is the vehicle subobject at +0x3F0. |
| VEHICLE HELPERS | Select wheel type | `0x00590DC0` | `0x00594DC0` | Handles the model fallback. |
| VEHICLE HELPERS | Read primary livery | `0x0133E2C0` | `0x013422C0` |  |
| VEHICLE HELPERS | Read secondary livery | `0x0133E3B0` | `0x013423B0` |  |
| VEHICLE HELPERS | Decode plate symbols | `0x00B7DF50` | `0x00B81F50` |  |
| VEHICLE HELPERS | Read packed primary RGB | `0x00B7CB80` | `0x00B80B80` |  |
| VEHICLE HELPERS | Read packed secondary RGB | `0x00B7CBA0` | `0x00B80BA0` |  |

## 4. Engine global data locations (139)

| Group | RVA | Sec | Type | Label | Site | Source | Notes |
|---|---|---|---|---|---|---|---|
| SCRIPT GLOBALS | `0x03E0CFB8` | BSS | ptr[64] | Global block pointers | `0x01E24296` | 0x01E24280 | Each slot holds a block base. The array itself starts here. |
| SCRIPT GLOBALS | `0x03E0D1B8` | BSS | u32[64] | Live slot counts | `0x01E24249` | 0x01E24240 | A count is measured in eight-byte slots. |
| SCRIPT GLOBALS | `0x03E0D2C0` | BSS | 8 B x 64 | Block name entries | `0x01E270B3` | 0x01E26FE0 | Program name storage. The loader reaches this array through a relocation at 0x0311A6F8. |
| SCRIPT GLOBALS | `0x03E10180` | BSS | u32[64] | Block compatibility tags | `0x01E206DA` | 0x01E20600 | Program +0x18 copied per block and compared during load. Exact tag meaning is inferred. |
| SCRIPT GLOBALS | `0x03E10138` | BSS | object | Global block allocator | `0x01E2063A` | 0x01E20600 | Allocation and release routines receive this address. |
| SCRIPT GLOBALS | `0x03E10280` | BSS | u32 | Program reference count | `0x01E20498` | 0x01E20260 | Shared lifetime counter. Zero triggers block cleanup. |
| SCRIPT GLOBALS | `0x03E0F8F8` | BSS | ptr | SGV record storage | `0x01E26950` | 0x01E26950 | A pointer to the optional 12-byte descriptor records. |
| SCRIPT GLOBALS | `0x03E0F900` | BSS | u16 | SGV record count | `0x01E26907` | 0x01E26840 |  |
| SCRIPT GLOBALS | `0x03E0F902` | BSS | u16 | SGV capacity | `0x01E267AD` | 0x01E26720 |  |
| SCRIPT RUNTIME | `0x03E0F910` | BSS | ptr[256] | Native registration buckets | `0x01E248E6` | 0x01E248E0 | The registration routine indexes the table by the low byte of the identifier. |
| SCRIPT RUNTIME | `0x030EB640` | RW | ptr[256] | VM opcode dispatch | `0x01E22268` | 0x01E221E0 | Use the ELF relocation addends for static targets. |
| SCRIPT RUNTIME | `0x03E0C958` | BSS | object | Script program registry | `0x01E2214E` | 0x01E220D0 | 32 bucket heads at +1. Chain bytes at +0x21 and record pointers at +0xD8. |
| SCRIPT RUNTIME | `0x03E0CFB0` | BSS | object | Program registry lock | `0x01E2213B` | 0x01E220D0 |  |
| SCRIPT RUNTIME | `0x03E0F8D8` | BSS | ptr | Script thread array | `0x01E25832` | 0x01E25830 | Pointer to pointer array. Check the count before indexing. |
| SCRIPT RUNTIME | `0x03E0F8E0` | BSS | u16 | Thread array count | `0x01E25820` | 0x01E25820 | Includes inactive slots. |
| SCRIPT RUNTIME | `0x03E0F8E2` | BSS | u16 | Thread array capacity | `0x01E24886` | 0x01E24880 | Inferred from container layout and cleanup. |
| SCRIPT RUNTIME | `0x03E102A0` | BSS | ptr | Active thread during dispatch | `0x01E21B80` | 0x01E21B80 | Saved and restored around VM execution. May be null. |
| SCRIPT RUNTIME | `0x03E10120` | BSS | ptr | Last dispatch name pointer | `0x01E220E8` | 0x01E220D0 | Assigned thread +0xD4 on entry. Lifetime depends on that thread. |
| SCRIPT RUNTIME | `0x0311A700` | RW | i64 | Current thread TLS displacement | `0x01E21B60` | 0x01E21B60 | The on-disk value is -0xB8. This slot holds a signed offset from FS:[0]. |
| SCRIPT RUNTIME | `0x0311A708` | RW | i64 | Script flag TLS displacement | `0x01E21B90` | 0x01E21B90 | The on-disk value is -0xB0. Thread-local byte. |
| SCRIPT RUNTIME | `0x03E0D4D4` | BSS | 36 B x 256 | Thread diagnostic records | `0x01E259DF` | 0x01E259D0 | Entry +0x21 is the populated flag. These are snapshots. |
| SCRIPT RUNTIME | `0x030EBE90` | RW | ptr[131] | VM opcode names | `0x01E21C3A` | 0x01E21C00 | The embedded formatter uses these names. Indices 0 through 130 have nonempty labels. |
| SCRIPT RUNTIME | `0x030EC2B0` | RW | ptr[131] | VM operand formats | `0x01E21C53` | 0x01E21C00 | One format string per named opcode. |
| SCRIPT RUNTIME | `0x03E0D4C8` | BSS | ptr | Last loaded block name | `0x01E206EC` | 0x01E20600 | A copy of the name source at program +0x60. |
| PLAYER AND SCENE | `0x03278708` | BSS | ptr | Local ped owner | `0x00AAB009` | PLAYER_PED_ID | Read the owner pointer, then its +0x08 pointer for the local ped. |
| PLAYER AND SCENE | `0x03EB2BE0` | BSS | ptr | Script entity handle pool | `0x01EE5190` | 0x01EE5180 | The resolver checks both the slot index and the tag byte. |
| PLAYER AND SCENE | `0x03E11168` | BSS | object | Model table | `0x009A5C9E` | 0x009A5C00 | The model getter checks the capacity and occupancy bitmap before using the record. |
| PLAYER AND SCENE | `0x03E111A8` | BSS | object | Model hash lookup | `0x01E29800` | 0x01E29800 | The lookup uses a 16-bit bucket count at +0x28. |
| PLAYER AND SCENE | `0x031E33F8` | BSS | ptr | Gameplay camera | `0x0037E940` | GET_GAMEPLAY_CAM_COORD | Object fields start at the dereferenced pointer. |
| PLAYER AND SCENE | `0x03227AA0` | BSS | ptr | Vehicle plate and tint data | `0x00B1F2E3` | GET_NUMBER_OF_VEHICLE_NUMBER_PLATES | The plate and tint queries use separate offsets on this object. |
| PLAYER AND SCENE | `0x03543F6C` | BSS | char[9] | Decoded plate buffer | `0x00B7DFEF` | 0x00B7DF50 | Shared temporary buffer returned by the plate decoder. |
| PLAYER AND SCENE | `0x02EF1250` | RW | i32 | Maximum wanted level | `0x00AAA8E3` | GET_MAX_WANTED_LEVEL |  |
| PLAYER AND SCENE | `0x0352319C` | BSS | i32 | Displayed override level | `0x009F85A3` | GET_FAKE_WANTED_LEVEL |  |
| PLAYER AND SCENE | `0x03221D88` | BSS | i32 | Time to escape | `0x00AAA093` | GET_WANTED_LEVEL_TIME_TO_ESCAPE |  |
| PLAYER AND SCENE | `0x035192EA` | BSS | u8 | Animal form flag | `0x009FAE53` | GET_IS_PLAYER_IN_ANIMAL_FORM |  |
| PLAYER AND SCENE | `0x035192D1` | BSS | u8 | Random event flag | `0x009F58D3` | GET_RANDOM_EVENT_FLAG |  |
| PLAYER AND SCENE | `0x035192D0` | BSS | u8 | Mission flag | `0x00B412C0` | GET_MISSION_FLAG |  |
| PLAYER AND SCENE | `0x035091AD` | BSS | u8 | Interior scene flag | `0x009E82C3` | IS_INTERIOR_SCENE |  |
| PLAYER AND SCENE | `0x0329B498` | BSS | i32 | Hair tint count | `0x00A969C3` | GET_NUM_PED_HAIR_TINTS |  |
| PLAYER AND SCENE | `0x0329B49C` | BSS | i32 | Makeup tint count | `0x00A969D3` | GET_NUM_PED_MAKEUP_TINTS |  |
| TIMING AND CLOCK | `0x03EB3420` | BSS | u32 | Game timer in ms | `0x009F63E3` | GET_GAME_TIMER |  |
| TIMING AND CLOCK | `0x03EB3424` | BSS | u32 | Frame counter | `0x009F6433` | GET_FRAME_COUNT |  |
| TIMING AND CLOCK | `0x03EB342C` | BSS | f32 | Frame time | `0x009F63F3` | GET_FRAME_TIME |  |
| TIMING AND CLOCK | `0x03EB33F4` | BSS | f32 | System time step | `0x009F6413` | GET_SYSTEM_TIME_STEP |  |
| TIMING AND CLOCK | `0x02F6EFB8` | RW | f32 | Script time step | `0x01E26443` | TIMESTEP |  |
| TIMING AND CLOCK | `0x0321D740` | BSS | i32 | Milliseconds per game minute | `0x00996AD3` | GET_MILLISECONDS_PER_GAME_MINUTE |  |
| TIMING AND CLOCK | `0x0321D744` | BSS | i32 | Day of week | `0x00996A93` | GET_CLOCK_DAY_OF_WEEK |  |
| TIMING AND CLOCK | `0x0321D748` | BSS | i32 | Day of month | `0x00996AA3` | GET_CLOCK_DAY_OF_MONTH |  |
| TIMING AND CLOCK | `0x0321D74C` | BSS | i32 | Month | `0x00996AB3` | GET_CLOCK_MONTH |  |
| TIMING AND CLOCK | `0x0321D750` | BSS | i32 | Year | `0x00996AC3` | GET_CLOCK_YEAR |  |
| TIMING AND CLOCK | `0x0321D754` | BSS | i32 | Hour | `0x00996A43` | GET_CLOCK_HOURS |  |
| TIMING AND CLOCK | `0x0321D758` | BSS | i32 | Minute | `0x00996A53` | GET_CLOCK_MINUTES |  |
| TIMING AND CLOCK | `0x0321D75C` | BSS | i32 | Second | `0x00996A63` | GET_CLOCK_SECONDS |  |
| TIMING AND CLOCK | `0x02F71594` | RW | f32 | Requested time scale | `0x009F57C8` | SET_TIME_SCALE |  |
| TIMING AND CLOCK | `0x02F71588` | RW | f32 | Clamped time scale | `0x009F57EA` | SET_TIME_SCALE |  |
| RENDERED CAMERA AND SCREEN | `0x031E32D0` | BSS | basis | Camera rotation source | `0x0037E240` | GET_FINAL_RENDERED_CAM_ROT | The rotation helper converts this basis into angles. |
| RENDERED CAMERA AND SCREEN | `0x031E3300` | BSS | f32 x 3 | Final position XYZ | `0x0037E590` | GET_FINAL_RENDERED_CAM_COORD |  |
| RENDERED CAMERA AND SCREEN | `0x031E3330` | BSS | f32 | Final field of view | `0x0037E610` | GET_FINAL_RENDERED_CAM_FOV |  |
| RENDERED CAMERA AND SCREEN | `0x031E3334` | BSS | f32 | Near clip | `0x0037E5D0` | GET_FINAL_RENDERED_CAM_NEAR_CLIP |  |
| RENDERED CAMERA AND SCREEN | `0x031E3338` | BSS | f32 | Far clip | `0x0037E5E0` | GET_FINAL_RENDERED_CAM_FAR_CLIP |  |
| RENDERED CAMERA AND SCREEN | `0x031E3314` | BSS | f32 | Near depth of field | `0x0037E5F0` | GET_FINAL_RENDERED_CAM_NEAR_DOF |  |
| RENDERED CAMERA AND SCREEN | `0x031E3318` | BSS | f32 | Far depth of field | `0x0037E600` | GET_FINAL_RENDERED_CAM_FAR_DOF |  |
| RENDERED CAMERA AND SCREEN | `0x031E338C` | BSS | f32 | Motion blur strength | `0x0037E620` | GET_FINAL_RENDERED_CAM_MOTION_BLUR_STRENGTH |  |
| RENDERED CAMERA AND SCREEN | `0x02ED76E8` | RW | f32 | First-person aim zoom | `0x009951D3` | GET_FIRST_PERSON_AIM_CAM_ZOOM_FACTOR |  |
| RENDERED CAMERA AND SCREEN | `0x02ED2A6C` | RW | f32 | Safe zone size | `0x0007E6D0` | GET_SAFE_ZONE_SIZE |  |
| RENDERED CAMERA AND SCREEN | `0x031E4190` | BSS | u8 | Widescreen borders active | `0x009940B3` | ARE_WIDESCREEN_BORDERS_ACTIVE |  |
| RENDERED CAMERA AND SCREEN | `0x032B6EB1` | BSS | u8 | Night vision request | `0x009CDC53` | GET_REQUESTINGNIGHTVISION |  |
| RENDERED CAMERA AND SCREEN | `0x033B19DC` | BSS | u8 | See-through effect active | `0x009CE6D3` | GET_USINGSEETHROUGH |  |
| RENDERED CAMERA AND SCREEN | `0x02F0A7D0` | RW | f32 | Motion blur velocity scale | `0x009CE8E3` | GET_MOTIONBLUR_MAX_VEL_SCALER |  |
| RENDERED CAMERA AND SCREEN | `0x03383DC0` | BSS | i32 | Actual width | `0x009CDB50` | GET_ACTUAL_SCREEN_RESOLUTION | The separate GET_SCREEN_RESOLUTION handler uses fixed 1280 by 720 constants. |
| RENDERED CAMERA AND SCREEN | `0x03383DC4` | BSS | i32 | Actual height | `0x009CDB66` | GET_ACTUAL_SCREEN_RESOLUTION |  |
| WEATHER AND LIGHTING | `0x0321D474` | BSS | i32 | Previous weather index | `0x009F5B80` | GET_PREV_WEATHER_TYPE_HASH_NAME | The hash is read at 0x0321B9C8 + index * 0xC4 + 4. |
| WEATHER AND LIGHTING | `0x0321D478` | BSS | i32 | Next weather index | `0x009F5BA0` | GET_NEXT_WEATHER_TYPE_HASH_NAME | The same hash lookup applies. |
| WEATHER AND LIGHTING | `0x0321D4A4` | BSS | f32 | Rain level | `0x009F6273` | GET_RAIN_LEVEL |  |
| WEATHER AND LIGHTING | `0x0321D4A8` | BSS | f32 | Snow level | `0x009F62B3` | GET_SNOW_LEVEL |  |
| WEATHER AND LIGHTING | `0x0321D4BC` | BSS | f32 | Wind speed | `0x009F61A3` | GET_WIND_SPEED |  |
| WEATHER AND LIGHTING | `0x0321D558` | BSS | f32 | Wind direction input | `0x009F61EE` | GET_WIND_DIRECTION | The getter computes a vector from this scalar. |
| WEATHER AND LIGHTING | `0x02F57E58` | RW | f32 | Cloud alpha | `0x009F63C3` | GET_CLOUDS_ALPHA |  |
| WEATHER AND LIGHTING | `0x035D6010` | BSS | i32 | Timecycle modifier | `0x009D0913` | GET_TIMECYCLE_MODIFIER_INDEX |  |
| WEATHER AND LIGHTING | `0x035D6018` | BSS | i32 | Timecycle transition | `0x009D0933` | GET_TIMECYCLE_TRANSITION_MODIFIER_INDEX |  |
| WEATHER AND LIGHTING | `0x035D6024` | BSS | u8 | Timecycle transition out | `0x009D0953` | GET_IS_TIMECYCLE_TRANSITIONING_OUT |  |
| WEATHER AND LIGHTING | `0x035D603C` | BSS | i32 | Extra timecycle modifier | `0x009D0C53` | GET_EXTRA_TCMODIFIER |  |
| WEATHER AND LIGHTING | `0x0321D47C` | BSS | u32 | Weather blend bits | `0x009F5E00` | GET_CURR_WEATHER_STATE | The upper 32 bits of the 64-bit read at +0x1AB0 go to the third output. |
| HUD, MENUS AND PREFERENCES | `0x0354127C` | BSS | u8 | HUD visibility | `0x009E1173` | IS_HUD_HIDDEN | The hidden query XORs this byte with 1. |
| HUD, MENUS AND PREFERENCES | `0x03541281` | BSS | u8 | Radar visibility | `0x009E1193` | IS_RADAR_HIDDEN | The hidden query XORs this byte with 1. |
| HUD, MENUS AND PREFERENCES | `0x03131FF1` | BSS | u8 | Minimap rendering | `0x009E11B3` | IS_MINIMAP_RENDERING |  |
| HUD, MENUS AND PREFERENCES | `0x0313D518` | BSS | i32 | HUD preference | `0x009E1043` | IS_HUD_PREFERENCE_SWITCHED_ON | Nonzero is on. |
| HUD, MENUS AND PREFERENCES | `0x0313D514` | BSS | i32 | Radar preference | `0x009E1063` | IS_RADAR_PREFERENCE_SWITCHED_ON | Nonzero is on. |
| HUD, MENUS AND PREFERENCES | `0x0313D510` | BSS | i32 | Subtitle preference | `0x009E1083` | IS_SUBTITLE_PREFERENCE_SWITCHED_ON | Nonzero is on. |
| HUD, MENUS AND PREFERENCES | `0x0313D52C` | BSS | i32 | Selected language code | `0x009E9E00` | GET_CURRENT_LANGUAGE | The getter checks its range. |
| HUD, MENUS AND PREFERENCES | `0x0313D4B4` | BSS | i32 | Look inversion | `0x00A6B103` | IS_LOOK_INVERTED |  |
| HUD, MENUS AND PREFERENCES | `0x0313D4B0` | BSS | i32 | Local aim setting | `0x00A6B133` | GET_LOCAL_PLAYER_AIM_STATE |  |
| HUD, MENUS AND PREFERENCES | `0x0313D748` | BSS | i32 | Alternate handbrake setting | `0x00A6B153` | GET_IS_USING_ALTERNATE_HANDBRAKE |  |
| HUD, MENUS AND PREFERENCES | `0x0313D74C` | BSS | i32 | Alternate drive-by setting | `0x00A6B173` | GET_IS_USING_ALTERNATE_DRIVEBY |  |
| HUD, MENUS AND PREFERENCES | `0x0313D55C` | BSS | i32 | Movement while zoomed | `0x00A6B193` | GET_ALLOW_MOVEMENT_WHILE_ZOOMED |  |
| HUD, MENUS AND PREFERENCES | `0x0313D6C4` | BSS | i32 | Third-person cover setting | `0x00AAB623` | GET_IS_USING_FPS_THIRD_PERSON_COVER |  |
| HUD, MENUS AND PREFERENCES | `0x031319AB` | BSS | u8 | Clear waypoint on arrival | `0x009E3223` | GET_WAYPOINT_CLEAR_ON_ARRIVAL_MODE |  |
| HUD, MENUS AND PREFERENCES | `0x0313C88B` | BSS | u8 | Pause map interior mode | `0x009E3593` | IS_PAUSEMAP_IN_INTERIOR_MODE |  |
| HUD, MENUS AND PREFERENCES | `0x0313DA4C` | BSS | u8 | Menu navigation flag | `0x009E56B3` | IS_NAVIGATING_MENU_CONTENT |  |
| HUD, MENUS AND PREFERENCES | `0x0313D832` | BSS | u8 | Menu trigger flag | `0x009E56C3` | HAS_MENU_TRIGGER_EVENT_OCCURRED |  |
| HUD, MENUS AND PREFERENCES | `0x0313D833` | BSS | u8 | Menu layout change flag | `0x009E56D3` | HAS_MENU_LAYOUT_CHANGED_EVENT_OCCURRED |  |
| HUD, MENUS AND PREFERENCES | `0x0352C9C4` | BSS | i32 | Current in-game web page | `0x009E4BA3` | GET_CURRENT_WEBPAGE_ID |  |
| HUD, MENUS AND PREFERENCES | `0x0352C9C8` | BSS | i32 | Current in-game website | `0x009E4BB3` | GET_CURRENT_WEBSITE_ID |  |
| HUD, MENUS AND PREFERENCES | `0x0352C9D0` | BSS | i32[20] | UI ActionScript flags | `0x009E4BCD` | GET_GLOBAL_ACTIONSCRIPT_FLAG | The getter bounds the index to 0 through 19. Separate from script VM globals. |
| STREAMING, SAVES AND PLAYBACK | `0x03EB9B64` | BSS | i32 | Streaming request count | `0x00AD9CE3` | GET_NUMBER_OF_STREAMING_REQUESTS |  |
| STREAMING, SAVES AND PLAYBACK | `0x0350510D` | BSS | u8 | New scene load active | `0x00ADA433` | IS_NEW_LOAD_SCENE_ACTIVE |  |
| STREAMING, SAVES AND PLAYBACK | `0x03509410` | BSS | u8 | Streaming volume active | `0x00ADA2D3` | IS_STREAMVOL_ACTIVE |  |
| STREAMING, SAVES AND PLAYBACK | `0x03501A50` | BSS | i32 | Player switch type | `0x00ADA5F3` | GET_PLAYER_SWITCH_TYPE |  |
| STREAMING, SAVES AND PLAYBACK | `0x03501B34` | BSS | i32 | Player switch state | `0x00ADA663` | GET_PLAYER_SWITCH_STATE |  |
| STREAMING, SAVES AND PLAYBACK | `0x03501C38` | BSS | i32 | Short switch state | `0x00ADA683` | GET_PLAYER_SHORT_SWITCH_STATE |  |
| STREAMING, SAVES AND PLAYBACK | `0x03501B30` | BSS | i32 | Switch jump cut index | `0x00ADA6C3` | GET_PLAYER_SWITCH_JUMP_CUT_INDEX |  |
| STREAMING, SAVES AND PLAYBACK | `0x035019F4` | BSS | f32 | Level-of-detail scale | `0x00ADABB3` | GET_LODSCALE |  |
| STREAMING, SAVES AND PLAYBACK | `0x031A27DC` | BSS | i32 | Data set selector | `0x009876C3` | HAS_LOADED_SP_DATA_SET | The SP check compares against 0. The MP check compares against 2. |
| STREAMING, SAVES AND PLAYBACK | `0x02ED0A54` | RW | u8 | Initial loading screen | `0x009D2C23` | GET_IS_INITIAL_LOADING_SCREEN_ACTIVE |  |
| STREAMING, SAVES AND PLAYBACK | `0x035412CC` | BSS | u8 | No loading screen flag | `0x00AB1593` | GET_NO_LOADING_SCREEN |  |
| STREAMING, SAVES AND PLAYBACK | `0x0313D418` | BSS | i32 | Manual save status | `0x009F77A3` | GET_STATUS_OF_MANUAL_SAVE |  |
| STREAMING, SAVES AND PLAYBACK | `0x0313D530` | BSS | i32 | Autosave preference | `0x009F8033` | GET_IS_AUTO_SAVE_OFF | The native reports off when this value is zero. |
| STREAMING, SAVES AND PLAYBACK | `0x03519838` | BSS | u8 | Autosave request | `0x009F8083` | HAS_CODE_REQUESTED_AUTOSAVE |  |
| STREAMING, SAVES AND PLAYBACK | `0x035197C4` | BSS | i32 | Replay mission ID | `0x009F8103` | GET_REPLAY_STAT_MISSION_ID |  |
| STREAMING, SAVES AND PLAYBACK | `0x035197C8` | BSS | i32 | Replay mission type | `0x009F8113` | GET_REPLAY_STAT_MISSION_TYPE |  |
| STREAMING, SAVES AND PLAYBACK | `0x0313CAB0` | BSS | u8 | Credits running | `0x009F7803` | ARE_CREDITS_RUNNING |  |
| STREAMING, SAVES AND PLAYBACK | `0x031D650E` | BSS | u8 | Phone radio active | `0x009843B3` | IS_MOBILE_PHONE_RADIO_ACTIVE |  |
| STREAMING, SAVES AND PLAYBACK | `0x031D6854` | BSS | i32 | Unlocked station count | `0x00984DC3` | GET_NUM_UNLOCKED_RADIO_STATIONS |  |
| STREAMING, SAVES AND PLAYBACK | `0x031D0B0A` | BSS | u8 | Mission complete audio ready | `0x00986773` | IS_MISSION_COMPLETE_READY_FOR_UI |  |
| STREAMING, SAVES AND PLAYBACK | `0x03852164` | BSS | i32 | TV channel | `0x009D1BC3` | GET_TV_CHANNEL |  |
| STREAMING, SAVES AND PLAYBACK | `0x03852210` | BSS | f32 | TV volume | `0x009D1BE3` | GET_TV_VOLUME |  |
| VERSION DATA | `0x03125920` | BSS | text | Version number | `0x0002D243` | 0x0002D190 |  |
| VERSION DATA | `0x03125940` | BSS | text | Numeric version string | `0x0002D287` | 0x0002D190 |  |
| VERSION DATA | `0x03125960` | BSS | text | Online version number | `0x0002D2C9` | 0x0002D190 |  |
| VERSION DATA | `0x03125980` | BSS | text | Install version number | `0x0002D2FD` | 0x0002D190 |  |
| VERSION DATA | `0x031259A0` | BSS | i32 | Save format version | `0x0002D331` | 0x0002D190 |  |
| VERSION DATA | `0x03125EF0` | BSS | text | Formatted build name | `0x0002D366` | 0x0002D190 |  |
| MAP AND BLIPS | `0x03132030` | BSS | ptr[1700] | Blip pointer table | `0x00098E1E` | GET_BLIP_INFO_ID_COORD | The handle resolver accepts indices 0 through 0x6A3 and checks a 16-bit tag. |
| MAP AND BLIPS | `0x03135550` | BSS | i32 | Blip iteration limit | `0x009D6BEC` | 0x009D6BD0 | Upper bound used by the search loop. |
| MAP AND BLIPS | `0x0352CA20` | BSS | i32 | Blip iterator cursor | `0x009E1F8F` | GET_FIRST_BLIP_INFO_ID | Reset by the first-blip query. |
| MAP AND BLIPS | `0x02ED0D68` | RW | i32 | Fallback blip index | `0x00098D80` | 0x00098D80 |  |
| MAP AND BLIPS | `0x03131AB0` | BSS | u8 | Main player blip flag | `0x0009B0C5` | GET_MAIN_PLAYER_BLIP_ID |  |
| MAP AND BLIPS | `0x03131AB4` | BSS | u32 | Main player blip handle | `0x0009B0D1` | GET_MAIN_PLAYER_BLIP_ID |  |
| MAP AND BLIPS | `0x031319B0` | BSS | 24 B each | Waypoint records | `0x0009D06E` | IS_WAYPOINT_ACTIVE | The query reads record +4 after selecting the player context. |

## 5. Script global blocks (64)

| Block | First ID | Last ID | Pointer cell | Count cell | Name cell | Tag cell |
|---|---|---|---|---|---|---|
| 00 | 0 | 262143 | `0x03E0CFB8` | `0x03E0D1B8` | `0x03E0D2C0` | `0x03E10180` |
| 01 | 262144 | 524287 | `0x03E0CFC0` | `0x03E0D1BC` | `0x03E0D2C8` | `0x03E10184` |
| 02 | 524288 | 786431 | `0x03E0CFC8` | `0x03E0D1C0` | `0x03E0D2D0` | `0x03E10188` |
| 03 | 786432 | 1048575 | `0x03E0CFD0` | `0x03E0D1C4` | `0x03E0D2D8` | `0x03E1018C` |
| 04 | 1048576 | 1310719 | `0x03E0CFD8` | `0x03E0D1C8` | `0x03E0D2E0` | `0x03E10190` |
| 05 | 1310720 | 1572863 | `0x03E0CFE0` | `0x03E0D1CC` | `0x03E0D2E8` | `0x03E10194` |
| 06 | 1572864 | 1835007 | `0x03E0CFE8` | `0x03E0D1D0` | `0x03E0D2F0` | `0x03E10198` |
| 07 | 1835008 | 2097151 | `0x03E0CFF0` | `0x03E0D1D4` | `0x03E0D2F8` | `0x03E1019C` |
| 08 | 2097152 | 2359295 | `0x03E0CFF8` | `0x03E0D1D8` | `0x03E0D300` | `0x03E101A0` |
| 09 | 2359296 | 2621439 | `0x03E0D000` | `0x03E0D1DC` | `0x03E0D308` | `0x03E101A4` |
| 10 | 2621440 | 2883583 | `0x03E0D008` | `0x03E0D1E0` | `0x03E0D310` | `0x03E101A8` |
| 11 | 2883584 | 3145727 | `0x03E0D010` | `0x03E0D1E4` | `0x03E0D318` | `0x03E101AC` |
| 12 | 3145728 | 3407871 | `0x03E0D018` | `0x03E0D1E8` | `0x03E0D320` | `0x03E101B0` |
| 13 | 3407872 | 3670015 | `0x03E0D020` | `0x03E0D1EC` | `0x03E0D328` | `0x03E101B4` |
| 14 | 3670016 | 3932159 | `0x03E0D028` | `0x03E0D1F0` | `0x03E0D330` | `0x03E101B8` |
| 15 | 3932160 | 4194303 | `0x03E0D030` | `0x03E0D1F4` | `0x03E0D338` | `0x03E101BC` |
| 16 | 4194304 | 4456447 | `0x03E0D038` | `0x03E0D1F8` | `0x03E0D340` | `0x03E101C0` |
| 17 | 4456448 | 4718591 | `0x03E0D040` | `0x03E0D1FC` | `0x03E0D348` | `0x03E101C4` |
| 18 | 4718592 | 4980735 | `0x03E0D048` | `0x03E0D200` | `0x03E0D350` | `0x03E101C8` |
| 19 | 4980736 | 5242879 | `0x03E0D050` | `0x03E0D204` | `0x03E0D358` | `0x03E101CC` |
| 20 | 5242880 | 5505023 | `0x03E0D058` | `0x03E0D208` | `0x03E0D360` | `0x03E101D0` |
| 21 | 5505024 | 5767167 | `0x03E0D060` | `0x03E0D20C` | `0x03E0D368` | `0x03E101D4` |
| 22 | 5767168 | 6029311 | `0x03E0D068` | `0x03E0D210` | `0x03E0D370` | `0x03E101D8` |
| 23 | 6029312 | 6291455 | `0x03E0D070` | `0x03E0D214` | `0x03E0D378` | `0x03E101DC` |
| 24 | 6291456 | 6553599 | `0x03E0D078` | `0x03E0D218` | `0x03E0D380` | `0x03E101E0` |
| 25 | 6553600 | 6815743 | `0x03E0D080` | `0x03E0D21C` | `0x03E0D388` | `0x03E101E4` |
| 26 | 6815744 | 7077887 | `0x03E0D088` | `0x03E0D220` | `0x03E0D390` | `0x03E101E8` |
| 27 | 7077888 | 7340031 | `0x03E0D090` | `0x03E0D224` | `0x03E0D398` | `0x03E101EC` |
| 28 | 7340032 | 7602175 | `0x03E0D098` | `0x03E0D228` | `0x03E0D3A0` | `0x03E101F0` |
| 29 | 7602176 | 7864319 | `0x03E0D0A0` | `0x03E0D22C` | `0x03E0D3A8` | `0x03E101F4` |
| 30 | 7864320 | 8126463 | `0x03E0D0A8` | `0x03E0D230` | `0x03E0D3B0` | `0x03E101F8` |
| 31 | 8126464 | 8388607 | `0x03E0D0B0` | `0x03E0D234` | `0x03E0D3B8` | `0x03E101FC` |
| 32 | 8388608 | 8650751 | `0x03E0D0B8` | `0x03E0D238` | `0x03E0D3C0` | `0x03E10200` |
| 33 | 8650752 | 8912895 | `0x03E0D0C0` | `0x03E0D23C` | `0x03E0D3C8` | `0x03E10204` |
| 34 | 8912896 | 9175039 | `0x03E0D0C8` | `0x03E0D240` | `0x03E0D3D0` | `0x03E10208` |
| 35 | 9175040 | 9437183 | `0x03E0D0D0` | `0x03E0D244` | `0x03E0D3D8` | `0x03E1020C` |
| 36 | 9437184 | 9699327 | `0x03E0D0D8` | `0x03E0D248` | `0x03E0D3E0` | `0x03E10210` |
| 37 | 9699328 | 9961471 | `0x03E0D0E0` | `0x03E0D24C` | `0x03E0D3E8` | `0x03E10214` |
| 38 | 9961472 | 10223615 | `0x03E0D0E8` | `0x03E0D250` | `0x03E0D3F0` | `0x03E10218` |
| 39 | 10223616 | 10485759 | `0x03E0D0F0` | `0x03E0D254` | `0x03E0D3F8` | `0x03E1021C` |
| 40 | 10485760 | 10747903 | `0x03E0D0F8` | `0x03E0D258` | `0x03E0D400` | `0x03E10220` |
| 41 | 10747904 | 11010047 | `0x03E0D100` | `0x03E0D25C` | `0x03E0D408` | `0x03E10224` |
| 42 | 11010048 | 11272191 | `0x03E0D108` | `0x03E0D260` | `0x03E0D410` | `0x03E10228` |
| 43 | 11272192 | 11534335 | `0x03E0D110` | `0x03E0D264` | `0x03E0D418` | `0x03E1022C` |
| 44 | 11534336 | 11796479 | `0x03E0D118` | `0x03E0D268` | `0x03E0D420` | `0x03E10230` |
| 45 | 11796480 | 12058623 | `0x03E0D120` | `0x03E0D26C` | `0x03E0D428` | `0x03E10234` |
| 46 | 12058624 | 12320767 | `0x03E0D128` | `0x03E0D270` | `0x03E0D430` | `0x03E10238` |
| 47 | 12320768 | 12582911 | `0x03E0D130` | `0x03E0D274` | `0x03E0D438` | `0x03E1023C` |
| 48 | 12582912 | 12845055 | `0x03E0D138` | `0x03E0D278` | `0x03E0D440` | `0x03E10240` |
| 49 | 12845056 | 13107199 | `0x03E0D140` | `0x03E0D27C` | `0x03E0D448` | `0x03E10244` |
| 50 | 13107200 | 13369343 | `0x03E0D148` | `0x03E0D280` | `0x03E0D450` | `0x03E10248` |
| 51 | 13369344 | 13631487 | `0x03E0D150` | `0x03E0D284` | `0x03E0D458` | `0x03E1024C` |
| 52 | 13631488 | 13893631 | `0x03E0D158` | `0x03E0D288` | `0x03E0D460` | `0x03E10250` |
| 53 | 13893632 | 14155775 | `0x03E0D160` | `0x03E0D28C` | `0x03E0D468` | `0x03E10254` |
| 54 | 14155776 | 14417919 | `0x03E0D168` | `0x03E0D290` | `0x03E0D470` | `0x03E10258` |
| 55 | 14417920 | 14680063 | `0x03E0D170` | `0x03E0D294` | `0x03E0D478` | `0x03E1025C` |
| 56 | 14680064 | 14942207 | `0x03E0D178` | `0x03E0D298` | `0x03E0D480` | `0x03E10260` |
| 57 | 14942208 | 15204351 | `0x03E0D180` | `0x03E0D29C` | `0x03E0D488` | `0x03E10264` |
| 58 | 15204352 | 15466495 | `0x03E0D188` | `0x03E0D2A0` | `0x03E0D490` | `0x03E10268` |
| 59 | 15466496 | 15728639 | `0x03E0D190` | `0x03E0D2A4` | `0x03E0D498` | `0x03E1026C` |
| 60 | 15728640 | 15990783 | `0x03E0D198` | `0x03E0D2A8` | `0x03E0D4A0` | `0x03E10270` |
| 61 | 15990784 | 16252927 | `0x03E0D1A0` | `0x03E0D2AC` | `0x03E0D4A8` | `0x03E10274` |
| 62 | 16252928 | 16515071 | `0x03E0D1A8` | `0x03E0D2B0` | `0x03E0D4B0` | `0x03E10278` |
| 63 | 16515072 | 16777215 | `0x03E0D1B0` | `0x03E0D2B4` | `0x03E0D4B8` | `0x03E1027C` |

## 6. Global VM opcodes (6)

| Opcode | Mnemonic | Handler RVA | Operand |
|---|---|---|---|
| `0x52` | GLOBAL_U16 | `0x01E230BD` | 16-bit, block 0 |
| `0x53` | GLOBAL_U16_LOAD | `0x01E230E7` | 16-bit, block 0 |
| `0x54` | GLOBAL_U16_STORE | `0x01E23111` | 16-bit, block 0 |
| `0x61` | GLOBAL_U24 | `0x01E2319C` | 24-bit, block and slot |
| `0x62` | GLOBAL_U24_LOAD | `0x01E231FE` | 24-bit, block and slot |
| `0x63` | GLOBAL_U24_STORE | `0x01E2323A` | 24-bit, block and slot |

## 7. Selected native handlers (42)

| Handler RVA | Build identifier | Native |
|---|---|---|
| `0x00AAB000` | `0x4A8C381C258A124D` | PLAYER_PED_ID |
| `0x00AA9310` | `0x56E414973C2A8C0E` | GET_PLAYER_PED |
| `0x009B2BC0` | `0xD1A6A821F5AC81DB` | GET_ENTITY_COORDS |
| `0x009B31E0` | `0xAAB58D9C726404C0` | GET_ENTITY_MATRIX |
| `0x009B3010` | `0x8D91ADE44AC79BC9` | GET_ENTITY_HEALTH |
| `0x009B3060` | `0xF8A78594664D23A6` | GET_ENTITY_MAX_HEALTH |
| `0x009B3330` | `0x4B423FAA24E8ABF0` | GET_ENTITY_MODEL |
| `0x009B2DF0` | `0xCFC0C995455A6204` | GET_ENTITY_HEADING |
| `0x009B3BC0` | `0xE5741C6B6539231F` | GET_ENTITY_VELOCITY |
| `0x00A91940` | `0xE5E6F6EFCE07789A` | GET_PED_ARMOUR |
| `0x00A94770` | `0x0DFE7358172FC006` | GET_PED_TYPE |
| `0x00A90E80` | `0x6EF03BE64E058E2F` | GET_VEHICLE_PED_IS_IN |
| `0x009940D0` | `0xCF141FCD0940B0A3` | GET_GAMEPLAY_CAM_COORD |
| `0x00994110` | `0xD84A545408A3099A` | GET_GAMEPLAY_CAM_ROT |
| `0x009941B0` | `0x9FA6E15C7A998E4F` | GET_GAMEPLAY_CAM_FOV |
| `0x00995510` | `0x02AF3EA0F67D2329` | GET_FINAL_RENDERED_CAM_COORD |
| `0x00995550` | `0x958849BB56EC0F07` | GET_FINAL_RENDERED_CAM_ROT |
| `0x009956E0` | `0xB99978989A0F4E57` | GET_FINAL_RENDERED_CAM_FOV |
| `0x009CDB50` | `0x21564F65F997D833` | GET_ACTUAL_SCREEN_RESOLUTION |
| `0x009F63E0` | `0x1DD05E817C89C737` | GET_GAME_TIMER |
| `0x009F6430` | `0x8034325BF6D6E41F` | GET_FRAME_COUNT |
| `0x009F63F0` | `0x0B852B0BF94A8DC1` | GET_FRAME_TIME |
| `0x00AB1380` | `0x8F76B2250AC806FA` | GET_ID_OF_THIS_THREAD |
| `0x00AB13E0` | `0x1AF90EB93E0012D6` | GET_THIS_SCRIPT_NAME |
| `0x00AB1410` | `0x931D15B1D60C81B0` | GET_HASH_OF_THIS_SCRIPT_NAME |
| `0x009E1F80` | `0xD56419CB9E15983F` | GET_FIRST_BLIP_INFO_ID |
| `0x009E1FD0` | `0x7DFE6973AE84B6ED` | GET_BLIP_INFO_ID_COORD |
| `0x009E30F0` | `0xC450B06E5AAA0985` | DOES_BLIP_EXIST |
| `0x009E3160` | `0x02213DC34A224533` | IS_WAYPOINT_ACTIVE |
| `0x00B23140` | `0x4C7724D572378B05` | GET_VEHICLE_ENGINE_HEALTH |
| `0x00B2B610` | `0x3B5692CB240DBC2F` | GET_VEHICLE_BODY_HEALTH |
| `0x00B23340` | `0x31B58D7972181BFA` | GET_VEHICLE_PETROL_TANK_HEALTH |
| `0x00B21200` | `0xF04E476AE02C4646` | GET_VEHICLE_DIRT_LEVEL |
| `0x00B1D970` | `0xFF4B16F297D9CB3E` | GET_VEHICLE_COLOURS |
| `0x00B1CB70` | `0xD9B9D4D1CCED7CA6` | GET_VEHICLE_CUSTOM_PRIMARY_COLOUR |
| `0x00B1CD70` | `0x04434FA56DED5500` | GET_VEHICLE_CUSTOM_SECONDARY_COLOUR |
| `0x00B23BE0` | `0xA089B04A208DBD0B` | GET_VEHICLE_LIVERY |
| `0x00B23D00` | `0xE423A13CB489E307` | GET_VEHICLE_LIVERY2 |
| `0x00B268A0` | `0xA9DFDFED12311CA7` | GET_VEHICLE_MOD_KIT |
| `0x00B27930` | `0xDA63CE76F9AAB439` | GET_VEHICLE_WINDOW_TINT |
| `0x00B1F280` | `0xCA7159F2C5FF745A` | GET_VEHICLE_NUMBER_PLATE_TEXT |
| `0x00B26970` | `0x6A375D21624F9187` | GET_VEHICLE_WHEEL_TYPE |

## 8. Full native handler table (6743)

Not repeated here — see `07_GTA5_NativeHandlers.csv` / the XLSX sheet.  
Columns: category, handler RVA, build identifier, name, evidence, notes, nat_table name/confidence/prototype/PC hash/alternates, argc, natives157 define.

## 9. Mod PRX (Seren / LushModz-Expulsion 1.57) — base-0 offsets

| Table | Count | File |
|---|---|---|
| Functions | 3525 | see CSV/XLSX sheet |
| Globals (PRX-relative) | 1931 | see CSV/XLSX sheet |
| Exports | 1178 | see CSV/XLSX sheet |
| Symbols | 1229 | see CSV/XLSX sheet |
| Imports (PLT/GOT/data) | 93 | see CSV/XLSX sheet |
| Wrappers | 111 | see CSV/XLSX sheet |
| Jump tables | 34 | see CSV/XLSX sheet |
| String refs | 9096 | see CSV/XLSX sheet |
