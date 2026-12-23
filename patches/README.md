# patches

> 板级设备树补丁维护入口（基础 + 可选用）。

## 目录 / 文件

| 名称 | 内容 |
|---|---|
| `zero3-dt.patch` | 基础板级补丁，相对上游 `arch/arm64/boot/dts/allwinner/sun50i-h618-orangepi-zero3.dts` 纯追加：110 行新增、0 行删除、2 个 hunk；适用 6.18 / 7.2.13 / 7.3.10 / 7.4 |
| `optional/zero3-vpu-iommu-7.4.patch` | 7.4 专用可选补丁：9 行新增、0 行删除、1 个 hunk；须在基础补丁之后应用；仅内核含 `video-codec@1c0e000` 时使用 |

## 维护规则

- 只改补丁，不手改冻结版 `../sun50i-h618-orangepi-zero3-neo.dts`。
- 基础补丁保持纯追加、应用顺序无关；无冲突时 `patch -p1 --dry-run` 必须无 fuzz。
- optional 补丁只在基础补丁之后应用；7.3.10 / 6.18 / 7.2.13 无 `video-codec@1c0e000`，不要应用。
- 改动后重新展开冻结 dts（见 `../docs/PIPELINE.md`），并验证冻结 dts 编译出的 dtb 与内核树 `make ... allwinner/sun50i-h618-orangepi-zero3.dtb` 字节一致。
- 新内核变更上游 dts/dtsi 时同步更新 `../README.md` 与 `../docs/DECISIONS.md`。

## 文件统计校验

```bash
git apply --numstat zero3-dt.patch   # 期望：110	0	arch/arm64/boot/dts/allwinner/sun50i-h618-orangepi-zero3.dts
grep -c '^@@' zero3-dt.patch         # 期望：2
git apply --numstat optional/zero3-vpu-iommu-7.4.patch   # 期望：9	0	arch/arm64/boot/dts/allwinner/sun50i-h618-orangepi-zero3.dts
grep -c '^@@' optional/zero3-vpu-iommu-7.4.patch         # 期望：1
```
