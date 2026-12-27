# 9. Devices

Aquatic Sentinel is **hardware-agnostic**: it works with smart plugs, lights, sensors and doser pumps you can buy off the shelf, from many different makers, all on one page. Plug in a heater with a $12 smart plug and it becomes something you can schedule, automate, lock, and watch for failures.

![The Devices page](images/devices.png)

**In this chapter:** [The Devices page](#the-devices-page) · [Adding a device](#adding-a-device) · [Connecting Tuya](#connecting-tuya) · [Local or cloud?](#local-or-cloud) · [Plugs and power strips](#plugs-and-power-strips) · [Lights](#lights) · [Sensors and probes](#sensors-and-probes) · [Leak sensors](#leak-sensors) · [Door and window sensors](#door-and-window-sensors) · [Tuya cameras](#tuya-cameras) · [Other device families](#other-device-families) · [Dosers, valves and controllers](#dosers-valves-and-controllers)

> [!NOTE]
> **Devices that are not for a tank live on the Home page.** A garage door relay, door and window sensors, sprinkler timers and radiator valves move to [Home](22-home.md) while Home is showing, so this page stays about your aquariums. A note under the title says how many have moved, and **Settings → Appearance → Home Page → Hide it** puts them all back.

---

## The Devices page

Every device is a **card**: a name, its tank, whether it is online, and the controls that make sense for it — an on/off button for a plug, a brightness slider for a light, readings for a sensor.

Along the top:

| Control | What it does |
|---|---|
| **Sort** and **filter** menus | Order cards (by tank, for example) or show only one kind of device. |
| **Cards / Rows / Compact** | One button that steps through three layouts: full **Cards**, one-line **Rows** (a picture, the name, live readings and a status dot — click a row to open the full card) and **Compact** tiles. Your choice is remembered. |
| **⚡ Modular Render** | Switches between the current card design (*Modular*) and the older one (*Legacy*). Leave it on Modular; the older layout is kept only for comparison. |
| **🔔 Alerts Monitored** | Shows that device alarms are active, and lets you snooze them for a while. |
| **+ Add Device** | The menu of device types (next section). |
| **⋯ More** | **Export all devices** to a JSON file, or **Import devices** from one — a quick way to move to a new computer. |

A banner under the title says how devices are being controlled — for example **Local LAN Control (recommended)** — with a button to switch to cloud control ([see below](#local-or-cloud)). If several devices drop off at once, a red **Network issue detected** banner points you at your router, since that is far more likely than every device failing together.

Each card carries:

- a **status pill** — *Currently ON*, *OFF*, *OFFLINE* — and a button to flip it,
- for plugs that measure power, **watts, amps and volts**,
- a **LOCAL** or **CLOUD** badge, and the device's address,
- **⚡** (or **⚙**, or **🚨** for leak sensors) to open its **detail panel**, **Edit**, a **photo** button, and **✕** to delete,
- an **Alerts On** tick box: when ticked, you're warned if the device goes offline.

> [!IMPORTANT]
> **Close the Tuya or Smart Life app on your phone when you aren't using it.** Leaving it open while Aquatic Sentinel is running can cause conflicts and strange behavior. Take care with Google Home, too: it may interfere, or turn devices on or off incorrectly.

> [!TIP]
> Put a photo on a card — the manufacturer's picture, or one you take — so the card looks like the thing it controls. Give each device a clear name like *Sump Return Pump*; the same name is what voice commands and automations use.

---

## Adding a device

Press **+ Add Device** and choose the family:

![The Add Device menu](images/devices-add-menu.png)

| Menu entry | For |
|---|---|
| **Add Tuya** | Smart Life / Tuya plugs, strips, lights, thermostats, sensors, valves and more. |
| **Add Magic Home** | Magic Home / Zengge LED controllers. |
| **Add Kasa / TP-Link** | Kasa smart plugs and strips. |
| **Add Bluetooth** | The BLE-C600 meter and single-colour BLE lights (desktop only). |
| **Add ESPHome** | DIY ESP32 / ESP8266 sensors, and the [Aquatic Sentinel Controller](25-controller.md). |
| **Add HYDROS** | CoralVue Hydros controllers (preview). |
| **Add Govee** | Govee WiFi leak sensors. |
| **Dosing Pump ▸** | Opens a short list in place; today it holds **Sentia (AquaVitro / Seachem)**. |
| **Automatic Top Off** | Greyed out — *coming soon*. |
| **Add Zigbee ▸** | Hands you over to the Zigbee setup in Settings. |
| **Add Simulated** | A pretend device for trying things out safely. |

If you leave out something the form needs, such as the IP address of a Kasa or ESPHome device, it takes you to the empty box and says what to enter.

**Simulated devices** behave like real ones for schedules and automations but talk to no hardware — a safe way to build and test a rule before pointing it at your heater.

---

## Connecting Tuya

Most smart plugs and lights are Tuya-based (sold under the Smart Life and many other brand names). You connect them by **signing in with the same Smart Life (or Tuya Smart) account you already use on your phone** — no developer account, no keys to copy, and nothing that quietly expires.

### Sign in with Smart Life

1. In the Smart Life app on your phone, open **Me → ⚙ → Account and Security → User Code** and note the code.
2. In Aquatic Sentinel, open **Settings → Devices → Tuya / Smart Life Device Control**. Under **Tuya Sign in with Smart Life App (Recommended)**, type the **User Code** and press **Show QR code** (the button works once you have typed the code).
3. In the Smart Life app, tap the scan icon, scan the code on your screen and confirm on the phone.
4. The panel turns green and says **Signed in**.

![Settings → Devices → Tuya / Smart Life Device Control](images/settings-tuya-smart-life-signin.png)

What signing in gives you:

- **Cloud-only devices work.** Leak sensors, door sensors, sprinkler timers and relays that only talk to Tuya's cloud come back with live state.
- **Instant alerts.** Updates arrive by push, so a leak sensor getting wet raises the alarm within seconds instead of waiting for the next check.
- **Adding devices and their Local Keys is easy.** On the Devices page choose **+ Add Device → Add Tuya**, pick a device from your account and press **Fetch Details**: the form fills in its name, type, Local Key and datapoints, and in local mode the app **searches your network** for its address. Press **✕** on the purple banner if the search takes long and enter the address yourself.
- **It is stored encrypted** on a computer that has a secure store (Windows does). Where there is none, the panel says so plainly.

> [!NOTE]
> **"Home Assistant" in the Tuya app.** The Tuya app may ask you to confirm a sign-in for *"Home Assistant"*. That is simply the name Tuya's app shows for the device-sharing sign-in Aquatic Sentinel connects through. It is this app signing in, so go ahead and confirm.

> [!NOTE]
> **Only one Smart Life account at a time** is supported. If Aquatic Sentinel ever asks you to sign in again, repeat the steps above. How long a sign-in lasts before it asks again is still being measured.

**On an Android phone that is the server,** sign in from the phone's own Aquatic Sentinel page (the same Settings section). A phone can't scan its own screen, so press **Save QR picture**, then in the Smart Life app tap the scan icon, choose the photo/gallery button and pick the saved picture. Signing in works only on the computer or phone that runs Aquatic Sentinel, not over remote access. See [Android](17-android.md#whats-different-on-android).

### The developer account (advanced)

You can still use your own Tuya developer project instead — **Tuya Developer Account (Advanced)**, in the same Settings section. It needs a free account at **iot.tuya.com**, a Cloud Project, its **Access ID** and **Access Key**, and your Smart Life account linked to it (its **UID** is *not* your Smart Life username). Press **Launch Setup Wizard** to be walked through it, then **Test Connection**. It is only worth it if you prefer to run your own project; it can also supply a device's MAC address when you add one. When both are set up, the Smart Life sign-in is tried first. A developer project's free trial can expire, and when it does the cloud-only devices stop updating — which is the main reason the Smart Life sign-in is the recommended route.

Then choose a **Control mode** ([below](#local-or-cloud)). If nothing turns up, the [troubleshooting chapter](20-troubleshooting.md#devices) lists the fixes.

**Three buttons in the device form save a lot of time:**

- **🔍 Diagnose** (under *Advanced*) tries every protocol version (3.1, 3.3, 3.4, 3.5) against the device and shows what each returned; the version that returns the most real data is selected. If a device "connects but doesn't work", this is the button to press. (Many devices are version 3.3 even though the form defaults to 3.4.)
- **📡 Smart Network Scan** sweeps your network for Tuya devices. Ones you've already added are greyed out with an *Already in use* badge so you can't add them twice.
- **🔍 Identify** makes the physical device flash — a plug clicks its relay, a water-quality monitor flashes its backlight — until you press Stop, so you know which one is which.

---

## Local or cloud?

Aquatic Sentinel can talk to a device two ways:

| | **Local LAN** *(recommended)* | **Cloud** |
|---|---|---|
| How | Directly to the device on your network | Through the manufacturer's service |
| Speed | Fast | Slower |
| Internet down? | Keeps working | Stops |
| Setup | Each device needs its **IP address** and **Local Key** (the Smart Life sign-in fetches the key for you, and the app searches your network for the address) | Simplest — just sign in |
| Counts against a Tuya developer account's allowance? | No | Only if you use the developer-account route |

A fresh install starts on **Local LAN (recommended)**; an upgrade keeps whatever you had. Switch with the button on the Devices page banner or in **Settings → Devices**.

Good to know:

- **Local control is really local** — on/off in local mode is sent over your network, not the cloud.
- **A device that stops answering locally falls back to the cloud automatically** instead of showing offline. (This fixed lights that went "offline" while still powered.)
- **If your router gives a device a new IP address, the card finds it again** by itself, and a device's protocol version repairs itself from its own broadcast.
- **Some devices can never do local control.** Battery sensors that sleep — most leak sensors and water-quality testers — only wake now and then and report through the cloud, so a few minutes' delay is normal and local mode doesn't apply to them. They are checked about every five minutes, to stay within Tuya's request limits.
- Device state is kept fresh in the background from a moment after launch, even if you never open the Devices page.

---

## Plugs and power strips

A plug card has the on/off button, live power readings if the plug measures them, and **⚡** for the detail panel. A power strip shows a row for **each outlet**; give each a name (*Heater*, *Skimmer*, *Return pump*) and switch them independently.

### Locking an outlet in place

The most useful safety feature for a tank. A **🔒 lock button** sits beside each outlet's on/off button. A **locked outlet cannot be switched by accident** — by a stray tap, a voice command, a scene gone wrong, a schedule or an automation. Everything simply skips it. Lock the return pump and the heater; unlock them when you really want to switch them.

### The detail panel

Open **⚡** for more:

- **Power monitoring** — live watts, volts and amps with a rolling graph and average and peak.
- **Overcurrent protection** — a watt limit; if the device goes over it you get an alert, and optionally it is switched off automatically. Good for catching a failing pump or heater.
- **Power-on behaviour** — what the relay does when power returns: *Always off*, *Always on* or *Last state*.
- **Master power** on a strip — *Turn on all* and a deliberately slow *Turn off all* that needs three clicks.

> [!NOTE]
> A few extras in the panel — **Daily Schedule, Random Mode, Inching** — are timers that run **inside the open panel**, so they stop when you close it, and each is marked with an amber note saying so. For anything that must keep running, use the [Schedules](11-scenes-schedules-timers.md#schedules) page: schedules are saved and keep firing in the background with the window closed.

### A plug's countdown timer

A plug's **Countdown Timer** (set in its detail panel) shows on the card as a live **"Turns OFF in"** (or **"Turns ON in"**) pill, so you can see it counting down without opening anything.

### Bluetooth fallback: when the router dies

When your router or the internet goes down, a Tuya plug that is "cut off" can still be reached over **Bluetooth**. That matters most for a plug that powers the router itself.

- Open the plug's **detail panel** and tick **📶 Bluetooth Fallback**.
- If neither your network nor the cloud can reach the plug for about **two minutes**, Aquatic Sentinel switches it **ON** over Bluetooth. An **ON or OFF** you press — or a schedule, automation or scene sends — while the plug is cut off is retried over Bluetooth too.
- A **Bluetooth badge** appears on the card for a few minutes after a command went that way, and the [Journal](06-journal.md) records each fallback and each failure.
- Use the **Test Bluetooth: turn ON** and **turn OFF** buttons in the panel to check that your plug accepts it.

> [!IMPORTANT]
> **Tips and limits.** It is **Windows only** for now, and covers **on and off** (not brightness or colour). Keep the computer within about a room of the plug. A smart plug takes **one Bluetooth link at a time**, so the fallback fails if the phone or tablet running your Tuya / Smart Life app has Bluetooth turned on — turn it off there (the panel says so too). It has been proven on a plug in testing, not yet on every make.

### Power use

Many plugs report power. Those readings feed the [Power](10-power.md) page automatically.

---

## Lights

A light card has on/off and a brightness slider. Open the detail panel for the full set:

![A light's detail panel](images/devices-light-detail.png)

- **Quick adjust** — brightness, colour temperature (warm to cool), and **White** or **Colour** mode with a colour picker.
- **Photoperiod schedule** — a lights-on and lights-off time, which creates matching schedules for you (shown as *Auto* rows on the Schedules page).
- **Sunrise / sunset** — a gradual ramp up and down rather than a hard switch.
- **Cloud mode** — randomly dims the light the way passing clouds would (*Subtle*, *Moderate* or *Dramatic*).
- **Slow fade** — a gentle slow-wave dimming cycle.
- **24/7 natural cycle** — a whole day: gradual brightening, full daylight, a slow dusk and a moonlight phase, so fish wake up and go to sleep gently.

These effects are produced by Aquatic Sentinel itself ("software" modes), so the app needs to be running for them to play. You can dim a light by voice too — *"slowly dim the reef light to 20% over 30 minutes"* — see [Voice](14-voice.md).

---

## Sensors and probes

Water-quality monitors, pens and probes give you readings you never have to type. Aquatic Sentinel supports Tuya water-quality monitors (including the **PH-W218** 8-in-1 meter), the **BLE-C600** (a 7-in-1 pen: pH, TDS, EC, ORP, temperature, salinity and specific gravity), the **ZG-109TDS** Zigbee probe and Hydros probes. A reading logs to a tank of your choosing — pick it on the card — in the background, even when the Devices page is closed, and appears in [Parameters](04-parameters.md).

ESPHome sensors and the [Aquatic Sentinel Controller](25-controller.md) show their readings on their own cards. A thermometer that already reports to your MQTT broker can log to a tank through [Home Assistant (MQTT)](24-home-assistant.md#thermometers-already-on-your-broker).

- **Calibrate first.** The first time a probe logs, you're prompted to calibrate so your history doesn't begin with uncalibrated readings. Each sensor can carry a **calibration reminder** (every 14 days by default), a **Mark calibrated today** button, and **Calibrating now**, which pauses fault alerts for 15 minutes while the probe sits in its buffer solution. The BLE-C600 also has per-parameter offsets you can enter.
- **Impossible readings are held back.** Every reading passes a quality check. A value or a jump that can't be real — a temperature leaping from 78 to 153 °F — is quarantined: the last good value stays, **automations never act on the bad one**, and you're alerted only if the fault persists (about ten minutes). A reading that *could* be a real emergency alerts you immediately.
- **A ⚖ Drift? badge** appears when your manual test-kit results keep disagreeing with the probe in the same direction (a pH probe reading 0.3 high across several checks), suggesting a clean and recalibration.
- **°F or °C** — temperature devices have a toggle in their panel.

> [!NOTE]
> The **ZG-109TDS** is a freshwater instrument: it saturates around 20,000 µS/cm and cannot read full saltwater. Reef tanks should keep a dedicated salinity probe.

---

## Leak sensors

Leak sensors watch for water. When a **Tuya** leak sensor detects a leak, Aquatic Sentinel does everything at once:

- the **Dashboard** shows a red banner naming the sensor, and the tank card flashes,
- the **alarm** sounds and a **spoken "RED ALERT"** repeats until you deal with it (alarms duck, never mute, under speech),
- a **push notification** goes to your phone ([chapter 16](16-remote-access.md#using-it-on-a-phone)), and
- the Journal records the leak, and again when it clears.

The sensor card has **Test Leak Alert** and **Cancel Alarm** buttons, always visible — cancel silences the alarm at once rather than waiting for the next poll. Battery warnings and offline alerts are recorded too.

Battery leak sensors sleep, so they report through the cloud; the app also listens for them on your network, so a leak is heard as soon as the sensor wakes.

**Govee** WiFi leak sensors can be added too. They need a Govee API key — in the Govee Home app choose *Profile → Settings → Apply for API Key*, then paste it in **Settings → Devices → Govee WiFi Leak Sensors**. Some Govee models send their leak events only to the Govee app, which Aquatic Sentinel can't read, so **test yours with a few drops of water before relying on it**; a Tuya leak sensor is the dependable choice for protection.

---

## Door and window sensors

![A door sensor card](images/door-sensor-card.png)

A Tuya **Door / Window Sensor** is its own device type: a big **🚪 OPEN** or **✓ CLOSED** card with its battery level.

- **It is watched in the background**, even with no window open. The [Journal](06-journal.md) records each open and each close (the close entry says how long it was open).
- **Open too long alert.** In the sensor's detail panel, tick **Alert me when this is open too long**, choose after how many minutes, how often to repeat (0 means once only), and optionally **Only alert during certain hours** (for example, overnight). The alert speaks aloud and sends a phone notification, and it keeps working with the window closed.
- **Reverse open / closed** swaps the meaning if your sensor reads the other way round.

A door sensor reports through the cloud, so a change can take a few minutes to show unless you are signed in with Smart Life, which delivers it by push. Door sensors are one of the devices that move to the [Home page](22-home.md).

---

## Tuya cameras

![A Tuya camera card](images/camera-card.png)

A Tuya camera now looks like a camera. Its card carries **Motion**, **Floodlight**, **Recording**, **Live view**, **Playback** and every other setting the camera lets you change. The siren takes **two taps**, so it can't sound by accident, and if a camera doesn't confirm a setting you tapped, the app says so.

- **Live view** plays the camera's picture in the card, the detail panel and the Dashboard ([My Cameras](02-dashboard.md#my-cameras)), with full screen and zoom. **Record** saves a clip of what you are watching, and **Playback** lists the clips you recorded, by day, to play, save or delete. (Playback of a camera's own SD card is not available.)
- **Smooth video.** Press **✨ Sign in for smooth video** on a camera tile (or use **Sign in for camera live video** in Settings → Devices) and scan one more Smart Life QR code, and Live view plays as WebRTC video, the kind of picture the Smart Life app shows. Without that sign-in, or on a camera that can't do it, the picture comes through Tuya's cloud and is less smooth; the **⇄** switch lets you choose, and the **ⓘ** readout says which one you are watching and how it is doing.
- **You choose how long it plays.** In a camera's advanced properties, **Stop Live view after** is 5, 15 or 30 minutes, 1 or 2 hours, or Unlimited, saved for each camera.
- **Picture-in-Picture keeps playing** when you leave the page.
- **Watch from your phone** over remote access: turn on **Settings → System → Camera → Let remote viewers watch Tuya cameras** ([chapter 16](16-remote-access.md#tuya-cameras-over-remote-access)).

> [!NOTE]
> A camera that is asleep takes a few seconds to wake, and the first picture after a quiet spell can take longer. The smooth picture needs a camera that supports it, and on a phone it has been tried on few cameras. Tell us how it behaves on yours.

---

## Other device families

### Kasa / TP-Link
Older plugs answer again, newer ones can use your Kasa account, and plugs on firmware 1.1.1 need **Me → Settings → Third-Party Compatibility** switched on in the Kasa app (it takes a few minutes to apply). TP-Link warns this reopens older weaknesses, so anything on your home network can then switch that plug.

### Magic Home / Zengge
LED controllers over Wi-Fi. Add one with its IP address; the card gives you on/off, colour and brightness.

### Bluetooth
Bluetooth devices — the BLE-C600 and single-colour LED controllers — are reached by the computer that runs Aquatic Sentinel, so **it needs a Bluetooth radio** (and the desktop app); from a phone over remote access you can still take a reading. **Add Bluetooth → 👁 Find Device** scans, and you pick yours from the list; the app recognises the device type from its Bluetooth fingerprint. An unknown Bluetooth device can be configured by hand. Bluetooth is also the basis of the plug [fallback](#bluetooth-fallback-when-the-router-dies) above, which is Windows only.

### ESPHome
DIY sensors on ESP32 or ESP8266 boards running ESPHome with the `web_server` component. Enter its address and press **🔌 Test** to check the connection, then **📡 Discover** to find its sensors and switches. Temperatures appear in the unit you chose in Aquatic Sentinel, °F or °C.

**Have our own controller?** The [Aquatic Sentinel Controller](25-controller.md) is added from this form too. Press **Use Aquatic Sentinel Controller preset**, and the form fills itself in.

### Zigbee
Plug a supported **USB Zigbee coordinator** into the computer and pair devices from **Settings → Devices → Zigbee Devices**. The coordinator is the radio; Aquatic Sentinel drives it itself, so there is **no vendor hub and no extra program to keep running**. You get a setup panel, a pairing wizard and per-device diagnostics. If the coordinator is unplugged or stops answering you're told, and the app recovers by itself when it returns. Settings such as the reporting interval and the probe's freshwater/seawater mode are written back over the radio and applied the next time the sleeping device wakes. Zigbee is a desktop feature, not available on Android.

---

## Dosers, valves and controllers

### Seachem / AquaVitro Sentia doser

![The Sentia doser card](images/sentia-doser-card.png)

See the **reservoir level**, the **next dose** and a **14-day dose history**. In **Configure** you can set the schedule, change the ring-light colour with Seachem's presets, or **dose now**.

![Configuring the Sentia](images/sentia-doser-configure.png)

*Dose now* stays off until the doser is calibrated, and you're warned before dosing from an empty bottle. Reservoir alerts and every dose, change and alert go to the tank Journal. Set it up and configure it on the computer, or on the phone that hosts the app; over remote access you get the read-only card and the dose history. It talks to the Sentia through Seachem's cloud — there is no local connection.

> [!NOTE]
> **Known issue:** the doser's weekday schedule may land a day off. If a dose doesn't run on the day you picked, check which day it actually ran and tell us.

### Sprinkler timers and water valves
Run a Tuya valve for a set time and watch it count down; a manual *off* always wins over a running timer. A metering valve records how much water went through, keeps a history, and writes it to the Journal — in litres, as the valve reports them.

### "Other" Tuya devices
A Tuya device Aquatic Sentinel doesn't recognise can still be added, controlled and scheduled — it is added as **Other** rather than being a dead end.

### CoralVue Hydros (preview)
Sign in with your Hydros cloud account, choose your controller, and its probes and outlets appear as devices, with power monitoring, calibration, auto-logging and offline alerts. Support is a **preview**: built and checked against a simulator, not yet on real Hydros hardware — treat it as experimental and tell us what you find.

---

← [8. PAR mapping](08-par-mapping.md) · [Manual home](README.md) · **Next:** [10. Power](10-power.md) →
