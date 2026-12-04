# Portico

**Run familiar Windows apps and games on your Mac without installing Windows or setting up a virtual machine.**

When Notepad++ opens a file or a game draws a frame, it calls on services that Windows normally provides. Those interfaces are called the **Windows API**. Portico includes Wine, which implements those interfaces on macOS so compatible Windows programs can run on your Mac.

**English** · [简体中文](README.zh-CN.md) · [Download Portico](https://github.com/Lingxi-AI-cn/Portico/releases/latest)

- **New Wine, familiar settings.** Portico 0.2.64 is built on **Wine 11.23**, the latest Wine development release at the time it shipped. Portico gives Wine a redesigned settings interface and sets up your first environment for you. To give an older game a different Windows version or make a Mac folder appear as a Windows drive, open **Environment Settings** and choose it there.
- **4,165 Windows apps and games with installation instructions built in.** The Software Center covers favorites such as Notepad++, 7-Zip, WPS Office and Steam. For **953 titles, one click starts automatic installation**. Where an official download is available, Portico fetches the installer from the publisher, prepares the components it needs and starts setup. Portico includes the setup instructions and download links only. You get the apps and games from their publishers and can launch them from Start once installed. If a title uses Steam or needs an installer you already own, you'll see that before you start.

![Portico desktop with shortcuts to Heroes of Might and Magic V, Notepad++ and Steam](screenshots/desktop.jpg)

## Choose your download

Open **Apple menu → About This Mac** to find your chip and macOS version.

| Your Mac | Download Portico 0.2.64 |
| --- | --- |
| Apple silicon (M-series), macOS 15 or later | [Download for Apple silicon · build 91](https://github.com/Lingxi-AI-cn/Portico/releases/download/v0.2.64/Portico-0.2.64-91-Apple-Silicon.zip) |
| Intel Mac running macOS Catalina 10.15.7 | [Download for Intel Catalina · build 91](https://github.com/Lingxi-AI-cn/Portico/releases/download/v0.2.64/Portico-0.2.64-91-Catalina-Intel.zip) |

Unzip the download, drag **Portico.app** to **Applications**, then open it.

- **Apple silicon (M-series) requires Rosetta 2.** The bundled Wine runtime uses Intel instructions. Rosetta 2 translates them for your Mac. If macOS prompts you to install Rosetta on first use, choose **Install** and follow the prompts. [Apple’s installation guide](https://support.apple.com/en-us/102527)
- **Intel Macs run the Catalina edition natively.** The Intel processor executes the x86 instructions used by Wine and compatible Windows programs directly. No Rosetta installation is needed.

## Try your first app

1. Open **Install apps** on the taskbar. Try searching for **Notepad++**, or browse the Software Center by category.
2. Select **Notepad++**, review its installation instructions and choose **Install**. Portico prepares the environment and opens the official installer. Follow the prompts to finish.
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
