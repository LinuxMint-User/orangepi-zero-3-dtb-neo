# 当前状态（orangepi-zero-3-dtb-neo）

> 最后更新：2026-12-23 13:34 CST (+0800)（改本页前用 `date` 核对）。
> 现行结论以 [`DECISIONS.md`](DECISIONS.md) 的 `active` 行为准；本页只做索引。

## 分支 / 版本

- 仓库：`LinuxMint-User/orangepi-zero-3-dtb-neo`，分支 `main`；当前 HEAD 与推送状态不写入文档，以 `git log -1` / `git status -sb` 为准。
- 基础补丁：`patches/zero3-dt.patch`（相对上游 `sun50i-h618-orangepi-zero3.dts` 纯追加：110 行新增、0 行删除、2 个 hunk，md5 `8f158db9a8ac1571c95dfd4cf085db22`）。
- 可选补丁：`patches/optional/zero3-vpu-iommu-7.4.patch`（9 行新增、0 行删除、1 个 hunk，md5 `e43fba6414962c37deb65d7da32d1b6d`）；仅 7.4+，在基础补丁之后应用。
- 冻结版：`sun50i-h618-orangepi-zero3-neo.dts`（md5 `43721f328bbb93e6b213199ab9378ccd`）= 7.4 上游 + 基础 + 可选；与 7.4 树内构建的 dtb 字节一致，dtb md5 `6ccc9868d7f94fd8c56833eb710e1d54`。
- 已验证内核：
  - `6.18.0`、`7.2.13`、`7.4`：上游 `zero3.dts` 完全相同；7.4 `patch --dry-run` 无 fuzz，板级冒烟与 VPU 硬解通过。
  - `7.3.10`（LTS）：上游 `zero3.dts` 与上述一致，`h616.dtsi` 相对 7.4 仅少 `video-codec@1c0e000`；基础补丁编出的 dtb（md5 `3e95ea67a2c6d553b97b54b070b91f32`）2026-12-23 上板启动验证通过：无 video-codec/显示节点；`addr-mgt`、WiFi 节点、LED、网络正常，uwe5622-ng 4 模块加载且 smoke 通过；dmesg 无崩溃（仅 panfrost probe -110 与树外模块签名 taint；panfrost -110 为内核未开 `CONFIG_SUN50I_H6_PRCM_PPU`，开启后已正常 probe，见 D-019）。

## 里程碑

| 阶段 | 状态 |
|---|---|
| 6.18 / 7.2.13 板级补丁与上板验证 | 完成 |
| 7.4 上游设备树更新（VPU `video-codec@1c0e000`）与冻结 dts 重生成 | 完成（2026-12-21） |
| 7.4 VPU 4GB 板 IOMMU 规避（去 `iommus`）与三格式硬解验证 | 完成（2026-12-21） |
| 文档规范化（本规范） | 完成（2026-12-21） |
| 7.3.10 LTS 兼容：补丁拆分为基础 + optional VPU | 完成（2026-12-23） |
| 7.3.10 基础补丁 dtb 上板验证 | 完成（2026-12-23） |
| 7.3.10 GPU/panfrost 探测（开 `CONFIG_SUN50I_H6_PRCM_PPU`） | 完成（2026-12-23） |
| 显示/HDMI 支持 | 缺口确认（2026-12-21），方案待决策 |

## 当前主线

1. 7.4 板子：默认 IOMMU `Translated`、4GB 内存完整保留；H.264/HEVC/MPEG-2 各解出 10 帧（每份 1,228,800 B）。
2. 7.3.10 LTS：基础补丁 dtb 已上板验证通过；板子当前默认 7310（extlinux 备份 `extlinux.conf.pre-7.3base`）；已开 `CONFIG_SUN50I_H6_PRCM_PPU=y` 重编 7.3.10 Image（md5 `08765823…`，旧版备份 `/boot/Image-7.3.10.pre-ppu`），panfrost 1.7.0 成功 probe `mali-g31`，`/dev/dri/card0`、`renderD128` 出现。
3. 显示：7.3.10/7.4 上游 `h616.dtsi` 无显示节点，7.4 内核缺 H616 HDMI PHY 支持；旧厂商 6.1 镜像有完整显示。当前无画面是上游支持缺口，非本补丁引起；`card0` 只是 GPU DRM 节点，不代表 HDMI 输出。
4. GPU：阻塞为内核配置未开 `CONFIG_SUN50I_H6_PRCM_PPU`，非 DT 问题；配置/Image 改动留内核构建树，不入本仓库（D-019、D-020）。

## 关键否证（勿重试）

- D-003：旧冻结 dts 基于旧快照，缺 7.4 VPU 与 h616 新节点，不能继续作为当前产物。
- D-006：`mem=3G`（牺牲 1GB 内存）与全局 `iommu.passthrough=1`（关闭全局 IOMMU 转换）只是诊断/临时绕过，长期方案是 `D-004`：DT 去掉 `video-codec` 的 `iommus`（现位于 optional 补丁）。
- D-002：不要手改冻结 dts；改补丁后重新展开并做 dtb 字节一致性校验。
- D-001：单一补丁入口已 superseded，见 D-014（基础 + optional 两层）。

## 下一步

1. 板子当前默认 7.3.10；如需回 7.4，恢复 `extlinux.conf.pre-7.3base` 或把 `LABEL 74` 放回首项（用户执行）。
2. 显示/HDMI：待决策（设备树补显示节点 + 7.4/7.3 内核补 H616 HDMI PHY 支持，或继续用厂商 6.1）。
3. 新内核签出后：检查上游 `zero3.dts`/`h616.dtsi` 差异 → 基础补丁 dry-run（7.4+ 另打 optional）→ 编译 dtb → 冻结 dts 字节校验 → 上板冒烟。
4. 冷启动验收（待做）：
   - [ ] 新会话仅凭本仓库 `AGENTS.md` 接手并完成一次补丁 dry-run + 冻结 dts 校验。
