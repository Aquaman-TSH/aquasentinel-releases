# 23. The Linux server (preview)

The Linux desktop app needs a screen and a signed-in user. The **Linux server** is the same Aquatic Sentinel **without the window**: a background service for a Linux machine that stays on — a mini PC, an old laptop, a Raspberry Pi — and you use it from a web browser. Schedules, automations, leak alerts and device control keep running whether or not anyone has a browser open, and it starts again by itself after a power cut or a reboot.

![Aquatic Sentinel served by the Linux server, open in a browser tab](images/linux-server-browser-tab.png)

> [!IMPORTANT]
> **This is a preview.** It does the core job but not everything the desktop app does, and it has had very little testing on real machines. The **Raspberry Pi packages have only run under emulation on a PC and never on a real Raspberry Pi**, and signing in from a second device on your network has not yet been tried from a real second device. Use it for trying things out, not yet for anything you cannot afford to lose, and keep a backup ([chapter 19](19-backup-and-data.md)).

**In this chapter:** [What you need](#what-you-need) · [Installing](#installing) · [Opening it](#opening-it) · [Using it from another computer](#using-it-from-another-computer-on-your-home-network) · [Every day](#every-day) · [Raspberry Pi and SD cards](#raspberry-pi-going-easy-on-an-sd-card) · [Updating and removing](#updating-and-removing) · [What works and what doesn't](#what-works-and-what-doesnt) · [If something is wrong](#if-something-is-wrong)

---

## What you need

- A **64-bit Intel or AMD** machine, or a **Raspberry Pi 4 or 5 running a 64-bit system** (arm64). Older Pis and 32-bit systems are not supported.
- A Linux that uses **systemd**. The easy `.deb` is for **Debian, Ubuntu, Linux Mint, Zorin** and similar; other distributions (Fedora and so on) use the `.tar.gz`. Alpine Linux is not supported.
- Administrator rights (`sudo`).
- An **SSD or a good USB drive**. The database is written all day, and an SD card wears out under that — on a Pi, boot from a USB SSD if you can.

You do not need to install Node.js, or the Cloudflare tunnel program that [Remote Access](16-remote-access.md) uses: the download carries both.

---

## Installing

Download the server package from the newest release on the [releases page](https://github.com/Aquaman-TSH/aquasentinel-releases/releases). It is a **separate download** from the desktop app: look for `aquasentinel-server…` (the Intel/AMD `.deb`, the Raspberry Pi `.deb`, or the matching `.tar.gz`).

**On Debian, Ubuntu, Mint, Zorin and similar:** double-click the `.deb` and press **Install** in your software centre, or from a terminal in the folder you downloaded it to:

```bash
sudo apt install ./aquasentinel-server_<version>_amd64.deb
```

(`_arm64.deb` for a Raspberry Pi.) The package creates a locked-down `aquasentinel` user, puts the program in `/opt/aquasentinel`, keeps your data in `/var/lib/aquasentinel`, starts the server and makes it start after every reboot.

**On other distributions:** unpack the `.tar.gz` and run `sudo bash install.sh` from inside the unpacked folder. It does the same job but does not add the menu entry or the `aquasentinel` command.

> [!NOTE]
> **Your data is never deleted by the package** — not on removal, and not on `apt purge`. It lives in `/var/lib/aquasentinel`, readable only by the service's own user.

---

## Opening it

Choose **Aquatic Sentinel** in your applications menu, or type `aquasentinel open` in a terminal. If the server is not running it is started first (you may be asked for your password), and then your browser opens **`http://localhost:3480`**. The first time, you will see the setup screens. **Signing in to Smart Life works from here**, because to the app it looks like you are sitting at the machine ([chapter 9](09-devices.md#connecting-tuya)).

By default the server listens on **this machine only**. Nothing else on your network can reach it until you turn on LAN access (below).

**A machine with no screen.** Make an SSH tunnel from your own computer, then browse to it:

```bash
ssh -L 3480:127.0.0.1:3480 you@the-server
```

Leave that window open and go to `http://localhost:3480`. Anyone who can log in to the machine over SSH can use the whole app, exactly as if they were at its keyboard — fine for a machine in your home, but worth knowing.

---

## Using it from another computer on your home network

This is **off until you turn it on**, and it is the one case where Aquatic Sentinel accepts connections from other devices on your network. Every device that connects has to **sign in first**.

```bash
sudo aquasentinel lan on        # let the network in (restarts the server)
aquasentinel pair               # prints a one-time link for the device you want to sign in
```

`aquasentinel pair` prints a link that looks like `http://192.168.1.50:3480/pair#…`. Open it on the other device (type it in, or send it to yourself): the code is used up and that device stays signed in. **A code works once and expires after 10 minutes.** Add `--label "Kitchen tablet"` to name the device. On a machine with no screen, run these commands over SSH.

- **See and remove signed-in devices** under **Settings → System → Who Can Connect → Your paired devices** (in the app on the server itself, or through an SSH forward). Removing a device signs it out at once; **Reset all remote access** signs out every device and every unused code.
- **Turn it off again** with `sudo aquasentinel lan off`; `aquasentinel lan status` says which it is.
- **If it still can't be reached**, a firewall (for example *ufw*) may be blocking port 3480. Allow it from your home network only.
- **Some things stay on the server itself,** even for a signed-in device: signing in to Smart Life, the diagnostic log and the Financial and Family Health tiles ([chapter 22](22-home.md#kept-private)) are only ever allowed from the machine itself. On a machine with no screen, do those once through the SSH tunnel above.

> [!WARNING]
> **The connection is plain HTTP — it is not encrypted.** Someone on the same network who can watch the traffic could take the sign-in. Use LAN access only on a home network you trust, **never on guest or shared Wi-Fi, and never forward the port to the internet.** Away from home, use [Remote Access](16-remote-access.md) or SSH. This feature is new and has not been tried from a second real device yet; automated tests and a run on one PC pass.

> [!NOTE]
> **Not supported:** putting a reverse proxy (nginx, Caddy, a router's "port forward") on the same machine in front of the server. The app decides who is "at the machine" by looking at the request, and a proxy that does not pass the right headers makes a stranger look local.

### From your phone, or away from home

Turn on **Settings → Remote Access** in the app, as in [chapter 16](16-remote-access.md). The tunnel program it needs is included, so the link appears after a few seconds. **The server's own Remote Access link has not been seen working end to end yet** — treat that route as unproven, and treat the link like a key, as with any Remote Access link. SSH is the safer way in for now.

---

## Every day

If you installed the `.deb`, the `aquasentinel` command does the common jobs:

```bash
aquasentinel status      # is it running?
aquasentinel logs        # watch what it is doing (Ctrl+C to stop watching)
aquasentinel restart     # restart it
aquasentinel help        # the full list
```

![The aquasentinel commands in a terminal](images/linux-terminal-aquasentinel.png)

From the `.tar.gz` install, use `systemctl status aquasentinel`, `journalctl -u aquasentinel -f` and `sudo systemctl restart aquasentinel` instead.

A normal **stop, restart, reboot or upgrade saves your data first**. Copy `/var/lib/aquasentinel` somewhere safe now and then; the app also makes its own backups into it. The files that matter most are `aquaticsentinel.db` and the backups beside it.

---

## Raspberry Pi: going easy on an SD card

The server saves its database as **one whole file** each time. On an SSD that doesn't matter; on an SD card it is the main cause of wear. So:

- **The Raspberry Pi packages save at most every 5 minutes by default.** The Intel/AMD packages save within a moment of each change.
- **The trade-off:** if the power is cut (the plug pulled, not a normal shutdown) you can lose up to the last 5 minutes of changes on a Pi. A stop, restart, reboot, upgrade, **Back up now** or restore all save at once.
- **You can change the interval.** Once an hour the server logs a one-line tally of how much it wrote (look for `[db]` in `aquasentinel logs`). **How much a real Raspberry Pi writes has not been measured yet.** The full steps for changing it (`sudo systemctl edit aquasentinel`) are in the [Linux server guide](https://github.com/Aquaman-TSH/aquasentinel-releases/blob/main/linux-server.md).

---

## Updating and removing

**There is no update prompt and no in-app update on the server**, so it never tells you a newer version exists. Watch the releases page, and to upgrade, **install the newer `.deb` over the old one** (double-click it, or `sudo apt install ./the-new-file.deb`). It stops the server first so the database is saved, then starts it again; your data is untouched. For the `.tar.gz`, unpack the new one and run `sudo bash install.sh` again.

To remove it, open the applications menu and choose **Uninstall Aquatic Sentinel Server** (or run `aquasentinel uninstall`). It says what it is about to do and asks you to confirm. It **keeps your data unless you type `DELETE`** when it asks.

---

## What works and what doesn't

**Works:** the web screens; schedules and automations in the background; Tuya and Smart Life devices over the cloud and over your home network (the server must be on the same network as the devices); signing in with Smart Life; push and email alerts; backups and the Journal; and [Home Assistant](24-home-assistant.md), set up from the server's own browser tab (you start the broker yourself, because the **Start a broker for me** button works only in the desktop app).

**Doesn't work:**

- **Bluetooth** — the Bluetooth pH meter, Bluetooth lights and the Bluetooth fallback for plugs need the desktop app.
- **Zigbee** — left out of the preview.
- **Voice, speech and printing** — there is no microphone or speaker for the server to use.
- **Desktop notifications and keyboard shortcuts** — use push or email alerts.
- **A saved-key store** — a server has no desktop keyring, so saved keys and the Smart Life sign-in are kept **without extra protection** (not recommended on a shared machine), and the app says so. The data folder is private to the service's user; keep your backups private too.

For scale: on an Intel/AMD test machine with an empty database the server used about 110 to 125 MB of memory. A Raspberry Pi has not been measured.

---

## If something is wrong

- **The page doesn't load.** Is the service running (`aquasentinel status`)? On a machine with no screen, is the SSH tunnel still open?
- **It won't start.** `journalctl -u aquasentinel -n 100` shows the last lines. The usual cause is something else already using port 3480.
- **A device can't be found.** The server must be on the same network as the device, and the router must not isolate Wi-Fi devices from wired ones.
- **The diagnostic log.** Open the server in its own browser tab and go to **Settings → System → Debug Logging**: switch on **Write debug log to file**, use the app until the problem happens, then **Download Log**. It is shown only in the browser on the server itself, never through Remote Access, because a log names your devices.

---

← [22. Home](22-home.md) · [Manual home](README.md) · **Next:** [24. Home Assistant](24-home-assistant.md) →
