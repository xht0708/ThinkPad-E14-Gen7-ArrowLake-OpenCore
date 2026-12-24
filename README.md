# ThinkPad E14 Gen 7 Arrow Lake OpenCore 研究

面向搭载 Intel Core Ultra 5 225H（Arrow Lake-H）的 Lenovo ThinkPad E14 Gen 7 的实验性 OpenCore 研究。

> **状态：** 研究 / 实验阶段。macOS 尚不能完整启动。

**硬件：** Lenovo ThinkPad E14 Gen 7；Intel Core Ultra 5 225H（Arrow Lake-H）；Intel Arc 130T / Xe-LPG 集成显卡；UEFI 固件已启用 CFG Lock；SMBIOS：MacBookPro16,2。

**当前启动进度：** 当前稳定基线可到达：

```text
OpenCore
  -> boot.efi
  -> ExitBootServices
  -> XNU
  -> ACPI initialization
  -> AppleCredentialManager
  -> AppleKeyStore
  -> CoreAnalyticsHub start completed
```

目前看不到更后续的控制台输出。当前测试的 Recovery：

```text
macOS Sequoia 15.4
Darwin 24.4.0
```

## 当前稳定的 CPU 配置

```text
ProvideCurrentCpuInfo = true
CpuTopologyRebuild    = disabled
CpuTscSync            = disabled

AppleXcpmCfgLock      = true
AppleXcpmForceBoost   = false

SetApfsTrimTimeout    = 0
DisableIoMapper       = true
```

当前未使用：

```text
ctrsmt
TSC_sync_margin
npci
```

## 当前稳定的 Booter 配置

```text
AllowRelocationBlock   = false
EnableWriteUnprotector = false
RebuildAppleMemoryMap  = true
SyncRuntimePermissions = true
SetupVirtualMap        = true
ProvideCustomSlide     = false
```

## ACPI 发现

当前基线修复了五个 DSDT pass-1 前向 Scope 问题，ArlH_Rvp、DptfTabl 和 UsbCTabl 的模块级 AML 兼容性，以及重复或不兼容的固件 SSDT 路径。已消除重复出现的 Apple ACPICA 消息，例如：

```text
Unsupported module-level executable opcode 0x70
```

**Kext 隔离结果：** 以下组件在当前启动阶段已知正常：

- Lilu
- VirtualSMC
- RestrictEvents
- SMCProcessor
- SMCSuperIO

已知 SMCBatteryManager 和 SMCLightSensor 会导致较早阶段可复现的回归。WhateverGreen 已禁用，因为它未改善当前早期启动问题。

**仓库结构：** EFI/stable/ 为脱敏的稳定 OpenCore 基线；ACPI/OEM/ 为原始固件 ACPI 数据（排除私有 MSDM）；ACPI/Fixed/ 为稳定配置启用的 ACPI 表；ACPI/Sources/ 为自定义 ACPI 修复源码；Hardware/ 为脱敏硬件资料；docs/ 为调查与实验笔记；tools/ 为辅助脚本。

## SMBIOS 警告

公开的 EFI 有意使用以下无效的身份占位值：

```text
SystemSerialNumber = CHANGEME
MLB                = CHANGEME
SystemUUID         = 00000000-0000-0000-0000-000000000000
ROM                = 000000000000
```

尝试使用 EFI 前，请生成唯一的 SMBIOS 值。

## 下一步调查

计划顺序：保持稳定 EFI 不变；测试较新的 Sequoia Recovery / Darwin 版本；若仍停在相同画面，与成功的 Arrow Lake 系统比较 APIC / MADT / X2APIC 行为；仅在确认内核及用户空间启动稳定后，调查 Arrow Lake Xe 显卡。

## 免责声明

本仓库是实验性研究资料，并非适用于任意硬件的开箱即用黑苹果 EFI。
