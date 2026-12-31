# GTA V PS4 1.57 offset reference — validation notes

Related source file: [Reference.md](Reference.md)

The offset reference is a static-analysis research document. Its own header says it has not been tested on-console. Treat every address as a research lead until the exact binary and runtime behavior are independently verified.

## Metadata that should accompany every offset release

Record these before relying on the table:
- Exact title ID and region.
- Exact application version shown by the game.
- SHA-256 of the source eboot/module that was analyzed.
- Source dump provenance and date.
- Console firmware and GoldHEN version used for any runtime test.
- Whether an address is an RVA, file offset, module-relative address, or runtime pointer.
- The relevant ELF load segment and its file/memory mapping.

## RVA and file-offset caution

The reference currently states a general `file offset = RVA + 0x4000` conversion for file-backed segments. Confirm the ELF program-header mapping for each segment before applying that conversion. BSS/zero-fill data has no corresponding bytes in the file, and a single constant should not be assumed to map every possible segment or address.

## Confidence labels to add

Use explicit labels rather than treating every row equally:
- **Disassembly-confirmed** — instruction/data references directly establish the field or function.
- **Cross-reference-confirmed** — multiple independent call sites support the interpretation.
- **Inferred** — layout or behavior is deduced from surrounding code.
- **Runtime-validated** — checked against the exact target build on-console.
- **Unverified** — not yet independently checked.

For pointer fields, record the full dereference chain and null/validity checks. For function RVAs, record the expected signature, calling convention, and a short description of the evidence. For globals, record whether the address is a pointer slot, inline object, array, or scalar.

## Specific review priorities

1. Confirm the source eboot hash and exact game build before using any table row.
2. Audit the segment mapping used by the RVA-to-file-offset conversion.
3. Separate direct data addresses from pointers that require dereferencing.
4. Preserve the distinction between gameplay-camera data and final-rendered-camera data.
5. Add a test status and date to each offset family; do not label static-analysis results as runtime verified.
6. Keep offsets from other PRXs/modules in separate namespaces and record their module base and provenance.

## Safe integration rule

HAVIK should centralize offsets in a versioned table with named entries and documented types. Runtime code should validate pointers and expected values before dereferencing. If the detected game build does not match the table's metadata, disable dependent features rather than using stale addresses.

This document does not change or certify any address in the existing offset reference.


## Additional binary analysis — supplied findings

The following results were supplied from a static analysis of a candidate GTA V eboot. They have been recorded as **reported, not independently reproduced by this repository update**.

### Binary identity

- SHA-256: `c12121b0c51b9234070342f5025618b485750c773d215c4023697975f001d31f`
- The analyzed binary reportedly contains the strings `CUSA00411`, `CUSA00419`, and `CUSA00880`.
- No explicit game version string was found. The association with version 1.57 is an inference from matching addresses and must remain unverified until the exact executable is matched to a known 1.57 dump.

### Reported graphics and input import slots

The reported slot RVAs are:

| Imported function | Reported slot RVA |
|---|---:|
| `sceGnmSubmitAndFlipCommandBuffers` | `0x311BC00` |
| `sceGnmSubmitCommandBuffers` | `0x311BBF8` |
| `sceGnmSubmitDone` | `0x311BC58` |
| `sceVideoOutRegisterBuffers` | `0x311B190` |
| `scePadReadState` | `0x311B1C8` |

The analysis reports that the imports use `libSceGnmDriver_padebug.prx`, rather than the `libSceGnmDriver` module name used by XeMoFX. It also reports no imports for the `ForWorkload` flip variants, `scePadRead`, or `scePadReadExt`.

**Do not treat these slot RVAs as runtime addresses.** Confirm the exact ELF/module base, relocation behavior, import-table structure, and target binary hash before interpreting or using a slot. The reported module-name difference is a reason to inspect the actual import metadata, not proof that a particular patching method is safe or compatible.

### Reported structural checks

- 6,743 native-handler addresses reportedly fall inside the code section and land on 16-byte boundaries.
- 57 internal-function addresses reportedly meet the same checks.
- 86 of 91 structure-field offsets reportedly match the first instruction at their evidence addresses. The remaining five need manual review; a failed first-instruction check alone does not disprove a field offset.
- The reported `file offset = RVA + 0x4000` mapping applies to the two loadable segments checked in that analysis. Do not generalize it to other segments or memory-only ranges.
- Addresses beyond `0x311BD20` reportedly exist only in memory and have no corresponding bytes in the file.

These checks support internal consistency but do not establish that every symbol name, field interpretation, or hook slot is correct.

### Validation status and next checks

Status: **static-analysis report received; not independently reproduced; not runtime validated**.

Before any runtime integration:
1. Recompute SHA-256 from the exact source binary and compare it byte-for-byte with the hash above.
2. Verify the ELF program headers, load bias, import records, and relocations for each reported slot.
3. Confirm each imported symbol and its owning module from the binary's import metadata.
4. Keep the first PRX test read-only: report whether the expected slot is present and non-zero, and fail closed if the binary identity or slot validation does not match.
5. Test frame observation separately from any replacement or detour, and do not install a hook until the read-only checks are confirmed.

No address in this section is marked runtime validated.
