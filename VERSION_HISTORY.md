# GOHO Firmware Version History

Only the current and immediately previous images for each GOHO product and bootloader variant (including GOHO Bootloader EX) are kept in the latest repository tree. Older releases remain recoverable from Git commit history.

## 2026-11-13 — GOHO Rhea first firmware

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Rhea | v0.1.0 | TEST | `rhea/GOHO-RHEA-v0.1.0-TEST.bin`, `.hex` | First GOHO Rhea target, built from `goho_modules/rhea/makefile` using the official fixed-source Rings DSP and GOHO H743 audio/control/USB/LED services. Host tests and H743 target build passed; no physical-board test was run. |

## 2026-11-13 — GOHO Bennu and GOHO Pluto naming/build outputs

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bennu | v0.2.12 | TEST | `bennu/GOHO-BENNU-v0.2.12-TEST.bin`, `.hex` | Fresh STM32H743 build from `goho_modules/bennu/makefile`; output target and directory use the approved name. USB/CDC product identity is `GOHO Bennu`. |
| GOHO Bennu | v0.2.11 | TEST | `bennu/GOHO-BENNU-v0.2.11-TEST.bin`, `.hex` | Previous archived GOHO Bennu image; bytes preserved. |
| GOHO Pluto | v0.1.11 | TEST | `pluto/GOHO-PLUTO-v0.1.11-TEST.bin`, `.hex` | Fresh STM32H743 build from `goho_modules/pluto/makefile`; output target and directory use the approved name. USB/CDC product identity is `GOHO Pluto`. |
| GOHO Pluto | v0.1.10 | TEST | `pluto/GOHO-PLUTO-v0.1.10-TEST.bin`, `.hex` | Previous archived GOHO Pluto image; bytes preserved. |
| GOHO Bootloader | v1.0.0 | TEST | `bootloaders/GOHO-BOOTLOADER-v1.0.0-TEST.bin`, `.hex` | Existing artifact retained unchanged; no new bootloader build was made for this rename. |

## Plus images

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| Plaits Plus | v0.1.0 | TEST | `plaits-plus/PLAITS-PLUS-v0.1.0-TEST.bin`, `.hex` | Existing prebuilt image; only archive path/name changed. |
| Rings Plus | v0.1.0 | TEST | `rings-plus/RINGS-PLUS-v0.1.0-TEST.bin`, `.hex` | Existing prebuilt image; only archive path/name changed. |
| Elements Plus | v0.1.0 | TEST | `elements-plus/ELEMENTS-PLUS-v0.1.0-TEST.bin`, `.hex` | Existing prebuilt image; only archive path/name changed. |
| Peaks Plus | v0.1.0 | TEST | `peaks-plus/PEAKS-PLUS-v0.1.0-TEST.bin`, `.hex` | Existing prebuilt image; only archive path/name changed. |

The prebuilt Plus binaries retain their original embedded USB descriptors. No separate Bennu Plus image was present to archive.

All newly built GOHO images use GNU Arm Embedded Toolchain 10.3.1 and link their application vectors at `0x08020000`. Exact build directories, sizes, and hashes are recorded in `firmware-manifest.json` and `SHA256SUMS.txt`. The fresh images remain `TEST` until the user checks these exact images on hardware.


## 2026-11-16 — GOHO Eris v0.1.1

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Eris | v0.1.1 | TEST | `eris/GOHO-ERIS-v0.1.1-TEST.bin`, `.hex` | Corrected product identity, physical direct-pot mapping, and app-side virtual-disk reset request. Host CTest 50/50 and clean STM32H743 build passed. Hardware acceptance has not been performed. |

The earlier v0.1.0 test image was withdrawn from active downloads because its product identity and direct-pot mapping were superseded. Its historical commit remains in Git history; use v0.1.1 for Eris testing. BIN/HEX size and SHA-256 are in `firmware-manifest.json` and `SHA256SUMS.txt`.

## 2026-11-13 — Plus device identity rebuilds

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| Plaits Plus | v0.1.1 | TEST | `plaits-plus/PLAITS-PLUS-v0.1.1-TEST.bin`, `.hex` | Rebuilt H743 image; USB product/configuration/interface and CDC startup label use `Plaits Plus`. |
| Rings Plus | v0.1.1 | TEST | `rings-plus/RINGS-PLUS-v0.1.1-TEST.bin`, `.hex` | Rebuilt H743 image; USB product/configuration/interface and CDC startup label use `Rings Plus`. |
| Elements Plus | v0.1.1 | TEST | `elements-plus/ELEMENTS-PLUS-v0.1.1-TEST.bin`, `.hex` | Rebuilt H743 image; USB product/configuration/interface and CDC startup label use `Elements Plus`. |
| Peaks Plus | v0.1.1 | TEST | `peaks-plus/PEAKS-PLUS-v0.1.1-TEST.bin`, `.hex` | Rebuilt H743 image; USB product/configuration/interface and CDC startup label use `Peaks Plus`. |

The preceding v0.1.0 images remain as rollback versions; their bytes and embedded USB names are unchanged. The Plus projects do not add a USB MIDI class in this identity-only change. Exact sizes and SHA-256 values are in `firmware-manifest.json` and `SHA256SUMS.txt`. All v0.1.1 builds are untested on hardware and remain `TEST`.


## 2026-11-14 — GOHO Bennu and GOHO Pluto Pitch-control regression builds

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bennu | v0.2.13 | TEST | `bennu/GOHO-BENNU-v0.2.13-TEST.bin`, `.hex` | Clean STM32H743 regression build after the shared Pitch Bend/panel-control arbiter change; no physical-board test was run. |
| GOHO Pluto | v0.1.12 | TEST | `pluto/GOHO-PLUTO-v0.1.12-TEST.bin`, `.hex` | Clean STM32H743 regression build after the shared Pitch Bend/panel-control arbiter change; no physical-board test was run. |

The current archive tree keeps the new images and their immediately previous versions. Exact build directories, sizes, and SHA-256 values are recorded in `firmware-manifest.json` and `SHA256SUMS.txt`; superseded files remain recoverable in Git history.


## 2026-11-14 — GOHO Rhea Reverb control correction

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Rhea | v0.1.2 | TEST | `rhea/GOHO-RHEA-v0.1.2-TEST.bin`, `.hex` | Clean H743 rebuild. M3 Reverb and M1 Feedback paths are separated per Rings Plus; Host CTest 40/40 passed. Hardware test not run. |
| GOHO Rhea | v0.1.1 | TEST | `rhea/GOHO-RHEA-v0.1.1-TEST.bin`, `.hex` | Earlier H743 build; removed from the current tree when the archive was trimmed. Hardware test not run. |

The earlier Rhea v0.1.0 files were removed from the current archive tree; they remain recoverable from Git history.


## 2026-11-14 — GOHO Rhea Rings Plus signal-path correction

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Rhea | v0.1.4 | TEST | `rhea/GOHO-RHEA-v0.1.4-TEST.bin`, `.hex` | Matches Rings Plus external-exciter RMS threshold, disconnected-CV neutralization, and 0–60 semitone Pitch range. Rhea Host tests 2/2 and clean H743 build passed; hardware audio test not run. |
| GOHO Rhea | v0.1.2 | TEST | `rhea/GOHO-RHEA-v0.1.2-TEST.bin`, `.hex` | Previous published image retained for rollback. |

The unpublished v0.1.3 candidate was superseded before publication. Rhea v0.1.1 was removed from the current tree; earlier published bytes remain in Git history.


## 2026-11-14 — GOHO-NEXT-012 clean H743 test candidates

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bootloader | v1.0.1 | TEST | bootloaders/GOHO-BOOTLOADER-v1.0.1-TEST.bin, .hex | Clean H743 build with dual USB MSC and custom DFU candidate paths; no physical protocol/update test has run. Preserve v1.0.0 as rollback. |
| GOHO Bennu | v0.2.14 | TEST | bennu/GOHO-BENNU-v0.2.14-TEST.bin, .hex | Clean current-source H743 build. Existing v0.2.13 output differed from this clean build; new version is explicit and no hardware test was run. |
| GOHO Pluto | v0.1.13 | TEST | pluto/GOHO-PLUTO-v0.1.13-TEST.bin, .hex | Clean current-source H743 build. Existing v0.1.12 output differed from this clean build; new version is explicit and no hardware test was run. |
| GOHO Rhea | v0.1.4 | TEST | Existing archive reused | Clean current-source rebuild matched the existing v0.1.4 BIN and HEX exactly; no new version was created. |

All artifacts remain TEST. The firmware archive does not imply successful dual-port enumeration, DFU transfer, CDC/MIDI/Audio host behavior, or hardware operation.

## 2026-11-14 — GOHO-NEXT-012 dual USB application candidates

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bennu | v0.2.15 | TEST | `bennu/GOHO-BENNU-v0.2.15-TEST.bin`, `.hex` | Clean STM32H743 build with independent FS/HS CDC, Audio and MIDI class state plus service-level port arbitration. Host suite 44/44 passed; physical USB tests not run. |
| GOHO Pluto | v0.1.14 | TEST | `pluto/GOHO-PLUTO-v0.1.14-TEST.bin`, `.hex` | Same GOHO dual USB application integration, built from Pluto GOHO target. Host suite 44/44 passed; physical USB tests not run. |
| GOHO Rhea | v0.1.5 | TEST | `rhea/GOHO-RHEA-v0.1.5-TEST.bin`, `.hex` | Same GOHO dual USB application integration, built from Rhea GOHO target. Host suite 44/44 passed; physical USB tests not run. |

All three application images link at `0x08020000` and use GNU Arm Embedded Toolchain 10.3.1. The bundled ST USB Middleware class copies were modified with explicit authorization to isolate per-device endpoint and MIDI state. Firmware artifacts remain TEST pending physical board/host verification. The repository tree retains only the current and immediately previous version of each product; removed older artifacts remain in Git history. Exact file sizes and SHA-256 values are in `firmware-manifest.json` and `SHA256SUMS.txt`.


## 2026-11-14 — GOHO Bootloader and GOHO Bootloader EX split

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bootloader | v1.0.3 | TEST | `bootloaders/GOHO-BOOTLOADER-v1.0.3-TEST.bin`, `.hex` | Current user version; MSC virtual disk on PB14/PB15 only. Native OTG_FS is not initialized. No custom DFU. Build passed; physical update behavior not verified. |
| GOHO Bootloader | v1.0.2 | TEST | `bootloaders/GOHO-BOOTLOADER-v1.0.2-TEST.bin`, `.hex` | Previous dual-port MSC-only build; retained as rollback. |
| GOHO Bootloader EX | v1.0.1 | TEST | `bootloaders/GOHO-BOOTLOADER-EX-v1.0.1-TEST.bin`, `.hex` | Current experimental version; MSC virtual disk on native OTG_FS only. PB14/PB15 is not initialized. No custom DFU. Build passed; physical update behavior not verified. |
| GOHO Bootloader EX | v1.0.0 | TEST | `bootloaders/GOHO-BOOTLOADER-EX-v1.0.0-TEST.bin`, `.hex` | Previous single-port OTG_FS build before explicit EX naming; retained as rollback. |

The former generic bootloader v1.0.0/v1.0.1 artifacts were removed from the current tree because they lacked variant identity. Existing records remain in Git history. Exact artifact sizes and SHA-256 values are in `firmware-manifest.json` and `SHA256SUMS.txt`.


## 2026-11-14 — GOHO Bennu buttons-enabled runtime USB build

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bennu | v0.2.16 | TEST | `bennu/GOHO-BENNU-v0.2.16-TEST.bin`, `.hex` | Fresh clean STM32H743 build from the normal Bennu target. It defines `GOHO_USB_RUNTIME_HS_ONLY`, uses PB14/PB15 for runtime USB, and enables the normal Freeze/Seed button path on PA11/PA12. Hardware button, USB and audio behavior for this image have not been tested. Retain v0.2.15 as the previous image. |

Bennu v0.2.14 was removed from the current tree to keep only v0.2.16 and its immediately previous v0.2.15; older files remain in Git history.


## 2026-11-14 — GOHO Pluto and GOHO Rhea buttons-enabled runtime USB builds

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Pluto | v0.1.15 | TEST | `pluto/GOHO-PLUTO-v0.1.15-TEST.bin`, `.hex` | Fresh clean H743 build using HS-only runtime USB; normal shared Freeze/Seed button scanning remains enabled. Hardware tests not run. |
| GOHO Pluto | v0.1.14 | TEST | `pluto/GOHO-PLUTO-v0.1.14-TEST.bin`, `.hex` | Previous dual-port build retained for rollback; native OTG_FS shares PA11/PA12 with Freeze/Seed. |
| GOHO Rhea | v0.1.6 | TEST | `rhea/GOHO-RHEA-v0.1.6-TEST.bin`, `.hex` | Fresh clean H743 build using HS-only runtime USB; normal shared Freeze/Seed button scanning remains enabled. Hardware tests not run. |
| GOHO Rhea | v0.1.5 | TEST | `rhea/GOHO-RHEA-v0.1.5-TEST.bin`, `.hex` | Previous dual-port build retained for rollback; native OTG_FS shares PA11/PA12 with Freeze/Seed. |

Pluto v0.1.13 and Rhea v0.1.4 were removed from the current tree so each product keeps only its newest two versions; older files remain in Git history.

## 2026-11-14 — GOHO Bootloader and Bennu button-policy builds

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bootloader (Duo) | v1.0.4 | TEST | `bootloaders/GOHO-BOOTLOADER-v1.0.4-TEST.bin`, `.hex` | Clean H743 build; MSC updater on PB14/PB15. Physical behavior not tested. |
| GOHO Bootloader | v1.0.3 | TEST | `bootloaders/GOHO-BOOTLOADER-v1.0.3-TEST.bin`, `.hex` | Previous user version retained for rollback. |
| GOHO Bootloader EX | v1.0.2 | TEST | `bootloaders/GOHO-BOOTLOADER-EX-v1.0.2-TEST.bin`, `.hex` | Clean H743 single-port native-USB build; physical behavior not tested. |
| GOHO Bootloader EX | v1.0.1 | TEST | `bootloaders/GOHO-BOOTLOADER-EX-v1.0.1-TEST.bin`, `.hex` | Previous EX version retained for rollback. |
| GOHO Bennu | v0.2.17 | TEST | `bennu/GOHO-BENNU-v0.2.17-TEST.bin`, `.hex` | Clean H743 normal product build. Freeze/Seed buttons enabled; runtime USB uses PB14/PB15. Hardware behavior not tested. |
| GOHO Bennu | v0.2.16 | TEST | `bennu/GOHO-BENNU-v0.2.16-TEST.bin`, `.hex` | Previous normal Bennu build retained for rollback. |
| GOHO Bennu EX | v0.2.17 | TEST | `bennu/GOHO-BENNU-EX-v0.2.17-TEST.bin`, `.hex` | Separate EX test application; Freeze/Seed buttons intentionally disabled for GOHO Bootloader EX testing. Runtime USB uses PB14/PB15. Hardware behavior not tested. |

The four current images were built clean from the GOHO source project using GNU Arm Embedded Toolchain 10.3.1. Both Bennu application vector tables link at `0x08020000`. No hardware tests were run for these exact builds. Bennu v0.2.15 and bootloader v1.0.2 / EX v1.0.0 were removed from the current tree to retain the latest two images in each established series; older artifacts remain in Git history.


## 2026-11-15 — GOHO Bennu U2 native STM32 ROM DFU entry

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bootloader (Duo) | v1.0.5 | TEST | `bootloaders/GOHO-BOOTLOADER-v1.0.5-TEST.bin`, `.hex` | Consumes the one-shot U2 DFU request before GOHO peripheral initialization and branches to the STM32H743 system-memory bootloader at `0x1FF09800`; normal MSC remains on PB14/PB15. Clean H743 build; physical handoff and DFU transfer not tested. |
| GOHO Bootloader (Duo) | v1.0.4 | TEST | `bootloaders/GOHO-BOOTLOADER-v1.0.4-TEST.bin`, `.hex` | Previous published version retained for rollback. |
| GOHO Bennu | v0.2.18 | TEST | `bennu/GOHO-BENNU-v0.2.18-TEST.bin`, `.hex` | U2 on PD12 requests native STM32 ROM DFU; U1 and MIDI System Reset retain virtual-disk entry. Clean H743 build; physical button, ROM handoff, MIDI and disk behavior not tested. |
| GOHO Bennu | v0.2.17 | TEST | `bennu/GOHO-BENNU-v0.2.17-TEST.bin`, `.hex` | Previous published version retained for rollback. |

Native STM32 ROM DFU uses the PA11/PA12 OTG_FS port. All new artifacts remain `TEST`; exact file sizes and SHA-256 values are in `firmware-manifest.json` and `SHA256SUMS.txt`. Source revision: `499098d5863c0ee8564df78c5f2c9370775459b6` plus uncommitted GOHO U2 ROM DFU changes.


## 2026-11-15 — USB MIDI product-name descriptor correction

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bennu | v0.2.19 | TEST | `bennu/GOHO-BENNU-v0.2.19-TEST.bin`, `.hex` | Clean H743 build; retains the `GOHO Bennu` USB product identity and sets USB-MIDI 1.0 unused interface/jack string indices to zero. Host descriptor test passed; physical host display not tested. |
| GOHO Bennu EX | v0.2.18 | TEST | `bennu/GOHO-BENNU-EX-v0.2.18-TEST.bin`, `.hex` | Clean H743 EX build; USB product identity is `GOHO Bennu EX`. Host descriptor test passed; physical host display not tested. |
| GOHO Pluto | v0.1.16 | TEST | `pluto/GOHO-PLUTO-v0.1.16-TEST.bin`, `.hex` | Clean H743 build; USB product identity is `GOHO Pluto`. Host descriptor test passed; physical host display not tested. |
| GOHO Rhea | v0.1.7 | TEST | `rhea/GOHO-RHEA-v0.1.7-TEST.bin`, `.hex` | Clean H743 build; USB product identity is `GOHO Rhea`. Host descriptor test passed; physical host display not tested. |

The latest two versions are retained for each affected series. Bennu normal v0.2.17, Pluto v0.1.14 and Rhea v0.1.5 were removed from the current tree; older history remains in Git. Exact sizes and SHA-256 values are listed in `firmware-manifest.json` and `SHA256SUMS.txt`. Source revision: `499098d5863c0ee8564df78c5f2c9370775459b6 + uncommitted GOHO source changes including USB-MIDI string-index correction`.

## 2026-11-15 — Bennu USB 2-only isolation build

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bennu | v0.2.20 | TEST | `bennu/GOHO-BENNU-v0.2.20-TEST.bin`, `.hex` | Clean H743 build with `GOHO_USB_RUNTIME_HS_ONLY`: USB 1 / OTG_FS is not initialized; USB 2 / PB14-PB15 carries CDC, USB Audio and USB MIDI. This is an isolation test image following the user's report that v0.2.19's ports did not operate correctly. Physical USB and audio behavior are not yet verified. |
| GOHO Bennu | v0.2.19 | TEST | `bennu/GOHO-BENNU-v0.2.19-TEST.bin`, `.hex` | Previous image retained for comparison. |

The user also reports that the GOHO Bennu EX image appears in the host MIDI list without the `unknown MIDI device` suffix; retain that as a user-reported reference for the later MIDI-name investigation. It was not verified by this build. Bennu v0.2.18 was removed from the current tree to retain the latest two images; it remains recoverable from Git history.

## 2026-11-15 — GOHO-NEXT-013 shared platform updates

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bootloader | v1.0.6 | TEST | `bootloaders/GOHO-BOOTLOADER-v1.0.6-TEST.bin`, `.hex` | Clean H743 build; USB2/PB14-PB15 MSC. Physical update and handoff not tested. |
| GOHO Bootloader EX | v1.0.3 | TEST | `bootloaders/GOHO-BOOTLOADER-EX-v1.0.3-TEST.bin`, `.hex` | Clean H743 build; USB1/PA11-PA12 MSC. Physical update and handoff not tested. |
| GOHO Bennu | v0.2.21 | TEST | `bennu/GOHO-BENNU-v0.2.21-TEST.bin`, `.hex` | Standard USB split, common U1/U2, CV/Gate/probe and shared Reverb updates. H743 build and Host suite passed; hardware not tested. |
| GOHO Bennu EX | v0.2.19 | TEST | `bennu/GOHO-BENNU-EX-v0.2.19-TEST.bin`, `.hex` | USB1-only EX build; Freeze/Seed handlers remain disabled. H743 build passed; hardware not tested. |
| GOHO Pluto | v0.1.17 | TEST | `pluto/GOHO-PLUTO-v0.1.17-TEST.bin`, `.hex` | Standard USB split and common CV/Gate/probe/Reverb integration. H743 build passed; hardware not tested. |
| GOHO Rhea | v0.1.8 | TEST | `rhea/GOHO-RHEA-v0.1.8-TEST.bin`, `.hex` | Standard USB split and common CV/Gate/probe/Reverb integration. H743 build passed; hardware not tested. |

All six builds used the GOHO source project at `5c24927fe2f675134095d0827742532c5d113b8e` plus its uncommitted NEXT-013 working tree, and GNU Arm Embedded Toolchain 10.3.1. Artifacts remain TEST pending hardware verification. Exact sizes and hashes are in `firmware-manifest.json` and `SHA256SUMS.txt`.


## 2026-11-16 — GOHO Bennu USB2-only recovery build

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bennu | v0.2.22 | TEST | `bennu/GOHO-BENNU-v0.2.22-TEST.bin`, `.hex` | Restores the USB2-only route. USB1/OTG_FS is not initialized; CDC, USB Audio and USB MIDI use PB14/PB15; PA11/PA12 remain available for Freeze/Seed. Clean H743 build passed; exact image awaits board retest. |
| GOHO Bennu | v0.2.20 | TEST | `bennu/GOHO-BENNU-v0.2.20-TEST.bin`, `.hex` | Retained as rollback image. |

Bennu v0.2.21 was removed from the current downloadable tree per the user's restoration request; its history remains in Git. v0.2.19 was also removed so the current tree keeps only v0.2.22 and v0.2.20.


## 2026-11-16 — GOHO-NEXT-014 shared H743 user-data persistence candidates

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bennu | v0.2.23 | TEST | `bennu/GOHO-BENNU-v0.2.23-TEST.bin`, `.hex` | Clean H743 build with the Sector 7 shared user-data journal and Bennu legacy-data read/migration path. Host CTest 46/46 passed. Physical migration and power-loss recovery were not run. |
| GOHO Bennu EX | v0.2.20 | TEST | `bennu/GOHO-BENNU-EX-v0.2.20-TEST.bin`, `.hex` | Clean H743 EX build with the same persistent-storage backend. Physical persistence tests were not run. |
| GOHO Pluto | v0.1.18 | TEST | `pluto/GOHO-PLUTO-v0.1.18-TEST.bin`, `.hex` | Clean H743 build with its namespaced settings/calibration loading. A Pluto settings-save action and physical persistence test are not implemented/run. |
| GOHO Rhea | v0.1.9 | TEST | `rhea/GOHO-RHEA-v0.1.9-TEST.bin`, `.hex` | Clean H743 build with its namespaced settings/calibration loading. A Rhea settings-save action and physical persistence test are not implemented/run. |

All application images link at `0x08020000`; GNU Arm Embedded Toolchain 10.3.1. Source: local GOHO commit `f9a4a39d649f55a0877b717414c657c9588c388f`, mirrored on GitHub as `4b8a579a719181d916ccfbfbd47d7f0d288ca307` (tree `c399bc2169ec7e1c5574cbbed55f05bfaaf9bcfd`). Every image remains TEST. No Bootloader was rebuilt for NEXT-014.

## 2026-11-16 — GOHO-NEXT-015 shared persistence workflow candidates

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bennu | v0.2.24 | TEST | `bennu/GOHO-BENNU-v0.2.24-TEST.bin`, `.hex` | Clean GOHO H743 build; shared CDC calibration/status, capacity reporting and coalesced Bennu state persistence. |
| GOHO Bennu EX | v0.2.21 | TEST | `bennu/GOHO-BENNU-EX-v0.2.21-TEST.bin`, `.hex` | Clean GOHO H743 EX build; persistence software included; EX remains a separate test variant. |
| GOHO Pluto | v0.1.19 | TEST | `pluto/GOHO-PLUTO-v0.1.19-TEST.bin`, `.hex` | Clean GOHO H743 build; explicit namespaced model/settings save and shared calibration console. |
| GOHO Rhea | v0.1.10 | TEST | `rhea/GOHO-RHEA-v0.1.10-TEST.bin`, `.hex` | Clean GOHO H743 build; explicit namespaced model/settings save and shared calibration console. |

All images were built independently from the GOHO project with GNU Arm Embedded Toolchain 10.3.1 and link at `0x08020000`. They remain TEST: no physical Flash programming, calibration measurement, power-cycle, cross-module persistence, or MSC-update-preservation test was run. Host CTest passed 48/48; exact file hashes are recorded in the source project NEXT-015 report and this repository's manifest/checksum list.

The current download tree now retains only the latest two firmware images for every product and Bootloader variant. Bootloader v1.0.4 and Bootloader EX v1.0.1 were removed from the current tree; both remain recoverable from Git history. No Bootloader was rebuilt for NEXT-015.


## 2026-11-16 — GOHO Bennu startup audio-path fix

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bennu | v0.2.25 | TEST | `bennu/GOHO-BENNU-v0.2.25-TEST.bin`, `.hex` | Fixes normal boot entering Synth state without starting Codec/SAI/DMA. Processor-mode audio now starts so the probe detects physical input; AUTO keeps the existing ten-second no-input delay before Synth. Clean H743 build passed; physical board retest pending. |
| GOHO Bennu | v0.2.24 | TEST | `bennu/GOHO-BENNU-v0.2.24-TEST.bin`, `.hex` | Retained as the previous rollback image. |

The current Bennu download tree retains v0.2.24 and v0.2.25; v0.2.23 artifacts were removed from the current tree. Exact sizes and SHA-256 values are listed in `firmware-manifest.json` and `SHA256SUMS.txt`. Source: GOHO local commit `8b2866035b73b8ed6d38f146fc564be5331a5ed1` plus the uncommitted Bennu startup fix in `bennu_app.cc` and its versioned makefile.



## 2026-11-16 — GOHO bootloader 512/768 named builds

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO bootloader | v1.0.8 | TEST | `bootloaders/GOHO-BOOTLOADER-v1.0.8-TEST.bin`, `.hex` | 768 KiB RAM disk; USB2 PB14/PB15. Clean H743 build passed. Physical copy/update and application handoff were not tested. |
| GOHO boot loader 512 | v1.0.7 | TEST | `bootloaders/GOHO-BOOT-LOADER-512-v1.0.7-TEST.bin`, `.hex` | 512 KiB RAM disk; USB2 PB14/PB15. Clean H743 build passed. Physical copy/update and application handoff were not tested. |
| GOHO bootloaderex | v1.0.5 | TEST | `bootloaders/GOHO-BOOTLOADEREX-v1.0.5-TEST.bin`, `.hex` | 768 KiB RAM disk; USB1 PA11/PA12. Clean H743 build passed. Physical copy/update and application handoff were not tested. |
| GOHO boot loader ex 512 | v1.0.4 | TEST | `bootloaders/GOHO-BOOT-LOADER-EX-512-v1.0.4-TEST.bin`, `.hex` | 512 KiB RAM disk; USB1 PA11/PA12. Clean H743 build passed. Physical copy/update and application handoff were not tested. |

The downloadable Bootloader tree retains the 768 KiB and 512 KiB variants for both Duo and EX, which are the two available rollback choices. Older 512-era artifacts were removed from the latest tree and remain in Git history. All four new images are TEST builds; no hardware test is claimed. Exact build paths, sizes, and SHA-256 values are in `firmware-manifest.json` and `SHA256SUMS.txt`.

## 2026-11-16 — GOHO-NEXT-016 USB2 application routing correction

| Product | Version | Status | BIN | Size / SHA-256 |
|---|---:|---|---|---|
| GOHO Eris | v0.1.2 | TEST | `eris/GOHO-ERIS-v0.1.2-TEST.bin` + matching HEX | 549084 bytes; SHA-256 `b2354220063b25dd5254ac78deba72952ee5a71cdf550debd5ca04d530171842` |
| GOHO Pluto | v0.1.20 | TEST | `pluto/GOHO-PLUTO-v0.1.20-TEST.bin` + matching HEX | 336988 bytes; SHA-256 `c98a35bf4291aa4bf56ad0433bc5c81441a71715df4ba807f467422d1ff1251a` |
| GOHO Rhea | v0.1.11 | TEST | `rhea/GOHO-RHEA-v0.1.11-TEST.bin` + matching HEX | 211416 bytes; SHA-256 `6c1181f9c2ab791e2cd66a1aa4e136dff633b8735d47234660fe2cbe41f1e450` |

All three clean H743 builds use `GOHO_USB_RUNTIME_HS_ONLY`: CDC, USB Audio and USB MIDI are registered on USB2/PB14-PB15. USB1/OTG_FS is not initialized by the application and remains available for STM32 ROM DFU. USB enumeration, CDC traffic, USB Audio streaming and MIDI behavior on these exact images are not yet tested. Pluto v0.1.18 and Rhea v0.1.9 were removed from the active download tree to retain only the newest two versions; their history remains in Git.

## 2026-11-16 — GOHO-NEXT-017 physical control map and regression candidates

| Product | Version | Status | Artifacts | BIN size | BIN SHA-256 | Notes |
|---|---:|---|---|---:|---|---|
| GOHO Bennu | v0.2.26 | TEST | `bennu/GOHO-BENNU-v0.2.26-TEST.bin`, `.hex` | 356156 | `045e8596ad2d57ef0620cebbd040e8399ffba53f7e8a175286cd41594dc10411` | Common physical K/MUX identity and corrected board CV monitor; hardware NOT RUN. |
| GOHO Bennu EX | v0.2.22 | TEST | `bennu/GOHO-BENNU-EX-v0.2.22-TEST.bin`, `.hex` | 356036 | `a1a3026b0f52b509998a4c4ea1a5e76ed70cb8326dabaff78e9c2fa51ba6e740` | EX application policy retained; USB2 runtime profile; hardware NOT RUN. |
| GOHO Pluto | v0.1.21 | TEST | `pluto/GOHO-PLUTO-v0.1.21-TEST.bin`, `.hex` | 337660 | `449491a4514e8dab21011c31bd9e112f76ebe6e2be53057c417448b47da761ec` | Common physical K/MUX identity and board CV monitor; hardware NOT RUN. |
| GOHO Rhea | v0.1.12 | TEST | `rhea/GOHO-RHEA-v0.1.12-TEST.bin`, `.hex` | 214840 | `5566158a36063e431ae791099cc5d177f61ef43840e1a1c02a1b9083a6eb36da` | Common physical K/MUX identity and board CV monitor; hardware NOT RUN. |
| GOHO Eris | v0.1.3 | TEST | `eris/GOHO-ERIS-v0.1.3-TEST.bin`, `.hex` | 552444 | `7e49961babeaa5536e67c8feb827619afabb48cfb685152e3b82894a10cf5afd` | Common physical K/MUX identity and board CV monitor; hardware NOT RUN. |

All five builds used GOHO's independent Makefiles, GNU Arm Embedded Toolchain 10.3.1 and application vector `0x08020000`. Release Host CTest passed 51/51. Hardware controls, audio, LEDs, USB traffic, persistence and bootloader entry/exit were not tested on a physical board. The current download tree retains only the newest two images per affected product series; superseded files remain in Git history. The source working tree used for builds was based on `8b2866035b73b8ed6d38f146fc564be5331a5ed1` plus pre-existing NEXT-016 changes and NEXT-017 working changes; it was not clean.


## 2026-11-16 — GOHO-NEXT-018 identity and version protocol candidates

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bennu | v0.3.0 | TEST | `bennu/GOHO-BENNU-v0.3.0-TEST.bin`, `.hex` | Clean H743 build; USB1 CDC + USB2 Audio/MIDI; MIDI version query and version-based WS2812 startup display. Board checks not run. |
| GOHO Bennu EX | v0.3.0 | TEST | `bennu/GOHO-BENNU-EX-v0.3.0-TEST.bin`, `.hex` | Clean H743 build with the separate EX button policy; split USB configuration. Board checks not run. |
| GOHO Pluto | v0.2.0 | TEST | `pluto/GOHO-PLUTO-v0.2.0-TEST.bin`, `.hex` | Clean H743 build with split USB and the shared version protocol/display. Board checks not run. |
| GOHO Rhea | v0.2.0 | TEST | `rhea/GOHO-RHEA-v0.2.0-TEST.bin`, `.hex` | Clean H743 build with split USB and the shared version protocol/display. Board checks not run. |
| GOHO Eris | v0.1.4 | TEST | `eris/GOHO-ERIS-v0.1.4-TEST.bin`, `.hex` | Clean H743 build with split USB and the shared version protocol/display. Board checks not run. |
| GOHO bootloader Duo | v1.0.9 | TEST | `bootloaders/GOHO-BOOTLOADER-v1.0.9-TEST.bin`, `.hex` | Clean H743 build; version TXT entry is `109.TXT`; physical disk/update not tested. |
| GOHO bootloaderex | v1.0.6 | TEST | `bootloaders/GOHO-BOOTLOADEREX-v1.0.6-TEST.bin`, `.hex` | Clean H743 build; version TXT entry is `EX106.TXT`; physical disk/update not tested. |
| GOHO bootloader EX512 | v1.0.5 | TEST | `bootloaders/GOHO-BOOT-LOADER-EX-512-v1.0.5-TEST.bin`, `.hex` | Clean H743 build; version TXT entry is `EX512105.TXT`; physical disk/update not tested. |

The archive keeps the current and immediately previous image for each updated
series. The source repository was dirty at HEAD `8b2866035b73b8ed6d38f146fc564be5331a5ed1`; these artifacts include the existing working tree plus NEXT-018 changes and do not represent a committed source snapshot.


## 2026-11-16 — GOHO-NEXT-019 fixed Bootloader identity and MIDI device info v2

| Product | Version | Status | BIN | Size | SHA-256 |
|---|---:|---|---|---:|---|
| GOHO bootloader | 1.1.0 | TEST | `bootloaders/GOHO-BOOTLOADER-v1.1.0-TEST.bin` | 131072 | `8781a3307a10ee2fcd788eee4d75537431d2068001bfb8696c95bb8ca3e86223` |
| GOHO bootloader EX | 1.0.7 | TEST | `bootloaders/GOHO-BOOTLOADEREX-v1.0.7-TEST.bin` | 131072 | `53c6beb0be4aeda3d9dc8a30da98d05f8ad0959cc15b30a140c64eeb0d28fd8c` |
| GOHO 512 bootloader | 1.0.8 | TEST | `bootloaders/GOHO-BOOT-LOADER-512-v1.0.8-TEST.bin` | 131072 | `ba7916d14f77de919ad567aa1387c1121449bdbad6852e7c960a427a69a2cb8b` |
| GOHO 512 EX bootloader | 1.0.6 | TEST | `bootloaders/GOHO-BOOT-LOADER-EX-512-v1.0.6-TEST.bin` | 131072 | `c1c0a229eca2ffc4b868978a7851d8e162e880326185ec478fc09ae5a2e74086` |
| GOHO Bennu | 0.3.1 | TEST | `bennu/GOHO-BENNU-v0.3.1-TEST.bin` | 360948 | `35f2a4131a2fa90f53d313f07ba1efd5948a26bcb46e6de5a9abb0f35ee30bf2` |
| GOHO Bennu EX | 0.3.1 | TEST | `bennu/GOHO-BENNU-EX-v0.3.1-TEST.bin` | 360820 | `0f42455988c8ff6163e71184be0717e6668e304ac18721d9f1baf6d20d9f2f40` |
| GOHO Pluto | 0.2.1 | TEST | `pluto/GOHO-PLUTO-v0.2.1-TEST.bin` | 342684 | `480ce31c36027bcc64f8933fe6106a5bc6aed1d6ea0d96eea773b4b310a68174` |
| GOHO Rhea | 0.2.1 | TEST | `rhea/GOHO-RHEA-v0.2.1-TEST.bin` | 219856 | `2d142dfc3d7b34c6d9b5f8aabb3cfbf81a29fb9c19f115c4fc49bcf4a46c30b2` |
| GOHO Eris | 0.1.5 | TEST | `eris/GOHO-ERIS-v0.1.5-TEST.bin` | 557476 | `3b29a50ba21761b7b38861c6c12313527feaf2c036df13e75c8a68f933be97f6` |

All nine images were built with GNU Arm Embedded Toolchain 10.3.1 from the GOHO project. Each application vector is `0x08020000`; each Bootloader vector is `0x08000000`. The four Bootloader BIN/HEX records were independently parsed and their CRCs and absolute Intel HEX addresses matched. Host CTest passed 53/53. No physical board test was performed. The source worktree was dirty at `8b2866035b73b8ed6d38f146fc564be5331a5ed1`, included prior NEXT-017/018 changes, and remains uncommitted. The active download set retains only the latest two files per series; superseded files remain in Git history. Exact BIN/HEX checksums are in `SHA256SUMS.txt` and manifest build records.

## 2026-11-17 — GOHO-NEXT-019 USB runtime routing correction

| Product | Version | Status | Runtime USB route | BIN bytes | SHA-256 |
|---|---:|---|---|---:|---|
| GOHO Bennu | v0.3.2 | TEST | USB2 only: CDC + Audio + MIDI; USB1 not initialized | 360644 | `e5aef40fb5c227de24ae99d31cb3090289c0e505c7de244a77c6f7abd87b85e4` |
| GOHO Bennu EX | v0.3.2 | TEST | USB1 only: CDC + Audio + MIDI; USB2 not initialized | 360036 | `39f40ae6a46a3cb0a9606828ac668ee57d1a30bfe562538c592f031f24c9b1db` |
| GOHO Pluto | v0.2.2 | TEST | USB2 only: CDC + Audio + MIDI; USB1 not initialized | 342388 | `2356bea575386e967c529c49df2e3187f69d85a8ce0404e559f3d51360c0fb09` |
| GOHO Rhea | v0.2.2 | TEST | USB2 only: CDC + Audio + MIDI; USB1 not initialized | 219560 | `df2886a9f9cc4bdd51419a27ef4cadd94beea7e61f6fb1ec338437db4ced606c` |
| GOHO Eris | v0.1.6 | TEST | USB2 only: CDC + Audio + MIDI; USB1 not initialized | 557172 | `78080706c955e9826060225e0a649a3baf3ee393c22a11531ba19000f0950b96` |

All five are clean H743 builds with the established vector address. Host CTest 53/53 passed. Bennu EX keeps its USB1-only port assignment and disabled Freeze/Seed test variant policy. The earlier NEXT-019 split-routed images are not suitable for verifying the current route; their exact bytes are identified in the manifest as superseded. Physical USB, audio, MIDI, and button tests on these exact images remain unrun; all stay TEST.


## 2026-11-17 — GOHO-NEXT-019 runtime MIDI version re-query

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bennu | v0.3.3 | TEST | `bennu/GOHO-BENNU-v0.3.3-TEST.bin`, `.hex` | Every Channel 16 CC119=1 query independently returns Bootloader then APP version records; clean H743 build and Host CTest 53/53. USB2-only runtime route retained. |
| GOHO Bennu EX | v0.3.3 | TEST | `bennu/GOHO-BENNU-EX-v0.3.3-TEST.bin`, `.hex` | Same query fix; clean H743 build and Host CTest 53/53. USB1-only runtime route retained. |
| GOHO Pluto | v0.2.3 | TEST | `pluto/GOHO-PLUTO-v0.2.3-TEST.bin`, `.hex` | Same query fix; clean H743 build and Host CTest 53/53. USB2-only runtime route retained. |
| GOHO Rhea | v0.2.3 | TEST | `rhea/GOHO-RHEA-v0.2.3-TEST.bin`, `.hex` | Same query fix; clean H743 build and Host CTest 53/53. USB2-only runtime route retained. |
| GOHO Eris | v0.1.7 | TEST | `eris/GOHO-ERIS-v0.1.7-TEST.bin`, `.hex` | Same query fix; clean H743 build and Host CTest 53/53. USB2-only runtime route retained. |

All five images were built with GNU Arm Embedded Toolchain 10.3.1 at application address `0x08020000`. No physical-board validation was run. The active archive retains each product's latest two versions; the replaced oldest BIN/HEX pairs were removed from this checkout and remain recoverable from Git history.


## 2026-11-17 — GOHO shared WS2812B startup/version display correction

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bennu | v0.3.4 | TEST | `bennu/GOHO-BENNU-v0.3.4-TEST.bin`, `.hex` | Cumulative rainbow startup and MAJOR/MINOR/PATCH count display; clean H743 build. |
| GOHO Bennu EX | v0.3.4 | TEST | `bennu/GOHO-BENNU-EX-v0.3.4-TEST.bin`, `.hex` | Same shared LED behavior; USB1-only EX route retained; clean H743 build. |
| GOHO Pluto | v0.2.4 | TEST | `pluto/GOHO-PLUTO-v0.2.4-TEST.bin`, `.hex` | Same shared LED behavior; clean H743 build. |
| GOHO Rhea | v0.2.4 | TEST | `rhea/GOHO-RHEA-v0.2.4-TEST.bin`, `.hex` | Same shared LED behavior; clean H743 build. |
| GOHO Eris | v0.1.8 | TEST | `eris/GOHO-ERIS-v0.1.8-TEST.bin`, `.hex` | Same shared LED behavior; clean H743 build. |

All four Bootloader variants were also rebuilt clean. Their BIN and HEX files match the currently archived versions byte for byte, so their existing version records remain current. No physical-board LED validation was run. Only the latest two application versions per product remain in the active download tree; superseded images remain in Git history.


## 2026-11-19 — GOHO Bennu first-boot startup correction

| Product | Version | Status | Artifacts | Notes |
|---|---:|---|---|---|
| GOHO Bennu | v0.3.5 | TEST | `bennu/GOHO-BENNU-v0.3.5-TEST.bin`, `.hex` | Blank/invalid user settings no longer trap startup in the factory breathing-LED test; safe defaults continue through normal processor startup. Clean H743 build. Hardware retest pending. |
| GOHO Bennu EX | v0.3.5 | TEST | `bennu/GOHO-BENNU-EX-v0.3.5-TEST.bin`, `.hex` | Same first-boot correction; existing USB1-only EX routing retained. Clean H743 build. Hardware retest pending. |

The active Bennu archive retains v0.3.4 and v0.3.5; v0.3.3 files were removed from the current download tree and remain recoverable in Git history. Exact sizes and SHA-256 values are in `firmware-manifest.json` and `SHA256SUMS.txt`.


## 2026-12-11 — GOHO Bennu 0.3.5-B01 USB Audio sample trace

| Product | Version | Status | BIN | Size | SHA-256 |
|---|---|---|---|---:|---|
| GOHO Bennu | 0.3.5-B01 | TEST / admin test candidate | `bennu/GOHO-BENNU-v0.3.5-B01-TEST.bin` | 367100 | `cf48498eb1bd9b1c151b7bb6df87cb830fe6775a81a0695d6a8d87a129706d34` |

The candidate retains the RESUME-05 asynchronous Capture synchronization and adds opt-in device-side A/B/C trace capture. It is not hardware-tested, not default, and requires the GOHO Web admin-only catalog integration before online flashing. The current v0.3.5 download entry remains unchanged.


## 2026-12-11 — GOHO Bennu RESUME-05 hardware-tested rollback archive

| Product | Internal version | Catalog label | Status | BIN | Size | SHA-256 |
|---|---|---|---|---|---:|---|
| GOHO Bennu | 0.3.4 | RESUME-05 Rollback | TEST / admin-only rollback | `bennu/GOHO-BENNU-v0.3.4-RESUME05-ROLLBACK.bin` | 359092 | `52c080acf6dff701547296536902e84198d9c34ec08a8f75001a48f7a7db1478` |

The binary is copied byte-for-byte from the locally retained RESUME-05 artifact. Its internal version is unchanged. This rollback image is isolated from the default user firmware list; it is offered only in administrator mode and is not recommended as the current release.

## 2026-12-11 — GOHO Bennu TinyUSB 0.3.5-B02 TEST

Admin-only standard USB2 candidate for hardware acceptance. Digital mode, 48 kHz UAC2, CDC and MIDI. Existing RESUME-05 rollback remains available.

## 2026-12-11 — GOHO Bennu 0.3.5-B03 TEST

B03 is the standard Bennu TinyUSB UAC2 candidate in the administrator catalog. B02 and RESUME-05 remain separate rollback choices under GOHO Bennu. The prior 0.3.4 Bennu and Bennu EX releases and B01 diagnostic are archive only. Their binaries and checksums remain in this repository.

## 2026-12-11 — GOHO Bennu 0.3.5-B04 TEST

B04 is a standard Bennu administrator candidate. AUTO waits for continuous USB playback before interrupting an active synth. Both rollback images remain available.


## 2026-12-11 — GOHO Bennu 0.3.5-B05 TEST

B05 is an admin-only UAC2 candidate with independent Playback and Capture Audio Interface Collections. Capture-only selection is intended to leave Bennu AUTO Synth active; actual host enumeration and hardware acceptance are pending. B04, B02, and RESUME-05 rollback images remain archived and unchanged.


## 2026-12-12 — GOHO standard TinyUSB 0.4.0B candidates

| Product | Version | Status | Artifact | Notes |
|---|---|---|---|---|
| GOHO Bennu | 0.4.0B | TEST | `bennu/GOHO-BENNU-v0.4.0B.bin` | Clean H743 build from shared TinyUSB source; owner-reported standard module hardware acceptance. This version-label rebuild itself was not flashed. Admin test candidate. |
| GOHO Pluto | 0.4.0B | TEST | `pluto/GOHO-PLUTO-v0.4.0B.bin` | Clean H743 build from shared TinyUSB source; owner-reported standard module hardware acceptance. This version-label rebuild itself was not flashed. Admin test candidate. |
| GOHO Rhea | 0.4.0B | TEST | `rhea/GOHO-RHEA-v0.4.0B.bin` | Clean H743 build from shared TinyUSB source; owner-reported standard module hardware acceptance. This version-label rebuild itself was not flashed. Admin test candidate. |
| GOHO Eris | 0.4.0B | TEST | `eris/GOHO-ERIS-v0.4.0B.bin` | Clean H743 build from shared TinyUSB source; owner-reported standard module hardware acceptance. This version-label rebuild itself was not flashed. Admin test candidate. |

All four images use the shared GOHO CORE TinyUSB backend and retain the standard USB2 PB14/PB15 routing. Numerical protocol version remains 0.4.0; the firmware/CDC full label is 0.4.0B. Exact source revision, sizes, and SHA-256 values are in the manifest and checksum file.


## 2026-12-16 — GOHO Bennu DFU Combo (TEST)

| Product | Version | Status | Artifacts | Notes |
|---|---|---|---|---|
| Standard GOHO Bennu DFU Combo | B06 + RAM768 Duo bootloader 1.1.0 (ID 1) | TEST | [HEX](bennu/dfu-combo/GOHO-BENNU-v0.4.0-B06-BL1.1.0-RAM768-DFU-COMBO-TEST.hex) · [BIN](bennu/dfu-combo/GOHO-BENNU-v0.4.0-B06-BL1.1.0-RAM768-DFU-COMBO-TEST.bin) · [Artifact manifest](bennu/dfu-combo/manifest.json) | Packaged 2026-12-16 from existing verified images; no rebuild or hardware flash test. Not a default firmware. |

For **STM32 ROM DFU on USB1** only, not the USB2 virtual disk. Prefer HEX;
if using the BIN, its base address is \`0x08000000\`. The image ends at
\`0x08075AB7\`; it does not include settings at \`0x081E0000–0x081FFFFF\`.
**Do not use full-chip erase.** Existing application and bootloader selections
and the web firmware catalog are unchanged.
