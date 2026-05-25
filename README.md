# PVE Win11 GPU 直通完整配置文档 (VM 102)

> **参考来源：** [爱折腾的老高 — AMD核显直通显示输出简单方法完整版](https://diyforfun.cn/712.html)  
> **PVE 宿主机：** 192.168.100.254  
> **VM ID：** 102  
> **系统：** Windows 11 26H2 (28000.1575)  
> **CPU：** AMD Ryzen 7 8845HS w/ Radeon 780M Graphics  
> **编写日期：** 2026-05-25

---

## 目录

- [一、PVE 安装与基础设置](#一pve-安装与基础设置)
- [二、GRUB 启动参数与设备黑名单](#二grub-启动参数与设备黑名单)
- [三、提取 VBIOS 与制作 GOP ROM](#三提取-vbios-与制作-gop-rom)
- [四、创建 Windows 11 虚拟机](#四创建-windows-11-虚拟机)
- [五、配置 PCI 直通与 USB 直通](#五配置-pci-直通与-usb-直通)
- [六、安装系统与驱动](#六安装系统与驱动)
- [七、安装 RadeonResetBugFix](#七安装- radeonresetbugfix)
- [八、收尾工作](#八收尾工作)
- [九、最终配置总览](#九最终配置总览)
- [十、故障排查](#十故障排查)
- [十一、参考资源](#十一参考资源)

---

## 一、PVE 安装与基础设置

### 1.1 安装 PVE

PVE 系统安装完成，进入 WebUI。当前版本：**pve-manager/8.4.17**，内核 **6.8.12-18-pve**。

### 1.2 换源（清华源）

> 老高备注：PVE 8.0 以上换清华源速度较快，南方可选中科大。

```bash
# （1）备份原始 apt 源
cp /etc/apt/sources.list /etc/apt/sources.list_bak

# 编辑 sources.list
nano /etc/apt/sources.list

# 粘贴以下内容（ctrl+x → y → 回车保存退出）
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm main contrib non-free non-free-firmware
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm-updates main contrib non-free non-free-firmware
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm-backports main contrib non-free non-free-firmware
deb https://mirrors.tuna.tsinghua.edu.cn/debian-security bookworm-security main contrib non-free non-free-firmware
```

```bash
# （2）替换企业源为 PVE 无订阅源
nano /etc/apt/sources.list.d/pve-enterprise.list

# 将原有行注释掉：
# deb https://enterprise.proxmox.com/debian/pve bookworm pve-enterprise
# 添加：
deb https://mirrors.tuna.tsinghua.edu.cn/proxmox/debian/pve bookworm pve-no-subscription
```

```bash
# 创建 PVE 无订阅源文件
nano /etc/apt/sources.list.d/pve-no-subscription.list

# 粘贴：
deb https://mirrors.tuna.tsinghua.edu.cn/proxmox/debian bookworm pve-no-subscription
```

```bash
# （3）更新系统
# 注意：老高提醒，有群友反馈 PVE 8.1.4/5 内核 6.5.13 会导致 AMD 核显直通遇到问题
# 如果当前版本正常，暂时不要运行更新，避免升级到新版内核后出问题
# apt update && apt dist-upgrade -y
```

---

## 二、GRUB 启动参数与设备黑名单

> 这是 GPU 直通最关键的一步，核显直通能否成功就靠这里。

### 2.1 编辑 GRUB 参数

```bash
nano /etc/default/grub
```

找到 `GRUB_CMDLINE_LINUX_DEFAULT`，修改为：

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet initcall_blacklist=sysfb_init pcie_acs_override=downstream,multifunction"
```

**各参数详细说明：**
| 参数 | 作用 |
|------|------|
| `initcall_blacklist=sysfb_init` | **AMD 必须添加！** 防止宿主机抢占核显。如果不加，核显直通后 4K@60Hz 会降为 30Hz（老高实测踩坑经验） |
| `pcie_acs_override=downstream,multifunction` | 强制拆分 PCIe ACS（Access Control Service）的 IOMMU Group。AMD 芯片组下 GPU(c7:00.0) 和音频设备(c7:00.1) 默认在同一 IOMMU Group 无法分别直通，加此参数可以拆开。还能避免 VM 开关机时死机 |

> ⚠️ 如果更新 PVE 内核后提示 IOMMU 未开启，请手动在以上参数中添加 `amd_iommu=on`（新内核默认已内置，但升级后可能丢失）

```bash
# 更新 GRUB
update-grub
```

### 2.2 添加设备黑名单

```bash
nano /etc/modprobe.d/pve-blacklist.conf
```

写入以下内容：

```bash
blacklist nvidiafb
blacklist amdgpu
options vfio_iommu_type1 allow_unsafe_interrupts=1
```

**解释：**
- `blacklist amdgpu` — 屏蔽 AMD 原生显卡驱动，让 PVE 释放对核显的控制权。这样 VM 才能获取到核显的完整控制权，避免驱动冲突导致 Code 43
- `options vfio_iommu_type1 allow_unsafe_interrupts=1` — 允许不安全的设备中断。部分机型上不加此项，虚拟 Win 启动加载转圈时会导致 PVE 宿主直接卡死（老高群友反馈）

### 2.3 加载 VFIO 内核模块

```bash
nano /etc/modules

# 在文件末尾添加以下内容：
vfio
vfio_iommu_type1
vfio_pci
vfio_virqfd
```

### 2.4 更新 initramfs 并重启

```bash
update-initramfs -u -k all
reboot
```

> ⚠️ **特别注意：** 添加 `blacklist amdgpu` 并重启后，PVE 开机时会**卡在 "loading initial ramdisk" 界面**一段时间。这是**正常的！** 因为系统正在按照设备黑名单设置，释放对核显的控制权。**请耐心等待！** 只要 PVE WebUI 可以访问就没问题。（ESXi/PVE 核显直通时都会有这个屏蔽引导核显加载的过程）

### 2.5 验证 IOMMU

重启后，在 PVE Shell 中验证：

```bash
# 确认 IOMMU 已启用
dmesg | grep -i iommu

# 查看 GPU 所在 IOMMU Group
find /sys/kernel/iommu_groups/ -type l | grep c7:00

# 查看核显及声卡 PCI 信息
lspci -D -nn | grep VGA
lspci -D -nn | grep Audio
```

**我们的硬件预期输出：**
```
0000:c7:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD] Device 1900 (rev c7)
0000:c7:00.1 Audio device [0403]: Advanced Micro Devices, Inc. [AMD/ATI] Radeon High Definition Audio Controller
```

> `供应商 ID: 1002`（AMD），`设备 ID: 1900`（Radeon 780M / 8845HS 核显）

---

## 三、获取 VBIOS 与 GOP ROM 文件

> 老高的三大法宝：**VBIOS（核显驱动必需）+ GOP（开机画面必需）+ 二合一工具**
>
> AMD 8845HS 核显 VBIOS 中没有内置 UEFI GOP（Graphics Output Protocol），直接直通会出现**显示器黑屏无信号**的问题。必须要有 VBIOS 和 GOP 合并后的 ROM 文件。
>
> **本配置的 ROM 文件来源：** 从 [GitHub 上别人制作好的资源] 直接下载的预编译文件，并非自行提取。这些文件是热心网友制作并分享的，包含了 8845HS (Radeon 780M) 所需的完整 VBIOS + GOP 驱动。

**本机使用的两个文件：**
| 文件 | 路径 | 用途 |
|------|------|------|
| `vbios_8845hs.bin` | `/usr/share/kvm/vbios_8845hs.bin` | VBIOS + GOP 二合一 rom（显卡直通用） |
| `AMDGopDriver.rom` | `/usr/share/kvm/AMDGopDriver.rom` | AMD GOP 驱动（音频控制器直通用） |

> 下载后直接上传至 PVE 的 `/usr/share/kvm/` 目录即可，**无需自行提取和合并**。

### 3.1 自行提取的方法（备选参考）

如果无法获取别人制作好的文件，也可以参考以下方式自行制作：

#### 方法 A：使用老高 VBT 工具（推荐 ✅ 最简单）

**VBT（Video BIOS Tool）** 是老高自己开发的工具，只需点几个按钮就能完成：
1. 下载老高 VBT 工具（评论区/群文件/视频简介共享盘链接获取）
2. 在 Windows 电脑上运行 VBT 工具
3. 选择核显型号：**AMD Radeon 780M（8845HS）**
4. 点击"一键制作"
5. 工具自动生成二合一 rom 文件（vbios + GOP 合并）
6. 将生成的 rom 文件上传到 PVE 的 `/usr/share/kvm/` 目录

#### 方法 B：手动提取（UBU + EfiRom）

#### 步骤 1：获取 GPU PCI 信息

```bash
# 更新 PCI 设备信息
update-pciids
# 查看核显
lspci -D -nn | grep VGA
# 查看声卡
lspci -D -nn | grep Audio
```

#### 步骤 2：提取核显 VBIOS

**方法 A：使用 xi4oyu 的 vbios 工具**

```bash
# 源码：https://forum.proxmox.com/threads/have-anyone-susscesfully-passthroughed-the-igpu-amd-radeon-680m-to-vm.119178/
# 使用编译好的 vbios 工具（老高共享盘提供）
./vbios

# 成功后生成：vbios_1002_1900.bin
# 8845HS 设备 ID 为 1900，所以文件名为 vbios_1002_1900.bin
```

**方法 B：直接从 PCI 配置空间读取**

```bash
# 启用 rom 读取
echo 1 > /sys/bus/pci/devices/0000:c7:00.0/rom
# 读取 rom 内容
cat /sys/bus/pci/devices/0000:c7:00.0/rom > /usr/share/kvm/vbios_8845hs.bin
# 关闭 rom 读取
echo 0 > /sys/bus/pci/devices/0000:c7:00.0/rom
# 验证
ls -la /usr/share/kvm/vbios_8845hs.bin  # 大小通常为 256KB ~ 1MB
```

#### 步骤 3：提取 AMDGopDriver

需要在 **Windows 环境**下操作：

1. 下载 [UBU（UEFI BIOS Updater）](https://winraid.level1techs.com/t/tool-guide-news-uefi-bios-updater-ubu/30357)
2. 下载主板厂商提供的 BIOS 文件（或联系客服索取）
3. 运行 `UBU.bat`
4. 菜单选择：**2**（Extract BIOS modules）→ **S**（System BIOS）
5. 自动扫描后，在 `Extracted` 目录中找到 `AMDGopDriver.efi`
6. 下载 [edk2-BaseTools-win32](https://github.com/tianocore/edk2-BaseTools-win32)
7. 将 `AMDGopDriver.efi` 拷贝到 edk2-BaseTools-win32 文件夹
8. 打开 CMD，进入该文件夹，运行：
   ```cmd
   EfiRom.exe -f 0x1002 -i 0x1900 -e AMDGopDriver.efi
   ```
   > `0x1002` = AMD 供应商 ID，`0x1900` = 8845HS 核显设备 ID
9. 成功后生成 `AMDGopDriver.rom`

#### 步骤 4：上传到 PVE

```bash
# 使用 FinalShell、WinSCP 等工具，将两个文件上传到 PVE 的 /root/
# 然后移动到 /usr/share/kvm/
mv /root/vbios_8845hs.bin /usr/share/kvm/
mv /root/AMDGopDriver.rom /usr/share/kvm/

# 验证文件存在
ls -la /usr/share/kvm/vbios_8845hs.bin /usr/share/kvm/AMDGopDriver.rom
```

> 💡 **关于二合一 rom：** 老高推荐将 VBIOS 和 GOP 合并为一个 rom 文件。如果使用二合一 rom，则 `hostpci0` 只需要挂载 1 个 rom 文件。合并后的文件通常命名为 `vbios_8845hs.bin`（同时包含 VBIOS 和 GOP）。

---

## 四、创建 Windows 11 虚拟机

### 4.1 在 PVE WebUI 中创建虚拟机

> 以下操作可以在 WebUI 中完成，也可以使用命令行。这里同时给出两种方式。

#### WebUI 创建步骤：

| 步骤 | 设置项 | 值 |
|------|--------|-----|
| ① 常规 | VM ID | **102** |
| | 名称 | **Win11** |
| ② 操作系统 | 存储 | **local** |
| | ISO 镜像 | **Windows11_26H1...iso** |
| | 系统类型 | **Microsoft Windows** |
| ③ 系统 | 图形卡 | **无** |
| | 机型 | **q35** |
| | BIOS | **OVMF (UEFI)** |
| | 添加 EFI 磁盘 | ✅ **勾选** → 存储: T1-data |
| | 预注册密钥 | ✅ **勾选** |
| | TPM | ✅ **勾选** → TPM 版本: **v2.0** → 存储: T1-data |
| ④ 磁盘 | 总线/设备 | **SCSI** |
| | 磁盘大小 | **180GB**（按需设置） |
| | IO 线程 | ✅ **勾选** |
| | 缓存 | **默认（no cache）** |
| ⑤ CPU | 类型 | **host** |
| | 核心数 | **8** |
| | NUMA | ✅ **勾选** |
| ⑥ 内存 | 内存 | **16384 MB**（16GB） |
| | 最小内存（balloon） | **4096 MB** |
| ⑦ 网络 | 型号 | **VirtIO（半虚拟化）** |
| | 网桥 | **vmbr0** |
| | 防火墙 | ✅ **勾选** |
| ⑧ 确认 | 开机自启 | ✅ **勾选** |

#### 命令行创建（等效）：

```bash
qm create 102 \
  --name Win11 \
  --ostype win11 \
  --bios ovmf \
  --machine pc-q35 \
  --cpu host \
  --cores 8 --sockets 1 \
  --memory 16384 --balloon 4096 \
  --scsihw virtio-scsi-single \
  --net0 virtio,bridge=vmbr0,firewall=1 \
  --onboot 1 \
  --vga none

# 添加磁盘
qm set 102 --scsi0 T1-data:180,iothread=1
# 添加 EFI 磁盘（UEFI 引导必需）
qm set 102 --efidisk0 T1-data:0,efitype=4m,pre-enrolled-keys=1,size=4M
# 添加 TPM 2.0（Win11 强制要求）
qm set 102 --tpmstate0 T1-data:0,size=4M,version=v2.0
```

> ⚠️ **TPM 2.0 是 Win11 的强制要求**，没有 TPM 无法安装 Win11。PVE 使用 swtpm 软件模拟 TPM 芯片。

### 4.2 挂载 ISO（安装系统前）

```bash
# 光驱 1：Win11 系统 ISO
qm set 102 --ide2 local:iso/_________Windows11_26H1_28000.1575_X64__________2.79G__2026.2.14_.iso,media=cdrom

# 光驱 2：VirtIO 驱动 ISO（用于加载磁盘/网卡驱动）
qm set 102 --ide3 local:iso/virtio-win.iso,media=cdrom
```

---

## 五、配置 PCI 直通与 USB 直通

### 5.1 添加 PCI 直通设备

#### 在 WebUI 中添加：
1. **Win11 VM → 硬件 → 添加 → PCI 设备**
2. **显卡直通：**
   - PCI 设备：选择 **`0000:c7:00.0`（AMD Radeon 780M）**
   - ✅ 勾选 **主 GPU**（All functions 不勾选）
   - ✅ 勾选 **PCI-Express**
   - ✅ 勾选 **ROM-Bar**
3. **声卡直通：**
   - PCI 设备：选择 **`0000:c7:00.1`（HDMI Audio）**
   - ✅ 勾选 **PCI-Express**
4. **WiFi 直通（可选）：**
   - PCI 设备：选择 **`0000:04:00.0`（Intel Wi-Fi 6 AX200）**
   - ✅ 勾选 **PCI-Express**

#### 5.1.1 修改 VM 配置文件，添加 romfile 指向

```bash
# 编辑 VM 102 的配置文件
nano /etc/pve/qemu-server/102.conf
```

找到 `hostpci0` 和 `hostpci1` 行，修改为：

```conf
hostpci0: 0000:c7:00.0,pcie=1,romfile=vbios_8845hs.bin,x-vga=1
hostpci1: 0000:c7:00.1,pcie=1,romfile=AMDGopDriver.rom
hostpci2: 0000:04:00.0,pcie=1
```

**参数详解：**
| 参数 | 作用 |
|------|------|
| `pcie=1` | 以 PCIe 模式直通（非 PCI），性能更好 |
| `romfile=vbios_8845hs.bin` | 指定 VBIOS + GOP 合并后的 ROM 文件（放在 `/usr/share/kvm/` 下） |
| `romfile=AMDGopDriver.rom` | 音频控制器的 GOP 驱动，确保 UEFI 模式下正常工作 |
| `x-vga=1` | **关键！** 设置该设备为主显卡，VM 启动时由它输出 BIOS 画面和 Windows 引导画面 |

#### 命令行等效操作：

```bash
# 显卡直通（带 romfile）
qm set 102 --hostpci0 0000:c7:00.0,pcie=1,romfile=vbios_8845hs.bin,x-vga=1
# 声卡直通（HDMI 音频）
qm set 102 --hostpci1 0000:c7:00.1,pcie=1,romfile=AMDGopDriver.rom
# WiFi 直通
qm set 102 --hostpci2 0000:04:00.0,pcie=1
```

### 5.2 添加 USB 直通设备

> 在 PVE WebUI 中：**Win11 VM → 硬件 → 添加 → USB 设备 → 使用 USB 厂商/设备 ID**

| 设备 | VID:PID | 用途 | 添加命令 |
|------|---------|------|---------|
| usb0 | `25a7:fa7c` | 🎮 2.4G 无线接收器（键鼠套装） | `qm set 102 --usb0 host=25a7:fa7c` |
| usb1 | `320f:5088` | ⌨️ Telink 无线游戏键盘 | `qm set 102 --usb1 host=320f:5088` |
| usb2 | `0416:90a1` | 🔌 Winbond USB 虚拟串口 | `qm set 102 --usb2 host=0416:90a1` |
| usb3 | `3274:8012` | 🔌 MicroArray 通用设备 | `qm set 102 --usb3 host=3274:8012` |
| usb4 | `8087:0029` | 📡 Intel AX200 蓝牙 | `qm set 102 --usb4 host=8087:0029` |

> 使用 `host=VID:PID` 方式绑定，即使拔插换个 USB 口也不会丢失绑定。

### 5.3 设置启动顺序（安装前临时改）

```bash
# 安装前：ISO 优先，从 Win11 安装盘启动
qm set 102 --boot order=ide2\;scsi0\;net0
```

---

## 六、安装系统与驱动

### 6.1 启动并安装 Windows 11

```bash
# 启动 VM
qm start 102
```

此时显示器（连接到核显的 HDMI/DP 接口）上应该依次出现：
1. PVE 的 UEFI 启动画面
2. Windows 安装界面

**如果显示器黑屏：**
- 确认显示器连接到了**核显的输出接口**（不是主板其他接口）
- 确认 `romfile=vbios_8845hs.bin` 已正确设置
- 尝试切换 HDMI/DP 不同接口
- 等待 1-2 分钟看是否有反应

### 6.2 加载 VirtIO 磁盘驱动（关键步骤）

进入 Win11 安装界面后，到 **"选择要安装的磁盘"** 这一步时，磁盘列表应该是空的（因为 VirtIO SCSI 驱动未加载）：

1. 点击 **"加载驱动程序"**
2. 点击 **"浏览"**
3. 选择 **CD 驱动器**（VirtIO ISO 所在的光驱）
4. 展开目录到：`vioscsi\w11\amd64`
5. 点击 **"确定"**
6. 选择 **"Red Hat VirtIO SCSI 控制器"** → **"下一步"**
7. 驱动加载完成后，磁盘就会显示出来

### 6.3 正常安装 Windows 11

1. 选择磁盘 → **新建** → 应用（会自动创建系统保留分区）
2. 等待安装完成 → 自动重启
3. 进入 OOBE（安装设置）→ 按正常流程完成设置

### 6.4 安装 VirtIO 完整驱动包

进入 Win11 桌面后：

1. 打开文件资源管理器 → 找到 **VirtIO ISO 光驱**
2. 运行 **`virtio-win-gt-x64.msi`**
3. 选择 **全部组件** 安装，包括：
   - `NetKVM` — 网卡驱动（不装没网络）
   - `vioscsi` — SCSI 磁盘驱动
   - `Balloon` — 内存气球驱动
   - `vioserial` — 串口驱动
   - `pvpanic` — 崩溃通知驱动
   - `qemu-ga` — QEMU Guest Agent（PVE 与 VM 通信）
4. 安装完成后**暂时不要重启**

### 6.5 安装 AMD 核显驱动

1. 从 [AMD 官网](https://www.amd.com/zh-cn/support) 下载 Radeon 780M 驱动
2. 安装 AMD Software Adrenalin 驱动
3. 安装完成后**不要重启电脑**（重要！后面要装 RadeonResetBugFix 再一起重启）

### 6.6 开启远程桌面（备用调试）

```powershell
# 在 Win11 中管理员运行 PowerShell：
Enable-PSRemoting -Force
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "远程桌面"
```

> 开启远程桌面后，即使显示器没信号，也能通过 RDP 连进去排查问题。

---

## 七、安装 RadeonResetBugFix

### 7.1 问题说明

AMD 核显直通存在一个**已知的复位 Bug（Reset Bug）**：
- 第一次启动 VM 通常能正常显示
- 但重新启动 VM 后，设备管理器中 GPU 出现**错误代码 43**
- 显示器黑屏无信号

**原因：** VM 重启时 GPU 状态无法正确重置。

**解决方案：** 安装老高推荐的开源工具 **RadeonResetBugFix**。

### 7.2 下载与安装

```bash
# GitHub 下载地址：
# https://github.com/inga-lovinde/RadeonResetBugFix/releases
# 推荐版本：v0.17 及以上
```

1. 在 Win11 中下载 `RadeonResetBugFix-v0.17.zip`
2. 解压到 `C:\RadeonResetBugFix\`
3. **以管理员身份**打开 CMD，运行：
   ```cmd
   cd C:\RadeonResetBugFix
   RadeonResetBugFixService.exe install
   ```
4. 验证服务已安装：
   ```cmd
   sc query RadeonResetBugFix
   ```

### 7.3 关于开机黑屏 2 分钟的机制

安装 RadeonResetBugFix 后，**每次开机/重启 VM 需要等待约 2 分钟**才能显示画面。这是**正常现象**！

**流程原理（老高的原话）：**

```
PVE启动 → VM启动 → 显示器黑屏
    ↓（等待）
Win11 加载 → RadeonResetBugFix 服务启动
    ↓（约2分钟）
服务自动重置 GPU 状态 → 核显加载成功 → 画面输出
```

**关机时：** RadeonResetBugFix 服务会自动卸载核显，避免下次重启时核显不工作。下次重启时重复上面的流程。

> 老高实测结论：安装此服务后可以正常重启和关机。只需要每次耐心等待 2 分钟。

---

## 八、收尾工作

### 8.1 弹出 ISO 并恢复启动顺序

```bash
# 删除光驱（Win11 ISO 和 VirtIO ISO）
qm set 102 --delete ide2,ide3

# 恢复启动顺序为磁盘优先
qm set 102 --boot order=scsi0\;net0
```

### 8.2 设置 VGA 为 none

> 如果之前已经设置了 VGA none 则跳过此步。

```bash
qm set 102 --vga none
```

### 8.3 电源选项设置（重要！）

在 Win11 中设置：
1. 打开 **控制面板 → 硬件和声音 → 电源选项 → 更改计划设置**
2. **关闭显示器：** 设置为 **从不**
3. **使计算机进入睡眠状态：** 设置为 **从不**

> **原因：** 如果关闭显示器或切换信号源再切回来，HDMI 信号可能会丢失。虽然 VM 还在运行，但无法输出画面。设置"从不"可避免此问题。（老高群友踩坑经验）

### 8.4 禁止休眠

```powershell
# 在 Win11 管理员 PowerShell 中运行：
powercfg /h off
```

> ⚠️ **不要开启** Win11 的休眠、睡眠功能  
> ⚠️ **不要使用** PVE 管理界面的虚拟机休眠、停止功能  
> ⚠️ 休眠/睡眠后直通会恢复不过来，只能重启物理 PVE 宿主机

---

## 九、最终配置总览

### 9.1 完整配置文件

```bash
# /etc/pve/qemu-server/102.conf
# 可以通过 qm config 102 查看
```

```conf
bios: ovmf
boot: order=scsi0;net0
cores: 8
cpu: host
efidisk0: T1-data:vm-102-disk-0,efitype=4m,pre-enrolled-keys=1,size=4M
hostpci0: 0000:c7:00.0,pcie=1,romfile=vbios_8845hs.bin,x-vga=1
hostpci1: 0000:c7:00.1,pcie=1,romfile=AMDGopDriver.rom
hostpci2: 0000:04:00.0,pcie=1
machine: pc-q35-9.2+pve1
memory: 16384
name: Win11
net0: virtio=BC:24:11:AE:53:BD,bridge=vmbr0,firewall=1
numa: 0
onboot: 1
ostype: win11
scsi0: T1-data:vm-102-disk-1,iothread=1,size=180G
scsihw: virtio-scsi-single
tags: 192.168.100.101
tpmstate0: T1-data:vm-102-disk-2,size=4M,version=v2.0
usb0: host=25a7:fa7c
usb1: host=320f:5088
usb2: host=0416:90a1
usb3: host=3274:8012
usb4: host=8087:0029
vga: none
```

### 9.2 一键创建命令汇总

```bash
# ==============================
# 从零创建 VM 102 完整命令
# ==============================

# 创建 VM
qm create 102 \
  --name Win11 \
  --ostype win11 \
  --bios ovmf \
  --machine pc-q35 \
  --cpu host \
  --cores 8 --sockets 1 \
  --memory 16384 --balloon 4096 \
  --scsihw virtio-scsi-single \
  --net0 virtio,bridge=vmbr0,firewall=1 \
  --onboot 1 \
  --vga none

# 添加磁盘
qm set 102 --scsi0 T1-data:180,iothread=1
qm set 102 --efidisk0 T1-data:0,efitype=4m,pre-enrolled-keys=1,size=4M
qm set 102 --tpmstate0 T1-data:0,size=4M,version=v2.0

# 直通 GPU（显卡 + 音频）
qm set 102 --hostpci0 0000:c7:00.0,pcie=1,romfile=vbios_8845hs.bin,x-vga=1
qm set 102 --hostpci1 0000:c7:00.1,pcie=1,romfile=AMDGopDriver.rom

# 直通 WiFi
qm set 102 --hostpci2 0000:04:00.0,pcie=1

# 直通 USB 设备
qm set 102 --usb0 host=25a7:fa7c
qm set 102 --usb1 host=320f:5088
qm set 102 --usb2 host=0416:90a1
qm set 102 --usb3 host=3274:8012
qm set 102 --usb4 host=8087:0029

# 设置启动顺序（硬盘优先）
qm set 102 --boot order=scsi0\;net0
```

### 9.3 当前状态一览

| 项目 | 状态 | 备注 |
|------|------|------|
| 🟢 VM 运行状态 | ✅ **Running** | IP: 192.168.100.101 |
| 🖥 GPU 直通 | ✅ 已直通 | c7:00.0, vbios_8845hs.bin, x-vga=1 |
| 🔊 音频输出 | ✅ HDMI 音频 | c7:00.1, AMDGopDriver.rom |
| 📡 蓝牙 | ✅ AX200 | 8087:0029 |
| 📶 WiFi | ✅ AX200 | 04:00.0 |
| 🎮 USB 键鼠 | ✅ 已直通 | 25a7:fa7c + 320f:5088 |
| 🔐 TPM 2.0 | ✅ 已配置 | 软件模拟 |
| 🛠 RadeonResetBugFix | ✅ 已安装 | v0.17+ |
| 💿 系统盘 | 180GB | virtio-scsi-single |

---

## 十、故障排查

### 10.1 PVE 开机卡在 "loading initial ramdisk"

**原因：** 正常现象！

`blacklist amdgpu` 导致系统释放核显控制权，黑名单加载时会有短暂卡顿。

**解决方法：** 耐心等待即可。确认 PVE WebUI 能访问就没问题。

### 10.2 显示器黑屏无信号

**排查步骤（从上到下）：**
| 步骤 | 检查项 | 解决方法 |
|------|--------|---------|
| 1️⃣ | 显示器是否接在**核显输出口** | 接主板 HDMI/DP 接口 |
| 2️⃣ | `romfile` 是否指定且文件存在 | `ls -la /usr/share/kvm/vbios_8845hs.bin` |
| 3️⃣ | `x-vga=1` 是否设置 | 检查 hostpci0 参数 |
| 4️⃣ | 是否是第一次启动 | 安装 RadeonResetBugFix 后需等 2 分钟 |
| 5️⃣ | 尝试不同视频接口 | HDMI/DP/Type-C 逐个尝试 |
| 6️⃣ | VBIOS 是否有问题 | 重新提取 VBIOS 并合并 GOP |

### 10.3 GPU 错误代码 43

**现象：** 设备管理器 → 显示适配器 → AMD Radeon 780M ⚠️ 代码 43

**原因：** AMD GPU 复位 bug（重启后 GPU 状态无法正确重置）

**解决方法：**
1. 确认 RadeonResetBugFix 服务已安装并运行
2. 重启 VM，**等待 2 分钟**让服务自动修复
3. 如果仍不恢复，PVE Shell 中手动重置：
   ```bash
   # 停止 VM
   qm stop 102
   # 解绑 VFIO
   echo 0000:c7:00.0 > /sys/bus/pci/drivers/vfio-pci/unbind
   echo 0000:c7:00.1 > /sys/bus/pci/drivers/vfio-pci/unbind
   sleep 2
   # 重新绑定
   echo 0000:c7:00.0 > /sys/bus/pci/drivers/vfio-pci/bind
   echo 0000:c7:00.1 > /sys/bus/pci/drivers/vfio-pci/bind
   # 启动 VM
   qm start 102
   ```

### 10.4 VirtIO 磁盘/网卡不识别

**原因：** Windows 没有内置 VirtIO 驱动。

**解决方法：** 安装时通过 VirtIO ISO 加载：

| 硬件 | 驱动路径（w11/amd64） |
|------|----------------------|
| 🖴 SCSI 磁盘 | `vioscsi\w11\amd64` |
| 🌐 网卡 | `NetKVM\w11\amd64` |
| 🎈 Balloon | `Balloon\w11\amd64` |
| 🔌 串口 | `vioserial\w11\amd64` |

### 10.5 关闭显示器后无法恢复画面

**原因：** 显示器关闭/切换信号源后，HDMI 握手信号丢失

**解决方法：** Win11 电源选项 → 关闭显示器设为 **从不**，睡眠设为 **从不**。

---

## 十一、参考资源

### 教程与视频

| 资源 | 链接 |
|------|------|
| 🧑‍🏫 爱折腾的老高博客（本文主要参考） | [https://diyforfun.cn/712.html](https://diyforfun.cn/712.html) |
| 🎬 老高 B站视频教程 | [BV1ZN411n74e](https://www.bilibili.com/video/BV1ZN411n74e) |
| 🎬 老高 YouTube 视频 | [AMD核显直通显示输出](https://www.youtube.com/watch?v=BElSsyLSX5c) |
| 📖 Proxmox 论坛讨论 | [https://forum.proxmox.com/threads/8845hs-igpu-passthrough.167195](https://forum.proxmox.com/threads/8845hs-igpu-passthrough.167195) |
| 📖 xi4oyu 原始代码讨论 | [Proxmox 论坛 #11楼](https://forum.proxmox.com/threads/have-anyone-susscesfully-passthroughed-the-igpu-amd-radeon-680m-to-vm.119178/) |

### GitHub 工具

| 工具 | 链接 | 用途 |
|------|------|------|
| 🔧 RadeonResetBugFix | [inga-lovinde/RadeonResetBugFix](https://github.com/inga-lovinde/RadeonResetBugFix) | 解决 Code 43 复位 bug |
| 🔧 Ryzen GPU Passthrough | [isc30/ryzen-gpu-passthrough-proxmox](https://github.com/isc30/ryzen-gpu-passthrough-proxmox) | Ryzen GPU 直通完整指南 |
| 🔧 edk2-BaseTools-win32 | [tianocore/edk2-BaseTools-win32](https://github.com/tianocore/edk2-BaseTools-win32) | 制作 GOP ROM 的 EfiRom 工具 |
| 🔧 UBU | [Level1Techs 论坛](https://winraid.level1techs.com/t/tool-guide-news-uefi-bios-updater-ubu/30357) | UEFI BIOS 模块提取工具 |

### 驱动下载

| 驱动 | 下载地址 |
|------|---------|
| 💿 VirtIO 驱动 ISO（官方） | [https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso) |
| 💿 VirtIO 精简版（仅驱动） | [https://github.com/qemus/virtiso/releases](https://github.com/qemus/virtiso/releases) |
| 🖥 AMD Radeon 驱动 | [https://www.amd.com/zh-cn/support](https://www.amd.com/zh-cn/support) |

---

> **文档版本：** v2.0  
> **最后更新：** 2026-05-25  
> **编写参考：** 爱折腾的老高 — AMD核显直通显示输出简单方法完整版  
> **硬件平台：** AMD Ryzen 7 8845HS / Radeon 780M / PVE 8.4.17  
> **文件路径：** `/home/yuzu/projects/pve-win11-gpu-passthrough/README.md`
