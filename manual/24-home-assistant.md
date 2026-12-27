# 24. Home Assistant

If you run Home Assistant, your aquariums can sit right beside the rest of your smart home. Aquatic Sentinel **connects to Home Assistant over MQTT**, on your own network. Your tanks, water readings and alerts appear there, and Home Assistant can control the plugs, lights, scenes and sprinklers you choose.

![The Aquatic Sentinel page in Home Assistant, with health, temperature and water readings for three sample tanks](images/ha-page-tanks.png)

**In this chapter:** [Before you start](#before-you-start) · [Setting it up](#setting-it-up) · [Your Home Assistant page](#your-home-assistant-page) · [What Home Assistant can see](#what-home-assistant-can-see) · [What Home Assistant can control](#what-home-assistant-can-control) · [Sprinklers and the garage door](#sprinklers-and-the-garage-door) · [Alerts](#alerts) · [Thermometers already on your broker](#thermometers-already-on-your-broker) · [Turning it off or starting over](#turning-it-off-or-starting-over) · [Good to know](#good-to-know)

> [!NOTE]
> **Home Assistant is new in 3.85.** It is a **Pro** feature, unlocked free during the beta. The pictures show sample tanks and made-up readings. Temperatures appear in °F or °C, whichever your Home Assistant uses.

---

## Before you start

- **You don't need Home Assistant to use Aquatic Sentinel.** It is a separate, free program that runs a smart home from a small computer that stays on. Aquatic Sentinel watches your tanks and raises every alarm without it.
- **Two words you will meet.** *MQTT* is how the two programs talk. A *broker* is the small program that passes the messages between them. The setup guide helps you with both.
- **Set it up on the computer or phone that runs Aquatic Sentinel.** The Home Assistant settings can't be opened over a [remote link](16-remote-access.md).

> [!TIP]
> **No Home Assistant box? You may not need one!** Home Assistant is free, and if you're comfortable with Docker, it can run on a Linux computer you already own. There's no need to buy a Home Assistant Green or a Raspberry Pi. On Windows or a Macintosh, you can run it in a virtual machine instead. Either way, the computer needs to stay on. Home Assistant's [installation guide](https://www.home-assistant.io/installation/) shows how.

---

## Setting it up

1. Go to **Settings → Devices → Home Assistant (MQTT)**.
2. Open the first card, **Set it up, step by step**, if it isn't open already.
3. Answer one question: **How do you run Home Assistant?** The guide then shows only the steps you need.

| Your answer | What happens next |
|---|---|
| **On its own device** | For Home Assistant Green, a Raspberry Pi or a mini PC. Most people have this one. Five steps, and nothing to type into a command line. |
| **In Docker** | For a Home Assistant you set up yourself with Docker. Six steps. |
| **I'm not sure** | The guide tells you where to look: in Home Assistant, open **Settings → About** and read **Installation method**. |
| **I don't have it yet** | A link to Home Assistant's own installation guide. Set it up first, then come back. |

Each step says where to do it (in Home Assistant or in Aquatic Sentinel) and gets a tick when it is done. **Copy these steps** copies them as text, so you can send them to someone who is helping you.

### Home Assistant on its own device

1. **Find your Home Assistant.** Press **Find it for me**. If it isn't found, type the address you use to open Home Assistant in your browser.
2. **Add MQTT in Home Assistant.** Open **Settings → Devices & services**, press **Add integration** and pick **MQTT**. Choose the option that uses the official **Mosquitto** app. Home Assistant installs what it needs, which can take a few minutes. Is MQTT already in your list? Skip this step.
3. **Make a login.** Press **Make a login for me**. Aquatic Sentinel creates a user name and a password and shows you where to paste them. In Home Assistant, open **Settings → People → Users**, press **Add user** and paste them in. Turn on **Local access only**, leave **Administrator** off, and press **Create**.
4. **Turn it on.** Press **Turn on**. It tests the connection first. If something is wrong, it tells you what, and stays off.
5. **Look for your tanks.** In Home Assistant, open **Settings → Devices & services → MQTT**. **Aquatic Sentinel** and one device for each tank appear within about half a minute.

### Home Assistant in Docker

Home Assistant in Docker doesn't come with a broker, so the guide has one more step: it helps you run one.

![The six-step guide for Home Assistant in Docker](images/ha-setup-guide-docker.png)

1. **Start a broker.** Press **Start a broker for me**. You need Docker on this computer, and you do this only once. Already have a broker? Go to step 2.
2. **Find the broker.** Press **Find it for me**, or type the address of the computer that runs it.
3. **Make a login.** Press **Make a login for me**, then **Give it to my Docker broker**. It asks first, because the broker restarts for a moment.
4. **Connect Home Assistant to the broker.** The guide shows the address, port, user name and password, each with a **Copy** button. In Home Assistant, open **Settings → Devices & services**, press **Add integration**, pick **MQTT** and paste them in.
5. **Turn it on.** Press **Turn on**.
6. **Look for your tanks,** as in step 5 above.

> [!NOTE]
> **Start a broker for me** works in the desktop app. On an Android phone and on the [Linux server](23-linux-server.md), the guide shows what to run on the computer that will have the broker instead.

### Is it working?

The line below the guide says **Off**, **Connecting**, **Connected** or **Cannot connect**, with the reason if there is a problem. **Open Home Assistant** opens it in your browser.

![Home Assistant (MQTT) in Settings, connected](images/ha-settings-connected.png)

If you know MQTT and would rather fill in the details yourself, **Connection settings** holds the broker's address, port, user name and password, and a tick box for an encrypted connection. **Save and test connection** tells you whether they work. The password is stored encrypted wherever your computer has a secure store.

---

## Your Home Assistant page

There is no dashboard to design. Once you are connected:

1. Press **Make my Home Assistant page**.
2. Home Assistant opens in your browser and asks you to sign in. Use an account that is an administrator there.
3. An **Aquatic Sentinel** page appears in Home Assistant's left menu.

**Your Home Assistant password is never saved in Aquatic Sentinel.** You type it on Home Assistant's own page, and the sign-in is used once. Your other Home Assistant pages are not changed.

What is on the page:

- **Tanks:** health and temperature gauges, a 24-hour temperature graph, and anything that needs attention. A water reading is **green** when it is inside your safe range and **red** when it is outside. You also see the last water test, the next maintenance, and a button to log a feeding if you allow one.
- **Devices:** a switch for every plug, outlet and light you allow, and brightness for the lights.
- **Scenes:** a button for each scene you allow.
- **A page for each tank:** seven days of temperature and pH, every reading, care and the ammonia watch.

![The Devices tab, with a switch for every plug and light you allowed](images/ha-page-devices.png)

![A single tank's page](images/ha-page-one-tank.png)

### When a leak is reported

A red **WATER LEAK** bar flashes across every tab until the leak clears or you press **Dismiss**. Dismiss only hides the bar in Home Assistant. **The alarm in Aquatic Sentinel keeps going** until you deal with it there.

![A leak alert across the top of the page](images/ha-page-leak.png)

It looks the same on your phone:

<img src="images/ha-page-leak-phone.png" alt="The leak alert on a phone" width="230">

### Keeping the page up to date

The page doesn't change by itself when you add a tank, allow another light or change a safe range. Aquatic Sentinel tells you when it is out of date and lists what is missing. Press **Update my page** to bring it up to date, or **Open my page** to look at it.

If you have edited the page in Home Assistant yourself, Aquatic Sentinel **asks before replacing it**, so your work is safe.

---

## What Home Assistant can see

Open **What to share with Home Assistant**. Nothing in this group lets Home Assistant change anything.

- **Tanks.** Every tank is shared unless you untick it: water readings, health score, last water test and upcoming maintenance.
- **Sensors and probes.** Sensors that Home Assistant can't reach by itself, such as Zigbee and Bluetooth ones, are shared unless you untick them. They appear in the list once they have reported a reading.
- **Tuya devices are shared only when you tick them.** Home Assistant has its own Tuya support, and two programs controlling one device can conflict.
- **A Visit button (optional).** It opens your remote link from Home Assistant. It is off until you tick it. Anyone who uses your Home Assistant can see that link, so turn on [pairing](16-remote-access.md#pairing-choosing-who-can-connect) first.

If a reading is old, or comes from a probe that looks faulty, Home Assistant shows it as **unavailable** instead of showing a number you can't trust. Everything shows as unavailable while Aquatic Sentinel is closed.

---

## What Home Assistant can control

You are always in charge. **Everything here is off until you tick it.**

![What to let Home Assistant control: a tick box for each plug and light](images/ha-settings-control.png)

| What | What Home Assistant can do |
|---|---|
| **Plugs and power strips** | Turn them on and off. Each outlet of a strip has its own switch. |
| **Lights** | Turn them on and off and set the brightness. If the light can show colors, you also get a color picker. |
| **Log a feeding** | A button for each shared tank that adds a line to its feeding log. It doesn't switch anything, and a second press within a minute is ignored. |
| **Scenes** | A button that runs the scene. |
| **Sprinklers and the garage door** | They have their own list. See [below](#sprinklers-and-the-garage-door). |

Good to know:

- **These controls are for Tuya / Smart Life plugs, strips and lights.** Devices from other makers aren't in the list. A scene can become a button if every step simply turns one of these devices on or off. If a scene can't, the list says why.
- **A locked outlet stays locked.** Home Assistant can't switch an outlet you have [locked](09-devices.md#locking-an-outlet-in-place), and a scene skips it.
- **Brightness and color** need your Smart Life sign-in (or Tuya developer keys). The brightness slider does nothing while the light is showing a color.
- **Every command is in your [Journal](06-journal.md)**, including the ones that were refused.
- **Locks and cameras are never shared for control.**

> [!WARNING]
> **Don't tick a heater, a pump or anything else your fish need** unless you trust your Home Assistant automations to turn it back on.

---

## Sprinklers and the garage door

These two have their own list, called **Water and the garage door**, so allowing a plug never includes them.

**Sprinklers.** A valve never gets a simple on switch. It gets a **Run for** time of **1 to 30 minutes**, a **Start** button and a **Stop** button.

- The shut-off is set *before* the valve opens, and it still works if Aquatic Sentinel restarts.
- If the valve is still open a minute after its run should have ended, Aquatic Sentinel closes it again. If it can't confirm that the valve has closed, it warns you in the Journal and with a [phone notification](16-remote-access.md#using-it-on-a-phone), if you have set those up.
- **Start** is refused while the valve is already running.
- A controller with several zones gets its own set of buttons for each zone.

**The garage door.** You get one button. It works like the button on the opener's card in the app: a short press that opens or closes the door. A second press within 30 seconds is refused. **It can't tell you whether the door is open.**

---

## Alerts

Everything Aquatic Sentinel records as an alert, such as a leak, a device that went offline or a door left open, also arrives in Home Assistant as an **Alerts** event. You can use it to start your own Home Assistant automations: flash a light, or announce it on a speaker.

Aquatic Sentinel always raises its own alarm first, and never waits for Home Assistant. If the two were disconnected when an alert came in, Home Assistant doesn't get it later. The Journal has it.

---

## Thermometers already on your broker

If a thermometer already sends its readings to your broker (a Zigbee2MQTT probe, for example), Aquatic Sentinel can use it for a tank.

1. Press **Look for thermometers on the broker**.
2. Choose the tank it belongs to.
3. Press **Use for this tank**.

Its temperature is logged every 15 minutes. It appears in your [charts](04-parameters.md#reading-the-charts) and sets off your temperature alarms like any other thermometer.

- **It warns you if the thermometer goes quiet.** The warning comes after 2 hours, and you can choose 1, 2, 6, 12 or 24 hours, or never. You are also warned if the temperature stays *exactly* the same for a day, because the thermometer may be stuck.
- **Only temperature** is used, and readings outside 40–120 °F are ignored.
- **Stop using it** removes it again. Readings already logged stay in your charts.

---

## Turning it off or starting over

- **Turn off** closes the connection. Your settings are kept, and Home Assistant shows your tanks as unavailable.
- **Remove everything** takes all of Aquatic Sentinel's tanks and devices out of Home Assistant.
- **Start over** does that, and also clears the broker's address, the login and every choice on this page, so you can set it up again from the beginning.

None of these touch your tanks, devices or history in Aquatic Sentinel.

---

## Good to know

- **Keep your broker private.** Give it a password and keep it on your home network, because anyone who can sign in to it can use the controls you allowed.
- **A plug you switch by hand** usually shows in Home Assistant in less than a minute. If the plug works only through Tuya's cloud and you haven't signed in with Smart Life, it can take up to 15 minutes.
- **Start with a lamp.** Sprinkler valves and a garage door relay have been tested on real devices. Plugs, lights, light colors, sprinkler controllers with more than one zone, a sprinkler left running while the app is closed, and long-term use of a shared thermometer have not been tested on real devices yet. Try a lamp first, not a pump or a heater, and [tell us how it goes](20-troubleshooting.md#reporting-a-bug).

If something isn't working, see [Troubleshooting → Home Assistant](20-troubleshooting.md#home-assistant).

---

← [23. The Linux server](23-linux-server.md) · [Manual home](README.md) · **Next:** [25. The Aquatic Sentinel Controller](25-controller.md) →
