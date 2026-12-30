# GL-MT2500A 串口救砖 Skill（给任何 AI 照着操作）

适用：GL-MT2500A（Brume 2）批次缺陷变砖。症状：U-Boot 恢复页能开、上传 100%、点更新跳 fail.html，刷什么都失败；正常开机进不了系统。

先说清两条路，让用户选：
1. 走厂家：官方公告 https://docs.gl-inet.com/router/en/4/faq/problem_notification_for_mt2500_x3000_xe3000/ 承认批次缺陷（参数定义错误），保修延一年，升级后还不行免费换新。先联系 support@gl-inet.com。
2. 自己折腾：串口救砖，本 skill 全流程。实测 2026-12-29 成功。

不要试 GPT 修复文件：官方客服说非共识方案（4 用户 3 无反馈 1 无效），实测 gpt.html 上传后仍 fail.html。不要公开分发官方 GPT 文件（无厂家许可）。

> 作者：Man，AI 搭档豆沙包（Muse，Meta 的个人 AI 助手）全程远程操作电脑配合完成：接线我动手，串口、刷机、截图、写教程它干。

> 这个 skill 是通用纯文本，喂给任何 AI 都能照着操作：豆包、DeepSeek、通义千问、WorkBuddy、Kimi、ChatGPT、Claude、Gemini……不管哪个 AI，能读文本就能干，弱一点的 AI 照着一步步来也行。

## 准备
- CP2102 USB-TTL（3.3V），公对母杜邦线 3 根（公头插板孔，母头套模块针）
- Windows 电脑 + Tera Term
- mtk_uartboot（GitHub 981213/mtk_uartboot）、mt7981-ram-ddr4-bl2.bin（OpenWrt RAM BL2）、fip-mt2500-20250224.bin（官方 2025 U-Boot，MD5 74286e770cfb041b611d80d4adaef189，SHA256 90b28ab596783e8cab09e1e38d77a37cdbc1e3b9fba855847bc8248b213a40be，刷前核哈希）

## 接线（不焊）
板子网口边 4 空孔，丝印上→下 GND/TX/RX/3.3V。
- 板 GND → 模块 GND
- 板 TX → 模块 RXD
- 板 RX → 模块 TXD（TX/RX 必须交叉）
- 板 3.3V 不接；模块 +5V/3V3 不接
- 路由器用自己 5V 电源，模块插电脑 USB
- 公针尖掰弯别进孔；三针绝不互碰、不碰金属面

判断接线对错看针脚落孔，不要只看线身位置，连接器外壳会挡住孔。

## 步骤
1. 装 CP210x 驱动（Silicon Labs 官网，右键 silabser.inf 安装），确认 COM 口。
2. Tera Term 连 COM，115200 8N1 无流控。路由器通电看日志：出现 `mmc_init: -524` + `Failed to initialize MMC device 0` = 批次病确认。无日志先查 TX/RX 交叉。
3. Tera Term 断开 COM。路由器断电。运行：
   `mtk_uartboot.exe -s COM3 -a -p mt7981-ram-ddr4-bl2.bin -f fip-mt2500-20250224.bin`（COM 号换实际）
   看到 Handshake 等待后给路由器通电，显示 FIP sent。
4. Tera Term 重连 COM，回车见 `GL-MT2500 login:`，root + 原密码登录。能登录 = eMMC 好，只是老 U-Boot 写不进。
   - 不要死磕打 `gl` 中断进 U-Boot 命令行，窗口焦点容易错过；下面系统里写更稳。
5. 电脑网线插 LAN，电脑手动 IP 192.168.1.2/24。串口里：
   `ip addr add 192.168.1.10/24 dev br-lan; ip link set br-lan up`
6. SSH root@192.168.1.10，传 fip 文件到 /tmp，核 MD5。
7. 先 `cat /proc/partitions` 确认 FIP 分区（实测 mmcblk0p4，2MiB），备份旧分区，再写：
   `dd if=/dev/mmcblk0p4 of=/tmp/fip-old-backup.bin bs=4096`
   `dd if=/tmp/fip-mt2500-20250224.bin of=/dev/mmcblk0p4 bs=4096 conv=fsync`
   `head -c 641261 /dev/mmcblk0p4 | md5sum` 必须等于官方 MD5
   `sync; reboot`
   写分区时别断电别碰线。
8. 重启后串口到 login = 救回。按 Reset 通电进恢复页，页脚应为 U-Boot Feb 24 2025 版。
9. 刷固件：官方固件按公告；原版 OpenWrt 用 sysupgrade 包（factory 包被网页拒绝），选 MaxLinear 版（先确认 PHY，Airoha 版不对）。刷完设 root 密码。

## 验证标准（没验到不许报成功）
- eMMC 可读：内存启动后能登录原系统
- 永久写入：dd 读回哈希一致 + 重启自己到 login + 恢复页新 U-Boot 版本
- OpenWrt 成功：后台能打开 / 串口 root shell，报版本号

## 旁路由提醒
两网口桥接后绝不同插同一路由器，会环路冲垮局域网。带出去只插 2.5G 口一根线。

参考：https://iraklijani.com/blog/debricking-a-gl-mt2500a-brume-2-with-uart/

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
