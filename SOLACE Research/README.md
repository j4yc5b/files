# SOLACE research

Organized implementation notes for the SOLACE PS4 GTA V project.

- [Menu Feature Audit — GTA V PS4 1.57](Menu%20Feature%20Audit%20-%20GTA%20V%20PS4%201.57.md) — current menu-tree inventory, verified code behavior, duplicate cleanup, and blockers before connecting gameplay actions.

## Evidence labels

- **Verified in source** — directly confirmed in the current SOLACE repository.
- **Static research only** — present in the GTA V 1.57 research repository but not tested on-console.
- **Unverified** — requires further binary/source confirmation or runtime testing.
- **Runtime validated** — confirmed on the exact target game build and console.

Do not promote static findings to runtime-validated status without testing.

## Evidence status and user's PS4 testing

The user reports extensive personal testing of GTA V PS4 1.57 offsets/natives on their PS4; prior project context records approximately 100 offsets tested and reported working. Do **not** describe the entire offsets repository as "static research, not console-verified." Use the evidence labels below and preserve the user's test reports:

- **USER-REPORTED PS4 TESTED** — user personally reports testing the item on their PS4.
- **SOURCE-VERIFIED** — current SOLACE source implementation and definitions checked.
- **RESEARCH-ONLY** — found in reference material without a specific user test report.
- **RUNTIME-RETEST NEEDED** — current SOLACE integration/build has not been tested, or changed code needs a new test.

A tested offset/native does not automatically mean every SOLACE menu button is connected to it. Keep reference validity, code integration, and current-build runtime testing as separate statuses. Do not infer that every CSV row was tested from the user's report of extensive testing.
