# 当前状态（orangepi-zero-3-dtb-neo）

> 最后更新：2026-12-21 21:41 CST (+0800)（改本页前用 `date` 核对）。
> 现行结论以 [`DECISIONS.md`](DECISIONS.md) 的 `active` 行为准；本页只做索引。

## 分支 / 版本

- 仓库：`LinuxMint-User/orangepi-zero-3-dtb-neo`，分支 `main`；当前 HEAD 与推送状态不写入文档，以 `git log -1` / `git status -sb` 为准。
- 维护入口：`patches/zero3-dt.patch`（相对上游 `sun50i-h618-orangepi-zero3.dts` 纯追加：119 行新增、0 行删除、2 个 hunk，md5 `5d13ccc7188746e978bb7e63d41fe68a`）。
- 冻结版：`sun50i-h618-orangepi-zero3-neo.dts`（md5 `43721f328bbb93e6b213199ab9378ccd`）；与用 7.4 树内 dts 构建的 dtb 字节一致，dtb md5 `6ccc9868d7f94fd8c56833eb710e1d54`。
- 已验证内核：`6.18.0`、`7.2.13`、`7.4`；三个版本上游 `zero3.dts` 完全相同，`7.4` `patch --dry-run` 无 fuzz。

## 里程碑

| 阶段 | 状态 |
|---|---|
| 6.18 / 7.2.13 板级补丁与上板验证 | 完成 |
| 7.4 上游设备树更新（VPU `video-codec@1c0e000`）与冻结 dts 重生成 | 完成（2026-12-21） |
| 7.4 VPU 4GB 板 IOMMU 规避（去 `iommus`）与三格式硬解验证 | 完成（2026-12-21） |
| 文档规范化（本规范） | 完成（2026-12-21） |

## 当前主线

1. 补丁已在板子 7.4 上生效：默认 IOMMU `Translated`、4GB 内存完整保留、`cedrus` 无报错；H.264/HEVC/MPEG-2 各解出 10 帧（每份 1,228,800 B）。
2. 7.4 VPU 的 `iommus` 删除是基于 `sun50i-iommu` 只能映射 32 位物理地址的规避；如后续内核修复该限制，可重新评估是否删除覆盖。
3. 其它 6.18.x / 7.x 版本未验证，新增版本需自行 `patch --dry-run` + 编译 dtb 验证。

## 关键否证（勿重试）

- D-003：旧冻结 dts 基于旧快照，缺 7.4 VPU 与 h616 新节点，不能继续作为当前产物。
- D-006：`mem=3G`（牺牲 1GB 内存）与全局 `iommu.passthrough=1`（关闭全局 IOMMU 转换）只是诊断/临时绕过，长期方案是 `D-004`：DT 去掉 `video-codec` 的 `iommus`。
- D-002：不要手改冻结 dts；改补丁后重新展开并做 dtb 字节一致性校验。

## 下一步

1. 新内核签出后：检查上游 `zero3.dts`/`h616.dtsi` 差异 → `patch -p1 --dry-run` → 编译 dtb → 重新生成冻结 dts 并比对字节 → 上板冒烟。
2. 如需验证 VPU，用 GStreamer `v4l2slh264dec`/`v4l2slh265dec`/`v4l2slmpeg2dec` 无头测试，并看 `dmesg` 有无 cedrus/iommu/dma 报错。
3. 冷启动验收（待做）：
   - [ ] 新会话仅凭本仓库 `AGENTS.md` 接手并完成一次补丁 dry-run + 冻结 dts 校验。
