# Diri Reflex Releases

Signed and notarized macOS (Apple Silicon) binary releases and pre-compiled
W8A16 CoreML model packs for `diri-reflex`, the optional visual-targeting
sidecar for [Diri](https://github.com/cristicretu/diri).

This repository distributes **compiled release binaries and model bundles only**;
source code is proprietary (see [EULA.md](EULA.md)).

## Verification

Diri verifies every download before activation:

1. **SHA-256** checksum verification against the pinned release digest.
2. **Apple Developer ID** signature & Hardened Runtime check (`codesign --verify --strict`, `TeamIdentifier=A56RVNJ69X`, `flags=0x10000(runtime)`).
3. **Atomic installation** into `~/.diri-odin/bin/diri-reflex` (`0700`) and `~/.diri-odin/models/ane-grounder/`.

## Third-Party Notices

Pre-compiled CoreML model bundles derive from `google/siglip-base-patch16-256`
(Apache License, Version 2.0). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
and [licenses/Apache-2.0.txt](licenses/Apache-2.0.txt).
