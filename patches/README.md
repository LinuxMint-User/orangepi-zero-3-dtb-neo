# patches

> 板级设备树补丁的唯一维护入口。

## 目录 / 文件

| 名称 | 内容 |
|---|---|
| `zero3-dt.patch` | 相对上游 `arch/arm64/boot/dts/allwinner/sun50i-h618-orangepi-zero3.dts` 的纯追加补丁：119 行新增、0 行删除、2 个 hunk |

## 维护规则

- 只改本补丁，不手改冻结版 `../sun50i-h618-orangepi-zero3-neo.dts`。
- 保持纯追加、应用顺序无关；无冲突时 `patch -p1 --dry-run` 必须无 fuzz。
- 改动后重新展开冻结 dts（见 `../docs/PIPELINE.md`），并验证冻结 dts 编译出的 dtb 与内核树 `make ... allwinner/sun50i-h618-orangepi-zero3.dtb` 字节一致。
- 新内核变更上游 dts/dtsi 时同步更新 `../README.md` 与 `../docs/DECISIONS.md`。

## 文件统计校验

```bash
git apply --numstat zero3-dt.patch   # 期望：119	0	arch/arm64/boot/dts/allwinner/sun50i-h618-orangepi-zero3.dts
grep -c '^@@' zero3-dt.patch         # 期望：2
```
