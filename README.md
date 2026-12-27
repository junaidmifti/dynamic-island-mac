# Dynamic Island for Mac

A free macOS app that turns the MacBook notch into a Dynamic Island, with music controls, a timer, alarms, earbud battery and Mac stats. It's small, private and works offline.

**[Download the latest version](https://github.com/junaidmifti/dynamic-island-mac/releases/latest)**

## About this project

This is just a fun project I made for my own use. If you like it, you're welcome to use it too.

I know there are better alternatives out there. I tried to make this one a bit more secure: it needs no internet access, and it uses only one small third-party component, for Now Playing.

If you find it any good, please [share your feedback](https://github.com/junaidmifti/dynamic-island-mac/issues). If people find it useful, I might open source the code.

## Screenshots

<table>
<tr>
<td align="center" valign="top"><img src="screenshots/closed-notch.png" width="420" alt="Closed notch with album artwork on the left and equalizer bars on the right"><br>Closed, while music plays</td>
<td align="center" valign="top"><img src="screenshots/now-playing.png" width="420" alt="Now Playing tab with song title, playback controls and progress bar"><br>Now Playing</td>
</tr>
<tr>
<td align="center" valign="top"><img src="screenshots/mac-stats.png" width="420" alt="Stats tab with CPU, memory, network, temperature, power and battery"><br>Mac stats and Keep Awake</td>
<td align="center" valign="top"><img src="screenshots/headphones.png" width="420" alt="Headphones tab with left, right and case battery levels"><br>Earbud battery</td>
</tr>
<tr>
<td align="center" valign="top"><img src="screenshots/timer.png" width="420" alt="Timer tab set to 25 minutes"><br>Timer</td>
<td align="center" valign="top"><img src="screenshots/alarms.png" width="420" alt="Alarms tab set to 7:00 AM"><br>Alarms</td>
</tr>
</table>

## What it does

- **Now Playing:** music and video from most apps, with controls, plus a line for a second app that is also playing. An eye button hides it from the notch, for example during a movie.
- **Timer and alarms**
- **Headphones:** connect and disconnect messages, with left, right and case battery for the soundcore P31i
- **Next meeting:** a countdown from 10 minutes before a calendar event
- **Downloads:** follows browser downloads (off until you turn it on)
- **File shelf:** drop files on the notch to keep them handy or AirDrop them
- **Mac stats:** CPU, memory, network, temperature, charging power and battery health
- **Keep Awake:** stops your Mac going to sleep for a while
- **Two looks:** classic black or Liquid Glass (macOS 26 or later)

## What you need

- A Mac with **Apple silicon** (M1 or later). Intel Macs are not supported.
- **macOS 15 or later.** It has only been tested on a MacBook Air M2 with macOS 27.2.1, so other Macs and versions may have problems.
- On a Mac without a notch it shows a floating pill instead. This is untested.

## How to install

1. Download `DynamicIsland-1.1.1.zip` from the [Releases page](https://github.com/junaidmifti/dynamic-island-mac/releases/latest) and double-click it to unzip.
2. Drag **DynamicIsland** into your **Applications** folder.
3. Open it. macOS will say it can't check the app for malware. Click **Done**, not *Move to Trash*.
4. Go to **System Settings > Privacy & Security**, scroll down, and click **Open Anyway** next to DynamicIsland. Confirm with your password.
5. Rest your pointer on the notch to open the island.
6. To start it automatically, click its menu bar icon, then **Settings… > Open at login**.

**Why the warning?** Apple only removes it for apps from paid developer accounts that Apple has scanned ("notarized"). This app has not been through that check. If you're not comfortable with that, please don't install it.

### Check your download (optional)

In Terminal, run:

```
shasum -a 256 ~/Downloads/DynamicIsland-1.1.1.zip
```

It should print:

```
9acaa41fb304fa8054d4eec7be6c9da771bc2b1279347b109b5a805b2243b48b
```

## Permissions

macOS asks before giving the app any of these. You can say no, and the rest of the app still works.

| Permission | Used for | When it's asked |
|---|---|---|
| **Bluetooth** | Headphone messages and earbud battery | First launch |
| **Calendars** | Next meeting. Events are only read, never changed. | First launch |
| **Downloads folder** | Following browser downloads | Only if you turn Downloads on |

It never asks for **Accessibility, Screen Recording, Camera, Microphone, Contacts, Location or Full Disk Access**. The orange microphone dot only reads whether a microphone is in use. It can't hear anything.

## Safety and privacy

- **Works offline.** It has no networking code: no accounts, analytics, ads or automatic updates.
- **Your information stays on your Mac.** Song titles, calendar events and file names are kept in memory and not saved. Only your settings and alarms are stored.
- **Protected against tampering.** It uses Apple's Hardened Runtime, which blocks other programs from injecting code into it.
- **The music helper is locked down.** Now Playing uses one open-source component, [mediaremote-adapter](https://github.com/ungive/mediaremote-adapter). The app checks its fingerprint before every start and refuses to run a changed copy. It runs in a sandbox with no internet, no saving files and no reading your home folder.

### Compared with open-source notch apps

I looked at the public project files of a few popular open-source notch apps in December 2026. They differ, so check the one you're considering.

| | This app | What I found in some of the others |
|---|---|---|
| Internet access | None | Used for updates and online features |
| Updates | You download them yourself | Built-in automatic updater |
| Outside code | One component | Around 8 to 16 packages |
| Special permissions built in | Calendars only | Also camera and control of other apps |

Fewer moving parts means fewer things that can go wrong. **But the others have real advantages too:**

- **Their code is public, so anyone can inspect it.** This app's source is not published, so you are trusting what this page says.
- At least one uses Apple's App Sandbox for the whole app. This app only sandboxes its music helper.
- They have many more users, and automatic updates deliver security fixes sooner.

### Check some of it yourself

```
# Special permissions built into the app: should list only calendars
codesign -d --entitlements - /Applications/DynamicIsland.app

# Open internet connections: should print nothing
lsof -nP -a -i -c DynamicIsland
```

## Known limits

- The playback buttons control the app macOS treats as its current player. Another app that is playing is listed below it, and clicking it opens that app.
- A browser reports one video at a time, even with several tabs or windows playing.
- Now Playing, temperatures and earbud battery use unofficial methods, so a macOS or earbud update could break them.
- Alarms can't wake a sleeping Mac. Don't rely on them for anything important.

## How to remove it

Turn off **Open at login** in Settings, choose **Quit** from the menu bar icon, then drag the app from Applications to the Trash.

## Terms

Free to download and use, at home or at work, with no warranty. You may not sell it, modify it or re-upload it without permission; please share the link to this page instead. See [LICENSE.txt](LICENSE.txt).

The source code is not published. The media component is open source under the BSD 3-Clause License, included in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Not made or endorsed by Apple. Dynamic Island, Mac and macOS are trademarks of Apple Inc.
