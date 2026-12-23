# orangepi-zero-3-dtb-neo

> [中文](README.md) | English
>
> Working rules: [`AGENTS.md`](AGENTS.md) (Chinese); documentation index: [`docs/README.md`](docs/README.md); current status: [`docs/STATUS.md`](docs/STATUS.md).

Board device tree for the Orange Pi Zero 3 (Allwinner H618), targeting mainline kernels 6.18 / 7.2.13 / 7.3.10 / 7.4.

## Files

| File | Description |
|---|---|
| `patches/zero3-dt.patch` | **Base maintenance entry**. Pure-append patch against mainline dts: 0 deletions, 110 additions, 2 hunks; applies to 6.18 / 7.2.13 / 7.3.10 / 7.4 |
| `patches/optional/zero3-vpu-iommu-7.4.patch` | **7.4 optional patch**: 0 deletions, 9 additions, 1 hunk; apply after the base patch; removes `iommus` from the VPU node |
| `sun50i-h618-orangepi-zero3-neo.dts` | Full version: 7.4 mainline dts with base + optional patch applied, all `#include`s expanded, self-contained single file, frozen |

The baseline file is the upstream version in each kernel tree:
`arch/arm64/boot/dts/allwinner/sun50i-h618-orangepi-zero3.dts`

## Supported kernels

- Tested (compiled, smoke-tested and booted on board): `6.18.0`, `7.2.13`, `7.3.10`, `7.4`
- `7.3.10`: upstream `sun50i-h618-orangepi-zero3.dts` is identical to the three versions above; `sun50i-h616.dtsi` only lacks the `video-codec@1c0e000` node compared with 7.4.
  Base patch `patch --dry-run` applies without fuzz; dtb builds successfully (md5 `3e95ea67a2c6d553b97b54b070b91f32`, no VPU node);
  7.3.10 has no H616 VPU node/driver, so the optional VPU patch is neither needed nor applicable (it fails with missing `/soc/video-codec@1c0e000`).
  On 2026-12-23 this dtb booted on the board: no video-codec/display nodes; `addr-mgt`, WiFi nodes, LEDs and network work; uwe5622-ng 4 modules loaded and smoke passed (dmesg only shows panfrost -110 and out-of-tree module taint; `panfrost -110` was caused by the kernel not enabling `CONFIG_SUN50I_H6_PRCM_PPU`, and after enabling it panfrost probes normally, see D-019).
- `7.4`: base patch `patch --dry-run` applies without fuzz; the built dtb booted on the board and passed the uwe5622 smoke test;
  VPU decoding of H.264 / HEVC / MPEG-2 verified (without `iommu.passthrough`, GStreamer `v4l2sl*dec` headless decode).
- The upstream `sun50i-h618-orangepi-zero3.dts` is identical across 6.18 / 7.2.13 / 7.3.10 / 7.4.
- `7.4` adds `video-codec@1c0e000` (H616/H618 video engine / VPU node) in `sun50i-h616.dtsi`;
  the frozen `sun50i-h618-orangepi-zero3-neo.dts` was regenerated from 7.4 upstream and automatically includes that node
  (as well as other h616 dtsi additions after 7.2.13, such as `sram@1a00000`, `timer@3009000`, etc.).
- **7.4 VPU IOMMU issue on 4GB boards**: the 7.4 upstream node has `iommus = <&iommu 3>, <&iommu 2>`,
  but `sun50i-iommu` can only map 32-bit physical addresses, while on 4GB boards about 0.9GB of physical memory lies above 4GB;
  cedrus DMA allocation can fail when it lands in high memory (`dma alloc of size ... failed`,
  `attempt to map address beyond 4GB`). The optional patch
  `patches/optional/zero3-vpu-iommu-7.4.patch` uses
  `&{/soc/video-codec@1c0e000} { /delete-property/ iommus; };` to drop that reference, letting cedrus use 32-bit
  direct DMA (affects only the VPU; all 4GB of RAM remains usable), without `mem=3G` or global `iommu.passthrough=1`.
- **The frozen dts can be reused on older kernels**: `sun50i-h618-orangepi-zero3-neo.dts` is expanded from 7.4 upstream and includes nodes that only exist in 7.4, such as `video-codec@1c0e000`; 6.18 / 7.2.13 / 7.3.10 kernels have no matching driver and ignore unknown nodes. On 7.3.10, the 7.4 frozen dtb was directly reused and passed the uwe5622 driver smoke test (2026-12-22, driver-side record); this repository's 7.3.10 board validation used the dtb rebuilt from the base patch (md5 `3e95ea67…`). Reusing the 7.4 frozen dts on 6.18 / 7.2.13 has not been separately verified; for production use it is still recommended to apply the base patch to the matching kernel source and rebuild.
- Other 6.18.x / 7.x versions are **unverified**. The base patch only adds an `#include` line at the top and appends nodes at the end, so when upstream has no structural changes to that file it usually applies directly, but you still need to compile and verify it yourself.

## Patch contents

1. **WiFi / BT (SDIO)**
   - `vcc33-wifi`, `vcc-wifi-io`, `wifi-pwrseq`, `&mmc1` (4-bit DDR, non-removable)
   - Requires the out-of-tree uwe5622 driver
2. **`addr-mgt` node**
   - MAC address management; both `hciattach_opi` and `sprdwl_ng` depend on it
   - Requires the out-of-tree `sunxi_addr` module
3. **Onboard LED defaults**
   - `led-0` off, `led-1` heartbeat, matching vendor 6.1 behavior
4. **Gigabit PHY (YT8531)**
   - `keep-pll-enabled`, `auto-sleep-disabled`
   - The three PHY LEDs are declared via the mainline PHY LED framework's `leds` child node, **no kernel patch required**
5. **USB**
   - `reg_usb1_vbus` gets `regulator-always-on`, otherwise the low level left by U-Boot leaves the USB port unpowered
6. **7.4 VPU IOMMU workaround (optional patch)**
   - Removes the `iommus` property from `video-codec@1c0e000` to avoid cedrus DMA allocation failures when `sun50i-iommu` cannot map physical addresses above 4GB on 4GB boards
   - Needed only on 7.4+; if a later kernel fixes the 32-bit physical address limitation of this IOMMU, this override can be removed

## Usage

### Method 1: Apply patches (recommended)

6.18 / 7.2.13 / 7.3.10 only need the base patch; 7.4 additionally needs the optional patch:

```sh
cd linux-7.3.10                  # or linux-6.18.0 / linux-7.2.13 / linux-7.4
patch -p1 < /path/to/patches/zero3-dt.patch
# 7.4 only (h616.dtsi contains video-codec@1c0e000):
# patch -p1 < /path/to/patches/optional/zero3-vpu-iommu-7.4.patch
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
     allwinner/sun50i-h618-orangepi-zero3.dtb
```

Output: `arch/arm64/boot/dts/allwinner/sun50i-h618-orangepi-zero3.dtb`

### Method 2: Use the full dts directly

`sun50i-h618-orangepi-zero3-neo.dts` already has all `#include`s expanded and does not depend on any kernel source file,
so a single `dtc` command is enough:

```sh
dtc -I dts -O dtb -o sun50i-h618-orangepi-zero3-neo.dtb \
    sun50i-h618-orangepi-zero3-neo.dts
```

The output can be placed directly into `/boot/dtbs/allwinner/`.

When compiling you will see one warning:
`unit_address_vs_reg: /soc: node has a reg or ranges property, but no unit name`
This comes from upstream `sun50i-h616.dtsi` and is unrelated to these changes; it can be ignored.

Note: this file is the result of preprocessing, with node order, indentation and `dt-bindings` constants already expanded;
it is less readable than the patches and is only meant for archival and direct compilation. Do not edit it by hand.

## Notes

- **GPU requires kernel config**: 7.3.10 / 7.4 kernels must enable `CONFIG_SUN50I_H6_PRCM_PPU=y`; otherwise the `prcm_ppu` power domain required by the GPU node is missing and `panfrost` will time out with deferred probe `-110`. After enabling it (verified on 7.3.10, rebuilt Image md5 `08765823…`), `panfrost` probes `mali-g31` normally and creates `/dev/dri/card0` and `renderD128`; this config is not maintained in this repository, and `card0` is only a GPU DRM node and provides no HDMI display output (display gap see D-016).
- `addr-mgt` uses `allwinner,sunxi-addr_mgt`, which has no upstream binding; this node cannot be submitted upstream on its own.
- Same for the WiFi nodes: they only make sense once uwe5622 is upstreamed.
- The rest (PHY LED, USB, onboard LEDs, `&mmc1`) use properties already covered by existing bindings.

## Maintenance conventions

- Daily changes only touch `patches/zero3-dt.patch` (base) or `patches/optional/zero3-vpu-iommu-7.4.patch` (7.4 VPU override only).
- What "frozen" means: `sun50i-h618-orangepi-zero3-neo.dts` is a fixed snapshot (currently = 7.4 upstream + base + optional patches expanded; see `docs/STATUS.md` for md5). It does not change automatically with upstream updates or patch edits and should not be edited by hand; it is still an expanded artifact of patches applied to upstream, so if patches change and it needs to be synced, it must be explicitly regenerated per `docs/PIPELINE.md` with verification/records, while the old snapshot remains in git history.
