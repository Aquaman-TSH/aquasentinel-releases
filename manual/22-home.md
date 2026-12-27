# 22. Home

Aquatic Sentinel started as an aquarium app, but the same engine can look after the rest of the house. **Home** is a page of tiles for the things that are not a tank: the garage door, door sensors, sprinklers, the weather outside, your cameras and locks, and a few household helpers.

![The Home page: six tiles](images/home-hub.png)

**In this chapter:** [Where Home is](#where-home-is) · [The six tiles](#the-six-tiles) · [Device control](#device-control) · [Weather](#weather) · [Security](#security) · [Shopping, Financial and Family Health](#shopping-financial-and-family-health) · [Pictures for the tiles](#pictures-for-the-tiles) · [What is still being proven](#what-is-still-being-proven)

> [!NOTE]
> **Home is new in 3.84.** It has been tried with demonstration data and in automated tests, but not yet with every kind of real device. [What is still being proven](#what-is-still-being-proven) lists exactly what, so you know what to double-check.

---

## Where Home is

**Home** sits in the left menu between the Aquariums group and **Control**. You choose when it shows in **Settings → Appearance → Home Page**:

| Choice | What it does |
|---|---|
| **Automatic** *(the default)* | Home appears by itself once you have a device that belongs on it: a garage door relay, a door or window sensor, a sprinkler timer or a radiator valve. |
| **Always show** | Home is in the menu even with no such device. Pick this to try the weather or the household tiles first. |
| **Hide it** | No Home page. Every device is back on the [Devices](09-devices.md) page at once, so nothing is lost. |

While Home is showing, the devices that live there **move off the Devices page**, so Devices stays about your tanks. Home is not a tank: it never takes a tank slot, and nothing a house device reports is written to a tank's water history.

In [Simple View](01-getting-started.md#simple-view-and-advanced-view) Home is in the short menu too, whenever it applies.

---

## The six tiles

Home opens on a hub of six tiles. Each shows its state at a glance; click one to open its own page, and use **← Back to Home** (or click **Home** in the menu again) to return.

| Tile | At a glance | Opens |
|---|---|---|
| **Device control** | Doors open or closed, how many devices are online, room temperatures, whether sprinklers are running. | All your house devices, in sections, with full control. |
| **Weather** | Now, today's high and low, the next few days, any alert, and your other places. | The full Weather view. |
| **Security** | **All secure**, or what needs your attention. | The devices you placed in Security. |
| **Financial** | How many links are on your board, and the first few names. | A board of links and a stock watchlist. |
| **Shopping** | How much is left to buy, and your lists. | Shopping lists, price look-ups and coupons. |
| **Family Health** | How many people and reminders you have, and the next few reminders due. | People, reminders, links and an AI helper. |

**Device control, Weather and Security are free. Shopping, Financial and Family Health are Pro features** — and during the beta everyone has Pro, so you can try all six.

To hide a tile you never use, untick it under **Settings → Appearance → Home Page → Tiles on the Home page**. **Device control always shows**, because it is the way into your devices.

---

## Device control

![Device control: charts, filter chips and sections](images/home-device-control.png)

Your house devices, grouped into **sections**: **Garage**, **Irrigation**, **Sensors**, **Climate**, **Lights**, **Plugs**, **Cameras**, **Locks** and **Other**. A section appears only if you have a device of that kind. Across the top, filter chips show how many devices each section holds; **Find a device** searches by name, and **Sort** orders by **Name A–Z**, **Name Z–A** or **Kind**. The kind you pick is remembered on this device.

### Which devices live here

These move to Home by themselves, because they do not belong in an aquarium: a **garage door relay**, **door and window sensors**, **sprinkler and water-valve timers**, and **radiator valves** (and anything you set to the new **Thermostat** type). They keep working exactly as they did on the Devices page — see [Devices](09-devices.md) for door sensors, sprinklers and the rest.

Everything else — a camera, a lock, a light, a plug — stays on **Devices** until *you* move it. To move any device, open it, press **Edit**, and use **Where does it belong?**:

- **Automatic** — garage relays, door sensors and sprinklers go to Home; everything else stays on Devices.
- **Aquarium — the Devices page**
- **Home — Device control on the Home page**
- **Security — the Security tile on the Home page**

The **+ Add Device** menu on Home offers only the families that make sense in a house (Tuya, Magic Home, Kasa, Zigbee and Simulated); a device you add from Home starts there.

### Cards, Rows or Compact

The layout button next to **Sort** steps through three looks: **Cards** (the full card), **Rows** and **Compact**. A **row** is one line — a picture, the name, the live readings and a status dot — and several fit across a wide window, so a house full of devices fits on one screen. Click a row to open the full card. The layout button works on the Devices page too.

![Device control in the Rows layout](images/home-rows.png)

> [!TIP]
> **Using Home Assistant?** You can let it run a sprinkler for a set time or press the garage door button. Both are off until you allow them. See [chapter 24](24-home-assistant.md#sprinklers-and-the-garage-door).

> [!NOTE]
> A few devices, such as the garage door relay, appear as a plainer row with only the name: their live state lives in the card itself.

### At a glance: door opens and water used

A collapsible card at the top of Device control draws two small bar charts for the last **7, 14 or 30 days**: **door opens per day** (from your door and window sensors) and **water used per day** (from sprinkler timers that meter water). Each chart appears only if you own a device that feeds it. They are drawn from history the app already keeps, so they add no extra polling. Days are your local days, and a quiet day is a zero bar rather than a gap. **Show the numbers** lists the figures behind the bars.

### Thermostats

A radiator valve, or any device you switch to the **Thermostat** type, gets a room-thermostat card: the current temperature and a **target you can set**, always within the limits the device itself reports. If a device does not report a usable range, the app offers no target control rather than guess one.

A room is never a tank. Nothing a thermostat reports is written to a tank's water history, and tank heater controllers stay on the Devices page unless you move them.

### Locks show status only

A door lock card shows whether the lock is locked or unlocked, and that is all. **Aquatic Sentinel does not lock or unlock doors**: no button, scene, schedule, automation or voice command can do it.

---

## Weather

![The Weather view](images/home-weather.png)

The tile shows now, today's high and low and the next few days. Open it for the **Weather view**: a tab for your home place and for each of up to **five other places** you add (**Add a place**), an alerts card, the **next 24 hours** and **the days ahead**.

> [!IMPORTANT]
> **Weather needs a free OpenWeatherMap key of your own.** Create one at openweathermap.org, then enter it and your home city under **Settings → Devices → Weather**. The tile tells you when a key or city is missing.
>
> **Severe-weather alerts come from the US National Weather Service, so they cover US places only.** For a place elsewhere the view says so. And it says **"could not check"** rather than "no alerts" when the alerts service does not answer: it only says there are no active alerts when it actually asked and heard back.

The spoken *"what's the weather"* command ([Voice](14-voice.md)) uses the same key and home city.

---

## Security

![The Security view](images/home-security.png)

Security is **what you choose to put there**: door sensors, locks, cameras, leak sensors, a garage light — anything you want to see together. Nothing moves into Security by itself.

1. Open the **Security** tile and press **＋ Place devices here**.
2. Tick the devices — the kinds that usually belong (garage, sensors, cameras, locks) are listed first — and place them. They move off Devices and Device control.
3. To move one out again, **Edit** it and change **Where does it belong?**.

The tile says **All secure** only when **every** device you placed has actually answered. An open door, an unlocked lock, a leak, or a device that is offline is called out instead — an offline door sensor counts, because you cannot tell what it would have said — and a **leak is always listed first**. While a device has not answered yet, the tile says it is checking rather than "all secure". As on Device control, a lock shows its state and nothing more, and a camera's siren still takes two taps.

---

## Shopping, Financial and Family Health

These three are household helpers rather than device controllers. They are **Pro** features (unlocked for everyone during the beta).

**Shopping.** Named lists you tick off as you buy. **💲 Price** looks up current prices for an item and **🏷 Coupons** looks for offers; **🔎 Shops** opens a shopping search. Price and coupon look-ups use your own AI key — it must be a provider that can search the web, such as Google Gemini (see [AI features](13-ai.md#set-up-your-ai)). Prices can be out of date, and **coupon codes can't be checked**, so every result says they may be expired: try the code at checkout.

**Financial.** A board of one-click **links** to your bank, brokerage and bills, plus a **watchlist of stock symbols** with their last price from Yahoo Finance's public data. The prices can be delayed or missing, and they are information, not advice. Aquatic Sentinel **never asks for a login, an account number or what you own**, never connects to an account, and refuses a link that has a password in it.

**Family Health.** The people in your family, **reminders** (every day, on certain days, or once — a notification on this computer and a push to phones you subscribed under **Settings → Alerts → Push Notifications**), and links to your doctor and pharmacy, plus an **AI helper** for general questions. Reminders only fire while Aquatic Sentinel is running, and a reminder that was due while the computer was off for more than three hours (a one-off reminder: a day) is skipped rather than delivered late. The helper sends **only the question you type** to your AI provider — never your list of people, notes or reminders — and a question that sounds like an emergency is **not sent at all**: it shows emergency numbers instead. Answers are general information, not medical advice.

### Kept private

**Financial and Family Health, including your saved helper chats, are stored encrypted on this computer** wherever it has a secure store (Windows has one). Where it has none — an Android phone, or Linux without a keyring — they are saved without encryption, and the screen says so. They open **only on the computer or phone that runs Aquatic Sentinel, never through [Remote Access](16-remote-access.md)**: the tile reads **This computer only** to a remote viewer.

---

## Pictures for the tiles

**Settings → Appearance → Home Page → Home Page Theme** works like the Dashboard Theme: **Modern** (pictures that come with the app, used in the screenshots here) or **Custom** (your own).

![Home Page settings](images/home-theme-modern.png)

For a Custom theme, save a picture named **`home-<tile>`** in the same folder the Dashboard's Custom theme uses — the Settings panel shows where it is. The tile names are `home-devices`, `home-weather`, `home-security`, `home-financial`, `home-shopping` and `home-health`, as `.png`, `.jpg`, `.webp` or `.gif`. A tile with no picture of its own keeps the Modern one. A theme changes pictures only, never the colours or the layout, so an offline device always looks offline.

---

## What is still being proven

Home is new, and these are the parts that have **not yet been tried on real devices**. If one behaves oddly, please tell us with **File a Bug** ([chapter 20](20-troubleshooting.md#reporting-a-bug)).

- A real **garage door relay**, **door sensor** and **sprinkler** card on Home, and the **Rows** layout with real devices.
- The **Weather** tile with a real OpenWeatherMap key.
- **Family Health reminders** over a real day.
- The **lock** and **Thermostat** cards, which have never been tried on a real lock or a real radiator valve.
- Stock prices come from an **unofficial public source** and can be delayed or stop working.

---

← [21. Reference](21-reference.md) · [Manual home](README.md) · **Next:** [23. Linux server](23-linux-server.md) →
