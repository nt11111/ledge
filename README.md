<p align="center"><img src="icon.png" width="128" alt="Ledge app icon"></p>

<h1 align="center">Ledge</h1>

<p align="center">Your MacBook's notch, turned into a little workstation.</p>

<p align="center"><a href="https://github.com/nt11111/ledge/releases/latest"><b>Download the latest version</b></a></p>

Ledge sits in the notch at the top of your screen and stays out of the way until you need it. Rest your pointer on the notch and a panel drops down with four tabs: Home, Present, Ask and Shelf. Between them they hold:

- **Home:** your next meeting, your music and a timer, side by side.
- **Prompter:** a teleprompter only you can see. It scrolls by itself, follows your voice as you read, or shows your Keynote and PowerPoint presenter notes during a slideshow. A speaking coach shows your pace and filler words.
- **Shelf:** drag files onto the notch to keep them for later. New screenshots can land there too, and you can AirDrop from it.
- **Clipboard:** the last things you copied, ready to paste again.
- **Music:** play, pause and skip in Music or Spotify, with the album cover.
- **Pop-outs:** the notch stretches out for a moment when you plug in the charger, change the volume or connect AirPods, and shows a dot while an app uses your microphone or camera.
- **Lock screen widgets:** music with its controls, a running timer and your battery, right on the lock screen.
- **Ask:** chat with Claude from the notch using your own Anthropic API key. Press ⌃⌥A to ask about what's on your screen. During a call, Ledge can listen, spot questions people ask you, and show a short suggested answer in large text, using what you've told it about yourself. Ask for a shorter version, an example or a different answer with one click.
- **Timer, Meetings, Mirror and Claude Code:** countdowns, your next meeting with a Join and listen button that opens the call and starts Ask listening, a quick camera check, and a heads-up when a Claude Code session needs you.

No Ledge account and no tracking. Only Ask, which needs your own API key, sends anything to Claude.

## Installing

Ledge needs macOS 14 or later. It works best on a MacBook with a notch, but runs on any Mac.

1. **Download** `Ledge-1.1.dmg` from the [latest release](https://github.com/nt11111/ledge/releases/latest). It's under "Assets".
2. **Install:** open the downloaded file and drag **Ledge** onto the **Applications** folder in the same window.
3. **Open it once:** double-click Ledge in Applications. macOS will say it can't verify that Ledge is free of malware. That's because Ledge isn't registered with Apple yet, not because something is wrong. Click **Done**, not Move to Trash.
4. **Allow it:** open **System Settings › Privacy & Security** and scroll down to the Security section. Next to the message about Ledge, click **Open Anyway**, then **Open Anyway** again, and enter your Mac password or use Touch ID.
   - On macOS 14 (Sonoma) you can instead right-click Ledge in Applications, choose **Open**, then click **Open**.
5. **You're in:** a short welcome guide explains the basics. After that, Ledge lives in the menu bar (look for a small L icon) and doesn't appear in the Dock.

## Using it

- Rest your pointer on the notch, or swipe down on it with two fingers, to open the panel.
- Switch with the four tabs on the left, or swipe sideways with two fingers.
- Drag files onto the notch to keep them on the shelf.
- Open Settings from the L icon in the menu bar. If the icon is hidden behind the notch, open Ledge again from Applications or Spotlight and Settings appears. You can turn off any tool you don't use.

**Permissions.** Ledge asks for the microphone, calendar, camera and so on only when you first use a feature that needs them. Sound, your calendar and your camera picture never leave your Mac. If you use Ask, the text of your questions and meetings goes to Anthropic, as explained under Privacy.

**Updates.** When a new version comes out, a dot appears on the L icon in the menu bar. Click it and download the new version. Quit Ledge (from the L icon or Settings › About), then drag the new one into Applications, choosing **Replace**. Your settings and shelf are kept. Each new version needs the Open Anyway step once.

**Removing it.** Quit Ledge from its menu bar icon (or from Settings › About), then drag it from Applications to the Trash.

## Privacy

Ledge has no accounts, analytics or tracking. It goes online by itself for two things: downloading Spotify album covers from Spotify, and checking this page once a day for a newer version (you can turn that off in Settings › About). If you use Ask, your questions (plus any screenshot you send, and the About you and meeting notes you've written) go straight from your Mac to Anthropic with your own API key. Meeting audio is turned into text on your Mac and never recorded or uploaded; while Ledge is listening, what the other people say is sent as text with the last few minutes of transcript, so Claude can spot questions. Some places require everyone on a call to agree before it's transcribed, so check the rules where you are.
