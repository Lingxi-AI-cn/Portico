# Portico

**在 Mac 上打开熟悉的 Windows 应用和游戏，无需安装 Windows 或创建虚拟机。**

当 Notepad++ 打开文件、游戏画出一帧画面时，它们都会调用 Windows 提供的功能。这些接口统称为 **Windows API**。Portico 内置的 Wine 在 macOS 上实现了这些接口，让兼容的 Windows 程序可以直接在 Mac 上运行。

[English](README.md) · **简体中文** · [下载 Portico](https://github.com/Lingxi-AI-cn/Portico/releases/latest)

- **新版 Wine，熟悉的设置。** Portico 0.2.64 基于发布时最新的 Wine 开发版 **11.23**，并重新设计了 Wine 的设置界面。第一个运行环境会自动建好。想给老游戏换个 Windows 版本，或把 Mac 文件夹映射成 Windows 盘符，都能在「环境设置」里点选完成。
- **4,165 款 Windows 应用和游戏，安装步骤提前配好。** 软件中心收录了 Notepad++、7-Zip、WPS Office、Steam 等常用软件，也为游戏准备了相应的安装方式。当前有 **953 款支持一键开始自动安装**。有官方下载源时，Portico 会从发布方下载安装包，准备所需组件，并启动安装程序。Portico 提供安装配置和下载链接，第三方软件和游戏本体由各自的发布方分发。装好后，从「开始」菜单就能启动。需要通过 Steam 安装或自备安装包时，软件中心会在开始前说明。

![Portico 桌面上的《英雄无敌 5》、Notepad++ 和 Steam 快捷方式](screenshots/desktop.jpg)

## 下载适合你的版本

打开 Mac 左上角的 **苹果菜单 → 关于本机**，查看芯片和 macOS 版本。

| 你的 Mac | 下载 Portico 0.2.64 |
| --- | --- |
| Apple 芯片（M 系列），macOS 15 或更高版本 | [下载 Apple 芯片版 · 构建 90](https://github.com/Lingxi-AI-cn/Portico/releases/download/v0.2.64/Portico-0.2.64-90-Apple-Silicon.zip) |
| 搭载 Intel 处理器、运行 macOS Catalina 10.15.7 的 Mac | [下载 Intel Catalina 版 · 构建 90](https://github.com/Lingxi-AI-cn/Portico/releases/download/v0.2.64/Portico-0.2.64-90-Catalina-Intel.zip) |

解压后，将 **Portico.app** 拖入「应用程序」并打开。

- **Apple 芯片（M 系列）需要 Rosetta 2。** 随包的 Wine 使用 Intel 指令，Rosetta 2 负责在 M 系列芯片上翻译执行。首次使用时，如果 macOS 提示安装 Rosetta，点「安装」并按提示完成即可。[Apple 安装说明](https://support.apple.com/zh-cn/102527)
- **Intel Mac 可原生执行。** Catalina 版的 Wine 和兼容 Windows 程序的 x86 指令直接在 Intel 处理器上运行，无需 Rosetta。

## 安装第一个应用

1. 点任务栏的 **安装应用**。可以先试试搜索 **Notepad++**，也可以按分类浏览软件中心。
2. 选中 **Notepad++**，查看安装说明，点「安装」。Portico 会准备运行环境并打开官方安装程序，按向导完成安装即可。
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
