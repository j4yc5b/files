# PS4 Pro (NEO / GFX8) graphics research

Purpose: collect the target-specific facts and validation checklist for producing and testing HAVIK's GNM shaders on a PS4 Pro.

## Executive finding

The OpenGNM shader compiler documents three GPU families: PS4 base (GFX7), PS4 Pro (GFX8/NEO), and PS5 (GFX10.3). Its documented target switches are:

- `-4`: PS4 base / GFX7.
- `-n`: PS4 Pro / GFX8 / NEO.

HAVIK is intended for a PS4 Pro, so its vertex and fragment shader compilation commands must explicitly select `-n`. Do not treat a successful compiler build, a generated SPIR-V file, or a GFX7 shader as proof that the NEO shader path works.

## Documents

- [Shader target and binary notes](SHADER-TARGETS.md)
- [PS4 Pro validation checklist](VALIDATION-CHECKLIST.md)

## Upstream sources

1. opengnm-psbc README: https://github.com/PS4-OpenGNM/opengnm-psbc
2. OpenGNM shader guide: https://ps4-opengnm.github.io/opengnm/guides/shaders/
3. OpenGNM shader-binary reference: https://ps4-opengnm.github.io/opengnm/reference/shaderbinary/
4. OpenGNM stack getting started: https://ps4-opengnm.github.io/opengnm-stack/getting-started/
5. freegnm examples and hardware caveat: https://github.com/PS4-OpenGNM/freegnm-examples

Research date: 2026-12-31.

## Evidence boundary

The upstream compiler documentation says GFX8/NEO is supported. The current README's real-hardware validation statement specifically describes a standard PS4 (GFX7) test, while the freegnm examples repository warns that its examples have not been tested on a Pro/NEO console. Therefore, NEO target support is documented, but a successful end-to-end HAVIK render on the user's PS4 Pro remains unverified until tested on that hardware.
