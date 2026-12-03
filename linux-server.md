# Aquatic Sentinel server for Linux (preview)

Aquatic Sentinel normally runs as a desktop app. This is the same app **without the window**: it runs as a background service on a Linux machine that stays on (a mini PC, an old laptop, a small home server) and you use it from a web browser. Schedules, automations, leak alerts and device control keep running whether or not anyone has a browser open, and it starts again by itself after a power cut or a reboot.

> **This is a preview.** It is new for the 3.84 release and has had very little testing so far. It does the core job (devices, schedules, automations, alerts, the web screens) but it does not do everything the desktop app does. Read "What does not work" below before you rely on it for anything that matters.

## What you need

- A 64-bit Intel or AMD machine (x86-64), or a 64-bit ARM machine such as a **Raspberry Pi 4 or 5 running 64-bit Raspberry Pi OS** (arm64). **The ARM version has never been run on a real Raspberry Pi yet**, so treat it as an experiment. Older Pis and 32-bit systems are not supported.
- A Linux that uses **systemd** and the standard glibc C library. The easy `.deb` install is for Debian, Ubuntu, Linux Mint, Zorin and similar. Other Linux systems (Fedora and so on) can use the `.tar.gz` instead. **Alpine Linux is not supported.**
- Administrator rights (`sudo`).
- An SSD or a good USB drive. An SD card will wear out under a database that is written to all day. On a Raspberry Pi 4 or 5, boot from a USB SSD if you can.

You do not need to install Node.js: the download carries its own.

## Install (Debian, Ubuntu, Mint, Zorin and similar)

Download the `aquasentinel-server_<version>_amd64.deb` file from the releases page (`_arm64.deb` for a Raspberry Pi), then either:

- **double-click it** and press Install in your software centre, or
- in a terminal, from the folder you downloaded it to:

```bash
sudo apt install ./aquasentinel-server_<version>_amd64.deb
```

That is all. The package creates a locked-down `aquasentinel` user, puts the program in `/opt/aquasentinel`, keeps your data in `/var/lib/aquasentinel`, starts the server, and makes it start again after every reboot. Then open **Aquatic Sentinel** from your applications menu (see "Open it" below).

To check the download first, `sha256sum -c aquasentinel-server_<version>_amd64.deb.sha256` should print `OK`.

## Install (other Linux systems)

Download the `.tar.gz` and its `.sha256` file (`-linux-x64` for Intel or AMD, `-linux-arm64` for a Raspberry Pi), then:

```bash
sha256sum -c aquasentinel-server-<version>-linux-x64.tar.gz.sha256
tar -xzf aquasentinel-server-<version>-linux-x64.tar.gz
cd aquasentinel-server-<version>-linux-x64
sudo bash install.sh
```

`install.sh` does the same job as the `.deb`, but it does not add the menu entry or the `aquasentinel` command: use the address below, and `systemctl` and `journalctl` for the rest.

## Open it

Pick **Aquatic Sentinel** in your applications menu, or type `aquasentinel open` in a terminal. If the server is not running it is started first (you may be asked for your password), and then your web browser opens `http://localhost:3480`. The first time, you will see the setup screens. Signing in to Smart Life works from here, because to the app it looks like you are sitting at the machine.

By default the server listens on **this machine only** (`127.0.0.1`, port 3480). Nothing else on your network can reach it until you turn on LAN access (next section).

**A machine with no screen.** Use an SSH tunnel from your own computer, then browse to it:

```bash
ssh -L 3480:127.0.0.1:3480 you@the-server
```

Leave that window open, then go to `http://localhost:3480` in your browser. Anyone who can log in to the machine over SSH can use the whole app. That is the same as being at the keyboard, and it is fine for a machine in your home, but it is worth knowing.

### From another computer on your home network (LAN access, with a sign-in)

This is **off** until you turn it on. Then any device on your network can open `http://<this machine's address>:3480`, and **every one of them has to sign in first**.

```bash
sudo aquasentinel lan on        # let the network in (restarts the server)
aquasentinel pair               # prints a one-time link for the device you want to sign in
```

`aquasentinel pair` prints a link such as `http://192.168.1.50:3480/pair#asp_...`. Open it on the other device (type it in, or send it to yourself): the code is used up and the device stays signed in. The code works **once** and expires after **10 minutes**; run `aquasentinel pair --label "Kitchen tablet"` to name the device. On a machine with no screen, run the commands over SSH.

- **See and remove signed-in devices:** Settings → Remote Access (open the app on this machine, or through an SSH forward). Removing a device signs it out at once. **Reset all remote access** signs out every device and every unused code.
- **Turn it off again:** `sudo aquasentinel lan off`. `aquasentinel lan status` tells you which it is.
- **If it still cannot be reached:** a firewall (for example ufw) may be blocking port 3480. Allow it from your home network only.
- **🛑 The connection is not encrypted (plain http).** Someone on the same network who can watch the traffic could take the sign-in. Use it on a home network you trust, not on guest or shared Wi-Fi, and **never forward the port to the internet**. Away from home, use Remote Access (below) or SSH.
- **Some things stay on this machine even for a signed-in device:** signing in to Smart Life, the diagnostic log and the personal tiles (Financial, Family Health) are only ever allowed from the machine itself, so on a machine with no screen do those once through `ssh -L 3480:127.0.0.1:3480`.
- **Tarball install (no `aquasentinel` command):** run `/opt/aquasentinel/node/bin/node /opt/aquasentinel/electron/pairCli.cjs` to make a code, and turn LAN access on with `sudo systemctl edit aquasentinel`, adding `[Service]` and `Environment=AS_BIND_ADDRESS=0.0.0.0` (or one interface address), then restart. Anything that is not an IP address is ignored and the server stays on this machine only.

### From your phone, or away from home

Turn on **Settings → Remote Access** in the app. The tunnel program it needs (`cloudflared`, from Cloudflare) is included with the server, so there is nothing to install: the link appears in the app after a few seconds.

**Until sign-in for Remote Access ships, anyone who gets the Remote Access link can use the app.** Treat the link like a key. SSH is the safer way in, and it is the one we recommend for now.

Things that are only ever allowed from the machine itself, such as signing in to Smart Life, are refused through Remote Access on purpose.

### Not supported

- **Do not put a reverse proxy (nginx, Caddy, Traefik, a router's "port forward") on this machine in front of it.** The app decides who is "at the machine" by looking at the request, and a proxy on the same machine that does not pass the right headers (`X-Forwarded-For`) makes a stranger look local. This would hand them the parts that are meant to stay private. A proxy on another machine, or in front of LAN access, must forward `X-Forwarded-For`; it is still not something we test.
- Do not use any listening address other than the one `aquasentinel lan on` sets. A value that is not an IP address is ignored.

## Every day

```bash
aquasentinel status                  # is it running?
aquasentinel logs                    # watch what it is doing (Ctrl+C to stop watching)
aquasentinel restart                 # restart it
```

If you installed from the `.tar.gz`, use `systemctl status aquasentinel`, `journalctl -u aquasentinel -f` and `sudo systemctl restart aquasentinel` instead.

Your data is in `/var/lib/aquasentinel`, readable only by the `aquasentinel` user. **Copy that folder somewhere safe now and then.** The app also makes its own backups into it. The files that matter most are `aquaticsentinel.db` and the backups next to it.

## Raspberry Pi: going easy on an SD card

Your data is one database file, and each time the server saves it writes the **whole file** again. On an SSD that does not matter. On an SD card it is the main cause of wear.

- **The ARM (Raspberry Pi) package already sets a 5-minute save interval** (`Environment=AS_SAVE_INTERVAL_MS=300000` in its service file): the server writes the database at most once every 5 minutes. It is a recommendation, not a lock, and you can change it (below).
- **The Intel/AMD package does not set it.** There the server saves 250 milliseconds after the last change and never more than 30 seconds after a change.

**The trade-off:** if the power is cut (the plug pulled, not a normal shutdown) you can lose up to one interval of changes, so up to 5 minutes on the Pi package. A stop, a restart, a reboot, an upgrade, **Back up now**, a restore and clearing history all save at once, whatever the interval is: only the routine saving is spaced out. **How much a real Raspberry Pi actually writes has not been measured yet.** To see it on your own machine, the server writes one line an hour to its log (a quiet hour writes none):

```bash
aquasentinel logs        # look for lines that start with [db], for example:
                         # [db] 41 database saves in 1 h, 230.0 MB written (about 230 MB per hour); the database file is 5.6 MB
```

To see which interval is in force: `aquasentinel logs` shows a line that starts `[db] save timing`, and `systemctl cat aquasentinel` shows the service file together with anything you added.

### Changing it

Do not edit the service file; your change would be lost at the next upgrade. Add your own setting instead:

```bash
sudo systemctl edit aquasentinel
```

Type these two lines into the empty editor that opens, then save and close it:

```
[Service]
Environment=AS_SAVE_INTERVAL_MS=60000
```

```bash
sudo systemctl restart aquasentinel
```

The number is in milliseconds. 60000 is 1 minute, and anything from 5000 (5 seconds) to 3600000 (1 hour) is accepted. Your line wins over the package's. If the number cannot be used, the log says so and the normal Intel/AMD timing applies.

- **Save quickly again** (a Pi on an SSD, where wear is no worry): use the same two lines with **nothing after the equals sign**, `Environment=AS_SAVE_INTERVAL_MS=`, and restart.
- **Go back to what the package ships:** `sudo systemctl revert aquasentinel` removes your lines, then restart.
- **Turn it on for an Intel/AMD machine** (a mini PC on an old SD card or a cheap eMMC): the same two lines, with the number you want.

## Upgrade

There is **no in-app update prompt** in the server, so it never tells you a new version exists. You have to watch the releases page yourself. To upgrade, download the new `.deb` and install it the same way as before (double-click, or `sudo apt install ./the-new-file.deb`). It stops the server first (so the database is saved), swaps the program files, and starts it again. Your data is not touched.

With the `.tar.gz`: extract the new one and run `sudo bash install.sh` again from inside the new folder.

## Remove it

The easy way: open your applications menu and choose **Uninstall Aquatic Sentinel Server**. A terminal window opens, says what it is about to do, and asks you to confirm (the default is No). It asks for your password, removes the program and the background service, and **keeps your data** unless you type `DELETE` when it asks. The same thing from a terminal: `aquasentinel uninstall`.

You can also remove it from the Software app you installed it with (search for "Aquatic Sentinel"), or:

```bash
sudo apt remove aquasentinel-server    # removes the program, keeps your data
```

Your data is kept even if you use `apt purge`: your tanks and readings are not something to lose to a mistyped command. To delete it as well (this is what typing `DELETE` in the uninstaller does for you):

```bash
sudo rm -rf /var/lib/aquasentinel && sudo deluser --system aquasentinel
```

With the `.tar.gz`: `sudo bash uninstall.sh` removes the program and keeps your data, and `sudo bash uninstall.sh --purge-data` removes the data too (every tank, reading and setting).

## What works

- The web screens, from any browser on the machine, or from another computer through the SSH tunnel.
- Schedules and automations, which run in the background even with no browser open.
- Tuya and Smart Life devices over the cloud, and over your home network (the server must be on the same network as the devices).
- Signing in with Smart Life, push alerts to phones that have subscribed, and email alerts.
- Backups and the Journal.

## What does not work

- **Bluetooth.** The Bluetooth pH meter, Bluetooth lights and the Bluetooth fallback for plugs need the desktop app.
- **Zigbee.** Left out of the preview.
- **Voice, speech and printing.** There is no microphone or speaker for the server to use, so voice commands, spoken alerts and the wake word do nothing.
- **Desktop notifications and keyboard shortcuts.** Use push or email alerts.
- **A saved-key store.** Linux servers have no desktop keyring, so saved keys and tokens (your AI keys, the Smart Life sign-in) are kept in the database without extra protection. The app shows a warning about this. The data folder is private to the `aquasentinel` user; keep your backups private too.
- **Reaching it from the couch.** See "Open it" above.

## If something is wrong

- **The page does not load.** Is the service running (`aquasentinel status`)? On a machine with no screen, is the SSH tunnel still open?
- **It will not start.** `journalctl -u aquasentinel -n 100` shows the last 100 lines. The usual cause is something else already using port 3480.
- **It keeps restarting.** After five quick failures systemd gives up. Fix what the log says, then `sudo systemctl reset-failed aquasentinel && sudo systemctl start aquasentinel`.
- **A device cannot be found on the network.** The server must be on the same network as the device, and the router must not be isolating Wi-Fi devices from wired ones.

### The diagnostic log

If you are asked for a log (or want to look yourself): open the server in your browser, then **Settings → System → Debug Logging**. Switch on **Write debug log to file**, use the app for a while so the problem happens, then press **Download Log** and send the file. It is off by default; secrets (device keys, API keys) are masked before they are written. The file lives in `/var/lib/aquasentinel/logs`, rotates (about 10 MB × 20 files) and **Clear Log** empties it. The panel only appears in the browser on the machine that runs the server, never through the remote link, because a log names your devices. The server's own messages (why it would not start, for example) are always in `journalctl -u aquasentinel`.

## How much it uses

Measured on an x86-64 machine (WSL, Ubuntu 22.04, a fresh empty database, no devices added, browser idle): about **110 to 125 MB of memory**, about **3 seconds of processor time in total** (all of it at start-up; it sat at roughly zero afterwards), 11 threads, and about **290 MB of disk** for the program (most of that is the bundled Node.js). It listens on one port, 3480, on this machine only. Your database is held in memory as well as on disk, so memory grows with its size, and each device the server polls adds a little. Turning on Remote Access starts the bundled `cloudflared` as a second process, which has not been measured. A Raspberry Pi has not been measured at all; see "Raspberry Pi: going easy on an SD card".

To see it on your own machine: `systemctl status aquasentinel` shows memory and processor time since it started, and `du -sh /opt/aquasentinel /var/lib/aquasentinel` shows the disk.

Please report anything odd. This is a preview so that we can learn what real machines do.
