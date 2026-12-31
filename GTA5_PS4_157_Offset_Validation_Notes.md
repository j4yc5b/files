# GTA V PS4 1.57 offset reference — validation notes

Related source file: [GTA5_PS4_157_Offset_Reference.md](GTA5_PS4_157_Offset_Reference.md)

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
