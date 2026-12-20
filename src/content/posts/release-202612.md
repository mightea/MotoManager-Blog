---
title: "December 2026: a command bar, a faster web app and safer sign-in"
description: "Jump to any bike, page or action with ⌘K, pages that switch without reloading, AI assistants that can add your motorcycles — and stronger protection for your account."
date: 2026-12-04
updated: 2026-12-20
versions:
  web: "2026.12.1"
---

December is about getting around the web app quickly and keeping your account safe. There
is no iOS release this month. This post covers web app **2026.12.0 – 2026.12.1**.

## Highlights

### Jump anywhere with the command bar

Press ⌘K (Ctrl+K on Windows and Linux) and type what you're looking for: a motorcycle, a
page such as *Teile*, *Dokumente* or *Reifendruck*, or an action such as *Wartung erfassen*
or *Mangel erfassen*. "GS Teile" takes you straight to your GS's parts. On a bike page the
command bar already knows which bike you mean. The garage also gained a name filter, so a
long garage narrows down as you type.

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
