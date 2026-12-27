# 21. Reference

Quick lookups: default safe ranges, network ports, supported hardware and a short glossary.

**In this chapter:** [Default safe ranges](#default-safe-ranges) · [Supported hardware](#supported-hardware) · [Network ports](#network-ports) · [Glossary](#glossary)

---

## Default safe ranges

Every tank is judged against the safe range for its **type**. These are the out-of-the-box defaults; you can change any of them for a tank type in [Settings → Water](18-settings.md#water). A range of `0 – 0` means *any* detectable amount is a problem.

| Parameter | Freshwater | Planted | Saltwater (fish) | Reef | Brackish |
|---|---|---|---|---|---|
| **pH** | 6.5 – 7.8 | 6.5 – 7.2 | 8.1 – 8.4 | 8.2 – 8.4 | 7.5 – 8.5 |
| **Temperature (°F)** | 72 – 82 | 72 – 82 | 74 – 80 | 75 – 79 | 72 – 82 |
| **Ammonia (ppm)** | 0 | 0 | 0 | 0 | 0 |
| **Nitrite (ppm)** | 0 | 0 | 0 | 0 | 0 |
| **Nitrate (ppm)** | 0 – 30 | 5 – 30 | 0 – 20 | 0 – 5 | 0 – 20 |
| **GH (dGH)** | 4 – 12 | 3 – 8 | 8 – 12 | 8 – 12 | 6 – 20 |
| **KH (dKH)** | 3 – 8 | 2 – 6 | 8 – 12 | 8 – 11 | 5 – 15 |
| **Phosphate (ppm)** | 0 – 0.5 | 0.1 – 1.0 | 0 – 0.1 | 0 – 0.03 | 0 – 0.5 |
| **ORP (mV)** | 300 – 450 | 200 – 400 | 350 – 450 | 350 – 450 | 300 – 450 |
| **EC (µS/cm)** | 0 – 1,500 | 0 – 1,500 | 40,000 – 60,000 | 40,000 – 60,000 | 1,000 – 20,000 |
| **Salinity (ppt)** | 0 – 1 | 0 – 1 | 30 – 37 | 33 – 36 | 5 – 25 |
| **TDS (ppm)** | 0 – 500 | 0 – 500 | 30,000 – 38,000 | 30,000 – 38,000 | 500 – 12,000 |

How far outside the range a reading is matters too: a little over on nitrate is a water change, while any ammonia is urgent. The tank [health score](03-tanks.md#tank-health-score) takes that into account.

> [!NOTE]
> On saltwater, reef and brackish tanks the EC reading is shown in **mS/cm** (for example 53.00 mS/cm) rather than tens of thousands of µS/cm. This is display only; stored values don't change.

---

## Supported hardware

Aquatic Sentinel is **hardware-agnostic**: it works with equipment you already own or can buy off the shelf. More in [Devices](09-devices.md).

| Family | Examples | Control |
|---|---|---|
| **Tuya / Smart Life** | Plugs, power strips, lights, thermostats and radiator valves, water-quality monitors (including the PH-W218 8-in-1 meter), leak sensors, **door and window sensors**, **cameras**, a **garage door relay**, **door locks (status only)**, sprinkler valves and water timers, and "Other" for devices the app doesn't recognise yet | Cloud and local network; sign in with the Smart Life app or a Tuya developer account |
| **Kasa / TP-Link** | Smart plugs and strips, including the newer firmware | Local network (account optional) |
| **Magic Home / Zengge** | RGB and white LED controllers | Local network |
| **Govee** | WiFi leak sensors (some models only report to the Govee app) | Cloud |
| **ESPHome** | DIY ESP32 / ESP8266 sensors and switches with the web server enabled | Local network |
| **[Aquatic Sentinel Controller](25-controller.md)** | Our own controller on a Cheap Yellow Display (CYD) board, model ESP32-2432S028R; for monitoring for now | Local network |
| **Bluetooth (BLE)** | YINMIK BLE-C600 7-in-1 water-quality meter; single-colour LED controllers; the **Bluetooth fallback** for Tuya plugs | Bluetooth (Windows desktop) |
| **Zigbee** | The ZG-109TDS TDS / EC / temperature probe, via a USB coordinator | Built-in radio (desktop) |
| **Seachem / AquaVitro Sentia** | The Sentia doser | Cloud |
| **CoralVue Hydros** | Hydros controllers (preview) | Cloud |

Using Home Assistant? Aquatic Sentinel can share your tanks and sensors with it over MQTT ([chapter 24](24-home-assistant.md)).

A **door lock** card shows whether the lock is locked or unlocked and nothing more: Aquatic Sentinel does not lock or unlock doors. The lock and thermostat profiles have not yet been tried on real hardware ([chapter 22](22-home.md#what-is-still-being-proven)).

The [Linux server](23-linux-server.md) runs on **64-bit Intel/AMD** machines and on a **Raspberry Pi 4 or 5 running a 64-bit system**; the Pi packages have not yet run on a real Pi.

---

## Network ports

| Port | Used for |
|---|---|
| **3480** (TCP, on the computer running the app) | The built-in web server. It answers **on this computer only** (`http://localhost:3480`); other devices on your network cannot reach it. The one exception is the [Linux server](23-linux-server.md) with LAN access turned on, where every device must sign in. [Remote access](16-remote-access.md) does not open this port to the network. |
| **6668** (TCP, on your local network) | Tuya devices in local mode |
| **6666 / 6667** (UDP, local network) | Tuya devices announcing themselves, so the app can find their address |
| **9999** (TCP/UDP) and **80** (TCP), **20002** (UDP) — local network | Kasa / TP-Link plugs: older firmware answers on 9999; newer firmware (KLAP) on port 80 |
| **5577** (TCP/UDP, local network) | Magic Home / Zengge controllers |
| **1883** or **8883** (TCP, to your MQTT broker) | Home Assistant, if you turn it on: 1883 is the usual port, 8883 the usual one for an encrypted connection |
| **8123** (TCP, to your Home Assistant) | Making and updating your [Home Assistant page](24-home-assistant.md#your-home-assistant-page) |
| **443** (HTTPS, outbound) | The AI provider you chose, the Tuya cloud, weather, Cloudflare Tunnel |

---

## Glossary

| Term | Meaning |
|---|---|
| **Cloud mode / Local mode** | How Aquatic Sentinel talks to a device. *Cloud* goes through the manufacturer's service — works anywhere, needs internet. *Local* talks to the device directly on your network — faster, and works without internet. Devices that stop answering locally fall back to the cloud automatically. |
| **Local key** | A secret code a Tuya device needs for local control. The app can fetch it for you once your Tuya account is connected. |
| **EC** | Electrical conductivity of the water — a quick proxy for how much is dissolved in it. Used to estimate salinity and, with a ratio you set, nitrate. |
| **TDS** | Total dissolved solids, in ppm. |
| **ORP** | Oxidation-reduction potential, in millivolts — a general measure of water "cleanliness". Falling ORP is the signal behind the [ammonia risk](04-parameters.md#ammonia-risk-early-warning) warning. |
| **GH / KH** | General hardness / carbonate hardness (alkalinity). Low KH lets pH swing. |
| **PAR / PPFD** | The light plants and corals can actually use — a measurement of how many photons reach a spot, in µmol/m²/s. |
| **Photoperiod** | The hours of light a tank gets each day. |
| **Inhabitant** | Anything living in a tank: a fish, an invertebrate, a coral, a plant. |
| **Scene** | A named group of device actions that run together ("Feeding Time"). |
| **Recipe** | A ready-made [automation](12-automations.md) you install with one click. |
| **Profile** | The description that tells Aquatic Sentinel what a kind of device can do and how to show it. |
| **Trend Watch** | The early-warning box that flags slow drifts in your readings. |
| **Simple View / Advanced View** | Two sizes of the left menu. Simple View leaves 12 pages out while you get started; Advanced View is the whole menu. It is not a lock — see [chapter 1](01-getting-started.md#simple-view-and-advanced-view). |
| **Home page** | The page of tiles for things that are not a tank: garage door, door sensors, sprinklers, weather, security and some household helpers — [chapter 22](22-home.md). |
| **Smart Life sign-in** | Connecting Tuya by scanning a QR code with the Smart Life app, instead of creating a Tuya developer account — [chapter 9](09-devices.md#sign-in-with-smart-life). |
| **Quick help** | The ✨ Helper's list of everyday fish and water problems. It is written text that needs no AI key — [chapter 13](13-ai.md#the-helper). |
| **Linux server** | The app as a background service on a Linux machine that stays on, used from a web browser — [chapter 23](23-linux-server.md). |
| **Home Assistant** | A separate, free program that runs a smart home. Aquatic Sentinel can connect to it — [chapter 24](24-home-assistant.md). |
| **MQTT / broker** | MQTT is how Aquatic Sentinel and Home Assistant talk. The broker is the small program that passes the messages between them. |
| **CYD** | The Cheap Yellow Display, the inexpensive touchscreen board that the [Aquatic Sentinel Controller](25-controller.md) runs on. |
| **Pairing** | Approving a phone for [remote access](16-remote-access.md) by scanning a QR code. |
| **Prerelease / beta** | Every build so far is a beta: complete enough to use, still changing. All Pro features are unlocked free while it lasts. |

---

← [20. Troubleshooting](20-troubleshooting.md) · [Manual home](README.md) · **Next:** [22. Home](22-home.md) →
