# AGENTS.md（orangepi-zero-3-dtb-neo）

> 本文件规定“怎么在本仓库里工作”；背景见 `README.md` 与 `docs/STATUS.md`，记录规范见 `docs/RECORDING.md`。

## 新会话第一步（不要跳过）

0. 跑 `date '+%F %T %Z (%z)'`、`git status --short`、`git log --oneline -5`。
1. 按顺序读：`docs/STATUS.md` → `docs/DECISIONS.md` 的 `active` 行 → `README.md` 的“适用内核/补丁内容/用法”小节 → `docs/PIPELINE.md`。
2. 向用户复述三句话：**现在做到哪、卡在哪、下一步建议**；改文件前等用户确认，纯只读提问直接回答。

## 与用户协作

- “讨论/先看看/想想”只分析不改动；“执行/继续/开工”再动手。
- 引用用户要求用原话；回复简短；一次只给一条可复制命令。
- 删除/覆盖补丁、冻结 dts 或用户镜像前先列清单并征得同意；不扩大范围。

## 危险操作清单

| 类别 | 例子 | 谁执行 |
|---|---|---|
| 危险：板子实机 | 装新 dtb/内核、改 `/boot/dtbs`、改 `/boot/extlinux/extlinux.conf`、板子 `sudo`/`reboot`、刷写 TF 卡 | 用户执行或先问 |
| 危险：外部与不可逆 | `git push`、删除 `patches/zero3-dt.patch`/optional 补丁或冻结 dts、删除本机内核构建树、覆盖已发布 tag | 用户执行或先问 |
| 危险：依赖与外网 | 下载内核源码、安装 dtc/cpp/工具链 | 用户执行或先问 |
| 安全：仓库内与本地构建 | 读文件、改仓库内文档/补丁、用本机已有的 7.4 / 7.3.10 内核树编译 dtb/内核、本地校验、本地 git commit、追加 journal、`/tmp` 临时文件并清理 | AI 可直接执行并报告 |

## 硬规则

- `patches/zero3-dt.patch` 是基础板级补丁（唯一日常维护入口）；相对上游 `sun50i-h618-orangepi-zero3.dts` 保持**纯追加**（当前 110 行新增、0 行删除、2 个 hunk），补丁文件开头第一个 hunk 只加一行 `#include`。
- `patches/optional/zero3-vpu-iommu-7.4.patch` 是 7.4 专用可选补丁（当前 9 行新增、0 行删除、1 个 hunk），必须在基础补丁之后应用；仅内核含 `video-codec@1c0e000` 时使用（7.4+）。
- `sun50i-h618-orangepi-zero3-neo.dts` 是冻结产物，不手改；对应 7.4 上游 + 基础 + 可选补丁，用 7.4 内核树重新展开生成，并保证与树内 dtb 字节一致（md5 见 `docs/STATUS.md`）。
- 7.4 VPU 的 `iommus` 覆盖只删 `video-codec@1c0e000` 的 `iommus` 属性，不关闭 VPU 节点；不要长期改用 `mem=3G` 或全局 `iommu.passthrough=1`。
- 不把 7.4 VPU 的 IOMMU 规避当作通用 6.18/7.2.13/7.3.10 行为；7.3.10 无该节点与 VPU 驱动，其它内核版本未验证时明确写“未验证”。
- 结论/验证状态按 `docs/RECORDING.md` 记录；未经实机确认只写“已改，待验证”。
- 编译 dtb/内核使用本机无空格内核树（7.4 / 7.3.10，具体路径以本机为准、不写死在文档里），并发取 `nproc - 2`（至少 1），留 2 个核心给其他进程；编译/测试后确认没有后台残留进程，中断后先清理再继续。
- 内核源码树与构建目录放本机无空格缓存路径（路径不写死在文档里），体积大，不进本仓库。

## 重负载编译与 systemd-oomd

- 本机 systemd-oomd 给用户 slice（`app.slice` 等，drop-in `10-oomd-per-slice-defaults.conf`）配了 `ManagedOOMMemoryPressure=kill` / 80%。内核、模块等重负载编译若挂在 `user@1000.service/app.slice/...` 下，内存压力持续超阈值会被连进程树杀掉（曾中断内核编译并影响桌面）。
- `nohup` / `setsid` / `tmux` / `systemd-run --user` / `at` / `cron` 都不解决（仍在受监控的用户 slice，或落在同样有 80% kill 规则的 `system.slice`）。
- 无 sudo 做法：在 `user@1000.service` 下直接建直属子 cgroup（父级 `ManagedOOMMemoryPressure=auto`，不在受监控 slice 内），用外层 shell 把编译命令放进子 shell 再迁入执行，结束后由外层 `rmdir`：

```sh
cg=/sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/build.$$
mkdir "$cg"
bash -c 'echo $$ > "$1/cgroup.procs"; shift; exec "$@"' _ "$cg" \
  make -C <内核树绝对路径> ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(( $(nproc) - 2 ))
rmdir "$cg" 2>/dev/null || true
```

- 不要在已经迁入的 shell 内 `rmdir`（自身还在 cgroup 里会失败）；中断后手动清理残留的空 `build.*` cgroup。
- 不要建在 `app.slice` / `background.slice` / `session.slice` 里；不需要 sudo，也不要关闭或改 oomd 配置。

## 常见坑

- 拆分前工作区的旧补丁快照 `board/zero3-dt.patch`（6.18 时代，缺 VPU 覆盖）已不在本仓库范围；新补丁只在这里维护。
- 旧冻结 dts 曾因基于旧快照缺少 `sram@1a00000`/`timer@3009000`/`h618` 新节点等；重新生成时必须基于最新上游 + 当前补丁。
- 冻结 dts 生成：打补丁后的 7.4 dts（基础 + 可选）用 `cpp -P` 展开（去注释/行标记、十进制数字），加固定注释头；再与内核树 `make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- allwinner/sun50i-h618-orangepi-zero3.dtb` 产物比对字节一致。
- `dtc` 编译时的告警不要用 `2>/dev/null` 藏掉；先看 `dtc-warn.log` 的前几条。
- 6.18 / 7.2.13 / 7.3.10 / 7.4 上游 `sun50i-h618-orangepi-zero3.dts` 完全一致；`h616.dtsi` 的 7.4 相对 7.3.10 仅多 `video-codec@1c0e000`，由冻结 dts 自动继承。

## 提交与记录

- 每完成一个可验证步骤提交一次；前缀 `docs:` / `fix:` / `chore:`。
- 新结论进 `docs/DECISIONS.md`、状态/里程碑变化重写 `docs/STATUS.md`、关键实验追加 `docs/journal/YYYY-MM.md`。
- 文档索引只维护 `docs/README.md`；不要把驱动仓库改动混进本仓库提交。

## 交付格式

中文、简短；结论 + 证据；不确定标明；改完给一条命令。
