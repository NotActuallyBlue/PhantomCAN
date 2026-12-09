# PhantomCAN

**A Bluetooth OBD-II dongle for VW and Audi cars on Simos ECUs.** Plug it in under the dash, open your app, and log or flash from
your phone. It has its own little screen, so you always know what it's doing, and it feeds a PhantomDASH when you have one.

<p align="center"><img src="img/in_car_dongle.jpg" width="420" alt="PhantomCAN plugged in under the dash of a Golf GTI at night, its screen showing the home page"></p>

**Why you'd want one**

* **Log and flash with Simos.app** over a fast, stable Bluetooth link, for the ECU and the DSG.
* **Log for free with [PhantomLOG](https://github.com/NotActuallyBlue/PhantomLog/releases/latest)** on Android: live gauges, a health check after
  every pull, and all your logs on your phone. It only reads; flashing and tuning stay with Simos.app.
* **Drives a PhantomDASH** with live data. It stays live while you log with PhantomLOG; for Simos.app and while flashing, the dash steps aside and picks back up after.
* **Set it and forget it.** It sleeps when the car is off and wakes when you get in. When there's an update, you can install it from your phone, no cable needed.
* **No guesswork.** The screen tells you what to do next, and arrows point at the button to press.

## Why I built this

I bought a big-name handheld tuner for my GTI: almost $800 of hardware, then another $400 to unlock a transmission that was never
locked from the factory. It worked, but I had no idea what it changed or why, and every change cost more. These are expensive cars.
Being told to spend $1,000+ on a tune and still not know what's in it didn't sit right with me.

So I went looking for another way, and it was harder than it should be. The how-to was buried in old forum threads. Ready-made
wireless dongles were hard to find: the original builds weren't being made anymore, what was left was resold at big markups or stuck
on backorder, and few would ship to the US. A wired J2534 cable might work, but there was no guarantee, and it wasn't wireless. There
was a do-it-yourself build out there, if you could find it, but that meant tracking down the parts, buying the tools, printing an
enclosure and putting it all together yourself.

That's when I decided: if I'm going to build my own tool anyway, I'm building *my* tool. New parts, good parts, sourced myself, and
every one picked for a reason I understand. I spent three months learning how to tune before I built anything: what to change, and
why the car reacts the way it does. Then I built the dongle I wished I could have bought, with a screen that tells you what it's
doing, and shipped from the US. The dash and the app came after.

Ghostwerks is just me. It's about owning your car: knowing what's in your tune and having the tools to see it for yourself.

**It comes ready to use,** with its firmware installed. Firmware updates will show up in this page's [Releases](../../releases)
(the update file `phantomcan-dongle.bin`, a full image for USB recovery, and a checksum file). Until the first one, what your dongle
came with is the newest.

**Contents:** [Why I built this](#why-i-built-this) · [What you need](#what-you-need) · [Getting started](#getting-started) · [Choosing a mode](#choosing-a-mode) ·
[Simos mode](#simos-mode) · [The PhantomDASH](#the-phantomdash) · [Sending a log](#sending-a-log) ·
[Auto sleep](#auto-sleep) · [Updating the firmware](#updating-the-firmware) · [Troubleshooting](#troubleshooting) ·
[Specifications](#specifications) · [Safety and legal](#safety-and-legal) ·
[Credits and licenses](#credits-and-licenses)

---

## What the screen shows

The dongle starts on its **home screen**: one word for what it's doing (**Ready**, **Connected**, **Logging**, **Locked** or **No car**), a line or two saying what to do next, and whether the car, your app and the PhantomDASH are there. Tap **BOOT** for the **Details** page (is the ECU and TCU answering, is the dash live, the firmware date) and tap again to come back.

When the screen wants a button, a small arrow at the bottom edge points at it: **BOOT is the left button, KEY the right one.**

![The dongle's screens: home (ready, connected, locked), details, connecting an app, the hold menu, pairing the dash, update and help](img/screens.png)

## What you need

* A VAG car (Volkswagen, Audi, SEAT, Skoda) with a standard OBD-II port that uses **CAN at 500 kbit/s**, and that is logged with mode 22. The dongle itself does not care which model it is: what you can log and flash is decided by the app, and **Simos.app** provides the list of supported cars and control units.
* For Simos mode: **Simos.app**, a separate product you get from its own developer, for logging and flashing. Its developer can tell you which phones and computers it runs on.
* Or, for logging only: **PhantomLOG**, the free app for Android phones ([download](https://github.com/NotActuallyBlue/PhantomLog/releases/latest)).

Not supported: CAN FD and DoIP (found on the newest cars), K-line, and older cars that use the TP 2.0 protocol.

## Getting started

1. **Plug the dongle into the OBD-II port,** usually under the dashboard on the driver's side. It starts as soon as it has power.
2. **Turn the ignition on** so the dash lights up. For flashing, use ignition on with the engine off. Some cars need a few seconds after the dash
   lights up before the OBD port wakes.
3. **Wait for the start-up animation (about 3 seconds).** The screen then says **Connect your app** with a **one-minute countdown** and the Bluetooth name, **BLE_TO_ISOTP20**.
4. **Open PhantomLOG (Find my dongle) or Simos.app and connect while the countdown runs.** There's no pairing in your phone's Bluetooth settings; pick it in the app. If the minute runs out first, the screen says **Locked** and the dongle disappears from the app's list: **hold KEY for 2 seconds** to open it for another minute.
5. **Check the screen.** When it works, it says **Connected** in green.

To see what the buttons do, see [Choosing a mode](#choosing-a-mode). If you just let go of the button when you see the screen you want, you will not need the timings.

Do not connect the dongle to a computer over USB while it is plugged into a car. USB is for bench use only.

**The two buttons:** **BOOT** (left) and **KEY** (right). Tap BOOT for the Details page; hold it for the menu (pair the dash, update, demo mode). Hold KEY for 2 seconds to let an app connect, or 5 seconds for the Help screen.

**Support pages.** If I ask you for them when you report a problem: tap **BOOT five times quickly**. Three pages titled **Support** show the link, the bus and the firmware; tap on past the last one to get back home.

**Reading the first Support page:**

| Row | What it means |
|---|---|
| **MTU, INTERVAL** | The Bluetooth link to your phone: the packet size, and how often the phone and dongle talk (a smaller interval is faster; green is good). **no link** and **--** mean no app is connected. |
| **STREAM** | **ON** with a number means the app is logging and that many readings a second are being sent to it. |
| **DASH** | The link to the PhantomDASH (see [The PhantomDASH](#the-phantomdash)). |
| **CAN** | The car's bus. **OK** is healthy. **T** and **R** count transmit and receive errors on the bus; they should be at or near 0. |
| **ECU, TCU** | How long the engine and transmission computers took to answer the last request, once they have been asked something. |
| **ISO-TP ERR** | Replies that arrived damaged or late. A few over a long session is normal; a number climbing fast is worth telling me about. |
| **HEAP, FLASH LOG** | Memory in use and the dongle's own log. Only useful when you send a log (see [Sending a log](#sending-a-log)). |
| **RX, TX** | Frames received from and sent to the car. |

## Choosing a mode

The dongle has two buttons: **BOOT** and **KEY**. For the menu, hold **BOOT**. You do not need to count seconds: the screen shows what will happen when you let go, so
release when you see what you want. The times below are only a guide.

| Hold BOOT for | The screen offers | What happens |
|---|---|---|
| a quick tap | | switches between the home screen and the Details page (five quick taps: the Support pages) |
| about 3.5 to 6.5 seconds | **Let go to Pair dash** | opens a pairing window for the PhantomDASH, no restart (see [The PhantomDASH](#the-phantomdash)) |
| about 6.5 to 8 seconds | **Let go to Update** | firmware update mode |
| about 8 to 9.5 seconds | **Let go for Demo mode** | no car needed (see below) |
| 9.5 seconds or more | **Let go to Cancel** | restarts as it was |

**Connect your app.** After the 3-second start-up animation the dongle shows **Connect your app** with a one-minute
countdown and the Bluetooth name. Connect your app while it counts down. It goes away
as soon as something connects, when the minute is up, or when you press any button. Bluetooth stops accepting new
connections when the minute ends (the screen says **Locked**); **hold KEY for 2 seconds** to open it for another minute.
Bluetooth has no password, so the screen shows only the name.

**Help screen.** Hold **KEY** for 5 seconds to show a QR code that opens this page, along with the firmware date. Any button closes it.

Demo mode and Update last for one session only: unplug the dongle and plug it back in to go back to normal.

**Try it without a car.** Hold BOOT for about 8.5 seconds and let go on **Demo mode**. The dongle then runs against
simulated control units (an engine, a transmission, a gateway and an ABS module), so you can try an
app without a car. Nothing is sent on a car's CAN bus.

## Simos mode

The dongle's normal mode. It appears over Bluetooth as **BLE_TO_ISOTP20**.

1. Open Simos.app and choose the dongle in its Bluetooth device list.
2. Connect. The screen shows **Connected**; the Details page shows whether the ECU and TCU are answering.
3. Use the app as normal: ECU info, logging and flashing.

For flashing, keep the car in ignition on with the engine off, and make sure the car's battery and your phone or laptop are well
charged.

Compatibility notes:

* **Simos.app** works with both the engine control unit (ECU) and the transmission control unit (TCU).
* **PhantomLOG** logs the ECU and the TCU together, or the Haldex unit on its own.

## The PhantomDASH

For the PhantomDASH digital dash, a separate product. There is no separate mode for it: Simos mode serves the dash whenever no phone app is connected, and also while PhantomLOG logs. The dongle only reads: it asks the car for the values the dash wants and sends the raw answers over an encrypted ESP-NOW radio link.

* **Pairing, once:** close any phone app, hold **BOOT** until the screen says **Let go to Pair dash** (about 4 seconds) and let go. Then tap **Pair** on the dash's phone page. Both show the same six-digit code: if they match, confirm on the phone and press **KEY** (right) on the dongle; if not, press **BOOT** (left). Arrows on the dongle's screen point at the two buttons. There's nothing to type, and the keys are kept for next time. With no dash paired, the dongle doesn't start its radio link at all.
* **Every day:** the dash shows live values as soon as the car is awake. The home screen's **Dash** line says **live** while it's serving the dash.
* **While PhantomLOG logs:** the dash stays live. The dongle fills it from the answers PhantomLOG is already getting, so it asks the car for nothing extra and your logging rate doesn't change. The dash and PhantomLOG need to read the car the same way (HSL or mode 22); if they don't, PhantomLOG tells you once how to match them.
* **When you connect Simos.app, or start a flash:** the dongle hands the car to the app at once. It switches its dash radio off completely (the app gets the dongle's full memory and attention), and the dash shows **APP CONNECTED**. About 2 seconds after the app disconnects the dash link comes back by itself.
* **Lists:** the dongle carries no value lists. The names, scalings and gauges live on the dash; the dongle only asks the car for the identifiers the dash subscribes to and passes the raw answers back. Mode 22 lists and HSL lists (the engine computer's high-speed logging, which needs a tune with the HSL patch) both work.

## Auto sleep

The OBD-II port has power all the time, so to avoid draining the car's battery the dongle goes into a low-power sleep after **3 minutes**
with no CAN traffic, no connected phone, app or paired dash, and no button presses. Driving the car, unlocking it, connecting an app or pressing BOOT wakes it. If something merely stirred the car's network and nothing
connects, the dongle goes back to sleep after about 30 seconds instead of staying awake for the full 3 minutes. It does
not sleep while connected over USB, or in Demo mode or Update.

A phone that stays connected keeps the dongle awake, even with the app in the background: close the app (or turn off the phone's Bluetooth) when you are done.

**Fixed:** in one parked car the dongle used to stay awake for hours because the car's network kept sending a status frame after the dongle went to sleep. The firmware now holds the dongle's CAN transmit line quiet through sleep, and in that car it now goes to sleep and stays asleep.

Sleep lowers the dongle's power use but does not turn it off completely. Idle with no data and the screen off, it draws about **30 to 35 mA** while awake (the 3 minutes before sleep) and about **5 to 6 mA** asleep. That is roughly 0.14 Ah a day asleep, and about 0.8 Ah a day if it stays awake. It is safe to leave plugged in on a car you drive every day, even if it sits parked for a week; a week asleep uses about 1 Ah.

## Updating the firmware

You can update over Wi-Fi without any cable.

**The easy way, with PhantomLOG:** in the app, tap the dongle's **⋮** menu (or **Update PhantomCAN** before connecting), then **Check for updates**. It downloads the update over your normal internet. Then hold **BOOT** on the dongle until it says **Let go to Update**, let go, and tap **Scan QR & install firmware** in the app. The app joins the dongle's Wi-Fi and sends the update by itself.

**Without the app:**

1. On your phone, download `phantomcan-dongle.bin` from the newest [release](../../releases) first (hold **KEY** for 5 seconds on the dongle for the Help screen's QR code that opens this page). The dongle's network has no internet.
2. Hold BOOT for about 7 seconds and let go on **Update**.
3. Scan the QR code on the dongle's screen with the phone's camera to join its Wi-Fi, or join by hand: the network shown (**PhantomCAN-** followed by four characters that tell dongles
   apart) and enter the password shown there. The password is new every time.
4. Open `http://192.168.4.1` in a browser (if the phone says "connected without internet", tap the network's **Manage router** or similar link), tap **Choose the update file** and pick `phantomcan-dongle.bin`. The upload starts at once. Compare the file's SHA-256 with the `SHA256SUMS` file in the
   release if you want to check the download.
5. The dongle restarts by itself. **Wait about 30 seconds before unplugging it.** It checks the new firmware as it starts, and goes back to
   the previous version automatically if the new one does not start properly.

## Sending a log

If something did not work, the dongle's log shows what happened. It keeps its last 24 starts (each drive, and each wake from sleep, is a start).

1. Leave the dongle as it is after the problem (do not update it first).
2. Start **Update** and join its Wi-Fi as in steps 2 and 3 of [Updating the firmware](#updating-the-firmware).
3. Open `http://192.168.4.1` and tap **Download the log**. The phone saves `phantomcan-log.txt`.
4. Open a new issue under this page's **Issues** tab, attach the file and say what you did, what happened and roughly when. Wi-Fi passwords in the log are replaced by stars.

The dongle restarts by itself after 10 minutes if no update is sent, or unplug it and plug it back in.

## Troubleshooting

| Problem | Try this |
|---|---|
| The page at 192.168.4.1 does not open | Turn off mobile data while you are on the dongle's Wi-Fi, and type the address in full with `http://` (not `https://`). |
| The dongle doesn't show in the app | If the screen says **Locked**, hold **KEY** for 2 seconds to open Bluetooth for another minute. Also make sure no other phone is connected to it, or unplug it and plug it back in, then look for **BLE_TO_ISOTP20**. |
| The screen says **Turn the ignition on**, or nothing answers | Turn the ignition on and wait a few seconds. Some cars need the engine running before the OBD port wakes. |
| The screen says **No car** in red | The dongle can't hear the car's network. Unplug it and push it firmly into the port. |
| The app connects but nothing logs | Check the screen says **Connected** and the Details page shows the ECU **answering**. Make sure the ignition is on. Unplug the dongle, plug it back in and reconnect. |
| The screen is dark | It switches off after a while. Press BOOT to wake it. |
| The dongle never goes to sleep, or the dash keeps showing **APP CONNECTED** | A phone app is still connected, often Simos.app left open in the background. Close it or turn off the phone's Bluetooth. |
| The dongle does not respond after an update | Wait 30 seconds. If it is still unresponsive, unplug it and plug it back in; it starts the previous firmware if the new one failed. |

## Specifications

| | |
|---|---|
| Connection to the car | OBD-II port, CAN at 500 kbit/s (11-bit) |
| Power | 12 V from the OBD-II port. About 75 mA with the screen on and 35 mA with it off, awake and idle; about 6 mA asleep |
| Wireless | Bluetooth LE, a 2.4 GHz Wi-Fi access point (WPA2, update mode only) and an encrypted ESP-NOW link to the PhantomDASH |
| USB | USB-C, for bench use |
| Display | 1.9 inch color screen, 170 x 320 |
| Controls | BOOT and KEY buttons |
| Modes | Normal (Simos.app and PhantomLOG, and it feeds the PhantomDASH), plus Demo mode and Update |
| Protocols | ISO-TP (ISO 15765-2), UDS (ISO 14229) |

## Safety and legal

* Anything that writes to a control unit (including flashing) can damage it or void a warranty. Use the dongle on your own vehicle and at your own risk. Keep the battery
  charged and the ignition on, with the engine off, during flashing.
* **Do not connect USB to a computer while the dongle is in the car.**
* The Bluetooth connection cannot have a password (the apps do not support one), so the dongle limits when it accepts connections. In
  Simos mode it takes new Bluetooth connections for **one minute** after it starts and after every button press, then stops
  advertising and the screen shows **Locked**. Hold **KEY** for 2 seconds to open it for another minute. While the dongle is plugged into a computer over
  USB (desk use), Bluetooth never locks. An app that is already connected is never cut
  off, and the minute starts again when it disconnects. The Wi-Fi update network uses a new password each time, shown on the dongle's screen. Unplug the
  dongle when you are not using it.
* Modifying a vehicle's emissions equipment or its emissions-related software can be illegal for road use where you live. This dongle only
  reports what a control unit says; you are responsible for complying with local law.
* Volkswagen, Audi, Golf, GTI, Bluetooth and the other names used here belong to their owners. This product is not affiliated with or
  endorsed by them. PhantomCAN and Ghostwerks are names of this product and its maker. Simos.app is a separate product by its own developer. PhantomCAN is built to be used with it; it is not made, sponsored, endorsed or supported by them.

## Credits and licenses

PhantomCAN is made by Ghostwerks. The firmware is provided as ready-to-install files on the [Releases](../../releases) page, for use on PhantomCAN dongles.

It is built on open-source work, used under the licenses below, and the authors' notices are kept here as those licenses require:

* The Bluetooth and ISO-TP bridge it grew from, [esp32-isotp-ble-bridge](https://github.com/bri3d/esp32-isotp-ble-bridge) by Brian Ledbetter (bri3d), and its
  [fork](https://github.com/Switchleg1/esp32-isotp-ble-bridge) by Switchleg1 (MIT license).
* [isotp-c](https://github.com/lishen2/isotp-c) by Shen Li (MIT license).
* [QR Code generator library](https://www.nayuki.io/page/qr-code-generator-library) by Project Nayuki (MIT license; its notice is kept at the top of `main/qrcodegen.c`), used for the Wi-Fi code on the update screen.
* [Fira Sans](https://github.com/mozilla/Fira) by Mozilla, Telefonica, Carrois Corporate and bBox Type (SIL Open Font License 1.1, notice below), used for all text on the screen.
* [ESP-IDF](https://github.com/espressif/esp-idf) by Espressif Systems and the open-source components it includes, under their own licenses
  (mostly Apache 2.0, see [its license page](https://github.com/espressif/esp-idf/blob/master/LICENSE)).

<details>
<summary>MIT license notices (esp32-isotp-ble-bridge and isotp-c)</summary>

```
MIT License

Copyright (c) 2021 Brian Ledbetter

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

isotp-c, https://github.com/lishen2/isotp-c

MIT License

Copyright (c) 2019 Shen Li & Co-Operators

(The permission and warranty text is the same as above.)
```

</details>

<details>
<summary>SIL Open Font License notice (Fira Sans)</summary>

```
Digitized data copyright 2012-2018: The Mozilla Foundation, Telefonica S.A., Carrois Corporate GbR and bBox Type GmbH.

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
http://scripts.sil.org/OFL

-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

</details>
