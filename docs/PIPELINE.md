# PIPELINE（orangepi-zero-3-dtb-neo）

## 分层归因

- **层 1（补丁）**：`patches/zero3-dt.patch` 作用在上游 `arch/arm64/boot/dts/allwinner/sun50i-h618-orangepi-zero3.dts`（纯追加）。
- **层 2（冻结产物）**：打补丁后的 dts 经 `cpp -P` 展开为 `sun50i-h618-orangepi-zero3-neo.dts`（加固定注释头），应可独立用 `dtc` 编译。
- **层 3（运行）**：内核构建树生成 `sun50i-h618-orangepi-zero3.dtb` → 板子 `/boot/dtbs/allwinner/` → extlinux `FDT` 指向 → 启动后 `/proc/device-tree` 与 dmesg 验证。
- 归因三问：① 补丁/产物有对应节点？② dmesg 或 `/proc/device-tree` 有证据？③ 冻结 dts 与树内 dtb 一致？三问都为“是”仍卡，再查“谁应该调它”。

## 补丁与产物规则

- 维护入口只改 `patches/zero3-dt.patch`；保持 0 行删除、2 个 hunk 的纯追加形态（当前 119+/0-）。
- 改补丁后重新展开冻结 dts；**禁止手改** `sun50i-h618-orangepi-zero3-neo.dts`。
- 交付 dtb 必须与冻结 dts 编译结果字节一致；dtb 不入库（由内核树构建）。

## 固定命令

```bash
# 在内核树根目录（7.4 树在 ~/.cache/uwe5622-build/linux-7.4）
patch -p1 --dry-run < <repo>/patches/zero3-dt.patch
patch -p1 < <repo>/patches/zero3-dt.patch
JOBS=$(( $(nproc) - 2 )); [ "$JOBS" -lt 1 ] && JOBS=1
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j"$JOBS" allwinner/sun50i-h618-orangepi-zero3.dtb
md5sum arch/arm64/boot/dts/allwinner/sun50i-h618-orangepi-zero3.dtb

# 本地补丁统计（应显示 119 0）
git apply --numstat patches/zero3-dt.patch

# 冻结 dts 校验（dtc 编译后与树内 dtb 比对 sha256/md5）
```

## 交付校验

- 冻结 dts 与树内构建 dtb 字节一致（当前 dtb md5 `6ccc9868d7f94fd8c56833eb710e1d54`）。
- 上板后检查 `/proc/device-tree` 节点（`video-codec@1c0e000` 无 `iommus`、`addr-mgt`、`vcc33-wifi`、`wifi-pwrseq` 等）与 dmesg 无错误。
- 装 dtb/改 extlinux/重启属于危险操作，由用户执行或确认。
