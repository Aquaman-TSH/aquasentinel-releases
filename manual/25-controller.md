# 25. The Aquatic Sentinel Controller

This is our first ever smart aquarium controller, built exclusively to enhance Aquatic Sentinel. It runs on the **Cheap Yellow Display (CYD)**, an ESP32 touchscreen board that usually costs about $15 to $20. Our free firmware gives it its own screen, its own web page and a matching card in the app.

![The controller's Home screen: temperature, pH and TDS in green, with All systems normal below](images/cyd-home.png)

**In this chapter:** [What it does](#what-it-does) · [Setting it up](#setting-it-up) · [Adding it to Aquatic Sentinel](#adding-it-to-aquatic-sentinel) · [Its card](#its-card) · [Graphs](#graphs) · [Automatic and manual outputs](#automatic-and-manual-outputs) · [The Advanced panel](#the-advanced-panel) · [Alarms and the Journal](#alarms-and-the-journal) · [The screen saver](#the-screen-saver) · [Good to know](#good-to-know)

> [!IMPORTANT]
> **Use it for monitoring for now.** The controller can also run equipment through a relay board, but that still needs testing with a real one, so please don't rely on it for a heater or CO₂ yet. Whatever controller you use, always choose a heater with its own thermostat.

---

## What it does

- **Measures** water temperature, pH and TDS, plus air temperature and humidity, using the sensors you add.
- **Charts** the last seven days on its screen, on its web page and in the app.
- **Warns you** with a buzzer, a light and a message on its screen. Its alarms are also recorded in your [Journal](06-journal.md).
- **Runs as a demo** with a simulated tank, so you can try it before you buy any sensors.

You can start with nothing but the board, and add sensors one at a time whenever you are ready.

---

## Setting it up

The **[parts and wiring guide](https://github.com/Aquaman-TSH/aquasentinel-releases/blob/main/controller.md)** has everything: what to buy, how to connect each sensor, calibration, and what to do if something isn't right. Here is the short version.

**First, choose the right file.** The CYD (model ESP32-2432S028R) comes in two versions, and each one needs its own firmware. Count the USB ports on your board:

| Your CYD | Download |
|---|---|
| **One USB port** | [Firmware for one USB port](https://github.com/Aquaman-TSH/aquasentinel-releases/releases/download/v1.6.0-beta.3.85.2/AquaticSentinel-Controller-1.0.46-1usb.bin) |
| **Two USB ports** (USB-C and micro-USB) | [Firmware for two USB ports](https://github.com/Aquaman-TSH/aquasentinel-releases/releases/download/v1.6.0-beta.3.85.2/AquaticSentinel-Controller-1.0.46-2usb.bin) |

Then:

1. Connect the CYD to your computer with a USB cable that carries data.
2. In Chrome or Edge, open Espressif's [ESP Tool](https://espressif.github.io/esptool-js/). Press **Connect** and choose the board.
3. Set the flash address to `0x0`, choose the file you downloaded, and press **Program**.
4. Restart the CYD. If the screen is blank or scrambled, install the other file instead. Otherwise, a setup wizard on its screen helps you calibrate the touchscreen, join your Wi-Fi (2.4 GHz only) and choose what is connected.
5. At the end, the screen shows the controller's **address**. Write it down, because the app needs it.

Open that address in a browser to see the controller's own web page. Sign in as `admin` with the password `sentinel`, then **change the password** in its settings.

---

## Adding it to Aquatic Sentinel

1. Go to **Devices → + Add Device → Add ESPHome**.
2. Press **Use Aquatic Sentinel Controller preset**. It fills in the name and all the readings for you.
3. Type the controller's address in **IP Address**. If you forget, the form takes you back to the box and says so.
4. Press **🔌 Test** if you want to check the connection first.
5. Choose the **tank** it watches, if you like, then press **Add Device**.

Already added it as an ordinary ESPHome device? The app recognizes it and gives it the full card anyway.

> [!NOTE]
> In [Simple View](01-getting-started.md#simple-view-and-advanced-view) the Devices page isn't in the menu. Choose **Show Advanced View** first.

---

## Its card

The controller has its own card on the [Devices](09-devices.md) page. A small label under its name says how it is running:

| Label | Meaning |
|---|---|
| **Monitor** | It measures and raises alarms. It never switches equipment. |
| **Relay** | It has a relay board and switches equipment. |
| **Sim** | It is in demo mode, so the readings are made up. |

On the card you will find:

- **Water** and **Air:** the live readings. They are **green** inside the controller's own alarm limits and **red** outside them. Temperatures use the unit you chose in Aquatic Sentinel, °F or °C.
- **Alarms:** folded away while everything is fine. It opens by itself when an alarm comes on, and stays open until it clears.
- **Quick actions:** **Feed mode** and **Maintenance** (with the minutes left), **Resume** to end either one early, a button that keeps the controller's status **LED** dark, and **Mute buzzer**. Alarms still show on the controller's screen and in the app while the buzzer is muted.
- **Outputs** and **Lighting:** what the controller is switching. Click the heading to open them. See [below](#automatic-and-manual-outputs).
- **Dosing:** today's total and what is left, if you have set up a dosing pump.

**Feed mode and Maintenance pause equipment,** so they are grayed out while the controller only monitors.

In the **Rows** layout, the readings and alarms show as small labels on one line.

---

## Graphs

Click a reading on the card to open its graph.

- Choose **6 h**, **24 h** or **7 days**, and switch between readings with the buttons at the top.
- The dashed red lines are the controller's alarm limits.
- Below the graph are the reading now, the lowest, the average and the highest.

The controller takes a reading for the graph every 5 minutes and keeps seven days of them itself, so the graph has no gap when Aquatic Sentinel was closed.

> [!NOTE]
> The controller's readings stay on its card and graphs. They aren't added to your tank's [Parameters](04-parameters.md), so keep logging your water tests there as you normally do.

---

## Automatic and manual outputs

If your controller has a relay board, each output on the card has three buttons:

| Button | What it does |
|---|---|
| **AUTO** | The controller decides, using its own schedule and sensors. This is the normal setting. |
| **ON** | You switch it on by hand. |
| **OFF** | You switch it off by hand. |

Press **AUTO** to give an output back to the controller. The heading tells you how many outputs are on and how many are set by hand, for example *2 of 8 on · 1 manual*. **Lighting** works the same way: move a slider to set a channel by hand, and press **Auto** to give it back to its schedule.

The controller's own safety limits always win. If you press **ON** and the controller refuses, the card shows what the output is really doing.

---

## The Advanced panel

Press **🎛️ Advanced** on the card to see the controller's firmware version, address, Wi-Fi signal, how long it has been running, which boards and sensors it found, its alarm limits and any alarms that are on.

**Open settings page ↗** opens the controller's own web page in your browser, where you change its settings. It asks for the controller's own sign-in. This works on your home network, not over a [remote link](16-remote-access.md).

---

## Alarms and the Journal

When something goes outside its limits, the controller sounds its buzzer, turns on its light and shows a message on its screen. **It does this by itself,** even when Aquatic Sentinel is closed.

Aquatic Sentinel checks the controller every minute and writes changes in the [Journal](06-journal.md), under the controller's tank: an alarm that came on or cleared, an output switched by hand or given back to automatic, and Feed mode or Maintenance starting and ending.

The first alarm limits are only a guide. Set the ones that suit your fish on the **Alarms** tab of the controller's screen.

---

## The screen saver

When nobody has touched the screen for 10 minutes, the screen saver takes over. It fills the whole screen with one reading in huge numbers, then moves on to the next, so you can read your tank from across the room.

![The screen saver, showing one reading at a time in huge green numbers](images/cyd-screen-saver.gif)

*The screen saver, sped up. On the controller, each reading stays for five seconds.*

- **Green** means the reading is inside your alarm limits.
- **Flashing red** means a water reading is outside them.
- **A steady red `--`** means a sensor has stopped working.

A touch brings back the normal screen. To change the brightness, how long it waits or how long each reading stays, open **Settings → Screen & touch** on the controller's web page.

*The controller pictures come from our display simulator, which runs the controller's real screen software. They are shown at full brightness, with sample readings.*

---

## Good to know

- **Start with monitoring.** Watching over your tank is a great way to get to know your controller. Leave **Monitor only** turned on in its settings until we have finished testing equipment control.
- **It uses 2.4 GHz Wi-Fi only.** A 5 GHz network doesn't appear in its list.
- **If the card can't reach the controller,** your router may have given it a new address. Press **Edit** on the card and type the address the controller's screen shows now.
- **Repeat the pH calibration from time to time,** because pH probes drift as they age.

If something isn't working, see [Troubleshooting → The Aquatic Sentinel Controller](20-troubleshooting.md#the-aquatic-sentinel-controller), or the last section of the [parts and wiring guide](https://github.com/Aquaman-TSH/aquasentinel-releases/blob/main/controller.md).

---

← [24. Home Assistant](24-home-assistant.md) · [Manual home](README.md)
