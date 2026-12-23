# 结论台账（orangepi-zero-3-dtb-neo）

> 只看 `active` 行；历史行不改写，只改状态。`状态` 只管生命周期，验证程度看 `类型`。
> 列：ID | 日期 | 主题 | 结论（≤120 字） | 类型（事实/推断/决定） | 证据 | 状态 | 取代

| ID | 日期 | 主题 | 结论 | 类型 | 证据 | 状态 | 取代 |
|---|---|---|---|---|---|---|---|
| D-001 | 2026-12-21 | 维护入口 | 以 `patches/zero3-dt.patch` 为唯一维护入口；相对上游 dts 纯追加（119+、0-、2 hunk） | 决定 | `README.md` 文件表；`git apply --numstat` | superseded | D-014 |
| D-002 | 2026-12-21 | 冻结 dts | `sun50i-h618-orangepi-zero3-neo.dts` 由 7.4 上游 + 当前补丁 `cpp -P` 展开生成，与树内构建的 dtb 字节一致 | 事实 | commit `f206270`；冻结 dts md5 `43721f32…`；dtb md5 `6ccc9868…` | active | — |
| D-003 | 2026-12-21 | 旧冻结快照 | 旧冻结 dts 基于 7.2.13 旧快照生成，缺 7.4 VPU `video-codec@1c0e000`、`sram@1a00000`、`timer` 等新节点，已过时 | 事实 | 7.4 重新生成比对记录（2026-12-21） | superseded | D-002 |
| D-004 | 2026-12-21 | VPU IOMMU 规避 | 补丁末尾删除 `video-codec@1c0e000` 的 `iommus` 属性，让 cedrus 走 32 位 direct DMA；只影响 VPU，保留 4GB 内存与默认 IOMMU | 决定 | `README.md` 适用内核段；2026-12-21 板上验证 | active | — |
| D-005 | 2026-12-21 | VPU 解码验证 | 去 `iommus` 后默认 IOMMU Translated：H.264/HEVC/MPEG-2 各解出 10 帧（每份 1,228,800 B），dmesg 无 cedrus/iommu/dma 错误 | 事实 | 2026-12-21 用户实机 GStreamer 输出与 dmesg | active | — |
| D-006 | 2026-12-21 | 临时规避方案 | `mem=3G` 与全局 `iommu.passthrough=1` 可让 VPU 解码，但分别牺牲 1GB 内存/关闭全局 IOMMU 转换，仅作诊断，不长期采用 | 事实 | 2026-12-21 对比实验 | superseded | D-004 |
| D-007 | 2026-12-21 | 上游基线 | 6.18 / 7.2.13 / 7.4 的上游 `sun50i-h618-orangepi-zero3.dts` 完全相同；补丁在 7.4 `--dry-run` 无 fuzz | 事实 | `README.md` 适用内核段；2026-12-21 核对 | active | — |
| D-008 | 2026-12-21 | 7.4 上游新增 | 7.4 `sun50i-h616.dtsi` 新增 `video-codec@1c0e000`、`sram@1a00000`、`timer@3009000` 等，冻结 dts 自动继承，无需板级追加节点 | 事实 | `README.md` 适用内核段；7.4 dtsi | active | — |
| D-009 | 2026-12-21 | 以太网 PHY LED | YT8531 三路 LED 用主线 PHY LED 框架的 `leds` 子节点声明，不需要 motorcomm 内核补丁 | 决定 | `README.md` 补丁内容 4 | active | — |
| D-010 | 2026-12-21 | 板级补丁内容 | 补丁补齐 WiFi/BT SDIO、`addr-mgt`、板载 LED 默认、YT8531 `keep-pll-enabled`/`auto-sleep-disabled`、USB VBUS `regulator-always-on` | 决定 | `README.md` 补丁内容 1~5 | active | — |
| D-011 | 2026-12-21 | 旧补丁快照 | 拆分前工作区的 `board/zero3-dt.patch` 是 6.18 时代快照，不含 7.4 VPU 覆盖，已不是维护入口 | 事实 | 两文件 diff；旧工作区文档台账 U-002 | active | — |
| D-012 | 2026-12-21 | 已验证版本 | 6.18.0 / 7.2.13 / 7.4 已在板上启动并跑过 uwe5622 冒烟；其它 6.18.x / 7.x 未验证 | 事实 | `README.md` 适用内核段 | active | — |
| D-013 | 2026-12-21 | 哈希自引用 | 文档不记“当前 HEAD 哈希 / 已推送状态”，只记内容 md5 与溯源用历史提交哈希；避免写文档的提交使自身哈希立即过期 | 决定 | `docs/RECORDING.md` §4；`docs/STATUS.md` 版本行 | active | — |
| D-014 | 2026-12-23 | 补丁拆分 | 基础板级补丁 `patches/zero3-dt.patch`（110+/0-/2 hunk）通用；7.4 VPU 去 `iommus` 拆为 `patches/optional/zero3-vpu-iommu-7.4.patch`（9+/0-/1 hunk），仅 7.4+ 在基础后应用 | 决定 | `README.md` 文件表/用法；`patches/README.md` | active | D-001 |
| D-015 | 2026-12-23 | 7.3.10 差异 | 7.3.10 与 7.4 上游 `zero3.dts` 一致；`h616.dtsi` 仅少 `video-codec@1c0e000`；7.3.10 无 H616 VPU 驱动，基础补丁编译 dtb 成功（md5 `3e95ea67…`） | 事实 | 7.3.10/7.4 树 diff；7.3.10 dtb 编译（2026-12-23） | active | — |
| D-016 | 2026-12-23 | HDMI/显示缺口 | 7.3.10/7.4 上游 `h616.dtsi` 无显示节点，7.4 内核缺 H616 HDMI PHY 支持；旧 6.1 厂商镜像有完整显示；无画面为上游支持缺口，非本补丁问题 | 事实 | 板子 `/sys/class/drm` 为空；7.4 源码核对；厂商镜像反编译（2026-12-21） | active | — |
| D-017 | 2026-12-23 | 7.3.10 DT 复用 | 2026-12-22 驱动侧在 7.3.10 内核复用 7.4 冻结 dtb，WiFi/BT 冒烟通过；7.3 专用 dtb 尚未上板验证 | 事实 | 用户转述 uwe5622-ng 侧 2026-12-22 结论 | superseded | D-018 |
| D-018 | 2026-12-23 | 7.3.10 上板验证 | 7.3.10 + 基础补丁 dtb（md5 `3e95ea67…`）上板启动通过：无 video-codec/显示节点；addr-mgt、WiFi 节点、LED、网络、4 模块正常；dmesg 仅 panfrost -110 与树外模块 taint | 事实 | 板子 SSH 检查（2026-12-23）；uwe5622-ng smoke 通过 | active | D-017 |
| D-019 | 2026-12-23 | 7.3.10 GPU 探测 | 7.3.10/7.4 `.config` 未开 `CONFIG_SUN50I_H6_PRCM_PPU`，GPU 依赖的 `prcm_ppu` 电源域缺失致 panfrost deferred 超时 -110；开启后重编 7.3.10 Image（md5 `08765823…`）panfrost 1.7.0 成功 probe mali-g31，生成 `card0`/`renderD128` | 事实 | 7.3.10 Kconfig/`.config`；板子 dmesg 与 `/dev/dri`（2026-12-23）；上游 `zero3.dtsi` 已 `&gpu status=okay` | active | — |
| D-020 | 2026-12-23 | GPU 修复归属 | GPU 阻塞是内核配置/重编问题，非 DT 补丁；`CONFIG_SUN50I_H6_PRCM_PPU=y` 与重编 Image 保留在内核构建树，不入本仓库；`card0` 仅为 GPU DRM 节点，不提供 HDMI 显示输出（显示缺口仍见 D-016） | 决定 | 2026-12-23 内核构建与板子验证；`docs/STATUS.md` | active | — |
| D-021 | 2026-12-23 | 冻结 dts 语义与跨版本 | 冻结 dts 是固定快照（不随上游/补丁自动变化、不手改）；含 7.4 的 `video-codec` 等节点，低版本内核无驱动会忽略，7.3.10 曾复用 7.4 冻结 dtb 跑通驱动冒烟；补丁变更需显式重建并更新记录，旧快照留在 git 历史 | 决定 | `README.md` 适用内核/维护约定；驱动侧 2026-12-22 记录 | active | — |
