# Portico

**Run Windows apps and games on your Mac.** Give a favorite Windows editor, a portable utility, or a classic game a place on a familiar desktop. Portico includes Wine, so you can get started without setting up a Windows virtual machine.

**English** · [简体中文](README.zh-CN.md) · [Downloads](https://github.com/Lingxi-AI-cn/Portico/releases/latest)

![Portico desktop with shortcuts to Heroes of Might and Magic V, Notepad++ and Steam](screenshots/desktop.jpg)

## Choose your download

Open **Apple menu → About This Mac** to find your chip and macOS version.

| Your Mac | Download Portico 0.2.64 |
| --- | --- |
| Apple silicon (M-series), macOS 15 or later | [Download for Apple silicon · build 76](https://github.com/Lingxi-AI-cn/Portico/releases/download/v0.2.64/Portico-0.2.64-76-Apple-Silicon.zip) |
| Intel Mac running macOS Catalina 10.15.7 | [Download for Intel Catalina · build 77](https://github.com/Lingxi-AI-cn/Portico/releases/download/v0.2.64/Portico-0.2.64-77-Catalina-Intel.zip) |

Unzip the download, drag **Portico.app** to **Applications**, then open it. On Apple silicon, allow macOS to install Rosetta if prompted.

## Try your first app

1. Open **Install apps** on the taskbar. Try searching for **Notepad++**, or browse the Software Center by category.
2. Select the app and review its installation instructions. Portico can download the installer and prepare the components it needs. Some entries ask for your own installer or open in Steam.
3. Once installed, find the app in **Start**. Right-click it to pin it to the desktop. Next time, double-click its icon.

![Software Center with categories, search and app cards](screenshots/software-center.jpg)

Already have a Windows app that runs straight from a folder? Choose **Add portable app…** and select its EXE. Keep the folder together so the shortcut can find the program and its files.

![The Windows version of Notepad++ running on a Mac through Portico](screenshots/notepad-plus-plus.jpg)

## Make yourself at home

- **Keep different apps happy.** An *environment* is a separate space for Windows apps and their settings. Portico creates your first one. You can give an older game its own Windows version and graphics settings while your other apps keep theirs. Environments can be backed up and restored.
- **Pick a desktop you know.** Choose from Windows 11, 10, 7 and XP styles, or try the Windows 12 concept in **Settings → Personalization**. Portico's interface supports English, Chinese and automatic system language selection.
- **Bring your games.** Install supported titles through Steam or add a game you already own. Compatibility varies by title and hardware. On an Intel HD 4000 Mac mini running Catalina, we verified the intro and interactive main menu of *Heroes of Might and Magic V*.

![Personalization settings with the five desktop themes](screenshots/personalization.jpg)

![Heroes of Might and Magic V running full-screen in Portico on Apple silicon](screenshots/heroes-v.jpg)

## Help and updates

Check for updates in **Settings**. The Software Center catalog can update independently of the app. If something goes wrong, [report an issue](https://github.com/Lingxi-AI-cn/Portico/issues) with your Mac model, macOS version, Portico build, app or game name, and the step where it stopped.

Portico is distributed here for non-commercial use. Third-party software and games retain their own licenses. The Apple silicon edition includes Apple's D3DMetal evaluation components for game development, testing and evaluation on Apple hardware. Third-party licenses and notices accompany the app.
