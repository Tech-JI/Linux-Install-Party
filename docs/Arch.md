# 安装前的准备

## 0. 终端编辑器 vim 的使用

在安装 Arch Linux 的过程中，经常需要使用到 vim 编辑器。如果你不会使用 vim，可以访问[OpenVim.com](https://openvim.com/)在线学习使用。

## 1. 确保网络环境

如果使用网线接入路由器（dhcp 方式）直接上网则可跳过这一步。如果只能使用无线网络安装，请务必确保wifi名称为英文，因为安装过程中无法输入中文。

## 2. 刻录启动U盘

准备一个 2G 以上的U盘，刻录一个安装启动盘。安装镜像 iso 在[下载页面](https://archlinux.org/download/)下载，注意，你需要选择最新的镜像下载。可以1通过镜像站加速下载[Index of /archlinux/iso/latest/ (ustc.edu.cn)](https://mirrors.ustc.edu.cn/archlinux/iso/latest/)。下载完成后，可以通过校验sha-256哈希确保文件未损坏或被篡改。Windows上校验文件sha-256哈希的命令如下：

```powershell
Get-FileHash -Path 'archlinux-x86_64.iso' -Algorithm SHA256
```

如文件的哈希和正确的sha-256（可以在 https://archlinux.org/download/ -> Checksums and signatures 一段中找到）相同，则文件未损坏或被篡改。

---

Windows 下推荐使用[ventoy](https://www.ventoy.net/cn/doc_start.html)或者[Rufus](https://rufus.ie/)等开源工具进行U盘刻录。

Linux 下可以用 dd 命令刻录。注意 of 的参数为 sdx,不是 sdx1 sdx2 等。

```bash
sudo dd bs=4M if=/path/to/archlinux.iso of=/dev/sdx status=progress oflag=sync
```

> bs=4M 指定一个较为合理的文件输入输出块大小。
> status=progress 用来输出刻录过程总的信息。
> oflag=sync 用来控制写入数据时的行为特征。确保命令结束时数据及元数据真正写入磁盘，而不是刚写入缓存就返回。

## 3. 进入主板 BIOS 进行设置

插入优盘并开机。在开机的时候，连续快速按下 F2/F8/F10/DEL 等（取决于电脑厂商）按键，进入主板的 BIOS 界面。以下厂商的快捷键表仅供参考：

- 华硕 ASRock：F2或DEL
- 华硕 ASUS：套装电脑或笔记本电脑是 F2，主板是 F2 或 DEL
- 宏碁 Acer：F2 或 DEL
- 戴尔 Dell：F2 或 F12
- 精英 ECS：DEL
- 技嘉 Gigabyte / Aorus：F2 或 DEL
- 惠普 HP：电脑笔电 F10，服务器 ESC
- 联想 Lenovo 笔电：F2或Fn+F2
- 联想 Lenovo 桌电：F1
- 联想Lenovo（ThinkPad）：先按Enter再按F1
- 微软 Microsoft Surface 平板：按住音量「上」

## 4. 关闭主板设置中的 Secure Boot

在安全相关的选项卡中，找到一项名为 Secure Boot 的选项，选择 Disable 将其禁用。

## 5. 调整启动方式为 UEFI

在某些旧的主板里，需要调整启动模式为 UEFI,而非传统的 BIOS/CSM。在类似名为 `boot` 的选项卡中，将 Boot Mode 调整为 UEFI，而非 legacy/CSM。如在 VMWare 虚拟机里安装，需要在虚拟机配置文件（如`Arch.vmx`）中加入`firmware = "efi"`，或在虚拟机的设置里选择 `options` -> `advanced` -> `firmware`，改为 UEFI。

## 6. 调整硬盘启动顺序

在类似名为 `boot` 的选项卡中，找到类似名为 Boot Options(名称可能略有差异)的设置选项，将 USB 优盘的启动顺序调至首位。

## 7. 准备安装

最后保存 BIOS 设置并退出，一般的按键是 F10。此时系统重启，不出意外你应该已经进入 archlinux 的安装界面。





# Arch Linux 基础安装

本节从安装最基础的无图形化 ArchLinux 系统开始。[官方安装指南](https://wiki.archlinux.org/index.php/Installation_guide)

## 0. 禁用 reflector

reflector 会为你选择速度合适的镜像源，但其结果并不准确，同时会清空配置文件中的内容，对于新人来讲并不适用，我们首先对其进行禁用。

```bash
systemctl stop reflector.service
```

## 1. 再次确保是否为 UEFI 模式

在一系列的信息刷屏后，可以看到已经以 root 登陆安装系统了，此时可以执行的命令：

```bash
ls /sys/firmware/efi/efivars
```

若输出了一堆东西，即 efi 变量，则说明已在 UEFI 模式。否则请确认你的启动方式是否为 UEFI。

## 2. 连接网络

一般来说，你连接的网络几乎均可以通过 DHCP 的方式来进行 IP 地址和 DNS 的相关设置，你无需进行额外操作。在没有合适网络的情况下，使用手机的移动热点也是很方便的选择。如果你的网络环境需要配置静态 IP 和 DNS,请自行参考 Arch Wiki。

对于有线连接来说，直接插入网线即可。

对于无线连接，则需进行如下操作进行网络连接。

无线连接使用 iwctl 命令进行，按照如下步骤进行网络连接：

```bash
iwctl                           # 执行iwctl命令，进入交互式命令行
device list                     # 列出设备名，比如无线网卡看到叫 wlan0
station wlan0 scan              # 扫描网络
station wlan0 get-networks      # 列出网络 比如想连接YOUR-WIRELESS-NAME这个无线
station wlan0 connect YOUR-WIRELESS-NAME # 进行连接 输入密码即可
exit                            # 成功后exit退出
```

可以等待几秒等网络建立链接后再进行下面测试网络的操作。

```bash
ping www.gnu.org
```

---

**如果**你不能正常连接网络，首先确认系统已经启用网络接口[[1]](https://wiki.archlinux.org/index.php/Network_configuration/Wireless#Check_the_driver_status)。

```bash
ip link  # 列出网络接口信息，如不能联网的设备叫wlan0
ip link set wlan0 up # 比如无线网卡看到叫 wlan0
```

**如果**随后看到类似`Operation not possible due to RF-kill`的报错，继续尝试`rfkill`命令来解锁无线网卡。

```bash
rfkill unblock wifi
```

## 3. 更新系统时钟

```bash
timedatectl set-ntp true    # 将系统时间与网络时间进行同步
timedatectl status          # 检查服务状态
```

## 4. 分区

这里总共设置四个分区，是一个我认为较为通用的方案。以下步骤会清空硬盘。

- EFI 分区[[2]](https://wiki.archlinux.org/title/EFI_system_partition#Mount_the_partition)： `/boot/efi` 1G
- 虚拟内存：4G
- 根目录： `/` 100G
- 用户主目录： `/home` 剩余全部

> 这里根目录的大小仅为参考，一般来说个人日常使用的 linux 分配 100G 已经够用了。根目录最小建议不小于 50G，根目录过小会造成无法更新系统软件包等问题。

首先，运行 `fdisk -l` 命令检查硬盘已有的分区。

其次，运行 `cfdisk` 创建新分区。应该能看到一个 TUI 界面。可以通过方向键及 ENTER 选择。先选择 `gpt` （GUID Partition Table），按 ENTER 。“gpt” 是一种基于 UEFI 的固件系统分区方案。

![An interface that shows four label type.](https://linuxsimply.com/wp-content/uploads/2023/11/20-Select-label-type-2.png)

上下移动光标到 `Free space`，按 ENTER ，输入 `1G` 。重复这一步三次，硬盘大小分别是 4G、100G、默认（剩下所有的）。

![Select "New" and press ENTER to create the first partition.](https://linuxsimply.com/wp-content/uploads/2023/11/21-partitioning-disk-1.png)

![Set 1GB space for the first partition.](https://linuxsimply.com/wp-content/uploads/2023/11/22-Sda1-partition.png)

在下方选项里选择 `Write` 并按 ENTER ，输入 `yes` 确认，然后选择 `Quit` 关闭界面。

最后，运行 `lsblk` 命令查看现在的硬盘分区。应能看到以下输出（注意，不一定是sda1，也可能是nvme0n1p1）：

```bash
root@arch ~ # lsblk
NAME	MAJ:MIN	RM	SIZE	RO	TYPE	MOUNTPOINTS
sda 	  8:0  	 0	  1T	 0	disk
├─sda1	  8:1  	 0	  1G	 0	part
├─sda2	  8:2  	 0	  4G	 0	part
├─sda3	  8:3  	 0	100G	 0	part
└─sda4	  8:4  	 0	895G	 0	part
sr0 	 11:0  	 0	  1G	 0	rom
```

## 5. 格式化

现在为刚刚创建的三个磁盘分区创建文件系统。

sda2 是虚拟内存（swap）。运行以下命令创建并启用虚拟内存：

```bash
mkswap /dev/sda2
swapon /dev/sda2
```

![Create and activate the swap file system.](https://linuxsimply.com/wp-content/uploads/2023/11/30-swap.png)

接下来创建 root 文件系统：

```bash
mkfs.ext4 /dev/sda3
```

![Creates root directory](https://linuxsimply.com/wp-content/uploads/2023/11/31-Creating-root-directory.png)

创建 EFI 文件系统：

```bash
mkfs.fat -F 32 /dev/sda1
```

为用户数据目录创建文件系统：

```bash
mkfs.ext4 /dev/sda4
```

## 6. 挂载磁盘

Mount the created file systems using the commands （***The order matters!***）:

1. **Mount root partition:** Run `mount /dev/sda3 /mnt`
2. **Create boot directory:** Run `mkdir -p /mnt/boot/efi`
3. **Mount boot partition:** Run `mount /dev/sda1 /mnt/boot/efi`
4. **Create home directory:** Run `mkdir -p /mnt/home`
5. **Mount home partition:** Run `mount /dev/sda4 /mnt/home`

最后运行 `lsblk` 检查 Mountpoints 。如果成功则应显示如下：

```bash
root@arch ~ # lsblk
NAME	MAJ:MIN	RM	SIZE	RO	TYPE	MOUNTPOINTS
sda 	  8:0  	 0	  1T	 0	disk
├─sda1	  8:1  	 0	  1G	 0	part	/boot/efi
├─sda2	  8:2  	 0	  4G	 0	part	[SWAP]
├─sda3	  8:3  	 0	100G	 0	part	/
└─sda4	  8:4  	 0	895G	 0	part	/home
sr0 	 11:0  	 1	  1G	 0	rom
```

## 7.镜像源的选择

使用如下命令编辑镜像列表：

```bash
vim /etc/pacman.d/mirrorlist
```

其中的首行是将会使用的镜像源。添加中科大或者清华的放在最上面即可。

> 可以搜索 ustc，将包含 `Server = https://mirrors.ustc.edu.cn/archlinux/$repo/os/$arch` （注意，是 https 不是 http）的一行复制到文件开头

```ini
Server = https://mirrors.ustc.edu.cn/archlinux/$repo/os/$arch
Server = https://mirrors.tuna.tsinghua.edu.cn/archlinux/$repo/os/$arch
```

也可以按需求选择列表里（被注释掉）的其他镜像。

## 8. 安装系统

初始化并配置PGP密钥环

```bash
pacman-key --init
pacman-key --populate
```

必须的基础包

```bash
pacstrap /mnt base base-devel linux linux-headers linux-firmware
```

> 注意，目前需要首先确保等待 pacman-init.service 服务启动后，才能执行 pacstrap 或 pacman 命令安装包，否则会引发错误使得安装过程无法进行。使用 `systemctl status pacman-init.service` 命令来检查当前服务状态。更多内容参考 bbs 中的[帖子](https://bbs.archlinux.org/viewtopic.php?id=278518&p=2)

> 若安装时出现密钥环相关错误，参考此文章[GnuPG-2.1 and the pacman keyring](https://archlinux.org/news/gnupg-21-and-the-pacman-keyring/)并执行其中的命令。

必须的功能性软件

```bash
pacstrap /mnt dhcpcd iwd vim
```

## 9. 生成 fstab 文件

fstab 用来定义磁盘分区

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

复查一下 /mnt/etc/fstab 确保没有错误

```bash
cat /mnt/etc/fstab
```

## 10. change root

把环境切换到新系统的 `/mnt` 下

```bash
arch-chroot /mnt
```

## 11. 时区设置

设置时区，在 `/etc/localtime` 下用 `/usr` 中合适的时区创建符号连接。如下设置上海时区。

```bash
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

随后进行硬件时间设置，将当前的正确 UTC 时间写入硬件时间。

```bash
hwclock --systohc
```

## 12. 设置 Locale 进行本地化

Locale 决定了地域、货币、时区日期的格式、字符排列方式和其他本地化标准。

首先使用 vim 编辑 `/etc/locale.gen`，去掉 `en_US.UTF-8` 所在行以及 `zh_CN.UTF-8` 所在行的注释符号（`#`）。

```bash
vim /etc/locale.gen
```

然后使用如下命令生成 locale。

```bash
locale-gen
```

最后向 `/etc/locale.conf` 导入内容

```bash
echo 'LANG=en_US.UTF-8' > /etc/locale.conf
```

## 13. 设置主机名

首先在 `/etc/hostname` 设置主机名。（原本不存在这个文件，使用 vim 打开并写入后生成该文件）

```bash
vim /etc/hostname
```

加入你想为主机取的主机名，这里比如叫 arch。

接下来在 `/etc/hosts` 设置与其匹配的条目。

```
vim /etc/hosts
```

加入如下内容：

```bash
127.0.0.1   localhost
::1         localhost
127.0.1.1   arch
```



## 14. 为 root 用户设置密码

为 root 用户设置密码。输入密码的时候不会显示输入的字符，但是实际上是输入了的。这是 linux 的安全特性

```bash
passwd root
```

## 15. 安装微码

```bash
pacman -S intel-ucode   # Intel
pacman -S amd-ucode     # AMD
```

## 16. 安装启动引导程序

```bash
pacman -S grub efibootmgr   # grub是启动引导器，efibootmgr被 grub 脚本用来将启动项写入 NVRAM。
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
```

其中的 `--efi-directory` 应与挂载磁盘时 efi 磁盘（sda1）的挂载点相同。本教程中是 `/boot/efi`。

接下来编辑 `/etc/default/grub` 文件，去掉 `GRUB_CMDLINE_LINUX_DEFAULT` 一行中最后的 `quiet` 参数，同时把 `log level` 的数值从 `3` 改成 `5`。这样是为了后续如果出现系统错误，方便排错。同时在同一行加入 `nowatchdog` 参数，这可以显著提高开关机速度。

```bash
vim /etc/default/grub
```

使用 Nvidia 卡的用户需要注意，KDE6 默认使用 wayland session 为默认，如果你需要使用 wayland,则需开启 DRM。同样编辑 `/etc/default/grub` 文件，在 `GRUB_CMDLINE_LINUX_DEFAULT` 一行中最后的加入参数：`nvidia_drm.modeset=1`

最后生成 GRUB 所需的配置文件

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

> 我们在之前的命令中指定了 bootloader-id 为 GRUB，这一般不会出现问题。然而在某些主板安装完成后，你会发现没有 nvme 启动条目。这是因为某些主板的 UEFI 固件在显示 UEFI NVRAM 引导条目之前，需要在特定的位置存放可引导文件，不支持自定义存放 efi 文件[[6]](https://wiki.archlinux.org/index.php/GRUB#Default/fallback_boot_path)。解决方式是使用`--removable` 参数解决一些主板 NVRAM 的兼容性问题。

```bash
grub-install --target=x86_64-efi --efi-directory=/boot/efi --removable
grub-mkconfig -o /boot/grub/grub.cfg
```

除此之外，如果你的主板是一些较老的型号，如 intel 9 系列以下或者较老 AMD 的主板，它们很可能不支持从 nvme 启动系统，虽然可以通过修改 BIOS 加入 NVME 支持模块来解决，但这不在本文讨论范围内。

## 17. 完成安装

```bash
exit                # 退回安装环境#
umount -R  /mnt     # 卸载新分区
reboot              # 重启
```

注意，重启前要先拔掉优盘，否则你重启后还是进安装程序而不是安装好的系统。重启后，开启 dhcp 服务，即可连接网络

```bash
systemctl start dhcpcd  # 立即启动dhcp
ping www.gnu.org      # 测试网络连接
```

若为无线链接，则还需要启动 iwd 才可以使用 iwctl 连接网络

```bash
systemctl start iwd # 立即启动iwd
iwctl               # 和之前的方式一样，连接无线网络
```

到此为止，一个基础的，无 UI 界面的 Arch Linux 已经安装完成了。紧接着下一节，我们来安装图形界面。

> archlinux 在 2021 年 4 月在安装镜像中内置了一个[安装脚本](https://archlinux.org/packages/extra/any/archinstall/)，提供一些选项，即可快速安装。其和所有一键安装脚本类似，提供自动化，且不灵活的安装过程。不建议使用这种安装脚本，除了不灵活的原因，初学者也无法在这种安装过程中学到任何东西。如果你因为任何原因需要快速启动一个基础的 archlinux 环境，那么可以尝试此脚本。
> 


# 桌面环境与常用应用

官方文档: [安装后的工作](https://wiki.archlinux.org/index.php/General_recommendations)
本节只介绍最基本的，能使系统真正意义上可用所需的组件

注: 文档中带有 <sup>AUR</sup> 角标的软件代表是用户自行打包的第三方软件[AUR](https://aur.archlinux.org/)，不在 Arch 官方支持范围内，可能会出现更新不及时、无法安装、使用出错等各种问题。如果遇到问题，你可自行去其 AUR 页面查看其他人的评论中是否有解决方法。如果不是实在没有官方支持的同类软件，则不建议使用。

## 1.确保系统为最新

如果你在做完上一节的内容后，重启并放置过一段时间，那需要先按照上节末尾处的方式重新连接网络，然后更新系统。

```bash
pacman -Syyu    #升级系统中全部包
```

## 2.准备非 root 用户

添加用户，比如新增加的用户叫 testuser

```bash
useradd -m -G wheel -s /bin/bash testuser  #wheel附加组可sudo，以root用户执行命令 -m同时创建用户家目录
```

设置新用户 testuser 的密码

```bash
passwd testuser
```

编辑 sudoers 配置文件

```bash
EDITOR=vim visudo  # 需要以 root 用户运行 visudo 命令
```

找到下面这样的一行，把前面的注释符号 `#` 去掉，`:wq` 保存并退出即可。

```sudoers
#%wheel ALL=(ALL:ALL) ALL
```

这里稍微解释一下
%wheel 代表是 wheel 组，百分号是前缀
ALL= 代表在所有主机上都生效(如果把同样的`sudoers`文件下发到了多个主机上)
(ALL) 代表可以成为任意目标用户
ALL 代表可以执行任意命令
一个更详细的例子:

```sudoers
%mailadmin   snow,rain=(root) /usr/sbin/postfix, /usr/sbin/postsuper, /usr/bin/doveadm
nobody       ALL=(root) NOPASSWD: /usr/sbin/rndc reload
```

组 mailadmin 可以作为 root 用户，执行一些邮件服务器控制命令。可以在 "snow" 和 "rain"这两台主机上执行
用户 nobody 可以以 root 用户执行`rndc reload`命令。可以在所有主机上执行。同时可以不输入密码。(正常来说 sudo 都是要求输入调用方的密码的)

## 3.安装 KDE Plasma 桌面环境

```bash
pacman -S plasma-meta konsole dolphin  #安装plasma-meta元软件包以及终端和文件管理器
```

## 4.配置 greeter sddm

<!-- pacman -S sddm //包含在plasma-meta了 不用单独装
但是plasma-desktop 没有 还是要装
-->

```
systemctl enable sddm
```

## 5.设置交换文件 swap(可选)

在桌面环境中，交换分区或文件用来实现休眠(hibernate)的功能，即将当前环境保存在磁盘的交换文件或分区部分。除此之外，某些特定软件需要 swap 才可以正确运行。交换文件与分区性能相同，且交换文件更为灵活，可随时变更大小，增加与删除。[[1]](https://wiki.archlinux.org/title/Swap#Swap_file)

```bash
dd if=/dev/zero of=/swapfile bs=1M count=4096 status=progress #创建4G的交换空间 大小根据需要自定
chmod 600 /swapfile #设置正确的权限
mkswap /swapfile #格式化swap文件
swapon /swapfile #启用swap文件
```

最后，向/etc/fstab 中**追加**如下内容：

```bash
/swapfile none swap defaults 0 0
```

KDE 自身提供开箱即用的睡眠功能(suspend)，即将系统挂起到内存，消耗少量的电量。休眠(hibernate)会将系统挂起到交换分区或文件，几乎不消耗电量。睡眠功能已可满足绝大多数人的需求，如果你一定需要休眠功能，可以参考[官方文档](https://wiki.archlinux.org/title/Power_management/Suspend_and_hibernate)设置休眠相关步骤。

## 6.开启 32 位支持库

```bash
vim /etc/pacman.conf
```

去掉[multilib]一节中两行的注释，来开启 32 位库支持。

最后:wq 保存退出，刷新 pacman 数据库

```bash
pacman -Syyu
```

重启电脑，即可看到欢迎界面，输入新用户的密码即可登录桌面

## 7.安装基础功能包

进入桌面后，搜索 konsole。它是 KDE 桌面环境默认的命令行终端。

首先先进行桌面环境中的网络设置：

```bash
sudo systemctl disable iwd                                                  #确保iwd开机处于关闭状态，其无线连接会与NetworkManager冲突
sudo systemctl stop iwd                                                     #同上，立即关闭iwd
sudo systemctl enable --now NetworkManager                                  #确保先启动NetworkManager，并进行网络连接 若iwd已经与NetworkManager冲突 则执行完上一步重启一下电脑即可。
```

接下来安装一些基础功能包。

```bash
sudo pacman -S sof-firmware alsa-firmware alsa-ucm-conf                     #一些可能需要的声音固件
sudo pacman -S ntfs-3g                                                      #识别NTFS格式的硬盘
sudo pacman -S adobe-source-han-serif-cn-fonts wqy-zenhei                   #安装几个开源中文字体 一般装上文泉驿就能解决大多wine应用中文方块的问题
sudo pacman -S noto-fonts-cjk noto-fonts-emoji noto-fonts-extra             #安装谷歌开源字体及表情
sudo pacman -S firefox chromium                                             #安装常用的火狐、谷歌浏览器
sudo pacman -S ark                                                          #与dolphin同用右键解压
sudo pacman -S p7zip unrar unarchiver lzop lrzip                            #安装ark可选依赖
sudo pacman -S packagekit-qt5 packagekit appstream-qt appstream             #确保Discover(软件中心）可用 需重启
sudo pacman -S gwenview                                                     #图片查看器
sudo pacman -S git wget kate bind                                                #一些工具
```

> 不要安装过多字体：在字体超过 255 种时，某些 QT 程序可能无法正确显示某些表情和符号，详见链接[2](https://wiki.archlinux.org/title/fonts#Emoji_and_symbols)。

## 8. 设置 DNS

一般来说，如今大多电脑连接的路由器是可以自动处理 DNS 的，如果你的路由器不能处理，则需要额外进行 DNS 的设置。同时，如果使用 ISP 提供的默认 DNS,你的网络访问记录将存在**更大的**，被泄露或被当局存储记录的风险。除此之外，使用 ISP 提供的 DNS 还有可能将某些服务解析至一些已经失效或劣化的服务器。即使你的网络环境可以自动处理 DNS 设置，我们还是建议你使用可信的国际通用 DNS 设置。如下的配置将固定使用谷歌的 DNS,但是网络访问延迟可能增加。在阅读完随后的代理设置一节后，你的 DNS 请求将均通过代理发送，这将在 DNS 发送方面最大限度的保障你的隐私和安全。

vim 编辑/etc/resolv.conf，删除已有条目，并将如下内容加入其中

```bash
nameserver 8.8.8.8
nameserver 2001:4860:4860::8888
nameserver 8.8.4.4
nameserver 2001:4860:4860::8844
```

如果你的路由器可以自动处理 DNS,resolvconf 会在每次网络连接时用路由器的设置覆盖本机/etc/resolv.conf 中的设置，执行如下命令加入不可变标志，使其不能覆盖如上加入的配置[[3]](https://wiki.archlinux.org/title/Domain_name_resolution#Overwriting_of_/etc/resolv.conf)[[4]](https://nssurge.zendesk.com/hc/zh-cn/articles/360011927114-DNS-%E9%85%8D%E7%BD%AE%E6%8C%87%E5%8D%97)。

```bash
sudo chattr +i /etc/resolv.conf
```

## 9.设置系统为中文

打开 _System Settings_ > \_Regional Settings 在语言中添加中文加入，应用即可。

接下来编辑 `~/.config/plasma-localerc` ,将其中的 LANG 值更改为 zh_CN.UTF-8

## 10.安装 yay

AUR 为 archlinux user repository。任何用户都可以上传自己制作的 AUR 包，这也是 Arch Linux 可用软件众多的原因。由于任何人都可上传，也存在对应的风险，一般选用大众认可的包即可。

使用 [yay](https://github.com/Jguer/yay) 或 [paru](https://github.com/Morganamilo/paru) 可以安装 AUR 中的包。由于[中国大陆政府封锁 Github](https://zh.wikipedia.org/wiki/%E5%AF%B9GitHub%E7%9A%84%E5%AE%A1%E6%9F%A5%E5%92%8C%E5%B0%81%E9%94%81#%E4%B8%AD%E5%8D%8E%E4%BA%BA%E6%B0%91%E5%85%B1%E5%92%8C%E5%9B%BD)的原因，你很可能没有办法用 yay 官方仓库中正常的方式安装 yay，所以 ArchLinuxStudio 提供一份可以直接安装的 bin 包以供你在安装时暂时使用。

执行如下命令安装 yay。

```bash
wget https://raw.githubusercontent.com/ArchLinuxStudio/ArchLinuxTutorial/master/docs/res/yay-bin-12.3.3-1-x86_64.pkg.tar.zst
sudo pacman -U yay-bin-12.3.3-1-x86_64.pkg.tar.zst
```

> github.io 与 raw.githubusercontent.com 也被中国大陆政府封锁，只是封锁力度暂时还没有很大。如你在下载过程中卡住，可以尝试 ctrl+c 终止命令后重新尝试下载，也可尝试更换手机热点的网络环境再次进行下载，后文安装 Qv2ray 时同理。当你配置好全局代理后，你将不再需要担心任何网络封锁问题。我们将持续为本书读者提供突破互联网审查的可靠流程。

## 11.安装输入法

[Fcitx5 官方文档](<https://wiki.archlinux.org/index.php/Fcitx5_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)>)
中文及日文输入法均体验良好。

```bash
sudo pacman -S fcitx5-im #基础包组
sudo pacman -S fcitx5-chinese-addons #官方中文输入引擎
sudo pacman -S fcitx5-anthy #日文输入引擎
yay -S fcitx5-pinyin-moegirl #萌娘百科词库 由于中国大陆政府对github封锁，你可能在此卡住。如卡住，可根据后文设置好代理后再安装
yay -S fcitx5-pinyin-moegirl
sudo pacman -S fcitx5-pinyin-zhwiki #中文维基百科词库
sudo pacman -S fcitx5-material-color #主题
```

设置环境变量：编辑文件 `EDITOR=vim sudoedit /etc/environment` 加入以下内容。konsole 以及 dolphin 都需要这些环境变量，倒是 chrome 和 firefox 都不需要就可以输入中文

```bash
GTK_IM_MODULE=fcitx
QT_IM_MODULE=fcitx
XMODIFIERS=@im=fcitx
SDL_IM_MODULE=fcitx
```

打开 _系统设置_ > _区域设置_ > _输入法_，先点击`运行Fcitx`即可，拼音为默认添加项。如你还需要更多输入法如五笔，则再点击`添加输入法`，找到简体中文下的五笔 ，点击添加即可加入五笔输入法。

接下来点击 _拼音_ 右侧的配置按钮，点选`云拼音`和`在程序中显示预编辑文本` 最后应用。

回到输入法设置，点击`配置附加组件`，找到 _经典用户界面_ 在主题里选择一个你喜欢的颜色 最后应用。

注销，重新登陆，就可以发现已经可以在各个软件中输入中文了

---

- RIME
  中州韵输入法引擎（英语：Rime Input Method Engine，又称 Rime 输入法）是由佛振编写的开源中文输入法，目前项目网站、源代码均托管在 GitHub。基于同一个核心架构，该输入法分为三个官方发行版：Linux 发行版中州韵（ibus-rime）、Windows 发行版小狼毫（Weasel）、macOS 发行版鼠须管（Squirrel）。另有数个第三方发行版：Linux 发行版 fcitx-rime、Windows 发行版 PRIME、macOS 发行版 XIME、Android 发行版同文输入法（Trime）、iOS 发行版 iRime。

这里介绍一下 fcitx5-rime 的安装方式
'''bash
sudo pacman -S fcitx5-rime #不是 fcitx-rime，因为 fcitx 与 fcitx5 有版本冲突
'''
然后打开 打开 _系统设置_ > _区域设置_ > _输入法_ >,点击添加输入法，找到 RIME，即可添加 RIME 输入法。
RIME 输入法默认是繁体字按 <key>Ctrl</key>+<key>~</key>,即可打开选单，使用键盘上的<key>←</key><key>→</key>，选择朙月拼音·简化字,回车。

## 12.配置系统默认编辑器

默认情况下，Arch Linux 在一些终端编辑场景使用 vi 编辑器，但是我们使用 vim。如果不做一个额外配置，在 git 等场景下，在终端调用编辑器会出错。编辑 `EDITOR=vim sudoedit /etc/profile` 文件，加入如下内容，将 vim 设置为默认 EDITOR

```bash
export EDITOR='vim'
```

这样就不用在每次执行命令时都指定一遍 `EDITOR=vim` 了。

## 13.启用蓝牙相关功能

对于蓝牙及无线网卡，在 Linux 下推荐使用英特尔产品。博通以及瑞昱产品在兼容性，稳定性方面在 Linux 中表现很差，会带来很多不必要的麻烦，如在驱动，BLE 方面的支持很差或者没有。

如果你有蓝牙设备，需要安装蓝牙软件包并启用蓝牙服务。随后在系统设置中进行添加设备与连接即可。注意，文件传输功能现在需要额外安装包`bluez-obex`，其功能与 2024 年已从 `bluez` 包中分离出来。

```bash
sudo pacman -S bluez bluez-utils bluez-obex
sudo systemctl enable --now bluetooth
```

设置开机自动启用蓝牙设备，编辑`/etc/bluetooth/main.conf`文件，将`AutoEnable`设置为 true 即可。如果一些设备依然无法实现开机自动连接，尝试继续将`Experimental`以及`KernelExperimental`两项的值设置为 true。

博通（Broadcom）网卡在 Linux 下的支持度很差，无论是无线还是蓝牙模块。对于无线功能来说，一般直接安装 broadcom-wl 包即可。

```bash
sudo pacman -S broadcom-wl
```

对于蓝牙模块，需要查阅[broadcom-bt-firmware](https://github.com/winterheart/broadcom-bt-firmware)仓库，在 brcm 文件夹中找到适合于自己网卡型号的 hcd 文件，将其下载并置于 `/lib/firmware/brcm` 文件夹中后重启即可。如果你无法确认自己的网卡型号对应哪一个 hcd 文件，那就全部下载并置于文件夹中。

ref:

- [Broadcom wireless ArchWiki](https://wiki.archlinux.org/title/broadcom_wireless)
- [Fix WiFi and Bluetooth problems in ArcoLinux or Arch Linux](https://kaneis.wordpress.com/2020/12/16/fix-bluetooth-problem-not-scanning-any-devices-in-arcolinux-or-arch-linux-with-broadcom-bluetooth-usb-dongle-or-broadcom-half-mini-card-bcm94352-hmb-azurewave-aw-ce123h-supports-wifi-ac-and-bt4le/)
- [ [Broadcom BCM4352] A fix for empty bluetooth scan/visibility](https://bbs.archlinux.org/viewtopic.php?id=228561)

<!-- ## 11.异型字体设置

个人的设置是英文使用 Hack，中文使用 Noto Sans CJK SC。可以在系统设置->外观->字体中进行设置。如遇到`门复关`等字形现实为日型字体，有关用户全局级别更改日文异型字的设置，可参考[官方文档](<https://wiki.archlinux.org/index.php/Localization_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)/Simplified_Chinese_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)#%E4%BF%AE%E6%AD%A3%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%E6%98%BE%E7%A4%BA%E4%B8%BA%E5%BC%82%E4%BD%93%EF%BC%88%E6%97%A5%E6%96%87%EF%BC%89%E5%AD%97%E5%BD%A2>) -->


# 显卡驱动

现在是 2022 年，显卡驱动的安装在 Arch Linux 上已经变得非常容易。本文区分核芯显卡和独立显卡两大类描述显卡驱动的安装。**注意，确保你已经按照本教程之前的章节安装配置好科学上网、安装好必要的包后再向下进行，不要多个教程混着看，你可能漏掉了本教程前置步骤中的某些操作，从而造成问题。**

> 所有 AMD 显卡建议使用开源驱动。英伟达显卡建议使用闭源驱动，因为逆向工程的开源驱动性能过于低下，本文也只描述英伟达闭源驱动安装。如果你支持自由软件运动，请尽可能使用具有官方支持开源驱动的英特尔和 AMD 显卡。

## 核芯显卡

### 英特尔核芯显卡

[官网文档](https://wiki.archlinux.org/index.php/Intel_graphics)

英特尔核芯显卡安装如下几个包即可。

```bash
sudo pacman -S mesa lib32-mesa vulkan-intel lib32-vulkan-intel
```

> `xf86-video-intel`arch wiki 里写的很多发行版不建议安装它，而应使用 xorg 的 modesetting 驱动(也就是什么都不用装的意思)。经过我们测试目前确实是默认 modesetting 驱动较为稳定。

注意，只有 Intel HD 4000 及以上的核显才支持 vulkan。

### AMD 核芯显卡

对于具有核芯显卡的 AMD 处理器，需要先确定核显架构(Architecture)是什么，再决定安装什么驱动。推荐在 [techpowerup 网站](https://www.techpowerup.com/)进行查询，信息非常全面。在确定了显卡架构后，再根据架构对照[这个文档](https://wiki.archlinux.org/index.php/Xorg#AMD)决定安装什么驱动。**对于 GCN2.0 及以下架构的老显卡，直接安装开源 ATI 驱动即可，原本闭源的老旧的 Catalyst 驱动在 2021 年已被废弃。GCN2.0 及以下架构的老显卡也不要使用开源的 AMDGPU 驱动，因为其仅处于实验性质，需要各种自定义内核编译选项与配置，非常麻烦，得不偿失。**对于新型号，即 GCN3 架构及更新型的核芯显卡，直接安装开源驱动 AMDGPU 即可，也就是以下这几个包。

```bash
sudo pacman -S mesa lib32-mesa xf86-video-amdgpu vulkan-radeon lib32-vulkan-radeon libva-mesa-driver lib32-libva-mesa-driver mesa-vdpau lib32-mesa-vdpau
```

- 比如你的笔记本 cpu 是目前常见的 AMD R7 4800U，那么它的核显为 Vega 8。通过查询，可知其为 GCN 5.0 架构，那么对照 arch 官方文档，你可选择安装 AMDGPU 开源驱动。
- 再比如你的台式机 cpu 是目前常见的 锐龙 5 3400G，那么它的核显为 Vega 11。通过查询，可知其为 GCN 5.0 架构，那么对照 arch 官方文档，你可选择安装 AMDGPU 开源驱动。
- 再老一些的 apu A10-9700 处理器 ，它的核显为 Radeon R7。通过查询，可知其为 GCN 2.0 架构，那么对照 arch 官方文档，你选择安装 ATI 开源驱动。

## 独立显卡

这部分会分为仅有独立显卡(无核显)与同时拥有独立显卡和核芯显卡两种情况进行讲解。

### 英伟达独立显卡

本节建议查看官方文档，此处只列出主要的显卡系列。[官方文档](https://wiki.archlinux.org/index.php/NVIDIA)

较新型号的独立显卡直接安装如下几个包即可。

```bash
sudo pacman -S nvidia nvidia-settings lib32-nvidia-utils #必须安装
```

如果是 GeForce 630 以上到 GeForce 920 以下的老卡，安装 [nvidia-470xx-dkms](https://aur.archlinux.org/packages/nvidia-470xx-dkms/)<sup>AUR</sup>及其 32 位支持包。使用 dkms 驱动同时需要 headers。

```bash
yay -S nvidia-470xx-dkms nvidia-settings lib32-nvidia-470xx-utils linux-headers
```

如果是 GeForce 630 以下到 GeForce 400 系列的老卡，安装 [nvidia-390xx-dkms](https://aur.archlinux.org/packages/nvidia-390xx-dkms/)<sup>AUR</sup>及其 32 位支持包。使用 dkms 驱动同时需要 headers。

```bash
yay -S nvidia-390xx-dkms nvidia-settings lib32-nvidia-390xx-utils linux-headers
```

再老的显卡直接使用[开源驱动](https://wiki.archlinux.org/index.php/Nouveau)即可。

```bash
sudo pacman -S mesa lib32-mesa xf86-video-nouveau
```

---

**在同时拥有核芯显卡和英伟达独立显卡的笔记本上安装驱动是大多数人关注的事情，这里着重讲述。**

> 再次提醒请按照本书前置章节配置好系统后再进行，不要多个教程混看，**尤其是一些过时的教程**。尤其需要注意的是确保 base-devel 包的安装以及配置好科学上网软件，以及使用 X11 模式。

[英伟达双显卡模式官方文档](https://wiki.archlinux.org/index.php/NVIDIA_Optimus) /// [optimus-manager 官方文档](https://github.com/Askannz/optimus-manager/wiki)

若为同时拥有核芯显卡与英伟达独显的笔记本电脑，同样需要按照上述步骤先安装各个软件包。除此之外还需要安装 optimus-manager。可以在核芯显卡和独立显卡间轻松切换。optimus-manager 提供三种模式，分别为仅用独显，仅用核显，和 hybrid 动态切换模式。

```bash
yay -S optimus-manager optimus-manager-qt
```

安装完成后重启即可使用。optimus-manager 安装完成后会默认 enable optimus-manager 的服务，你可在重启前检查其状态，若没有 enable 则手动将其 enable。重启后在菜单栏搜索 optimus-manager 点击即可使用。可在其设置中设置开机自动启动。

```bash
sudo systemctl enable optimus-manager
```

此时你应该已经可以进行显卡切换了，如果有问题，请详细阅读 optimus-manager 的文档，里面有详细的描述。由于各类问题太多，本文不进行描述，optimus-manager 的文档很详尽，请自行查看。此处仅列出几项较为重要的注意事项:

- 如果需要在独显和核显模式间切换，要注意你没安装各类 GPU 监控插件，它们会阻止显卡切换，导致不可预料的错误。
- 不要使用 Nvidia Control Panel 中的`Save to X Configuration file`按钮。会导致配置冲突。
- 在显卡之间的切换时，重新登陆后如在 splash screen 卡住或者黑屏，可以尝试在 tty1 tty2 之间进行切换。
- 如果你在安装 optimus manager 并重启后，直接黑屏卡死，不能进入系统，很有可能是遇到了常见的"ACPI ISSUE"，简单来说，这是笔记本制造商的实现问题。可以尝试在内核启动参数中加入`acpi_osi=! acpi_osi="Windows 2009"` 后再尝试。[[1]](https://github.com/Askannz/optimus-manager/wiki/FAQ,-common-issues,-troubleshooting#when-i-switch-gpus-my-system-completely-locks-up-i-cannot-even-switch-to-a-tty-with-ctrlaltfx)

最后详细说下动态切换模式。本质上其还是使用官方的 [PRIME](https://wiki.archlinux.org/index.php/PRIME#PRIME_render_offload)对闭源驱动的方法进行切换。需要设置三个环境变量，或者用 nvidia-prime 包提供的命令 prime-run，二者本质也是一样的，都是设置三个环境变量。

```bash
sudo pacman -S nvidia-prime
prime-run some_program #使用prime-run前缀来用独显运行某些程序
```

对于 AMD 核显+N 卡独显的读者，optimus-manager 对于这套组合的支持目前已经发布，最新可用版本为 1.4。

---

**如果你不是强烈追求能效控制以及注重电池寿命的用户，那么可以不用往下看了，如果你是，那么需要针对你的硬件以及笔记本型号尝试正确的电源管理方式。此部分的设置可能导致黑屏，并且尝试过程可能较长，也会遇到各类问题，请根据你个人的操作水平自行斟酌是否操作**

电源控制做的事情是，在只用核显的模式下，确保正确关闭独立显卡。而在混合模式下，绝大多数情况下 Nvidia 模块实际是始终开启的，电源控制并不生效。这件事情其实很复杂，因为对于不同的显卡型号，以及笔记本型号的组合，可行的方案都是不同的。笼统来说，最广泛适用的办法是 bbswitch。但仍不建议上来就按照此方式安装使用，因为某些特定的硬件就是会出问题，也就是黑屏。这里建议按照 optimus-manager 官方的文档一步一步来，按步骤尝试，最后找到属于你自己的电脑合适的电源管理方式。**此[文档](https://github.com/Askannz/optimus-manager/wiki/A-guide--to-power-management-options)必须详细阅读！**

针对大多数笔记本适用的 Bbswitch,此处进行安装使用的讲解。首先安装包 bbswitch。若使用其它内核，则安装包 bbswitch-dkms。

```bash
sudo pacman -S bbswitch #安装 bbswitch 切换方式
```

接下来右键点击 optimus-manager 的托盘设置，在 Optimus 选项卡中的 switch method 选择 Bbswitch 即可。

### AMD 独立显卡

AMD 独立显卡的驱动安装步骤实际上 AMD 核芯显卡是相同的，都需要先确定架构，然后选定正确的驱动安装即可。真正需要关注的是如何在核芯显卡和独立显卡间进行切换。可以使用 [PRIME](https://wiki.archlinux.org/title/PRIME#For_open_source_drivers_-_PRIME) 对开源驱动的双显卡切换方式。

此外，可以使用 `glmark2`，`DRI_PRIME=1 glmark2` 分别对核显和独显进行测试，选择分数更高的一个进行使用。可以在 steam 游戏的启动前缀中加入`DRI_PRIME=1 mangohud %command%`来使用独显。(关于 [mangohud](/play/software?id=性能监控))。

笔记本上使用独立显卡运行 steam 游戏的另一个例子。

```bash
DRI_PRIME=1 steam steam://rungameid/570 #运行dota2
DRI_PRIME=1 steam steam://rungameid/730 #运行cs go
```

## 性能测试

[官方文档](https://wiki.archlinux.org/index.php/benchmarking)。

最传统和广为人知的方式为使用`glxgears`命令进行测试，其属于[mesa-utils](https://www.archlinux.org/packages/extra/x86_64/mesa-demos/)包。但其仅仅只能提供简单的测试场景及帧数显示，只测试了当前 OpenGL 功能的一小部分，功能明显不足。我们推荐如下两种工具。

### glmark2

glmark 提供了一系列丰富的测试，涉及图形单元性能（缓冲，建筑，照明，纹理等）的不同方面，允许进行更全面和有意义的测试。 每次测试单独计算帧速率。 最终，用户根据以前的所有测试获得了一个成绩分数。在 archlinux 上属于包[glmark2](https://aur.archlinux.org/packages/glmark2-git)<sup>AUR</sup>

### Unigine benchmark

Unigine 3D 引擎是一个更全面的基准测试工具。 截止目前有五个版本，从旧到新分别是

- sanctuary(2007)
- tropics(2008)
- heaven(2009)
- valley(2013)
- superposition(2017)

可从[AUR](https://aur.archlinux.org/packages/?O=0&K=Unigine)下载全部版本。它们均为专有软件。

## 显卡信息查看

对于英伟达显卡，nvidia-settings 这个包即可全面的展示显卡相关信息。

对于 AMD 显卡，稍微麻烦一些，通过 yay 安装 radeon-profile-git 这个包，同时安装其依赖 radeon-profile-daemon，最后启动这个进程。即可以图形化的方式查看 amd 显卡信息。[github 项目地址](https://github.com/marazmista/radeon-profile)

```bash
sudo systemctl enable --now radeon-profile-daemon.service
```

注意，不要对左下角的 auto low high 进行更改 有 bug 会卡死。同时，显存占用在某些型号显卡上展示可能有误。

## 后续

如果作为一个普通使用者，到这里你的系统已经配置完毕了。不会命令行也没太大关系，你可以慢慢探索 KDE 这个桌面环境，记住时常用如下命令或 Discover 软件更新系统即可。

```bash
sudo pacman -Syyu #更新官方仓库
yay -Syyu #同时更新官方仓库与AUR
```

接下来你可以查阅娱乐、办公、多媒体等章节了解更多使用软件的安装与使用。如果你需要成为一名较为专业的人员，那么请阅读进阶、以及编程等章节。
