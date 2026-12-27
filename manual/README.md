# Aquatic Sentinel — User Manual

**For version 1.6.0-beta.3.85.2** · [Download the latest release](https://github.com/Aquaman-TSH/aquasentinel-releases/releases) · [Join the Beta Discord](https://discord.gg/AhDD86t4m2)

> **Still on an older version?** The previous manual, written for 3.84.5, is kept here: **[User manual for 3.84.5](../manual-archive/3.84.5/README.md)**.

![The Dashboard](images/dashboard.png)

Aquatic Sentinel looks after your aquariums so you can enjoy them. It keeps your water tests, livestock, equipment and chores in one place; controls the smart plugs, lights and sensors you already own; watches your readings and warns you *before* a small drift becomes a loss; and answers your questions with an AI advisor that knows your tanks. It runs on Windows, Macintosh, Linux (as a desktop app, or as a background server) or an Android phone, keeps your data on your own computer, and during the beta every feature is unlocked and free.

This manual walks through all of it, one page of the app at a time.

---

## New to Aquatic Sentinel? Start here

1. **[Install it and meet the screen](01-getting-started.md)** — Windows, Macintosh, Linux or Android, and a tour of the left menu.
2. **[Add your first tank](03-tanks.md#adding-a-tank)** and **[log a water test](04-parameters.md#logging-a-test)**. Worried about a fish? **[Problems & Diseases](15-library.md#problems--diseases)** starts with the water.
3. **[Set up the free AI](13-ai.md#set-up-your-ai)** — a Google Gemini key takes about three minutes and costs nothing.
4. **[Sign in with Smart Life and add a smart plug](09-devices.md#connecting-tuya)** and put it on a **[schedule](11-scenes-schedules-timers.md#schedules)**. (Simple View hides the Devices page until you choose [Advanced View](01-getting-started.md#simple-view-and-advanced-view).)
5. **[Open it on your phone](16-remote-access.md)** to keep an eye on things from anywhere.

---

## Contents

### Your aquariums
| | |
|---|---|
| **[1. Getting started](01-getting-started.md)** | Install, first launch, the screen, Simple View and Advanced View, shortcuts and built-in help. |
| **[2. The Dashboard](02-dashboard.md)** | Your home page: alerts, tasks, Trend Watch, tanks and My Cameras. |
| **[3. My Tanks](03-tanks.md)** | Tanks, inhabitants, the health score, calculators and photos. |
| **[4. Water parameters](04-parameters.md)** | Logging tests, charts, alert rules, the nitrate estimate and the ammonia early warning. |
| **[5. Health](05-health.md)** | A health record for every animal, benchmarks, care tips and AI analysis. |
| **[6. Journal](06-journal.md)** | The diary of everything that happens in a tank. |
| **[7. Maintenance](07-maintenance.md)** | Recurring chores that don't slip. |
| **[8. PAR mapping](08-par-mapping.md)** | Map where the light actually lands. |

### Devices and control
| | |
|---|---|
| **[9. Devices](09-devices.md)** | Plugs, lights, sensors, leak and door sensors, cameras, dosers — and how to connect them with Smart Life. |
| **[10. Power](10-power.md)** | Energy use and cost, live and over time. |
| **[11. Scenes, schedules and timers](11-scenes-schedules-timers.md)** | One-tap scenes, daily schedules, countdown timers and alarms. |
| **[12. Automations](12-automations.md)** | Rules that react to your water and your devices. |
| **[25. The Aquatic Sentinel Controller](25-controller.md)** | Our own smart aquarium controller: a touchscreen that measures, charts and warns you, with its own card in the app. |

### Help from the app
| | |
|---|---|
| **[13. AI features](13-ai.md)** | The assistant, photo diagnosis, the test-vial reader and the ✨ Helper with its no-key Quick help. |
| **[14. Voice](14-voice.md)** | Talk to your tank. |
| **[15. The Library](15-library.md)** | The Encyclopedia (fish, corals, plants), Problems & Diseases, research notes, DIY Corner and Price Scout. |

### Everywhere you are
| | |
|---|---|
| **[16. Remote access and your phone](16-remote-access.md)** | See and control your tanks from anywhere, securely. |
| **[17. Android](17-android.md)** | Turn a spare phone into an always-on tank controller. |
| **[23. The Linux server (preview)](23-linux-server.md)** | The app as a background service on a Linux machine that stays on, with LAN sign-in. |

### Beyond the aquarium
| | |
|---|---|
| **[22. Home](22-home.md)** | A page of tiles for the house: garage door, door sensors, sprinklers, weather, security and household helpers. |
| **[24. Home Assistant](24-home-assistant.md)** | See your tanks in Home Assistant, and choose what it can control. |

### Settings, safety and support
| | |
|---|---|
| **[18. Settings](18-settings.md)** | Every setting, by category. |
| **[19. Backup and your data](19-backup-and-data.md)** | Automatic backups, restoring, and moving computers. |
| **[20. Troubleshooting and FAQ](20-troubleshooting.md)** | Fixes by symptom, and how to report a bug. |
| **[21. Reference](21-reference.md)** | Default safe ranges, supported hardware, network ports and a glossary. |

---

## I want to…

| I want to… | Go to |
|---|---|
| Know if my tank is OK right now | [Dashboard](02-dashboard.md) · [Health](05-health.md) |
| Be warned about ammonia between tests | [Ammonia risk](04-parameters.md#ammonia-risk-early-warning) |
| Stop a pump or heater being switched off by accident | [Locking an outlet](09-devices.md#locking-an-outlet-in-place) |
| Turn lights on and off every day | [Schedules](11-scenes-schedules-timers.md#schedules) |
| Switch several things at once for feeding | [Scenes](11-scenes-schedules-timers.md#scenes) |
| Turn the heater off if the tank gets too warm | [Automations](12-automations.md) |
| Get alerted if a leak sensor trips | [Leak sensors](09-devices.md#leak-sensors) |
| Check on my tank from work | [Remote access](16-remote-access.md) |
| Use a spare phone as a tank controller or camera | [Android](17-android.md) · [My Cameras](02-dashboard.md#my-cameras) |
| Connect Tuya devices without a developer account | [Sign in with Smart Life](09-devices.md#sign-in-with-smart-life) |
| Watch a Tuya camera | [Tuya cameras](09-devices.md#tuya-cameras) |
| Get a plug back on when the router dies | [Bluetooth fallback](09-devices.md#bluetooth-fallback-when-the-router-dies) |
| See fewer pages in the menu while I learn | [Simple View](01-getting-started.md#simple-view-and-advanced-view) |
| Look after the garage door, sprinklers and weather | [Home](22-home.md) |
| Find out what's wrong with my water or my fish | [Problems & Diseases](15-library.md#problems--diseases) · [Quick help](13-ai.md#the-helper) |
| Run it on a Linux machine with no screen | [The Linux server](23-linux-server.md) |
| Run it on my Macintosh | [Macintosh](01-getting-started.md#macintosh) |
| See my tanks in Home Assistant | [Home Assistant](24-home-assistant.md) |
| Build my own aquarium controller | [The Aquatic Sentinel Controller](25-controller.md) |
| Ask what's wrong with a sick fish | [AI photo diagnosis](15-library.md#ai-photo-diagnosis) · [Assistant](13-ai.md) |
| Log a water test without typing | [Test-vial reader](04-parameters.md#logging-a-test) · [Voice](14-voice.md) |
| Find out how much my equipment costs to run | [Power](10-power.md) |
| Back up my data | [Backup](19-backup-and-data.md) |
| Report a bug | [Reporting a bug](20-troubleshooting.md#reporting-a-bug) |

---

## What's new in 3.85

- **Home Assistant.** See your tanks, readings and alerts in Home Assistant, on a page Aquatic Sentinel makes for you, and control the plugs, lights, scenes and sprinklers you choose. It connects over MQTT, on your own network. → [Chapter 24](24-home-assistant.md)
- **The Aquatic Sentinel Controller.** Our first ever smart aquarium controller, built on an inexpensive touchscreen board, with its own card and graphs in the app. → [Chapter 25](25-controller.md)
- **Aquatic Sentinel for Macintosh.** Our first Macintosh version, for Intel and Apple Silicon. → [Macintosh](01-getting-started.md#macintosh)
- **Nitrate estimates follow your tests again,** and there is no estimate from an EC reading more than two days old. Press **Suggest** once for each tank to get going. → [Nitrate estimate](04-parameters.md#nitrate-estimate)
- **Remote Access is easier to set up:** press **Download it for me** instead of installing cloudflared yourself. → [Turning it on](16-remote-access.md#turning-it-on)
- **Smarter with ESPHome devices.** Automations now notice when an ESPHome switch or light turns on, and temperatures use the unit you chose. → [ESPHome](09-devices.md#esphome)
- **Clearer device forms, and calmer outages.** The ESPHome and Kasa forms show you what is missing, and a Tuya outage no longer looks like everything turned off. → [Devices](09-devices.md)

## Also new in 3.84

- **A Home page** for the rest of the house — garage door, door sensors, sprinklers, weather, security, and Shopping, Financial and Family Health helpers. → [Chapter 22](22-home.md)
- **Simple View and Advanced View** of the menu: a fresh install starts with a shorter menu; everyone already set up keeps the whole one. → [Simple View](01-getting-started.md#simple-view-and-advanced-view)
- **Problems & Diseases**, now starting with *"Is it the water?"*, plus a ✨ Helper whose **Quick help works with no AI key**, and a new last step in the setup wizard. → [Problems & Diseases](15-library.md#problems--diseases) · [The Helper](13-ai.md#the-helper)
- **Schedules: sort, and see what fires next.** A **Next fire** column, and a bar to order by device or name, soonest or latest first, and show one device. → [Sorting and finding schedules](11-scenes-schedules-timers.md#sorting-and-finding-schedules)
- **A Linux server preview** — the app as a background service for a machine that stays on, with packages for Intel/AMD and Raspberry Pi and a sign-in for other devices on your network. → [Chapter 23](23-linux-server.md)
- **Remote Access wording corrected:** the built-in web server answers on the computer that runs it only; the Linux server with LAN sign-in is the one exception. → [On this computer](16-remote-access.md#on-this-computer)

## Also new in 3.83

- **Sign in with the Smart Life app** instead of creating a Tuya developer account — including on an Android phone. → [Sign in with Smart Life](09-devices.md#sign-in-with-smart-life)
- **An Encyclopedia of 424 species with a Plants tab**, and a Diseases reference grown from 19 to 102 conditions with photos. → [Encyclopedia](15-library.md#encyclopedia)
- **Tuya cameras** with Live view and recording, **door and window sensors**, and **Bluetooth fallback** for plugs. → [Cameras](09-devices.md#tuya-cameras) · [Door sensors](09-devices.md#door-and-window-sensors) · [Bluetooth fallback](09-devices.md#bluetooth-fallback-when-the-router-dies)
- **Dashboard → My Cameras**, a **Power draw** trigger for automations and a **Sensor Calibrated** line on the Parameters charts. → [My Cameras](02-dashboard.md#my-cameras)

These releases are new enough that parts have not yet been tried on real hardware. Each chapter says so where it applies.

The full list is in the [release notes](https://github.com/Aquaman-TSH/aquasentinel-releases/releases).

---

## How to read this manual

- **Bold** names are things you click or see on screen exactly as written — **Settings → System → Remote Access** means *open Settings, choose System, then open the Remote Access section*.
- **Callout boxes** mark a tip, a note, or something worth pausing on.
- Every chapter ends with links to the previous and next chapters, and each opens with a list of what's inside.
- Screenshots are taken from a demonstration set-up with invented tanks and devices; yours will show your own.

---

## Help and feedback

This is a beta, and your feedback shapes it.

- **Found something wrong?** Use **File a Bug** in the app's left menu — it writes the report for you.
- **Questions, ideas, and photos of your tank:** the [Beta Discord](https://discord.gg/AhDD86t4m2).
- **Something not covered here?** The app's own **Help & About** page has a searchable feature guide, and every page has a **?** button with tips for that page.

© 2026 EasyAquatix.
