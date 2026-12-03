# Portico

**在 Mac 上运行 Windows 应用与游戏。** 把顺手的 Windows 编辑器、解压就能用的小工具，还有舍不得放下的老游戏，放进一个熟悉的桌面。Portico 已内置 Wine，无需先配置 Windows 虚拟机。

[English](README.md) · **简体中文** · [版本下载](https://github.com/Lingxi-AI-cn/Portico/releases/latest)

![Portico 桌面上的《英雄无敌 5》、Notepad++ 和 Steam 快捷方式](screenshots/desktop.jpg)

## 下载适合你的版本

打开 Mac 左上角的 **苹果菜单 → 关于本机**，查看芯片和 macOS 版本。

| 你的 Mac | 下载 Portico 0.2.64 |
| --- | --- |
| Apple 芯片（M 系列），macOS 15 或更高版本 | [下载 Apple 芯片版 · 构建 76](https://github.com/Lingxi-AI-cn/Portico/releases/download/v0.2.64/Portico-0.2.64-76-Apple-Silicon.zip) |
| 搭载 Intel 处理器、运行 macOS Catalina 10.15.7 的 Mac | [下载 Intel Catalina 版 · 构建 77](https://github.com/Lingxi-AI-cn/Portico/releases/download/v0.2.64/Portico-0.2.64-77-Catalina-Intel.zip) |

解压后，将 **Portico.app** 拖入「应用程序」并打开。使用 Apple 芯片的 Mac 如果提示安装 Rosetta，跟随系统提示安装即可。

## 安装第一个应用

1. 点任务栏的 **安装应用**。可以先试试搜索 **Notepad++**，也可以按分类浏览软件中心。
2. 选中应用，查看安装说明。Portico 可以下载安装包，准备应用需要的组件。部分软件需要你提供安装文件，部分游戏会通过 Steam 安装。
3. 安装完成后，在 **开始** 菜单里找到应用，右键选择固定到桌面。下次双击图标就能打开。

![软件中心的分类、搜索框和应用卡片](screenshots/software-center.jpg)

手上已经有解压即用的软件？点 **添加免安装应用…**，选中它的 EXE 文件即可创建快捷方式。请把软件留在原文件夹里，方便启动时找到旁边的数据文件。

![通过 Portico 在 Mac 上运行的 Windows 版 Notepad++](screenshots/notepad-plus-plus.jpg)

## 按自己的习惯使用

- **让新软件和老游戏各用各的设置。** 「运行环境」是单独存放 Windows 应用和设置的空间。Portico 会自动建好第一个。老游戏需要特定 Windows 版本或图形设置时，可以给它单独建一个环境。环境也可以备份和恢复。
- **换成熟悉的桌面。** 在 **设置 → 个性化** 里选择 Windows 11、10、7、XP 或 Windows 12 概念风格。界面可以切换中文、英文，也可以自动跟随系统。
- **把游戏带回 Mac。** 可以通过 Steam 安装支持的游戏，也可以添加自己已有的游戏。运行效果取决于游戏和机型。我们在搭载 Intel HD 4000、运行 Catalina 的 Mac mini 上实测了《英雄无敌 5》，片头画面和主菜单操作均正常。

![个性化设置中的五种桌面风格](screenshots/personalization.jpg)

![在 Apple 芯片 Mac 上用 Portico 全屏运行《英雄无敌 5》](screenshots/heroes-v.jpg)

## 更新与反馈

可以在 **设置** 中检查更新。软件中心的应用目录也能单独更新。遇到问题时，欢迎[提交反馈](https://github.com/Lingxi-AI-cn/Portico/issues)，并附上 Mac 型号、macOS 版本、Portico 构建号、软件或游戏名称，以及具体在哪一步出现问题。

这里的 Portico 版本用于非商业分发。第三方软件和游戏沿用各自的许可。Apple 芯片版包含 Apple 的 D3DMetal 评估组件，供在 Apple 硬件上开发、测试和评估游戏。第三方许可证和致谢随应用提供。
