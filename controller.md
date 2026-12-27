<a id="top"></a>

# Build your own Aquatic Sentinel Controller

We are proud of this one! The Aquatic Sentinel Controller is our first ever smart aquarium controller, built exclusively to enhance Aquatic Sentinel. It runs on an inexpensive touchscreen board called the **Cheap Yellow Display (CYD)**. This guide shows you what to buy, how to connect it, and how to set it up.

You can start with nothing but the board. Add sensors one at a time, whenever you are ready.

<p><img src="https://raw.githubusercontent.com/Aquaman-TSH/aquasentinel-releases/main/screenshots/3.85/cyd-screen-saver.gif" alt="The screen saver filling the screen with one reading at a time in huge green digits: temperature, then pH, then TDS" width="480" height="360"></p>

*The screen saver, sped up. It shows one reading at a time, in numbers you can read from across the room. The readings in this guide's pictures are samples.*

**In this guide**

1. [Choose what to build](#1-choose-what-to-build)
2. [Parts and prices](#2-parts-and-prices)
3. [Which CYD do you have?](#3-which-cyd-do-you-have)
4. [Install the firmware](#4-install-the-firmware)
5. [First start](#5-first-start)
6. [Connect the sensors](#6-connect-the-sensors)
7. [Tell the controller what you connected](#7-tell-the-controller-what-you-connected)
8. [Calibrate](#8-calibrate)
9. [Enjoy the screen saver](#9-enjoy-the-screen-saver)
10. [Add it to Aquatic Sentinel](#10-add-it-to-aquatic-sentinel)
11. [Controlling equipment](#11-controlling-equipment)
12. [If something isn't right](#12-if-something-isnt-right)

---

## 1. Choose what to build

Every version uses the same firmware, so you can start small and add parts later.

| Build | What you connect | Best for |
|---|---|---|
| **Demo** | Nothing | Trying it out. The controller runs a simulated tank. |
| **Temperature monitor** | One waterproof temperature probe | The simplest useful build. |
| **Water monitor** | Temperature and pH, plus TDS if you like | Watching over your tank every day. |

You can add an air temperature and humidity sensor to either monitor.

## 2. Parts and prices

These are rough US prices from December 2026, before shipping and tax. Shop around, because they change often.

| Part | What it is for | Price |
|---|---|---|
| **CYD board,** model ESP32-2432S028R | The controller and its screen | $12 to $20 |
| **5 V USB power supply and cable** | Power. Choose a cable that also carries data. | $5 to $8 |
| **DS18B20 waterproof probe** | Water temperature | $5 to $11 |
| **DS2482-100 board** | Connects the temperature probe when you also use a pH board | $10 to $21 |
| **ADS1115 board** | Reads the pH and TDS boards | $3 to $6 |
| **pH board and probe** | pH | $20 to $64 |
| **pH 4 and pH 7 solutions** | Calibrating the pH probe | $8 to $15 |
| **TDS board and probe** | TDS (optional) | $12 to $17 |
| **DHT22 sensor** | Air temperature and humidity (optional) | Varies |
| **Wires and resistors** | One 4.7 kΩ resistor, and two equal resistors for the pH board | $3 to $5 |

A water monitor with temperature and pH costs about **$65** with low-cost parts, or about **$145** with name-brand parts.

## 3. Which CYD do you have?

The CYD comes in two versions, and each one needs its own firmware file. Count the USB ports on your board:

| Your CYD | Firmware file |
|---|---|
| **One USB port** | [Firmware for one USB port](https://github.com/Aquaman-TSH/aquasentinel-releases/releases/download/v1.6.0-beta.3.85.2/AquaticSentinel-Controller-1.0.46-1usb.bin) |
| **Two USB ports** (USB-C and micro-USB) | [Firmware for two USB ports](https://github.com/Aquaman-TSH/aquasentinel-releases/releases/download/v1.6.0-beta.3.85.2/AquaticSentinel-Controller-1.0.46-2usb.bin) |

If the screen stays blank or looks scrambled after you install the firmware, download the other file and install that one instead.

## 4. Install the firmware

Do this before you connect any sensors.

1. Connect the CYD to your computer with a USB cable that carries data.
2. In Chrome or Edge, open Espressif's [ESP Tool](https://espressif.github.io/esptool-js/). Press **Connect** and choose the board.
3. Set the flash address to `0x0`, choose the file you downloaded, and press **Program**.
4. When it finishes, unplug the CYD and plug it back in.

If your computer doesn't find the board, try another cable first, because many USB cables only charge. On Windows, you may also need the CH340 USB driver. If the tool can't connect, hold down the **BOOT** button on the board while it tries.

## 5. First start

The controller's screen walks you through the setup. It takes about two minutes.

1. **Touchscreen:** press and hold each of the four crosses until the text turns green.
2. **Wi-Fi:** choose your network and type its password. The controller uses 2.4 GHz Wi-Fi, so 5 GHz networks don't appear in the list.
3. **Time zone:** choose yours, so that charts and schedules use the right time.
4. **Basics:** choose °F or °C, then what is connected. Choose **Sensors only** for a monitor, or **Demo** for a simulated tank.
5. **All set:** the screen shows the address of the controller's web page. Write it down, because you will need it later.

Open that address on your phone or computer. Sign in as `admin` with the password `sentinel`, then **change the password** in the settings.

<p><img src="https://raw.githubusercontent.com/Aquaman-TSH/aquasentinel-releases/main/screenshots/3.85/cyd-home.png" alt="The controller's Home screen: temperature, pH and TDS in green, with All systems normal below" width="480" height="360"></p>

*The normal display: everything at a glance.*

## 6. Connect the sensors

**Unplug the controller before you connect or move a wire.** Add one sensor at a time and check it before you add the next. That way, you always know which part needs attention.

The sensors connect to the small socket marked **CN1**. It has four wires. Go by the labels printed on your board, because wire colors vary. GPIO27 and GPIO22 may be printed as IO27 and IO22.

| CN1 pin | Purpose |
|---|---|
| **3V3** | 3.3 V power |
| **GND** | Ground |
| **GPIO27** | Data (SDA) |
| **GPIO22** | Clock (SCL) |

### Temperature monitor: the probe connects directly

Use this when the temperature probe is your only water sensor.

| DS18B20 wire | Connect it to |
|---|---|
| Power (VDD) | 3V3 |
| Ground (GND) | GND |
| Data | GPIO27 |

Then add **one 4.7 kΩ resistor** between the data wire and 3V3.

### Water monitor: the boards share four wires

The DS2482 and ADS1115 boards both connect to the same four CN1 pins, side by side: 3V3 to 3V3, GND to GND, SDA to GPIO27, and SCL to GPIO22.

**Temperature, on the DS2482 board**

- Connect the probe's data wire to the board's 1-Wire connection, its power wire to 3V3, and its ground wire to GND.
- Add **one 4.7 kΩ resistor** between the data wire and 3V3.
- You can connect a second probe to the same wires.

**pH, on the ADS1115 board**

- Connect the pH board's signal to input **A0** through a **2:1 divider**. This is two equal resistors that cut the signal in half: one goes from the pH signal to A0, and the other goes from A0 to GND.
- **Don't skip the divider.** Many pH boards send up to 5 V, which can damage the ADS1115 when it runs on 3.3 V. The firmware expects the divider, too.
- Connect the grounds of both boards together.

**TDS, on the ADS1115 board**

- Connect the TDS board's signal to input **A1**, and power the TDS board from 3V3.

### Air temperature and humidity

Connect the DHT22's power to 3V3 and its ground to GND. The data wire depends on your build:

- **Temperature monitor:** connect it to **GPIO22**.
- **Water monitor:** CN1 is already in use, so connect it to **GPIO5, 18, 19 or 23**. These are the contacts of the microSD card slot, so you will need to solder a wire.

A bare DHT22 also needs a 10 kΩ resistor between its data wire and 3V3. Most sensors on a small three-pin board already have one.

## 7. Tell the controller what you connected

On the controller's web page, go to **Settings → Sensors and boards**. Clear the box for each board you don't have, so the controller doesn't look for it.

| Setting | Temperature monitor | Water monitor |
|---|---|---|
| Temperature bridge (DS2482) | Off | **On** |
| DS18B20 probes wired straight to a pin | **GPIO27** | Off |
| pH / TDS board (ADS1115) | Off | **On** |
| Light and dosing driver (PCA9685) | Off | Off |
| Monitor only (no relay board) | **On** | **On** |
| DHT22 or DHT11 air sensor, if you added one | GPIO22 | The pin you used |

Press **Save settings**, then restart the controller. It looks for its boards only when it starts.

## 8. Calibrate

- **pH:** on the web page, open **Calibration**. Put the probe in the pH 7 solution, wait for the reading to settle, and calibrate. Rinse the probe, then do the same with the pH 4 solution.
- **TDS:** put the probe in a solution with a known ppm and enter that number.
- **Temperature:** compare the reading with a thermometer you trust. You can enter a correction if they differ.

Repeat the pH calibration from time to time, because pH probes drift as they age. Keep testing your water as you normally do.

Next, check the **Alarms** tab on the touchscreen. The starting limits are only a guide, so set the ones that suit your fish.

## 9. Enjoy the screen saver

When nobody has touched the screen for 10 minutes, the screen saver takes over. It fills the whole screen with one reading in huge numbers, then moves on to the next.

- **Green** means the reading is inside your alarm limits.
- **Flashing red** means a water reading is outside them.
- **A steady red `--`** means a sensor has stopped working.

A touch brings back the normal display. To change the screen saver, go to **Settings → Screen & touch** on the web page:

- **Screen saver brightness:** it starts at 8%, which is gentle at night. Turn it up if you want to read it easily in a bright room.
- **Screen saver starts after:** how long to wait before it starts, from 1 to 60 minutes.
- **Seconds per reading:** how long each reading stays on the screen, from 1 to 60 seconds.

## 10. Add it to Aquatic Sentinel

1. In Aquatic Sentinel, go to **Devices → Add Device → Add ESPHome**.
2. Press **Use Aquatic Sentinel Controller preset**.
3. Enter the controller's address, then press **Add Device**.

The controller now has its own card, with its readings, alarms and seven-day charts. Its alarms are also recorded in your Journal.

## 11. Controlling equipment

The firmware is also designed to run heaters, lights, CO2, filters, automatic top-off and dosing pumps through a relay board. We are still testing this with real relay boards, so this guide covers monitoring only. We will add the wiring for equipment when that testing is done.

Until then, leave **Monitor only** turned on. Whatever controller you use, always choose a heater with its own thermostat.

## 12. If something isn't right

| What you see | What to try |
|---|---|
| The screen is blank or scrambled | Install the other firmware file. See [Which CYD do you have?](#3-which-cyd-do-you-have) |
| The colors look wrong | On the web page, go to **System → Display colours**, show the color test, then try **Invert colours** or **Swap red and blue**. |
| Taps land in the wrong place | On the controller, open **Setup**, swipe up, and choose **Calibrate**. |
| Temperature shows `--` | Check the probe's wires and the 4.7 kΩ resistor. |
| pH shows `--` | Check the ADS1115 wires and the divider. |
| The air sensor shows nothing | Look at the **Now:** line under its setting. It tells you why. |
| A setting didn't take effect | Restart the controller. |
| You want to start over | On the controller, open **Setup**, swipe up, and choose **Factory reset → Clear all**. This erases every setting. |

**Still stuck, or have an idea?** Use **File a Bug** in Aquatic Sentinel's left menu. We would love to hear how your build turns out. Happy fishkeeping! 🐠

[↑ Return to top](#user-content-top)
