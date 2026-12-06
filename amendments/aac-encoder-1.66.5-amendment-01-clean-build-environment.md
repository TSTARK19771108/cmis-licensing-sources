# Amendment 01 to release `aac-encoder-1.66.5` — clean build environment

Clothe Me Inspired LLC · Dated 2026-12-06

Status: documentation amendment only. It adds to, and does not replace, the materials published at tag `aac-encoder-1.66.5` (tag commit `8dfde1a0fbc0a34cf8663c9c5872a0c701d71e2f`). No source archive, checksum, license notice or other file under `aac-encoder-1.66.5/` at that tag was changed, and the tag was not moved.

## Requirement

Build and relink the FFmpeg AAC encoder in a clean environment with no host include or library search paths. Before running the published configure, make and `emcc` commands, unset these variables in the shell:

```bash
unset CPATH C_INCLUDE_PATH CPLUS_INCLUDE_PATH LIBRARY_PATH
```

Use only the pinned Emscripten toolchain (4.0.21, revision `d6f42310010ddec0753a69bab01a4b33aae255b7`) and the published FFmpeg source (`60a2818f76dcd1fee3155b1791304af104a0fc1b`, unmodified).

## Why

During CMIS's independent rebuild verification, an inherited host `CPATH` exposed a system `iconv.h`. FFmpeg's configure then enabled iconv, producing a larger, different binary (576,983 bytes). With the variables above unset, the rebuild produced 582,424 bytes, differing from the shipped encoder by one floating-point constant byte, with byte-identical audio output in the tests performed. A modified-library rebuild and relink using the same clean environment also succeeded.

This is a build-host precaution, not a defect in the upstream Mediabunny instructions.

## Scope

This amendment does not, by itself, establish LGPL, Apple or Google distribution compliance, and does not concern encoder 1.61.3.
