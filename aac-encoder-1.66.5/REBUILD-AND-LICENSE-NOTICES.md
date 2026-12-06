# AAC encoder 1.66.5 — source, notices and relinking

Clothe Me Inspired LLC · Prepared December 6, 2026

## Package attribution and licenses

Mediabunny and @mediabunny/aac-encoder 1.66.5: Copyright (c) 2026-present, Vanilagy and contributors. Mozilla Public License 2.0. Original per-file copyright/license notices are preserved inside the unmodified source archive; see MPL-2.0.txt.

FFmpeg: copyright its respective authors/contributors; see original source headers and LICENSE.md. This exact encoder build uses FFmpeg under GNU Lesser General Public License 2.1 or later. Full text: LGPL-2.1.txt; original release notices: FFmpeg-COPYING.LGPLv2.1 and FFmpeg-LICENSE.md. This binary enables no GPL, version-3 or nonfree components per publisher provenance. The complete FFmpeg source contains license texts for other optional components; those texts do not mean those components are enabled in this build. FFmpeg is not owned by Clothe Me Inspired LLC.

## Exact sources

- FFmpeg complete source archive: ffmpeg-60a2818f76dcd1fee3155b1791304af104a0fc1b-source.tar.gz; SHA-256 50cac4cd224ec15e613b2180e654466a2ee25f86dde77c88228b80cda69f7351; 18,053,763 bytes; 11,186 tar entries.
- Mediabunny source: mediabunny-1.66.5-source.zip; unmodified tag v1.66.5 at commit 52ca0157194bad6ae3f2a4238cf7cffaa7b8449a. Per-file hashes: mediabunny-1.66.5-manifest.json. Includes C bridge, TypeScript wrapper/worker, package build scripts, root lockfile and original README.
- Exact upstream README is also supplied separately as AAC-ENCODER-UPSTREAM-README-1.66.5.md. Its Provenance section binds the binary hash to the source and build commands.
- Build toolchain: Emscripten 4.0.21, revision d6f42310010ddec0753a69bab01a4b33aae255b7. Official setup: https://emscripten.org/docs/getting_started/downloads.html . This release identifies, rather than bundles, that external compiler/toolchain; review any need for additional utilities for the actual distributed executable boundary.

## Rebuild and relink with modified FFmpeg

1. Extract the FFmpeg tar.gz and Mediabunny ZIP. Preserve original license/copyright notices. Mark any modified source files with your changes and dates as applicable under the licenses.
2. Install/activate Emscripten 4.0.21 and source its environment.
3. From the Mediabunny root, set FFMPEG_PATH to the extracted FFmpeg directory. Follow the **exact commands** under Building and development in the supplied upstream README: emconfigure ./configure with its complete flags, emmake make, then emcc linking src/bridge.c with libavcodec.a and libavutil.a. Those commands include -Oz, -flto, -msimd128 and Emscripten's SINGLE_FILE/MODULARIZE settings.
4. The result is packages/aac-encoder/build/aac.js, containing the rebuilt JS/WASM. Run npm run build in Mediabunny's root as the README describes. If further frontend package installation/build prerequisites are needed, use the versioned root package manifests/lockfile; avoid copying different-version source into this recipe.
5. Use the rebuilt compatible extension in place of the original extension when producing the dependent application. A rebuilt extension can be evaluated independently through Mediabunny's public custom-coder interface. This is a publisher-documented recipe, not an independently completed modified-library relink or a guarantee that replacing one minified application file suffices.

For FFmpeg-containing components, you may modify the work for your own use and reverse engineer it to debug those modifications, as provided by LGPL 2.1 or later. Nothing in these notices limits applicable open-source license rights.

## Distribution limitations and open review

Static linking occurs between the FFmpeg libraries and the WASM bridge; importing JavaScript dynamically is not proof of LGPL section 6(b) shared-library linking. Section 6(a) requires adequate source/object/reproduction materials; section 6(d) concerns equivalent access from the same designated download place. A separately hosted archive can be part of a compliance route but does not alone establish that each store delivery meets it. Section 6(c)'s written-offer alternative has a minimum three-year term; no written offer is issued by these files. Do not substitute a generic retention sentence for an actual offer.

Before distribution clearance, obtain appropriate open-source licensing review of Apple/Google terms, any custom EULA, signing/DRM restrictions, source-access route, and sufficiency of relink materials for the delivered executable boundary. LGPL 2.1 lacks LGPL 3's express installation-information provision; that does not automatically clear store restrictions. No production signing keys are supplied.

Historical encoder 1.61.3 has a different WASM hash and unresolved FFmpeg provenance. This 1.66.5 source release does not retroactively clear those historical distributions. No blanket all-software or content-rights clearance is claimed.
