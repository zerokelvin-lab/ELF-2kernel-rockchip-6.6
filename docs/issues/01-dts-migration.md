# DTS 移植 - 2025-05-25

## 环境
- 内核版本：6.6.89 (Rockchip develop-6.6)
- 交叉编译器：aarch64-buildroot-linux-gnu
- 开发板：ELF2 (RK3588, FriendlyElec)

## 问题 1：MIPI_DSI_MODE_EOT_PACKET 未定义

### 现象


### 原因
ELF2 DTS 从 5.10 内核迁移时使用了 ，但 6.6 内核的  中没有定义此宏。6.6 内核只有 （反义，bit 9）。

### 解决办法
从  属性中移除 ：


### 验证
DTB 编译成功，无 error：


---

## 问题 2：unit address 格式 warning

### 现象


### 原因
5.10 内核的 DTS 使用  格式的 unit address，6.6 内核的 DTC 更严格，要求不使用前导零。

### 解决办法


### 验证
DTB 编译成功，无 warning。

---

## 移植的文件

| 文件 | 来源 | 说明 |
|------|------|------|
| elf2-kernel.dts | 官方 5.10 SDK | 主 DTS 文件 |
| elf2-3588.dtsi | 官方 5.10 SDK | 板级硬件配置 |
| elf2-3588-common.dtsi | 官方 5.10 SDK | 通用外设配置 |
| elf2-3588-Camera.dtsi | 官方 5.10 SDK | 摄像头配置 |
| Makefile | 6.6 内核 | 添加 elf2-kernel.dtb 编译目标 |
| elf2_6.6_defconfig | 基于 rockchip_linux_defconfig | + IWLWIFI/NFS/Docker |

## 编译结果

- Image: 44MB
- elf2-kernel.dtb: 286K
- 编译时间: ~15 分钟 (8 核)
