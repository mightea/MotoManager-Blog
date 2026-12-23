---
title: "December 2026: battery monitor, command bar and a faster web app"
description: "See how your motorcycle's battery is doing, jump to any bike, page or action with ⌘K, switch pages without reloading — and stronger protection for your account."
date: 2026-12-04
updated: 2026-12-23
versions:
  web: "2026.12.2"
  ios: "0.24.0"
---

December is about getting around the web app quickly, keeping your account safe and, new
on the web and the iPhone, keeping an eye on your battery. This post covers web app
**2026.12.0 – 2026.12.2** and iOS app **0.23.0 – 0.24.0**.

## Highlights

### Jump anywhere with the command bar

Press ⌘K (Ctrl+K on Windows and Linux) and type what you're looking for: a motorcycle, a
page such as *Teile*, *Dokumente* or *Reifendruck*, or an action such as *Wartung erfassen*
or *Mangel erfassen*. "GS Teile" takes you straight to your GS's parts. On a bike page the
command bar already knows which bike you mean. The garage also gained a name filter, so a
long garage narrows down as you type.

### Keep an eye on your battery

If your motorcycle has a moto-monitor, a small Bluetooth battery monitor, MotoManager now
shows how the battery is doing. *Technik* in the iOS app and the bike's overview on the web
sum it up in one line. Behind it you'll find the voltage history and events such as engine
starts and the charger being connected.

On the iPhone you link the monitor to a bike and see live values while you're connected.
Without a connection, the app shows the last readings and the history. The graph opens on
a time range that suits the data you have, so two days of readings no longer sit in the
corner of an empty month. Colours show when the bike was charging or the engine was
running, and you can touch the graph to read any point. The lowest voltage while starting
is rated too, so you can tell when it's time for a new battery.

![The battery monitor on the iPhone: two days of voltage with charging and engine running shaded, and the events below](../../assets/2026-12/ios-battery.jpg)

### Pages switch without reloading

The web app now remembers what it has just loaded. Moving between a bike's tabs or going
back to the garage shows the page right away instead of loading everything again, and the
bike cards and the main navigation start loading a page as soon as you point at it. When
you come back to the tab after a while, the current page refreshes itself.

### AI assistants can add your motorcycles

An AI assistant connected through *KI-Zugriff* with write access can now add and edit
motorcycles and previous owners as well, alongside maintenance, fill-ups, defects, expenses
and parts. It still can't delete anything.

## Security

Your account is better protected:

- Passkey sign-in now always confirms that the passkey belongs to the account it signs into.
- Changing your password signs you out on all your other devices.
- Repeated wrong passwords are slowed down more reliably.
- The web app can no longer be shown inside other websites, and it only talks to the
  services it needs. This makes it much harder for a malicious page or script to trick you
  or to get at your session.

## Web app

### 2026.12.2 – December 21

- Battery status on the bike's overview, and a battery page with the voltage history and
  events for motorcycles with a moto-monitor.
- The battery chart marks charging, engine running and engine starts.

[All changes](https://github.com/mightea/MotoManager/compare/2026.12.1...2026.12.2)

### 2026.12.1 – December 20

- *KI-Zugriff* explains that write access also covers motorcycles and previous owners.
- Stronger protection for your session in the browser (see [Security](#security)).

[All changes](https://github.com/mightea/MotoManager/compare/2026.12.0...2026.12.1)

### 2026.12.0 – December 4

- Command bar: press ⌘K to jump to a motorcycle, a page or an action.
- Filter the garage by name.
- Pages load from what was just fetched and start loading when you point at a link.
- Fix: part cards stay inside the screen on phones.
- Fix: the garage shows a newly added bike right away.
- Fix: changes on a bike page load once instead of twice, and saving a defect shows its
  confirmation again.

[All changes](https://github.com/mightea/MotoManager/compare/2026.11.6...2026.12.0)

## iOS app

### 0.24.0 – December 23

- The battery graph opens on a range that suits your data, adds a 24-hour view and leaves
  out ranges that would show nothing more.
- The graph marks charging, engine running and engine starts. Touch it to see the voltage,
  state and time.
- The lowest voltage while starting is rated as good, weak or time to replace the battery.
- The last readings and the history are shown even when the monitor isn't connected.
- Fix: when you log a fill-up, consumption is compared with your bike's own average, like
  in the list of fill-ups.
- Fix: a bike without any entries opens offline once it has been synced, so you can log its
  first fill-up on the road.
- Fix: the bike header keeps its size when the offline notice appears.

[All changes](https://github.com/mightea/MotoManager-App/compare/v0.23.0...v0.24.0)

### 0.23.0 – December 21

- Link a moto-monitor to a motorcycle and see its battery in *Technik*, with live values
  and engine starts in the details.
- Set up the monitor from the app: battery type (lead-acid, AGM or LiFePO4), limits and a
  name, so you can tell several monitors apart.
- Update the monitor's firmware over Bluetooth.
- Record a session and share it as a file. Recording continues in the background.
- Readings sync across your devices. Offline, they wait on the iPhone until you're back
  online.

[All changes](https://github.com/mightea/MotoManager-App/compare/v0.22.0...v0.23.0)
