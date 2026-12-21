# 结论台账（orangepi-zero-3-dtb-neo）

> 只看 `active` 行；历史行不改写，只改状态。`状态` 只管生命周期，验证程度看 `类型`。
> 列：ID | 日期 | 主题 | 结论（≤120 字） | 类型（事实/推断/决定） | 证据 | 状态 | 取代

| ID | 日期 | 主题 | 结论 | 类型 | 证据 | 状态 | 取代 |
|---|---|---|---|---|---|---|---|
| D-001 | 2026-12-21 | 维护入口 | 以 `patches/zero3-dt.patch` 为唯一维护入口；相对上游 dts 纯追加（119+、0-、2 hunk） | 决定 | `README.md` 文件表；`git apply --numstat` | active | — |
| D-002 | 2026-12-21 | 冻结 dts | `sun50i-h618-orangepi-zero3-neo.dts` 由 7.4 上游 + 当前补丁 `cpp -P` 展开生成，与树内构建的 dtb 字节一致 | 事实 | commit `f206270`；冻结 dts md5 `43721f32…`；dtb md5 `6ccc9868…` | active | — |
| D-003 | 2026-12-21 | 旧冻结快照 | 旧冻结 dts 基于 7.2.13 旧快照生成，缺 7.4 VPU `video-codec@1c0e000`、`sram@1a00000`、`timer` 等新节点，已过时 | 事实 | 7.4 重新生成比对记录（2026-12-21） | superseded | D-002 |
| D-004 | 2026-12-21 | VPU IOMMU 规避 | 补丁末尾删除 `video-codec@1c0e000` 的 `iommus` 属性，让 cedrus 走 32 位 direct DMA；只影响 VPU，保留 4GB 内存与默认 IOMMU | 决定 | `README.md` 适用内核段；2026-12-21 板上验证 | active | — |
| D-005 | 2026-12-21 | VPU 解码验证 | 去 `iommus` 后默认 IOMMU Translated：H.264/HEVC/MPEG-2 各解出 10 帧（每份 1,228,800 B），dmesg 无 cedrus/iommu/dma 错误 | 事实 | 2026-12-21 用户实机 GStreamer 输出与 dmesg | active | — |
| D-006 | 2026-12-21 | 临时规避方案 | `mem=3G` 与全局 `iommu.passthrough=1` 可让 VPU 解码，但分别牺牲 1GB 内存/关闭全局 IOMMU 转换，仅作诊断，不长期采用 | 事实 | 2026-12-21 对比实验 | superseded | D-004 |
| D-007 | 2026-12-21 | 上游基线 | 6.18 / 7.2.13 / 7.4 的上游 `sun50i-h618-orangepi-zero3.dts` 完全相同；补丁在 7.4 `--dry-run` 无 fuzz | 事实 | `README.md` 适用内核段；2026-12-21 核对 | active | — |
| D-008 | 2026-12-21 | 7.4 上游新增 | 7.4 `sun50i-h616.dtsi` 新增 `video-codec@1c0e000`、`sram@1a00000`、`timer@3009000` 等，冻结 dts 自动继承，无需板级追加节点 | 事实 | `README.md` 适用内核段；7.4 dtsi | active | — |
| D-009 | 2026-12-21 | 以太网 PHY LED | YT8531 三路 LED 用主线 PHY LED 框架的 `leds` 子节点声明，不需要 motorcomm 内核补丁 | 决定 | `README.md` 补丁内容 4 | active | — |
| D-010 | 2026-12-21 | 板级补丁内容 | 补丁补齐 WiFi/BT SDIO、`addr-mgt`、板载 LED 默认、YT8531 `keep-pll-enabled`/`auto-sleep-disabled`、USB VBUS `regulator-always-on` | 决定 | `README.md` 补丁内容 1~5 | active | — |
| D-011 | 2026-12-21 | 旧补丁快照 | 工作区 `uwe5622/board/zero3-dt.patch` 是 6.18 时代快照，不含 7.4 VPU 覆盖，已不是维护入口 | 事实 | 两文件 diff；`../../uwe5622/docs/DECISIONS.md` U-002 | active | — |
| D-012 | 2026-12-21 | 已验证版本 | 6.18.0 / 7.2.13 / 7.4 已在板上启动并跑过 uwe5622 冒烟；其它 6.18.x / 7.x 未验证 | 事实 | `README.md` 适用内核段 | active | — |
| D-013 | 2026-12-21 | 哈希自引用 | 文档不记“当前 HEAD 哈希 / 已推送状态”，只记内容 md5 与溯源用历史提交哈希；避免写文档的提交使自身哈希立即过期 | 决定 | `docs/RECORDING.md` §4；`docs/STATUS.md` 版本行 | active | — |
