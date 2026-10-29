# orangepi-zero-3-dtb-neo

Orange Pi Zero 3（Allwinner H618）板级设备树。

## 文件

| 文件 | 说明 |
|---|---|
| `patches/zero3-dt.patch` | **维护入口**。相对主线 dts 的纯追加补丁：0 行删除、96 行新增、2 个 hunk |
| `sun50i-h618-orangepi-zero3-neo.dts` | 完整版：主线 dts 应用补丁后的结果，并已展开所有 `#include`，自包含单文件，内容已冻结 |

基线文件是各内核树里的上游版本：
`arch/arm64/boot/dts/allwinner/sun50i-h618-orangepi-zero3.dts`

## 适用内核

- 实测（编译后在板上跑过冒烟）：`6.18.0`（LTS）、`7.2.13`
- `patch --dry-run` 仅在这两个版本的原始源码上验证无 fuzz；两个版本的上游 dts 本身完全一致
- 其他 6.18.x / 7.x 版本**未验证**。补丁只在文件开头加一行 `#include`、末尾追加节点，上游该文件没有结构性改动时通常可以直接套用，但需自行编译验证。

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

## 用法

### 方式一：打补丁（推荐）

```sh
cd linux-6.18.0                  # 或 linux-7.2.13
patch -p1 < /path/to/patches/zero3-dt.patch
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

- `addr-mgt` 使用 `allwinner,sunxi-addr_mgt`，上游没有对应 binding，这个节点不能单独投稿上游。
- WiFi 节点同理，要等 uwe5622 进入上游才有意义。
- 其余部分（PHY LED、USB、板载 LED、`&mmc1`）用到的属性都已在现有 binding 内。

## 维护约定

- 日常改动只改 `patches/zero3-dt.patch`。
- `sun50i-h618-orangepi-zero3-neo.dts` 已冻结：与当前补丁逐字节对应，此后不再跟随上游或补丁自动更新；只有补丁内容发生变化时才手工重新生成一次完整版。
