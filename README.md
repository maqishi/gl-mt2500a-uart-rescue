# GL-MT2500A 变砖救回全记录：U-Boot 写不进 eMMC，串口救砖 + 直刷 OpenWrt

> 机器：GL-MT2500A（Brume 2，铝壳，板子 MT2500-V1.1，2022/11/1，MT7981 + MaxLinear PHY）
> 结果：2026-12-29 救回，新 U-Boot 永久写入，直刷 OpenWrt 25.12.7，Argon 主题，旁路由在用。
> 这篇是真人实操记录，图都是当时拍的。不会焊也能做，我就没焊。

> 作者：Man，AI 搭档豆沙包（Muse，Meta 的个人 AI 助手）全程远程操作电脑配合完成：接线我动手，串口、刷机、截图、写教程它干。

> 这个 skill 是通用纯文本，喂给任何 AI 都能照着操作：豆包、DeepSeek、通义千问、WorkBuddy、Kimi、ChatGPT、Claude、Gemini……不管哪个 AI，能读文本就能干，弱一点的 AI 照着一步步来也行。

## 先说结论：两条路

1. **走厂家**：这是厂家承认的批次缺陷。公告里写了保修延长一年、升级后还不行免费换新。我联系客服后，客服给了个方案：我付往返运费，厂家免费维修。**不想折腾的，直接联系厂家，别自己刷。**
2. **自己折腾**：拆机接串口（TTL），用 mtk_uartboot 把新 U-Boot 先塞进内存跑起来，再永久写进 eMMC。全文就是这条路。

## 厂家公告是怎么写的

公告链接：https://docs.gl-inet.com/router/en/4/faq/problem_notification_for_mt2500_x3000_xe3000/

- 2025-03-26 发布，2026-11-11 更新。
- 原文大意：GL-MT2500 / X3000 / XE3000 出现**启动失败、U-Boot 恢复固件失败**，原因是**软件缺陷、某些参数定义错误**，可能缩短机器寿命，厂家道歉。
- 解决办法：**必须先升级 U-Boot，再升级固件，两步都不能省**。哪怕固件已是最新，U-Boot 也必须升。
- 只能用 Chrome / Edge，**不要用 Firefox**。
- **保修免费延长一年**；按公告升级后问题还在的，联系 support@gl-inet.com，**免费换新**。
- 2026 年更新补充：只影响部分批次，2025-07-01 之后下单的大概率是新批次、不用升 U-Boot；不确定批次的，先把型号、固件版本、MAC、故障描述发邮件给厂家确认，再动手。

我的机器就是公告里那种：老 U-Boot（2022.07-rc3，2022-09-12 版）初始化不了 eMMC，网页刷什么都失败。

## 我的症状（对号入座）

- 按住 Reset 通电能进 U-Boot 恢复页（192.168.1.1），上传固件能到 100%，MD5 也对。
- 点更新就跳 `fail.html`：「更新过程中出了问题 / 很可能你选错了文件」。
- 官方 2025 版 U-Boot、官方固件 4.7.15 / 4.5.16、原版 OpenWrt，刷哪个都一样失败。
- 正常开机进不了系统，局域网里找不到它，192.168.8.1 打不开。

这不是文件选错，是老 U-Boot 根本写不进 eMMC。串口日志实锤：

```
Loading Environment from MMC... unable to select a mode: -110
mmc_init: -524
*** Failed to initialize MMC device 0! ***
```

![串口日志：eMMC 初始化失败](images/04-uart-mmc-error.jpg)

## GPT 修复文件：对我们没用

国外论坛有人说，客服邮件发过一个 `gpt_main` 修复文件，在 `http://192.168.1.1/gpt.html` 刷。我也跟客服要到了官方文件（MT2500-gpt_main.bin，17408 字节），实测结果：

- gpt.html 页面能打开，上传 100%，MD5 显示 `4489825f3ee2675417d0d0c8ea924dd4`。
- 点 Update，照样跳 fail.html。

客服后来的说法是：GPT 方案不是公司共识方案，内部只给过 4 个用户，3 个没反馈、1 个明确没效果，可能是最终方案出来前的临时测试；官方有效方案就是按公告升 U-Boot。

所以别在 GPT 上耗了。**要么走厂家维修/换新，要么串口自己救。**（官方 GPT 文件我不公开分发，没拿到厂家许可。）

## 准备东西

- CP2102 USB 转 TTL 模块（3.3V 电平），十几块。
- 公对母杜邦线 3 根。注意是**公对母**：公头插板子孔里，母头套模块针上。我一开始买错过。
- 电脑一台（Windows 就行），装 Tera Term（串口终端）。
- 工具包三个文件：
  - `mtk_uartboot.exe`（GitHub：981213/mtk_uartboot）
  - `mt7981-ram-ddr4-bl2.bin`（OpenWrt 的 RAM 版 BL2）
  - `fip-mt2500-20250224.bin`（官方 2025 版 U-Boot，MD5 `74286e770cfb041b611d80d4adaef189`，SHA256 `90b28ab596783e8cab09e1e38d77a37cdbc1e3b9fba855847bc8248b213a40be`，刷之前自己核对哈希）

拆开就是这样：铝壳、主板、底盖、CP2102 模块。状态：还没接线，先认清板子。下一步看主板全景确认型号版本。

![拆机全家福：外壳、主板、底盖、CP2102](images/family.jpg)

主板全景，左下角丝印 MT2500-V1.1、2022/11/1，中间 MT7981 芯片。状态：确认是这块板、这个批次。下一步找网口边的 UART 孔。

![主板全景 MT2500-V1.1](images/board-overview.jpg)

参考的英文博客（同型号同症状，方法源头，致谢）：https://iraklijani.com/blog/debricking-a-gl-mt2500a-brume-2-with-uart/

## 接线（不会焊版）

拆开铝壳，板子网口边上有 4 个空孔，丝印从上到下：**GND、TX、RX、3.3V**。没有排针，就是空孔。

J13 特写看清楚：四个孔一排，方孔是 3.3V，千万别接。状态：引脚位置确认。下一步按下面表格交叉接线。

![J13 UART 引脚特写 GND TX RX 3.3V](images/j13-uart-pins.jpg)

接法，记住 TX/RX 要交叉：

| 板子 | CP2102 |
|---|---|
| GND | GND |
| TX | RXD |
| RX | TXD |
| 3.3V | **不接！** |

- CP2102 的 +5V、3V3 也都不接。路由器用自己的 5V 电源，模块插电脑 USB。
- 公头针比孔细，把针尖稍微掰弯一点，塞进孔里别住就行。我实测塞稳了不用手压，整晚没掉。
- 三根线针脚绝不能互相碰，也不能碰金属面。放木桌/纸上没事。

接线全景：红线 GND、棕线接板子 TX、橙线接板子 RX，另一头套 CP2102。状态：三根线接好，路由器还没通电。下一步把模块插电脑装驱动。

![接线全景：主板三线连 CP2102](images/wiring-overview.jpg)

CP2102 特写（HW-598A）：红棕橙三根套在 GND、RXD、TXD 上，+5V 和 3V3 两根针空着。状态：模块端接对。下一步插电脑。

![CP2102 HW-598A 特写](images/cp2102-closeup.jpg)

模块插电脑扩展坞，红灯亮就是供电正常。状态：电脑能认硬件了。下一步装驱动、开串口看日志。

![CP2102 插电脑红灯亮](images/cp2102-plugged.jpg)

![CP2102 接线实拍](images/01-cp2102-wiring.jpg)

![模块红灯亮=供电正常，+5V/3V3 空着](images/02-cp2102-led.jpg)

![杜邦线弯针别进孔里，不用手压](images/03-wires-wedged.jpg)

## 第一步：先看串口日志，确认是这个病

1. CP2102 插电脑。Windows 没驱动的话，去 Silicon Labs 官网下 CP210x 驱动，右键 `silabser.inf` 安装。装好设备管理器里是 COM 口（我的是 COM3）。
2. Tera Term 连这个 COM 口，参数 **115200，8 数据位，无校验，1 停止位，无流控**。
3. 路由器通电（不用按 Reset），日志刷出来。看到 `mmc_init: -524` 和 `Failed to initialize MMC device 0`，就是这个批次病，继续往下。看不到日志先查接线 TX/RX 有没有交叉。

## 第二步：内存里先跑新 U-Boot（不写盘，先验证）

原理：老 U-Boot 写不进 eMMC，但芯片 BootROM 还能从串口接收程序。mtk_uartboot 把 BL2 + 新 U-Boot（FIP）塞进内存跑，机器就能正常读 eMMC、启动原系统。

1. Tera Term 先断开 COM 口（不然端口被占）。
2. 路由器断电。电脑上运行（COM 口号换成你的）：

```
mtk_uartboot.exe -s COM3 -a -p mt7981-ram-ddr4-bl2.bin -f fip-mt2500-20250224.bin
```

3. 看到 `Handshake...` 等待后，给路由器通电。程序会把 BL2 和 FIP 发过去，显示 `FIP sent`。

![FIP 已发送，内存启动成功](images/05-fip-sent.jpg)

4. 这时新 U-Boot 在内存里跑，会直接启动 eMMC 里的原系统。Tera Term 重连 COM3，按回车看到 `GL-MT2500 login:`，用 root + 你原来的密码登录。**能登录 = eMMC 是好的，只是老 U-Boot 写不进去。**

> 踩坑：博客里的方法是内存启动后赶紧打 `gl` 中断自动启动，进 U-Boot 命令行用 `mtkupgrade fip` + XMODEM 写。我试了三次，`gl` 都没赶上（窗口焦点问题）。不用死磕，下面这个方法更稳。

## 第三步：从系统里把新 U-Boot 永久写进 eMMC

系统已经跑起来了，直接在 Linux 里写 FIP 分区：

1. 电脑网线插路由器 LAN 口，电脑网卡手动 IP `192.168.1.2 / 255.255.255.0`。
2. 串口里给路由器临时加 IP（原系统 LAN 可能不是 1 段）：

```
ip addr add 192.168.1.10/24 dev br-lan
ip link set br-lan up
```

3. 电脑 SSH 登录 `root@192.168.1.10`，把 `fip-mt2500-20250224.bin` 传到路由器 `/tmp/`（Tera Term 自带 SCP 传输就行）。
4. 核对哈希，必须和前面给的一致：

```
md5sum /tmp/fip-mt2500-20250224.bin
# 74286e770cfb041b611d80d4adaef189
```

5. 先备份旧 FIP 分区（mmcblk0p4，2MiB），再写入，写完读回校验：

```
dd if=/dev/mmcblk0p4 of=/tmp/fip-old-backup.bin bs=4096
dd if=/tmp/fip-mt2500-20250224.bin of=/dev/mmcblk0p4 bs=4096 conv=fsync
head -c 641261 /dev/mmcblk0p4 | md5sum
# 读回 MD5 必须还是 74286e770cfb041b611d80d4adaef189
sync
reboot
```

![写入完成，读回哈希一致](images/06-fip-write-verified.jpg)

6. 重启后串口看到系统自己启动到 login，**救回来了**。再按住 Reset 通电进恢复页，页脚显示 `U-Boot 2022.07-rc3 (Feb 24 2025 ...)`，老 U-Boot 没了。

![重启后自己启动到登录提示](images/07-reboot-login.jpg)

> 警告：写分区这一步别断电、别碰线。分区号 p4 是这台机器实测的，动手前 `cat /proc/partitions` 自己确认一遍，别照抄别人的。

## 第四步：刷 OpenWrt（或官方固件）

新 U-Boot 的网页恢复能正常写了：

- 刷官方固件：按公告来，192.168.1.1 上传官方固件。
- 刷原版 OpenWrt：**用 sysupgrade 包，不要用 factory 包**。我实测 factory 包被新 U-Boot 网页拒绝（fail.html），sysupgrade 包一次成功。型号选 MaxLinear 版（这台是 MaxLinear PHY，Airoha 版不对）。

刷完重启，串口看到 OpenWrt 启动、进 root shell，后台 192.168.1.1 能打开，就算全活了。记得设 root 密码。

![OpenWrt 启动中，MaxLinear PHY 识别正常](images/08-openwrt-booting.jpg)

![OpenWrt root shell，救砖完成](images/09-openwrt-shell.jpg)

## 我现在的用法（旁路由）

- 2.5G 口插主路由 LAN，1G 口和 2.5G 口桥接，当交换机口用。
- **血泪提醒：两个口桥接后，绝不能同时插同一台路由器，会成环路把整个局域网冲垮。**我当晚就干了这事，家里网络直接不稳定，拔掉一根才恢复。
- 固定 IP 和主路由同段，手机直接输 IP 进后台；另保留 192.168.8.1 别名，带出去时手机手动网关指它。

## 总结

- 这是厂家承认的批次缺陷，公告在上面。**先找厂家**，换新/维修都比自己拆机强。
- 厂家路走不通、又愿意折腾的：串口日志确认 `mmc_init: -524` → mtk_uartboot 内存启动 → 系统里 dd 写 FIP 分区 → 网页刷 sysupgrade。全程不用焊。
- GPT 文件别试了，官方自己都说不是共识方案，我实测也没用。

救砖过程全程截图存档，问题欢迎留言。方法源头是 Irakli 的英文博客，再次致谢。

## 下载清单（全部官方/原作者链接）

| 东西 | 在哪下 | 链接 |
|---|---|---|
| CP210x 驱动 | Silicon Labs 官网 | https://www.silabs.com/documents/public/software/CP210x_Universal_Windows_Driver.zip |
| Tera Term 串口软件 | GitHub 官方项目 | https://github.com/TeraTermProject/teraterm/releases |
| mtk_uartboot 加载器 | GitHub 原作者 981213 | https://github.com/981213/mtk_uartboot/releases |
| 官方 2025 U-Boot/FIP | GL-iNet 官方 GitHub | https://github.com/gl-inet/mt798x-boot/blob/main/bin/uboot-mt2500-20250224-md5-74286e770cfb041b611d80d4adaef189.bin |
| BL2 内存启动文件 | OpenWrt 官方 | https://downloads.openwrt.org/releases/25.12.7/targets/mediatek/filogic/ |
| OpenWrt 25.12.7 固件（sysupgrade，MaxLinear 版） | OpenWrt 官方 | https://downloads.openwrt.org/releases/25.12.7/targets/mediatek/filogic/openwrt-25.12.7-mediatek-filogic-glinet_gl-mt2500-squashfs-sysupgrade.bin |
| GL 官方固件 | GL-iNet 官网 | https://dl.gl-inet.com/router/mt2500/stable |
| 厂家批次缺陷公告 | GL-iNet 官方文档 | https://docs.gl-inet.com/router/en/4/faq/problem_notification_for_mt2500_x3000_xe3000/ |
| 参考博客（原作者 Irakli） | 作者博客 | https://iraklijani.com/blog/debricking-a-gl-mt2500a-brume-2-with-uart/ |
| Argon 主题 | GitHub 原作者 jerrykuku | https://github.com/jerrykuku/luci-theme-argon/releases |

硬件：CP2102 USB-TTL 模块 + 公对母杜邦线，淘宝/京东搜「CP2102 USB转TTL」和「杜邦线 公对母」就行，几块钱。

---

## 附录：全程 51 步详细实录

每一步都写清：现在是什么状态、图里看什么、下一步到哪。敏感信息已打码。

### 第 1 步：接好线，先别给路由器通电

CP2102 插电脑，红线 GND、棕线 RXD、橙线 TXD。板子 TX 接模块 RXD、板子 RX 接模块 TXD，必须交叉。+5V 和 3V3 空着。状态：线接好，路由器没电。下一步装驱动。

![第 1 步：接好线，先别给路由器通电](images/all/00-wiring-cp2102-plugged-router-unpowered.jpg)

### 第 2 步：发现没驱动

Windows 设置里 CP2102 显示「驱动程序无法使用」。状态：电脑认出硬件但没驱动，串口用不了。下一步下官方驱动。

![第 2 步：发现没驱动](images/all/01-cp2102-driver-unavailable.jpg)

### 第 3 步：下载官方驱动

去 Silicon Labs 官网下 CP210x Universal Windows Driver。状态：驱动包在下载文件夹。下一步解压。

![第 3 步：下载官方驱动](images/all/02-cp210x-driver-downloaded.jpg)

### 第 4 步：解压驱动包

右键解压 zip。状态：解压中。下一步找 inf 文件。

![第 4 步：解压驱动包](images/all/03-driver-extract-dialog.jpg)

### 第 5 步：找到 silabser.inf

解压后有 silabser.inf。状态：安装文件就绪。下一步右键安装。

![第 5 步：找到 silabser.inf](images/all/04-driver-extracted-silabser-inf.jpg)

### 第 6 步：右键安装 inf

右键 silabser.inf 点「安装」。状态：开始装驱动。下一步过安全警告。

![第 6 步：右键安装 inf](images/all/05-silabser-inf-right-click-install.jpg)

### 第 7 步：安全警告点打开

Windows 弹未知发行者警告，点打开。状态：驱动安装中。下一步等成功提示。

![第 7 步：安全警告点打开](images/all/06-driver-security-warning.jpg)

### 第 8 步：驱动装好了

弹窗「操作成功完成」。状态：驱动就绪。下一步开串口软件。

![第 8 步：驱动装好了](images/all/07-driver-install-success.jpg)

### 第 9 步：Tera Term 串口还是灰的

驱动装之前开的 Tera Term 认不到串口。状态：软件开早了。下一步重开新建连接。

![第 9 步：Tera Term 串口还是灰的](images/all/08-tera-serial-still-grey-before-restart.jpg)

### 第 10 步：认出 COM3

新建连接里出现 COM3 CP210x。状态：串口通了。下一步选中它。

![第 10 步：认出 COM3](images/all/09-tera-com3-cp210x.jpg)

### 第 11 步：选中 COM3

选串口 COM3。状态：待设置参数。下一步改波特率。

![第 11 步：选中 COM3](images/all/10-tera-serial-com3-selected.jpg)

### 第 12 步：默认 9600 不对

串口默认 9600，路由器是 115200。状态：参数不对会乱码。下一步改。

![第 12 步：默认 9600 不对](images/all/11-serial-settings-9600-before.jpg)

### 第 13 步：改成 115200 8N1

115200、8 数据位、无校验、1 停止位、无流控。状态：参数正确。下一步通电看日志。

![第 13 步：改成 115200 8N1](images/all/12-serial-settings-115200-8n1.jpg)

### 第 14 步：模块红灯亮

CP2102 红灯常亮是供电正常，+5V/3V3 空着。状态：模块活着。下一步开日志记录。

![第 14 步：模块红灯亮](images/all/13-cp2102-red-led-on.jpg)

### 第 15 步：开串口日志记录

Tera Term 开 Log 存文件。状态：日志会留档。下一步等通电。

![第 15 步：开串口日志记录](images/all/14-tera-log-dialog.jpg)

### 第 16 步：串口等待中

COM3 空白等待。状态：一切就绪，路由器还没通电。下一步通电。

![第 16 步：串口等待中](images/all/15-tera-com3-waiting-before-power.jpg)

### 第 17 步：通电，日志实锤批次病

日志 mmc_init -524、Failed to initialize MMC device 0。状态：老 U-Boot 初始化不了 eMMC，确诊。下一步内存启动新 U-Boot。

![第 17 步：通电，日志实锤批次病](images/all/16-uart-boot-log-mmc-error.jpg)

### 第 18 步：板子通电蓝灯亮

MT2500-V1.1 板子，三根线在网口边，蓝灯亮。状态：硬件活着。下一步看日志顶部确认芯片内存。

![第 18 步：板子通电蓝灯亮](images/all/17-board-powered-blue-led.jpg)

### 第 19 步：日志顶部确认 MT7981

CPU MT7981、1GiB 内存。状态：芯片对版。下一步断开串口跑加载器。

![第 19 步：日志顶部确认 MT7981](images/all/18-uart-boot-log-top.jpg)

### 第 20 步：准备 mtk_uartboot 命令

命令带 COM 口、BL2、官方 FIP。状态：加载器待启动，路由器先断电。下一步启动加载器等握手。

![第 20 步：准备 mtk_uartboot 命令](images/all/19-mtk-uartboot-command.jpg)

### 第 21 步：加载器等握手

显示 Handshake... 状态：加载器在等路由器通电。下一步给路由器通电。

![第 21 步：加载器等握手](images/all/20-mtk-uartboot-handshake-waiting.jpg)

### 第 22 步：踩坑，命令别乱粘

命令粘进错窗口会刷屏。状态：停手关掉错窗口，加载器窗口别关。下一步通电。

![第 22 步：踩坑，命令别乱粘](images/all/21-paste-mess-stop.jpg)

### 第 23 步：内存启动成功

串口出现 GL-MT2500 login。状态：新 U-Boot 在内存跑起来，原系统启动了，eMMC 是好的。下一步登录。

![第 23 步：内存启动成功](images/all/22-ramboot-firmware-login.jpg)

### 第 24 步：登录提示是活的

回车重复出 login。状态：系统响应正常。下一步输 root 登录。

![第 24 步：登录提示是活的](images/all/23-login-prompt-live.jpg)

### 第 25 步：root 登录成功

进到 root shell。状态：能操作系统了。下一步看分区。

![第 25 步：root 登录成功](images/all/24-root-login-success.jpg)

### 第 26 步：确认 FIP 分区是 p4

分区表 mmcblk0p4 是 FIP，2MiB。状态：写入目标确认。下一步本来想进 U-Boot 命令行。

![第 26 步：确认 FIP 分区是 p4](images/all/25-partitions.jpg)

### 第 27 步：线别稳不用手压

杜邦线弯针别进孔很稳。状态：接线可靠。下一步第二次内存启动。

![第 27 步：线别稳不用手压](images/all/26-wires-wedged-no-hold.jpg)

### 第 28 步：加载器后自动开串口

命令链了 Tera Term。状态：想赶在启动前打 gl。下一步通电。

![第 28 步：加载器后自动开串口](images/all/27-loader-plus-tera-command.jpg)

### 第 29 步：FIP sent，内存启动再次成功

BL2 起来、FIP sent、Received FIP。状态：内存启动没问题。下一步看 gl 赶上没。

![第 29 步：FIP sent，内存启动再次成功](images/all/28-fip-sent-received.jpg)

### 第 30 步：gl 没赶上

系统直接启动到 login。状态：中断窗口太短。下一步再试一次或改路线。

![第 30 步：gl 没赶上](images/all/29-missed-gl-login-again.jpg)

### 第 31 步：第三次还是没赶上，改路线

焦点在错窗口。状态：放弃 gl，改在系统里用 SSH 写分区，更稳。下一步给路由器加临时 IP。

![第 31 步：第三次还是没赶上，改路线](images/all/30-fip-sent-second-try.jpg)

### 第 32 步：给 br-lan 加临时 IP

ip addr add 192.168.1.10/24 dev br-lan。状态：路由器有网口地址了。下一步插网线。

![第 32 步：给 br-lan 加临时 IP](images/all/31-temp-ip-br-lan.jpg)

### 第 33 步：网线插 LAN 千兆起来

eth1 Link Up 1Gbps。状态：物理链路通。下一步 ping 电脑。

![第 33 步：网线插 LAN 千兆起来](images/all/32-eth1-link-up-1gbps.jpg)

### 第 34 步：ping 电脑不通

100% 丢包。状态：电脑 IP 没设对。下一步查电脑网卡。

![第 34 步：ping 电脑不通](images/all/33-ping-pc-loss.jpg)

### 第 35 步：USB 网卡绿灯亮

网卡物理连接正常。状态：线没问题，是 IP 问题。下一步看日志排查。

![第 35 步：USB 网卡绿灯亮](images/all/34-usb-ethernet-green.jpg)

### 第 36 步：看系统日志排查

logread 看网络状态。状态：排查中。下一步试 DHCP。

![第 36 步：看系统日志排查](images/all/35-logread.jpg)

### 第 37 步：DHCP 没租约，改手动

临时 DHCP 没发到地址。状态：改电脑手动 IP。下一步设 192.168.1.2。

![第 37 步：DHCP 没租约，改手动](images/all/36-no-dhcp-lease.jpg)

### 第 38 步：电脑手动 192.168.1.2

网卡手动 IP、千兆。状态：电脑和路由器同网段。下一步 SSH。

![第 38 步：电脑手动 192.168.1.2](images/all/37-pc-ethernet-192-168-1-2.jpg)

### 第 39 步：SSH 主机密钥警告

首次连接接受密钥。状态：SSH 通了。下一步登录。

![第 39 步：SSH 主机密钥警告](images/all/38-ssh-hostkey-warning.jpg)

### 第 40 步：SSH 登录成功

SSH 进路由器。状态：可以传文件了。下一步传官方 FIP。

![第 40 步：SSH 登录成功](images/all/39-ssh-login-success.jpg)

### 第 41 步：SCP 传官方 FIP

fip-mt2500-20250224.bin 传到 /tmp。状态：文件到位。下一步核哈希。

![第 41 步：SCP 传官方 FIP](images/all/40-scp-fip-to-tmp.jpg)

### 第 42 步：核对哈希一致

MD5 和官方一致。状态：文件没坏。下一步备份旧分区。

![第 42 步：核对哈希一致](images/all/41-fip-hash-verified.jpg)

### 第 43 步：备份旧 FIP 分区

dd 备份 p4。状态：旧分区留底。下一步正式写入。

![第 43 步：备份旧 FIP 分区](images/all/42-old-fip-backup.jpg)

### 第 44 步：写入完成读回一致

dd 写 p4，读回哈希一致。状态：新 U-Boot 永久写入。下一步重启验证。

![第 44 步：写入完成读回一致](images/all/43-fip-write-readback-verified.jpg)

### 第 45 步：重启内核从 eMMC 启动

内核正常加载。状态：新 U-Boot 能读 eMMC 了。下一步等登录提示。

![第 45 步：重启内核从 eMMC 启动](images/all/44-reboot-kernel-booting.jpg)

### 第 46 步：重启后网口起来

链路正常。状态：启动顺利。下一步确认 login。

![第 46 步：重启后网口起来](images/all/45-reboot-link-up.jpg)

### 第 47 步：自己到 login，救回来了

重启后自动到登录提示。状态：永久救砖成功。下一步刷 OpenWrt。

![第 47 步：自己到 login，救回来了](images/all/46-reboot-login-success.jpg)

### 第 48 步：踩坑，factory 包被拒绝

新 U-Boot 网页拒 factory 格式。状态：换 sysupgrade 包。下一步刷 sysupgrade。

![第 48 步：踩坑，factory 包被拒绝](images/all/47-factory-flash-fail-log.jpg)

### 第 49 步：sysupgrade 刷入启动中

OpenWrt 启动，网口起来。状态：刷机成功。下一步进 shell 确认。

![第 49 步：sysupgrade 刷入启动中](images/all/48-openwrt2512-booting.jpg)

### 第 50 步：OpenWrt root shell

进到 OpenWrt 系统。状态：设 root 密码。下一步确认网络后台。

![第 50 步：OpenWrt root shell](images/all/49-openwrt-root-shell.jpg)

### 第 51 步：网络和后台确认

LAN、LuCI 正常。状态：全部完成，当旁路由用。

![第 51 步：网络和后台确认](images/all/50-openwrt-network-luci.jpg)
