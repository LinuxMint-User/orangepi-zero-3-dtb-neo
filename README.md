# orangepi-zero-3-dtb-neo

> 中文 | [English](README.en.md)
>
> 工作规则见 [`AGENTS.md`](AGENTS.md)；文档索引见 [`docs/README.md`](docs/README.md)；现行状态见 [`docs/STATUS.md`](docs/STATUS.md)。

Orange Pi Zero 3（Allwinner H618）板级设备树，面向主线内核 6.18 / 7.2.13 / 7.3.10 / 7.4。

## 文件

| 文件 | 说明 |
|---|---|
| `patches/zero3-dt.patch` | **基础维护入口**。相对主线 dts 的纯追加补丁：0 行删除、110 行新增、2 个 hunk；适用 6.18 / 7.2.13 / 7.3.10 / 7.4 |
| `patches/optional/zero3-vpu-iommu-7.4.patch` | **7.4 可选补丁**：0 行删除、9 行新增、1 个 hunk；在基础补丁之后应用，去掉 VPU 节点的 `iommus` |
| `sun50i-h618-orangepi-zero3-neo.dts` | 完整版：7.4 主线 dts 应用基础 + 可选补丁后的结果，并已展开所有 `#include`，自包含单文件，内容已冻结 |

基线文件是各内核树里的上游版本：
`arch/arm64/boot/dts/allwinner/sun50i-h618-orangepi-zero3.dts`

## 适用内核

- 实测（编译后在板上跑过冒烟并实机启动）：`6.18.0`、`7.2.13`、`7.3.10`、`7.4`
- `7.3.10`：上游 `sun50i-h618-orangepi-zero3.dts` 与上面三个版本完全一致；`sun50i-h616.dtsi` 相对 7.4 仅少 `video-codec@1c0e000` 节点。
  基础补丁 `patch --dry-run` 无 fuzz，编译 dtb 成功（md5 `3e95ea67a2c6d553b97b54b070b91f32`，不含 VPU 节点）；
  7.3.10 没有 H616 VPU 节点/驱动，不需要也不能打 optional VPU 补丁（会报找不到 `/soc/video-codec@1c0e000`）。
  2026-12-23 该 dtb 已在板子上启动验证通过：无 video-codec/显示节点，`addr-mgt`、WiFi 节点、LED、网络正常，uwe5622-ng 4 模块加载且 smoke 通过（dmesg 仅 panfrost -110 与树外模块 taint；`panfrost -110` 系内核未开 `CONFIG_SUN50I_H6_PRCM_PPU`，开启后已正常 probe，见 D-019）
- `7.4`：基础补丁 `patch --dry-run` 无 fuzz，编译出的 dtb 已在板上启动并跑过 uwe5622 冒烟；
  VPU 解码 H.264 / HEVC / MPEG-2 实测通过（不开 `iommu.passthrough`，GStreamer `v4l2sl*dec` 无头解码）
- 6.18 / 7.2.13 / 7.3.10 / 7.4 四个版本的上游 `sun50i-h618-orangepi-zero3.dts` 本身完全一致
- `7.4` 在 `sun50i-h616.dtsi` 中新增了 `video-codec@1c0e000`（H616/H618 视频引擎 / VPU 节点），
  冻结版 `sun50i-h618-orangepi-zero3-neo.dts` 已按 7.4 上游重新展开，自动包含该节点
  （以及 7.2.13 之后 h616 dtsi 的其余新增节点，如 `sram@1a00000`、`timer@3009000` 等）
- **7.4 VPU 在 4GB 板上的 IOMMU 问题**：7.4 上游该节点带 `iommus = <&iommu 3>, <&iommu 2>`，
  但 `sun50i-iommu` 只能映射 32 位物理地址，而 4GB 内存板上有约 0.9GB 物理地址在 4GB 以上，
  cedrus 的 DMA 分配落到高地址时会失败（`dma alloc of size ... failed`、
  `attempt to map address beyond 4GB`）。可选补丁
  `patches/optional/zero3-vpu-iommu-7.4.patch` 用
  `&{/soc/video-codec@1c0e000} { /delete-property/ iommus; };` 去掉该引用，让 cedrus 走 32 位
  direct DMA（只影响 VPU，4GB 内存仍可全部使用），无需 `mem=3G` 或全局 `iommu.passthrough=1`
- **冻结 dts 可在低版本内核复用**：`sun50i-h618-orangepi-zero3-neo.dts` 固定按 7.4 上游展开，含 7.4 才有的 `video-codec@1c0e000` 等节点；6.18 / 7.2.13 / 7.3.10 内核没有对应驱动时会忽略未知节点。7.3.10 曾直接复用 7.4 冻结 dtb 跑通 uwe5622 驱动冒烟（2026-12-22，驱动侧记录）；本仓库 7.3.10 上板验证用的是基础补丁重编的 dtb（md5 `3e95ea67…`）。6.18 / 7.2.13 复用 7.4 冻结 dts 未单独验证；正式使用仍建议按对应内核源码套基础补丁重新生成。
- 其他 6.18.x / 7.x 版本**未验证**。基础补丁只在文件开头加一行 `#include`、末尾追加节点，上游该文件没有结构性改动时通常可以直接套用，但需自行编译验证。

## 补丁内容

1. **WiFi / BT（SDIO）**
   - `vcc33-wifi`、`vcc-wifi-io`、`wifi-pwrseq`、`&mmc1`（4 位 DDR、非可移除）
   - 需要树外驱动 uwe5622
2. **`addr-mgt` 节点**
   - MAC 地址管理，`hciattach_opi` 与 `sprdwl_ng` 都依赖它
   - 需要树外模块 `sunxi_addr`
3. **板载 LED 默认状态**
   - `led-0` 常灭、`led-1` heartbeat，对齐厂商 6.1 行为
4. **千兆 PHY（YT8531）**
   - `keep-pll-enabled`、`auto-sleep-disabled`
   - 三路 PHY LED 用主线 PHY LED 框架的 `leds` 子节点声明，**不需要内核补丁**
5. **USB**
   - `reg_usb1_vbus` 加 `regulator-always-on`，否则 U-Boot 留下的低电平会让 USB 口没电
6. **7.4 VPU IOMMU 规避（可选补丁）**
   - 去掉 `video-codec@1c0e000` 的 `iommus` 属性，避免 4GB 板上 `sun50i-iommu` 无法映射 >4GB 物理地址导致 cedrus DMA 分配失败
   - 仅 7.4+ 需要；如果后续内核修复了该 IOMMU 的 32 位物理地址限制，可以删掉这条覆盖

## 用法

### 方式一：打补丁（推荐）

6.18 / 7.2.13 / 7.3.10 只打基础补丁；7.4 需要再打 optional 补丁：

```sh
cd linux-7.3.10                  # 或 linux-6.18.0 / linux-7.2.13 / linux-7.4
patch -p1 < /path/to/patches/zero3-dt.patch
# 仅 7.4（h616.dtsi 含 video-codec@1c0e000）：
# patch -p1 < /path/to/patches/optional/zero3-vpu-iommu-7.4.patch
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
     allwinner/sun50i-h618-orangepi-zero3.dtb
```

产物：`arch/arm64/boot/dts/allwinner/sun50i-h618-orangepi-zero3.dtb`

### 方式二：直接用完整 dts

`sun50i-h618-orangepi-zero3-neo.dts` 已经展开全部 `#include`，不再依赖任何内核源码文件，
用 `dtc` 一条命令即可：

```sh
dtc -I dts -O dtb -o sun50i-h618-orangepi-zero3-neo.dtb \
    sun50i-h618-orangepi-zero3-neo.dts
```

产物可直接放进 `/boot/dtbs/allwinner/`。

编译时会看到一条 `unit_address_vs_reg: /soc: node has a reg or ranges property, but no unit name`
警告，这是上游 `sun50i-h616.dtsi` 自带的，与本次改动无关，可以忽略。

注意：这份文件是预处理展开的结果，节点顺序、缩进和 `dt-bindings` 里的常量都已变成展开后的形式，
可读性不如补丁；它只用于存档和直接编译，不要手工编辑。

## 注意

- **GPU 需要内核配置**：7.3.10 / 7.4 内核需开启 `CONFIG_SUN50I_H6_PRCM_PPU=y`，否则 GPU 节点依赖的 `prcm_ppu` 电源域缺失，`panfrost` 会 deferred probe 超时 `-110`。开启后（7.3.10 已验证，重编 Image md5 `08765823…`）`panfrost` 可正常 probe 出 `mali-g31` 并生成 `/dev/dri/card0`、`renderD128`；该配置不在本仓库维护，且 `card0` 只是 GPU DRM 节点，不提供 HDMI 显示输出（显示缺口见 D-016）。
- `addr-mgt` 使用 `allwinner,sunxi-addr_mgt`，上游没有对应 binding，这个节点不能单独投稿上游。
- WiFi 节点同理，要等 uwe5622 进入上游才有意义。
- 其余部分（PHY LED、USB、板载 LED、`&mmc1`）用到的属性都已在现有 binding 内。

## 维护约定

- 日常改动只改 `patches/zero3-dt.patch`（基础）或 `patches/optional/zero3-vpu-iommu-7.4.patch`（仅 7.4 VPU 覆盖）。
- 冻结含义：`sun50i-h618-orangepi-zero3-neo.dts` 是固定快照（当前 = 7.4 上游 + 基础 + 可选补丁展开，md5 见 `docs/STATUS.md`），不随上游升级或补丁编辑自动变化，日常不手改；它本质仍是补丁作用于上游的展开产物，若补丁变更需要同步，必须按 `docs/PIPELINE.md` 显式重新生成并校验/记录，旧快照保留在 git 历史中。
