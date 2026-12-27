# 20. Troubleshooting and FAQ

Most problems have a short fix. This chapter is organised by what you're seeing; if yours isn't here, the last section shows how to report it in under a minute.

**In this chapter:** [Starting the app](#starting-the-app) · [Finding a page](#finding-a-page) · [Devices](#devices) · [Schedules and automations](#schedules-and-automations) · [Readings](#readings) · [AI](#ai) · [Phone and remote access](#phone-and-remote-access) · [Home Assistant](#home-assistant) · [The Aquatic Sentinel Controller](#the-aquatic-sentinel-controller) · [Your data](#your-data) · [Known issues](#known-issues-in-this-version) · [Reporting a bug](#reporting-a-bug) · [Questions people ask](#questions-people-ask)

---

## Starting the app

**Windows says "Windows protected your PC".**
The installer isn't code-signed yet, so SmartScreen asks first. Click **More info**, then **Run anyway**. The warning is about the missing signature, not about anything found in the file.

**On Linux, a dialog asks me to confirm the first run.**
Same reason — the AppImage isn't signed. Confirm once and it won't ask again.

**On Linux, nothing happens when I open the file.**
First check that the file is allowed to run: right-click it, choose **Properties**, and turn on **Allow executing file as program**. If it still doesn't open, your system may be missing a small helper that AppImage files need. Open a terminal, run `sudo apt install libfuse2` (on Ubuntu 24.04 or newer, `sudo apt install libfuse2t64`), and open the file again.

**On a Macintosh, macOS won't open the app, or says it is damaged.**
The app isn't signed with Apple yet. In **Applications**, right-click **AquaticSentinel**, choose **Open**, then **Open** again. If it is still blocked, open **System Settings → Privacy & Security**, scroll down, and choose **Open Anyway**. If macOS says the app is damaged, open Terminal, run `xattr -cr /Applications/AquaticSentinel.app`, and open the app again.

**On a Macintosh, I closed the window. Is it still running?**
Yes. The red button only hides the window, and monitoring continues. Click the Dock icon to bring it back, or press **⌘Q** to quit.

**A message says Aquatic Sentinel can't start because a port is busy.**
This almost always means a second copy is already running — perhaps minimised, since the app starts with your computer. Find it in the taskbar (or Task Manager) and close it, then start again.

**It seems to be running an old version after an update.**
Quit it completely — including from the system tray — and start it again.

**The "update available" window.**
The prompt no longer freezes anything behind it, so you can leave it and decide when to restart.

**On Linux, the window stays dark blue and blank at start.**
This used to happen occasionally on one PC. The app now retries the load, restarts itself once if it still fails, and then explains what happened. If you still see it, close and reopen the app, and tell us ([Reporting a bug](#reporting-a-bug)). Note that a blank window does not mean the app is not monitoring — but close it and reopen it so you can be sure.

**On Linux, the app did not come back after "Restart Now".**
The first update *into* version 3.84 from an older AppImage may not restart by itself; just start it again. From then on **Restart Now** restarts the app by itself.

---

## Finding a page

**A page from this manual isn't in my left menu — Devices, Automations, Journal, Power, Scenes, Schedules, Health, the AI Assistant and so on.**
You are in **Simple View**, which leaves 12 pages out of the menu. Choose **Show Advanced View** under the menu, or **Settings → Appearance → Menu view**. Nothing was removed ([chapter 1](01-getting-started.md#simple-view-and-advanced-view)).

**Ctrl+5 opened a page that isn't in my menu.**
The number keys count from the *full* menu, not the menu you see, so in Simple View Ctrl+4 to Ctrl+8 still open Health, Journal, PAR Mapping, Devices and Power.

**Where did my garage door, door sensor or sprinklers go from the Devices page?**
To the [Home page](22-home.md), which appears once you have a device that belongs there. **Settings → Appearance → Home Page → Hide it** puts everything back on Devices at once.

**There is no Home page.**
It shows automatically only once you own a garage relay, a door or window sensor, a sprinkler timer or a radiator valve. Choose **Always show** under **Settings → Appearance → Home Page** to see it anyway.

---

## Devices

**A device shows offline.**
Work down this list:

1. **Is it really off?** Check its power and Wi-Fi.
2. **Local or cloud?** Devices in *Local* mode talk to the device directly; if that stops working, Aquatic Sentinel falls back to the manufacturer's cloud on its own, so a device is only shown offline if *neither* route answers.
3. **Did its address change?** If your router gave the device a new IP, the card finds it again by itself, even while you are looking at the page.
4. **Is it a battery sensor?** Sleeping sensors (many leak sensors and water-quality probes) wake only now and then and report through the cloud — a few minutes' delay is normal, and several types **can never** use local mode. See [Devices](09-devices.md#local-or-cloud).

**A banner says "Network issue detected — N devices went offline simultaneously".**
When two or more devices drop at once, it's almost never the devices — check your router, your switch and your internet. The banner clears by itself when they come back.

**My Tuya devices that only work through the cloud (leak sensors, door sensors, sprinkler timers, relays) are offline or empty.**
Sign in with Smart Life under **Settings → Devices → Tuya / Smart Life Device Control**: it brings them back with live state and doesn't depend on a Tuya developer project that may have expired ([Devices → Sign in with Smart Life](09-devices.md#sign-in-with-smart-life)). If the panel shows an error, press **Sign out**, then sign in again with a fresh User Code and QR code.

**Discover Devices returns nothing (developer account).**
If you use the developer-account route, make sure your Smart Life account is linked to your Cloud Project at *iot.tuya.com → your project → Devices → Link Tuya App Account*, and that the **UID** you entered is the one from the developer platform, not your app username. See [Devices → The developer account](09-devices.md#the-developer-account-advanced). With the Smart Life sign-in you don't need any of that: **+ Add Device → Add Tuya** lists the devices of your account.

**A device "connects but doesn't work".**
That is almost always the wrong protocol version. In the device form, press **🔍 Diagnose** under *Advanced*: it tries every version against the device and picks the one that returns the most real data.

**My Tuya devices behave strangely: they go offline, or ignore a command.**
Close the Tuya or Smart Life app on your phone when you aren't using it. Leaving it open while Aquatic Sentinel is running can cause conflicts. Take care with Google Home, too: it may interfere, or turn devices on or off incorrectly.

**A Kasa plug on firmware 1.1.1 won't connect.**
In the Kasa app, turn on **Me → Settings → Third-Party Compatibility**. It doesn't apply instantly — allow a few minutes. TP-Link warns that this setting can reopen older weaknesses, so anything on your home network can then switch the plug.

**I can't find the device on my network.**
Use **📡 Smart Network Scan** (it sweeps your network for Tuya devices; ones you've already added are greyed out) and **🔍 Identify**, which flashes the device so you know which one it is. These work from a browser on the same computer, but are blocked over remote access on purpose.

**A camera's Live view is choppy, slow to start or says it cannot play.**
A sleeping camera takes several seconds to wake, and the first picture after a quiet spell can take longer than the next. For the smooth picture, press **✨ Sign in for smooth video** on the camera's tile and scan one more Smart Life QR code; without it the picture comes through Tuya's cloud, which is less smooth. The **ⓘ** button says which picture you are watching and how it is doing, and **⇄** switches between them. **Playback of a camera's own SD card is not available** yet ([Devices → Tuya cameras](09-devices.md#tuya-cameras)).

**The Bluetooth fallback didn't switch my plug on.**
It is **Windows-only**, covers on/off only, and a plug takes **one Bluetooth link at a time** — so it fails if the phone or tablet running your Tuya / Smart Life app has Bluetooth turned on. Turn Bluetooth off there, keep the computer within range of the plug, and try the panel's **ON** and **OFF** test buttons ([Devices → Bluetooth fallback](09-devices.md#bluetooth-fallback-when-the-router-dies)).

**Hydros.**
CoralVue Hydros support is still a **preview**, validated against a simulator but not yet on real hardware — treat it as experimental and tell us what you see.

---

## Schedules and automations

**A schedule or automation didn't run.**
They run **inside Aquatic Sentinel**, so the app must be running at the time:

- Check **Settings → System → Startup** — *Start with Windows* (or Linux) should be on, so the app is back after a reboot. On a Macintosh the switch is *Open at Login*, and it is off until you turn it on.
- On a **phone**, make sure battery optimisation is off for the app and the phone is plugged in ([chapter 17](17-android.md#setup-tips-keep-it-alive-overnight)).
- Check the **Settings → Automation → Enable Automation Engine** master switch is on.
- Open **Schedules → History** or the automation's own **History** to see whether it fired and what happened.
- A **locked outlet** ignores schedules, scenes and automations alike — see [Locking an outlet](09-devices.md#locking-an-outlet-in-place).
- An automation that depends on a sensor acts **only on fresh readings**. If the sensor went quiet, the rule pauses rather than acting on stale data, and the Dashboard says so.

---

## Readings

**A reading looks impossible.**
Every probe reading passes a check before it is stored. A value or a jump that can't be real — a temperature leaping from 78 to 153 °F — is **held back**: the last good value stays, automations won't act on the bad one, and you're alerted only if the fault lasts. A reading that could be a genuine emergency (a stuck heater, for instance) alerts you immediately and is never hidden.

**The Dashboard shows my manual test as blank.**
It shouldn't: every tile shows the latest value of *its own* parameter, with how long ago it was measured, even if a probe logged something newer. If you see otherwise, please [report it](#reporting-a-bug).

**My nitrate estimate is off.**
It's a rough cross-check from a conductivity ratio, not a measurement — see [Parameters → Nitrate estimate](04-parameters.md#nitrate-estimate). Press **Suggest** once for each tank, and the estimate follows your tests as you log them. Test directly before acting on it.

**The nitrate estimate on the tank page is just a dash.**
The last EC reading is more than two days old, so there is nothing recent to estimate from. The page says how old the reading is. A new EC reading brings the estimate back.

---

## AI

**The assistant says there's no key, or can't connect.**
Open **Settings → AI Assistant** and run the **setup wizard**; it tests the key before saving it. The page also has **Test Connection**.

**"Overloaded" or "model not available".**
A free model is busy or has been retired. The app retries on another model by itself; if it keeps failing, pick a different model in Settings → AI Assistant — switching takes effect immediately.

**"Your balance is empty".**
That's your provider's account, not Aquatic Sentinel. Top up, or switch to a free provider such as Google Gemini.

**Price Scout finds nothing.**
Searching the web is only free with Gemini on an older Google account; see the note in [AI features](13-ai.md#providers).

---

## Phone and remote access

**My phone can't open the app by its address on my home Wi-Fi.**
That is expected: the built-in web server answers **only on the computer that runs it** (`http://localhost:3480`), so another device on your Wi-Fi can't open `http://<address>:3480`, and no firewall setting changes that. Use [remote access](16-remote-access.md) to reach it from your phone, at home or away. The one exception is the Linux server with LAN access turned on ([chapter 23](23-linux-server.md)).

**Remote Access says cloudflared is not on this computer.**
Press **Download it for me**, then start remote access again ([chapter 16](16-remote-access.md#turning-it-on)).

**Watching a Tuya camera from my phone doesn't work.**
It is off until you turn on **Settings → System → Camera → Let remote viewers watch Tuya cameras (Live view)**, and it needs the Smart Life sign-in on the computer ([chapter 16](16-remote-access.md#tuya-cameras-over-remote-access)).

**The remote link shows an Aquatic Sentinel page instead of the app.**
That's the "your computer is off" page — your computer is asleep, off, or the app is closed. Wake it, and the phone loads the app by itself.

**A paired phone stopped working.**
It may have been removed from **Settings → System → Who Can Connect**, or *Reset all remote access* was used. Pair it again with a new QR code.

**The camera won't start on my phone.**
Browsers only allow the camera on a secure connection: use `http://localhost:3480` on the phone itself, or the `https://` remote link — not `http://` with an IP number.

---

## Home Assistant

**It says "Cannot connect".**
Read the reason next to it. Check the broker's address, user name and password, and that the broker is running. **Save and test connection** tries again.

**It says "Connected", but my tanks aren't in Home Assistant.**
Aquatic Sentinel has reached the broker, but Home Assistant isn't using it yet. In Home Assistant, open **Settings → Devices & services** and check that **MQTT** is in the list and shows no error. If you run your own broker, both must use the same one.

**Everything shows as "unavailable" in Home Assistant.**
Aquatic Sentinel is closed or restarting, or the connection is turned off. It comes back by itself. A single reading that shows as unavailable is old, or comes from a probe that looks faulty.

**A plug or light has no switch in Home Assistant.**
Nothing can be controlled until you tick it under **What to let Home Assistant control**. If it is ticked but isn't on your page, press **Update my page**. Only Tuya / Smart Life plugs, strips and lights can be controlled.

**A plug I switched by hand still shows the old state.**
It usually catches up in less than a minute. If the plug works only through Tuya's cloud and you haven't signed in with Smart Life, it can take up to 15 minutes.

**I want to begin again.**
Press **Start over** at the bottom of the section. Your tanks and devices in Aquatic Sentinel are not touched ([chapter 24](24-home-assistant.md#turning-it-off-or-starting-over)).

---

## The Aquatic Sentinel Controller

**The screen is blank or scrambled after I installed the firmware.**
Install the other firmware file. There are two versions of the board, and each one needs its own ([chapter 25](25-controller.md#setting-it-up)).

**The app can't reach the controller.**
Check that it is switched on and connected to your Wi-Fi, and that the address on its card is the one its screen shows. Press **Edit** on the card to change it.

**Feed mode and Maintenance are grayed out.**
The controller is set to monitor only. Those two pause equipment, and there is no equipment to pause.

**A reading shows `--`, or something else isn't right.**
The last section of the [parts and wiring guide](https://github.com/Aquaman-TSH/aquasentinel-releases/blob/main/controller.md) goes through it, symptom by symptom.

---

## Your data

**Where is my data?** On your computer — see [Backup and your data](19-backup-and-data.md).

**I lost something.** The app keeps seven daily backups. Open **Settings → System → Database and Backup → Restore…** and pick one.

**I changed computers.** Copy a backup across, or on the new computer use **Upload a backup** through your remote address, then **Restore**.

---

## Known issues in this version

Things we know about and are working on, so you don't have to wonder whether it is you:

- **Close the Tuya or Smart Life app on your phone when you aren't using it.** Leaving it open while Aquatic Sentinel is running can cause conflicts and strange behavior. Take care with Google Home at the same time, too: it may interfere, or turn devices on or off incorrectly.
- **Home Assistant: start with a lamp.** Sprinkler valves and a garage door relay have been tested on real devices. Plugs, lights, light colors, sprinkler controllers with more than one zone, a sprinkler left running while the app is closed, and long-term use of a shared thermometer have not been tested on real devices yet. Try a lamp first, not a pump or a heater.
- **ESPHome sensors don't appear in Home Assistant yet.** They work as usual in Aquatic Sentinel. Zigbee, Bluetooth and the Tuya devices you choose do appear.
- **Aquatic Sentinel Controller:** use it for monitoring for now. Equipment control has not been tested with a real relay board yet.
- **Macintosh:** the Apple Silicon version, Bluetooth devices, the microphone and camera, and finding Tuya devices on your network have not been tested yet.
- **Linux desktop app: quit Aquatic Sentinel before you sign out or shut down.** If the computer closes it during the first five minutes after you open it, anything you entered in that time may not be saved. The Linux server is not affected.
- **Bluetooth LED lights and Zigbee devices** have not been retested since version 3.83. If yours stops working, please tell us.
- **New and still being proven on real devices:** the [Home page](22-home.md#what-is-still-being-proven) with a real garage relay, door sensor and sprinkler, the Rows layout, the Weather tile with a real key and the Family Health reminders; and the **lock** and **Thermostat** cards, which have never been tried on a real lock or radiator valve.
- **Weather** needs your own OpenWeatherMap key, and its alerts cover **US places only**.
- **Stock prices** on the Financial tile come from an unofficial public source and can be delayed or stop working; **coupon codes** are never checked.
- **Smart Life sign-in:** one account at a time; how long a sign-in lasts before it asks again is still being measured. On an Android phone it is saved **without encryption**, and has been tried on one phone.
- **Camera Live view:** the cloud picture is less smooth than the Smart Life app's; the smooth picture on a phone has been tried on few cameras; Playback of a camera's SD card is not available.
- **Bluetooth fallback:** Windows only, on/off only, and it fails while another device's Bluetooth is linked to the plug.
- **Linux server preview:** the Raspberry Pi packages have never run on a real Raspberry Pi, SD-card wear is not measured, LAN sign-in has not been tried from a second real device, and the server's own Remote Access link has not been seen working end to end ([chapter 23](23-linux-server.md)).
- **Sentia doser:** the weekday schedule may land a day off. **Hydros** support is still a preview.
- **The Windows, Macintosh and Linux downloads aren't code-signed yet**, so your computer may warn you the first time you open one.

The in-app **Help & About** page keeps the current list.

---

## Reporting a bug

This is a beta, and your reports are how it gets better. Reporting one takes a minute and **sends nothing by itself**.

1. In the left menu, under **Join Beta Discord**, click **File a Bug**. (On a phone, open the ☰ menu first.)
2. The page you were on is already chosen. **Say what went wrong** in your own words.
3. Press **Submit bug report**. You can read the whole report on screen before anything leaves your computer.
4. Your **email app opens** with the report written and addressed to us — press **Send**. No email app? Press **Copy report** and paste it into a message.

![File a Bug](images/file-a-bug.png)

**What's in it:** your words, plus the basics that help us repeat the problem — the app version, your platform, the page you were on, your layout, language, and how many tanks and devices you have. **What's never in it:** your name, addresses, device IDs, API keys or log text.

More ways to get help:

- **The Beta Discord** — [discord.gg/AhDD86t4m2](https://discord.gg/AhDD86t4m2), also linked in the left menu. It's the place for questions, feature requests and showing off your tank.
- **Debug logging** — **Settings → System → Debug Logging → Write debug log to file** saves diagnostic output (with secrets masked) that you can send us. On the [Linux server](23-linux-server.md#if-something-is-wrong) open it from the server's own browser tab and use **Download Log**.
- **Remote support (Windows)** — **Settings → System → Remote Support → Launch Quick Assist** lets someone from support see your screen; a code appears for you to share.

---

## Questions people ask

**Do I have to pay for the AI?** No. Aquatic Sentinel is free, the AI features are free on every plan, and Google Gemini gives you a free key. You can use a paid key if you prefer.

**Does it need to stay running?** Yes — schedules, automations, alarms and sensor polling all run inside the app, which is why it starts with your computer by default on Windows and Linux (on a Macintosh, turn on **Open at Login**). An old phone left plugged in is an ideal always-on host.

**Can I use it on a Macintosh?** Yes, there is a Macintosh version now. See [chapter 1](01-getting-started.md#macintosh).

**Can I use it on an iPhone or iPad?** Yes, in its web browser, while another computer or phone runs Aquatic Sentinel. See [chapter 16](16-remote-access.md).

**Do I need Home Assistant?** No. Aquatic Sentinel does everything in this manual without it. If you already use it, [chapter 24](24-home-assistant.md) shows how to see your tanks there.

**Does it work without the internet?** Yes for logging, charts, schedules, automations, scenes, timers and devices in local mode. You need the internet for the AI, weather, Tuya cloud devices and remote access.

**Where do I find the version number?** At the bottom of the left menu and on the Help & About page.

**How do I add an amphibian?** Choose the **Amphibians** filter on the Encyclopedia, then **+ Add Species**.

**How do I add a BLE device like the C600?** **Devices → + Add Device**, pick the BLE type, press **👁 Find Device** and choose yours from the list.

---

← [19. Backup and your data](19-backup-and-data.md) · [Manual home](README.md) · **Next:** [21. Reference](21-reference.md) →
