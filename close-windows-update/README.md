# 永久关闭 Windows 自动更新

Windows 自动更新经常在不合适的时机重启电脑，影响工作。本工具提供两种方式关闭自动更新：**一键脚本**（推荐）和**手动配置**。

## 方式一：一键脚本（推荐）

> 通过修改注册表，将 Windows 更新暂停时长设置为 3650 天（约 10 年），无需重启，即改即生效。

### 使用步骤

1. [下载脚本](https://github.com/hosea3000/windows-tool/blob/main/close-windows-update/close-windows-update.bat)（右键 → 另存为）
2. 右键点击下载的 `close-windows-update.bat`，选择 **"以管理员身份运行"**
3. 看到 `Successfully set pause days to 3650 (10 years).` 提示即表示成功

### 脚本原理

```bat
reg add "HKLM\SOFTWARE\Microsoft\WindowsUpdate\UX\Settings" /v FlightSettingsMaxPauseDays /t REG_DWORD /d 3650 /f
```

仅修改一条注册表项 `FlightSettingsMaxPauseDays`，将暂停天数上限从默认值扩展到 3650 天。脚本**不删除、不破坏**任何系统组件，纯绿色。

### 恢复更新

进入 **设置 → Windows 更新**，点击"恢复更新"即可，或手动将暂停天数调回默认值。

## 方式二：手动配置

本这个脚本安全绿色，如果不想安装也可以手动配置：

👉 [查看完整图文教程](https://github.com/hosea3000/windows-tool/blob/main/close-windows-update/tutorial.md)
