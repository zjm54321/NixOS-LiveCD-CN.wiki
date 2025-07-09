# NixOS 安装指南

> [!NOTE]
> 默认用户：`nixos`，初始密码：`nix`

## 安装前准备

### 第0步：使用 root 用户
```bash
sudo su
```
> [!WARNING]
> **接下来的所有步骤都需要在 `root` 用户下执行！**

### 第1步：Clash 配置
1. 使用 `clash-verge` 命令打开clash-verge
2. 打开 TUN 模式
3. 选择合适的节点
4. 重启 mihomo 内核
5. 新建终端，测试网络连通性：
```bash
ping google.com
```

### 第2步：配置 SSH
1. 检查 GPG 卡状态：
```bash
gpg --card-status
```

2. 查看 SSH 密钥：
```bash
ssh-add -L
```

3. 测试 GitHub SSH 连接：
```bash
ssh git@github.com
```

### 第3步：下载并进入 nix 环境
```bash
# 克隆你的 NixOS 配置文件
git clone git@github.com:你的nixos配置文件
cd 你的nixos配置文件/

# 示例：
git clone git@github.com:zjm54321/nix-config.git
cd nix-config/

# 进入开发环境
nix develop
```

>[!NOTE]
> 如果提示需要信任某些配置，请输入 `y` 确认。
> 
> 示例：
> ```bash
> [root@nixos:/home/nixos/nix-config]# nix develop
> do you want to allow configuration setting 'extra-substituters' to be set to 'https://nix-community.cachix.org' (y/N)? y
> do you want to permanently mark this value as trusted (y/N)? y
> do you want to allow configuration setting 'extra-trusted-public-keys' to be set to 'nix-community.cachix.org-1:mB9FSh9qf2dCimDSUo8Zy7bkq5CX+/rkCWyvRCYg3Fs=' (y/N)? y
> do you want to permanently mark this value as trusted (y/N)? y
> ```

## 正式安装

### 第4步：配置分区并挂载到 /mnt

1. [todo] 分区

2. 生成硬件配置：
```bash
nixos-generate-config --root /mnt/

# 输出示例：
writing /mnt/etc/nixos/hardware-configuration.nix...
writing /mnt/etc/nixos/configuration.nix...
For more hardware-specific settings, see https://github.com/NixOS/nixos-hardware.
```

3. 复制硬件配置到项目目录：
```bash
cp /mnt/etc/nixos/hardware-configuration.nix 你的 flakes 目录中的 hardware-configuration.nix 位置
```

### 第5步：正式安装系统
```bash
# 标准安装命令
nixos-install --no-root-passwd --flake .#你的nixos配置

# 输出示例：
[root@nixos:/home/nixos/nix-config]# just install vm-hyperv
nixos-install --no-root-passwd --flake .#vm-hyperv
warning: Git tree '/home/nixos/nix-config' is dirty
copying channel...
building the flake in git+file:///home/nixos/nix-config...
warning: Git tree '/home/nixos/nix-config' is dirty
error: file 'nar/1i1whcd5sv6gkizr2812a8ag9qrhjnb45bhwl3knxazizs1nd5z0.nar.xz' does not exist in binary cache 'https://mirrors.ustc.edu.cn/nix-channels/store'
warning: download buffer is full; consider increasing the 'download-buffer-size' setting
installing the boot loader...
setting up /etc...
warning: /root/.nix-defexpr/channels exists, but channels have been disabled.
warning: /nix/var/nix/profiles/per-user/root/channels exists, but channels have
been disabled.
warning: /root/.nix-defexpr/channels exists, but channels have been disabled.
Due to https://github.com/NixOS/nix/issues/9574, Nix may still use these channels when NIX_PATH is unset.
Delete the above directory or directories to prevent this.
Created "/boot/EFI".
Created "/boot/EFI/systemd".
Created "/boot/EFI/BOOT".
Created "/boot/loader".
Created "/boot/loader/keys".
Created "/boot/loader/entries".
Created "/boot/EFI/Linux".
Copied "/nix/store/ymmaa926pv3f3wlgpw9y1aygdvqi1m7j-systemd-257.6/lib/systemd/boot/efi/systemd-bootx64.efi" to "/boot/EFI/systemd/systemd-bootx64.efi".
Copied "/nix/store/ymmaa926pv3f3wlgpw9y1aygdvqi1m7j-systemd-257.6/lib/systemd/boot/efi/systemd-bootx64.efi" to "/boot/EFI/BOOT/BOOTX64.EFI".
⚠️ Mount point '/boot' which backs the random seed file is world accessible, whiich is a security hole! ⚠️
⚠️ Random seed file '/boot/loader/.#bootctlrandom-seed55a7da771a4ecaf8' is worldd accessible, which is a security hole! ⚠️
Random seed file /boot/loader/random-seed successfully written (32 bytes).
Successfully initialized system token in EFI variable with 32 bytes.
Created EFI boot entry "Linux Boot Manager".
installation finished!
```

## 安装后步骤
安装完成后，重启进入系统。而后则可以进行如下步骤：

### luks 使用 TPM 解密

#### 第一步：重置 TPM

> [!NOTE]
> 如果前一个系统为 Windows 且启用了 Bitlocker ，则需要执行以下步骤
>
> ```bash
> sudo su
> echo 5 > /sys/class/tpm/tpm0/ppi/request
> ```

```bash
# 清除 TPM 状态
sudo tpm2_clear

# 重新初始化 TPM
sudo tpm2_startup -c

# 验证 TPM 状态
sudo tpm2_getcap properties-fixed
```


#### 第二步：添加 LUKS 恢复密钥

```bash
# 查看当前 LUKS 分区密码槽
sudo systemd-cryptenroll /dev/nvme0n1p2

# 添加新的恢复密钥
sudo systemd-cryptenroll --recovery-key /dev/nvme0n1p2

# 验证密钥槽
sudo systemd-cryptenroll /dev/nvme0n1p2
```

> [!NOTE]
> **不要忘记保存你的恢复密钥！**

#### 第三步：添加 TPM 密钥
```bash
# 启用带安全加密的 TPM 
sudo systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=0+2+7+12 --wipe-slot=tpm2 /dev/nvme0n1p2

# 或者不使用安全加密
sudo systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=0+2+12 --wipe-slot=tpm2 /dev/nvme0n1p2

# 验证 TPM 密钥已添加
sudo systemd-cryptenroll /dev/nvme0n1p2
```

> [!WARNING]
> 不使用安全加密无法构建完整的信任链，**存在安全风险**。


#### 第四步：删除旧的 LUKS 密钥

```bash
# 删除旧的 LUKS 密钥槽
sudo systemd-cryptenroll --wipe-slot=password /dev/nvme0n1p2

# 验证 LUKS 密钥槽
sudo systemd-cryptenroll /dev/nvme0n1p2
```