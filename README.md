# CMIS software licensing sources

Clothe Me Inspired LLC

This repository is solely for versioned third-party software sources, license notices and rebuilding information associated with Clothe Me In Scripture. It does not contain the CMIS application, member data, credentials or narrated recordings.

## AAC encoder 1.66.5

Open **Releases → CMIS AAC encoder 1.66.5 — source and license materials**. Download the individually attached FFmpeg source archive, Mediabunny source archive, licenses, source provenance, checksums and rebuilding instructions. The automatically generated GitHub “Source code” ZIP/tar.gz contains only this repository, not the FFmpeg source archive: use the explicitly named release assets.

Exact FFmpeg source: `60a2818f76dcd1fee3155b1791304af104a0fc1b` (unmodified).

Encoder WASM SHA-256: `023cd419e4cf6d95ca3342f0d5b5e0ee3678bef3c393bc1bf7a8fa94f2a33b0f`.

The encoder extension is MPL 2.0; the included FFmpeg AAC build is LGPL 2.1-or-later. Original notices remain with each source. No blanket license is applied to all source trees.

Source availability does not by itself establish compliance with every website or Apple/Google distribution requirement. Store/EULA/source-access-route review and independent modified-library relink validation remain outstanding. This release does not retroactively establish provenance or compliance for encoder 1.61.3.

## Amendments

- [Amendment 01 — clean build environment (2026-12-06)](amendments/aac-encoder-1.66.5-amendment-01-clean-build-environment.md): build and relink with host include/library paths unset. Documentation only; the files at tag `aac-encoder-1.66.5` are unchanged.
