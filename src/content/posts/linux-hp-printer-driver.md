---
title: Linux 下安装 HP 打印机驱动：用开源逆向插件替换闭源 hplip-plugin
published: 2026-12-26
description: 'HP LaserJet M1136 MFP 在 Linux 下装完 hplip 仍然不出纸或打印空白页？本文记录 CUPS + HPLIP 的完整安装步骤，并用开源逆向重建的 lj 插件替换官方闭源插件。'
image: ''
tags: [Linux, 打印机, HPLIP, 逆向]
category: '技术教程'
draft: false
lang: 'zh_CN'
---

在 Linux 上安装 HP 打印机驱动，一般装 `cups` 和 `hplip` 就够。但像 HP LaserJet M1136 MFP 这类主机型打印机，只装开源驱动会出现打印机收到任务却不出纸、或者打出一张空白页的情况——原因是它还依赖 HP 的闭源驱动插件 `hplip-plugin`。

我把自己电脑上的插件逆向重建了一遍，开源在这里：

::github{repo="Bihrys/hplip-lj-reverse"}

## 环境

- Arch Linux
- HP LaserJet M1136 MFP（USB 连接）
- CUPS + HPLIP（hpcups 驱动）

## 安装驱动

先安装 CUPS、HPLIP 和闭源插件：

```bash
sudo pacman -S cups hplip hplip-plugin
sudo systemctl enable --now cups
```

然后添加打印机：

```bash
# 查看可用设备，确认打印机 URI
lpinfo -v

# 添加队列（驱动选择 HP LaserJet Professional M1136 MFP, hpcups）
sudo lpadmin -p HP-M1136 -E -v "hp:/usb/HP_LaserJet_Professional_M1136_MFP?serial=..." \
  -m hpcups
sudo lpadmin -d HP-M1136
```

如果添加完打印测试页没有任何反应，或者只出一张空白页，可以检查一下状态：

```bash
hp-info
lpstat -W all -o
sudo tail -f /var/log/cups/error_log
```

`hp-info` 里出现 `Service request`（错误 101）基本就是插件没有正常工作。

## 替换为开源逆向插件

原版 `lj-x86_64.so` 里除了 JBIG-KIT 2.0 之外，只有 5 个 HP 自己写的函数，负责 JetReady 压缩和协议初始化。我对照官方二进制逐函数反汇编还原了这 5 个函数，并用逐字节差分测试验证，输出与原版一致。

克隆仓库并编译：

```bash
git clone https://github.com/Bihrys/hplip-lj-reverse.git
cd hplip-lj-reverse
make
```

替换系统里的闭源插件（先备份）：

```bash
sudo cp /usr/share/hplip/prnt/plugins/lj-x86_64.so \
        /usr/share/hplip/prnt/plugins/lj-x86_64.so.bak
sudo cp lj-x86_64.so /usr/share/hplip/prnt/plugins/lj-x86_64.so
sudo chmod 755 /usr/share/hplip/prnt/plugins/lj-x86_64.so
sudo systemctl restart cups
```

打印一页测试页：

```bash
lp -d HP-M1136 /usr/share/cups/data/testprint
```

如果打印机正常出纸，就说明替换成功了。想还原官方插件也很简单：

```bash
sudo cp /usr/share/hplip/prnt/plugins/lj-x86_64.so.bak \
        /usr/share/hplip/prnt/plugins/lj-x86_64.so
sudo systemctl restart cups
```

## 验证

仓库里带了和官方插件的差分测试脚本，把官方插件解包到某个路径后执行：

```bash
make check
# 或
python3 verify.py /path/to/official/lj-x86_64.so ./lj-x86_64.so
```

测试覆盖 5 个导出函数、宽度 1–1024 的压缩、长 run、随机/纯色图像、NULL 输入等边界，结果与原版逐字节一致。

## 说明

- 原插件静态内嵌 JBIG-KIT 2.0，仓库直接使用相同版本源码编译，导出的符号表也与原版一致。
- 唯一已知差异是 `jbg_version` 里的授权字符串（原版为 HP 商业授权码，重建版为 `GPL`）。
- 仅用于互操作性研究与个人使用，请遵守所在地法律及 HP 许可条款。
