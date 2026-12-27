# 1. Getting started

This chapter takes you from download to your first tank, with a tour of the screen so you always know where you are.

**In this chapter:** [Install](#install-aquatic-sentinel) · [First launch](#first-launch) · [Finding your way around](#finding-your-way-around) · [Simple View and Advanced View](#simple-view-and-advanced-view) · [Getting help](#getting-help-inside-the-app) · [Keyboard shortcuts](#keyboard-shortcuts)

---

## Install Aquatic Sentinel

Aquatic Sentinel runs on **Windows**, **Macintosh**, **Linux** and **Android**. Pick the one that suits the computer or phone you want to leave running — it is the one that does the work (schedules, alarms, device control). Everything else, including an iPhone or iPad, can use it through a web browser.

**Already using Aquatic Sentinel?** Install the new version over the old one. Your tanks, devices and settings are kept.

All downloads are on the releases page: **<https://github.com/Aquaman-TSH/aquasentinel-releases/releases>**. The newest release is at the top.

> [!NOTE]
> Every Aquatic Sentinel release is published as a *prerelease* while we are in beta, so GitHub's "Latest release" badge is empty. Just use the newest entry on the list.

### Windows

1. Download **`AquaSentinel-Setup-<version>.exe`** from the newest release.
2. Run it. The first time, Windows SmartScreen may show **"Windows protected your PC"**. This appears because the installer isn't code-signed yet, not because of anything Windows found in the file. Click **More info**, then **Run anyway**.
3. Choose an install folder (the default is fine). The installer adds a desktop shortcut and a Start Menu entry.
4. Open **AquaticSentinel**.

Requirements: Windows 10 or 11 (64-bit), 4 GB of memory (8 GB recommended) and about 300 MB of disk space.

After the first install, **updates install themselves** — you will be asked to restart when one is ready, and your data is kept. **Help & About → Check for Updates** looks for one on demand.

### Linux

1. Download **`AquaSentinel-<version>-x86_64.AppImage`** and move it to a folder you own, such as `Applications` in your home folder. The app updates itself by replacing this file, so keep it there.
2. Right-click the file, choose **Properties**, and turn on **Allow executing file as program**. Some systems call it **Executable as Program**.
3. Double-click the file to open Aquatic Sentinel.

**Nothing happens when you open it?** Ubuntu 22.04 and newer may be missing a small helper that AppImage files need. Open a terminal, run `sudo apt install libfuse2` (on Ubuntu 24.04 or newer, `sudo apt install libfuse2t64`), and open the file again.

It runs on 64-bit Intel/AMD systems with Ubuntu 22.04 or newer, and distributions built on it. Some desktops ask you to confirm the first run because the file isn't signed. See [Platform differences on Linux](18-settings.md#platform-notes) for what works differently (Wayland, keyrings, firewalls).

> [!TIP]
> **A Linux machine that stays on, with no screen?** There is also a **Linux server** preview — the same app as a background service that you open in a web browser, with packages for Intel/AMD and Raspberry Pi. See [chapter 23](23-linux-server.md).

### Macintosh

This is our first Macintosh version. It has been tested, but we would like more testing, so please try it and [tell us how it goes](20-troubleshooting.md#reporting-a-bug).

**Which file do I need?** Choose **Apple menu → About This Mac**. If it lists an Apple chip, such as M1 or M2, download the Apple Silicon file (**`AquaSentinel-<version>-arm64.dmg`**). If it lists an Intel processor, download the Intel file (**`AquaSentinel-<version>-x64.dmg`**). You need macOS 13 or newer.

The app isn't signed with Apple yet, so macOS asks you to allow it. You only need to do this once:

1. Open the `.dmg` file and drag **AquaticSentinel** to **Applications**.
2. In **Applications**, right-click **AquaticSentinel** and choose **Open**, then **Open** again.
3. If macOS still blocks it, open **System Settings → Privacy & Security**, scroll down, and choose **Open Anyway**.

If macOS says the app is damaged, don't worry: it is only reacting to the missing signature. Open Terminal, run `xattr -cr /Applications/AquaticSentinel.app`, and open the app again.

What is different on a Macintosh:

- **Closing the window doesn't stop it.** The red button (or **⌘W**) only hides the window, and monitoring continues. Click the Dock icon to bring the window back. To quit, press **⌘Q**.
- **The menu bar** at the top of the screen has the usual menus. **Settings…** is under the **Aquatic Sentinel** menu, and **View → Dashboard** takes you home.
- **Alarms bounce the Dock icon** until you look at the app.
- **You choose whether it opens when you sign in.** Turn on **Open at Login** in **Settings → System → Startup**. It is off until you do.
- **It doesn't update by itself.** When a new version comes out, download the newer `.dmg` and install it over the old one.
- **Shortcuts use ⌘** where this manual says Ctrl. See [Keyboard shortcuts](#keyboard-shortcuts).

We have not tested these yet, and would especially like your feedback on them: the Apple Silicon version, Bluetooth devices, the microphone and camera, and finding Tuya devices on your network.

### Android

An old Android phone or tablet makes an excellent always-on tank controller. The whole app runs on the phone. See [chapter 17](17-android.md) for installation, setup and tips.

### iPhone and iPad

Aquatic Sentinel doesn't run on these, but you can use it from their web browser while another computer or phone runs it — see [Remote access and your phone](16-remote-access.md).

---

## First launch

On the very first launch (when you have no tanks yet), a short **setup wizard** appears:

| Step | What you do |
|---|---|
| **Welcome** | Read what the app does. |
| **Your first tank** | Give it a name, choose a type (freshwater, saltwater, reef, planted or brackish) and enter its volume. |
| **Connect a device** | Optional. You can skip it — devices are added later from the **Devices** page. |
| **Quick tour** | A summary of the pages in your menu. In Simple View (below) it lists only the pages the short menu shows, and says more are waiting in Advanced View. |
| **All done** | A link to the short narrated video tour, and three shortcuts: **Log your first water test**, **Get help on fish and water problems** (it opens [Problems & Diseases](15-library.md)) and **Add your fish and inhabitants**. |

![The setup wizard's last step](images/wizard-last-step.png)

After the wizard you will see a **beta welcome** message with the link to the Beta Discord.

> [!TIP]
> You can run the wizard again any time from **Settings → Subscription → Relaunch Setup Wizard**, and the video tour lives on the **Help & About** page ("New here? Watch the Getting Started tour").

### Everything is unlocked during the beta

The **BETA** and **PRO** badges at the top of the left menu mean exactly what they say: while Aquatic Sentinel is in beta, **all Pro features are unlocked for everyone**, free. That includes unlimited tanks and devices, automations, voice and the Power dashboard. The AI features are free on every plan — you bring your own key from a provider such as Google Gemini, which has a free tier ([chapter 13](13-ai.md)).

### Starts with your computer

An aquarium monitor only protects your tank while it is running, so on Windows and Linux Aquatic Sentinel **starts when you sign in** and keeps going in the background. You can turn this off, or have it start minimized, in **Settings → System → Startup**. On a Macintosh it is off until you turn it on there.

### Where your data lives

Everything is stored **on your own computer** in a single database file — nothing is uploaded unless you switch on a service that needs the internet (the AI assistant, Tuya cloud control, weather, remote access). On Windows the file is `%APPDATA%\aquaticsentinel\aquaticsentinel.db`, and on a Macintosh `~/Library/Application Support/aquaticsentinel/aquaticsentinel.db`. See [Backup and your data](19-backup-and-data.md).

---

## Finding your way around

![The left menu](images/left-menu.png)

The **left menu** holds the pages, in up to five groups:

| Group | Pages |
|---|---|
| **Aquariums** | Dashboard · My Tanks · Parameters · Health · Journal · PAR Mapping · Devices · Power · Maintenance |
| **Home** | Home — only when the [Home page](22-home.md) applies to you (see below) |
| **Control** | Scenes · Schedules · Timers · Automations · AI Assistant |
| **Library** | Encyclopedia · Problems & Diseases · Research · DIY Corner · Price Scout |
| **System** | Settings · Help & About |

**Home** is the page for the rest of the house — garage door, door sensors, sprinklers, the weather — and it is covered in [chapter 22](22-home.md). It appears by itself once you own a device that belongs there; **Settings → Appearance → Home Page** can show it always or hide it.

- A red number on **Maintenance** counts overdue tasks.
- **Collapse** (top of the menu, or **Ctrl+N**) shrinks the menu to an icon rail when you want the room.
- At the bottom you will find the version number, **Join Beta Discord**, and **File a Bug** ([chapter 20](20-troubleshooting.md#reporting-a-bug)).
- On a phone the menu is the **☰** button in the top-left corner.

The three round buttons at the top right of every page are:

| Button | What it does |
|---|---|
| ⚙ | Opens **Settings**. |
| ⏱ | Starts a **timer or alarm** quickly (**Ctrl+Shift+T**). |
| ? | Opens **help for the page you're on** — see below. |

If you are using the app through a phone or a remote link, a **🌐 REMOTE** badge appears there too, so you always know you are looking at the remote copy.

### Layout: Auto, Phone or Desktop

**Settings → Appearance → Layout** chooses between **Auto** (follows the size of the screen — the default), **Phone** and **Desktop**.

---

## Simple View and Advanced View

A full menu can be a lot to take in on day one, so a **brand-new install starts in Simple View**, which leaves **12 pages out of the left menu**:

> **Health · Journal · PAR Mapping · Devices · Power · Scenes · Schedules · Automations · AI Assistant · Research · DIY Corner · Price Scout**

The rest stay: Dashboard, My Tanks, Parameters, Maintenance, Timers, Encyclopedia, Problems & Diseases, Settings, Help & About, and Home when it applies.

![The left menu in Simple View, with the link to switch views](images/simple-view-menu.png)

**Advanced View** is the whole menu.

![The whole menu in Advanced View](images/advanced-view-menu.png)

- **To switch:** use the link under the menu — **Show Advanced View** in Simple View, **Show Simple View** in Advanced View — or **Settings → Appearance → Menu view**. It takes effect at once, and the first time you use the menu link to go to Advanced, a short note tells you where the way back is.
- **Who starts where:** a fresh install starts in Simple View. **If you were already set up** — you had finished the wizard, or had a tank or a device — you are put in **Advanced View**, so nobody loses a menu item by updating. This is decided once, the first time this version starts, and it does not flip later when you add a tank.
- **It is not a lock.** The view only changes the *menu*. A hidden page still opens from a Dashboard button, by voice, from a link inside the app, and with the keyboard shortcuts below; and the page you are on is always shown in the menu. Nothing is removed or switched off.
- In Simple View the **Dashboard** also looks simpler — see [chapter 2](02-dashboard.md#simple-view).

> [!NOTE]
> Some of this manual describes pages that Simple View hides — Devices, Automations, Journal, the Power dashboard and so on. If you cannot see one in your menu, you are in Simple View: choose **Show Advanced View**.

---

## Getting help inside the app

Aquatic Sentinel has four kinds of built-in help, from quickest to deepest:

1. **The ? button** on every page opens a side panel with tips written for that page.
2. **The ✨ Helper** is the glowing button in the corner of every page. Ask it in your own words — *"How do I log a water test?"*, *"Why is my device offline?"* — and it answers for the page you're on, points you to the right place, or drafts an automation for you to approve. Each page offers one-tap starter questions. It never changes anything without you confirming. You can drag it out of the way, and it remembers where you left it. Its **Quick help** list — *"My fish look sick"* and the common water problems — works **without an AI key**, and so does a typed question about them. (Everything else uses your AI key — see [chapter 13](13-ai.md#the-helper).)
3. **Help & About** (bottom of the left menu) describes every feature, answers common questions and lists known issues. It also has a button that opens this manual.
4. **The narrated video tour** — on the Help page and at the end of the setup wizard.

![The Helper panel](images/helper-panel.png)

New people also see a small bubble beside the Helper button saying **"Need help? Pick me!"**. It shows only in Simple View, goes away for good once you open the Helper or close the bubble, and retires by itself after three runs of the app. Details are in [chapter 13](13-ai.md#the-helper).

---

## Keyboard shortcuts

Press **?** anywhere (outside a text box) to see the cheat sheet.

![The shortcut cheat sheet](images/shortcuts.png)

| Shortcut | Action |
|---|---|
| **?** | Show or hide the cheat sheet |
| **D** | Switch between dark and light theme |
| **Ctrl+1 … Ctrl+9** | Open the first nine pages of the full menu, in order (see the note below) |
| **Ctrl+Home** | Dashboard |
| **Ctrl+,** | Settings |
| **Ctrl+L** | Log a water test |
| **Ctrl+M** | Add a maintenance task |
| **Ctrl+N** | Collapse or expand the left menu |
| **Ctrl+Shift+T** | New timer or alarm |
| **Ctrl+Shift+A** | Start a voice command |
| **Ctrl+Shift+S** | **Silence** all active alarms — works even when the app is minimised |
| **Ctrl+Shift+B** | Back up now |
| **Ctrl+R** | Restart the application |
| **Escape** | Close a dialog or panel |

> [!NOTE]
> **Ctrl+1 to Ctrl+9 count from the full menu, not the menu you see.** In order they open Dashboard, My Tanks, Parameters, Health, Journal, PAR Mapping, Devices, Power and Maintenance — so in Simple View **Ctrl+4 to Ctrl+8 still open Health, Journal, PAR Mapping, Devices and Power**, even though the menu leaves them out. The cheat sheet says so in Simple View.

> [!NOTE]
> **On a Macintosh, use ⌘ instead of Ctrl** — for example **⇧⌘S** to silence alarms and **⌘,** for Settings. The one exception is adding a maintenance task: that is **⌃M** (Control+M), because ⌘M minimizes the window. The cheat sheet shows the right keys.

> [!NOTE]
> Three shortcuts — **Ctrl+Shift+A**, **Ctrl+Shift+S** and **Ctrl+R** — are system-wide hotkeys, which some Linux desktops (those using *Wayland*) don't allow. Where that applies, the app hides them and shows an on-screen **Silence** button instead. All the others keep working.

---

← [Manual home](README.md) · **Next:** [2. The Dashboard](02-dashboard.md) →
