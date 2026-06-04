# Windows 微软拼音输入法配置小鹤双拼方案

一键将 Windows 自带微软拼音输入法增加**小鹤双拼**方案，无需安装第三方输入法。

## 背景问题

Windows 自带的微软拼音输入法支持双拼，但内置的双拼方案只有微软、自然码等几种，**不包含小鹤双拼**。如果要在自带输入法上使用小鹤双拼，需要手动逐个按键配置 27 个映射关系，繁琐且容易出错。本脚本通过导入注册表一键完成配置。

## 使用方法

1. [下载脚本](https://github.com/hosea3000/windows-tool/blob/main/xiaohe/run.reg)（右键 → 另存为）
2. 双击下载的 `run.reg` 文件
3. 弹出确认框点击 **"是"**
4. 提示成功后，将输入法切换到微软拼音即可使用小鹤双拼

> 无需重启，导入后立即生效。

## 脚本原理

导入以下注册表项到 `HKEY_CURRENT_USER\SOFTWARE\Microsoft\InputMethod\Settings\CHS`：

| 键值 | 作用 |
|------|------|
| `Enable Double Pinyin` = 1 | 开启双拼模式 |
| `DoublePinyinScheme` = 10 | 选择自定义双拼方案（0x0A） |
| `UserDefinedDoublePinyinScheme0` | 小鹤双拼的完整键位映射 |

脚本**仅修改当前用户的输入法配置**，不安装任何软件，不修改系统文件。

## 恢复默认

进入 **设置 → 时间和语言 → 语言 → 中文(简体) → 微软拼音 → 键盘选项**，将双拼改回全拼即可。

## 兼容性

- Windows 10 / Windows 11
- 仅适用于微软拼音输入法

## 手动安装

👉 [查看完整图文教程](https://github.com/hosea3000/windows-tool/blob/main/xiaohe/tutorial.md)
