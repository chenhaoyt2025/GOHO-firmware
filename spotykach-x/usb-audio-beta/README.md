# Spotykach X USB Audio · Beta (DUPLEX03)

This is a separate **test application**, not a replacement for the official firmware or the September 3 X. It is built from the current X source base, not a byte-for-byte reconstruction of the September image; some legacy pad/LED behavior differs. Software build and descriptors were checked; real-device audio has not yet been validated.

- On a Spotykach with the supported external Daisy bootloader, use its **USB 2 bootloader mode** and select the Beta in [GOHO Web](https://goho.party/). This writes only the application; do not install a bootloader or use USB 1 for this update.
- Runtime USB 2 provides 48 kHz stereo audio in both directions and USB MIDI. An active computer/phone playback stream takes priority over Line In and the added local engines. Line In and the original selection return when the stream stops.
- To revert, choose the separate **Spotykach X · 2026-09-03** in the web flasher.

## Files and license

- [Beta application BIN](./Spotykach-X-USB-Audio-DUPLEX03-beta.bin) — 238,796 bytes, SHA-256 `81e925635032a58eaa58b1ea0180de5403482a897a0b30c96e3f0ae8fac6ae32`.
- [Relinking kit](./Spotykach-X-USB-Audio-DUPLEX03-beta-relink.tar.gz) — SHA-256 `f0d6c15d3c8dd9f6add9d56f5d57b6fd291885ae3f191f166cb2e61355f56022`. Includes the LGPL 2.1 ReverbSc source, notices, and compile/link materials. The unmodified kit was verified to reproduce this BIN exactly with GNU Arm Embedded GCC 10.3.1. See the kit README for replacing the LGPL component.
- Upstream: [Spotykach](https://github.com/Synthux-Academy/Spotykach), [Spotykach X](https://github.com/chenhaoyt2025/SpotykachX), [DaisySP-LGPL](https://github.com/electro-smith/DaisySP-LGPL/tree/c89d380c62620d6fee9105c5035e081c9b7ea843).

## 中文

这是单独的 USB Audio 测试版。接 Spotykach **USB 2**、进入原有外部烧录模式，在 GOHO Web 选 Beta。不要刷 Bootloader。要回退，选「Spotykach X · 2026-09-03」。Beta 基于现有 X 源码，并非旧 X 的等同重编，部分旧按键／灯效有差异；目前软件检查已通过，尚未上板验证。以上重链接包附 LGPL 库源码和对象，不含 X 应用源码。
