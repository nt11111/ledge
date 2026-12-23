<p align="center"><img src="icon.png" width="128" alt="Tinfish app icon"></p>

<h1 align="center">Tinfish</h1>

<p align="center">Your MacBook's notch, turned into a little workstation.</p>

<p align="center"><a href="https://github.com/nt11111/tinfish/releases/latest"><b>Download Tinfish for macOS</b></a></p>

Tinfish lives in the notch at the top of your screen. Rest your pointer on the notch and Marlin peeks out with one line about what's going on. Click, and the panel opens with your meetings, music, notes, files and Marlin, your AI assistant.

![Marlin peeking out of the notch with the next meeting and a Join button](screenshots/peek.png)

**Tinfish used to be called Ledge.** If you have Ledge, see [Moving from Ledge](#moving-from-ledge).

## Five tabs

Screenshots from Tinfish 1.1 using sample meetings, messages and files.

### Today

![Today tab with music, the next meeting, Claude usage and a focus timer](screenshots/today.png)

- Your next meeting shows in large numbers, with a **Join now** button. The ear button beside it joins the call and has Marlin listen.
- Control music from supported apps, including Apple Music, Spotify and browser media. Optional synced lyrics and Apple Music Up Next are available.
- Start a timer and watch Marlin swim toward the hook as it runs down.
- Click a tile to open the full tool, or drag the panel's corner to change its size. The tiles rearrange to fit.

### Meeting Helper

![Meeting Helper showing the Prompter, speaker feedback and Keep Awake](screenshots/meeting-helper.png)

- **Prompter** follows your voice, scrolls on its own or lets you scroll by hand. It also reads your Keynote and PowerPoint slide notes and shows speaking feedback.
- **Mirror** lets you check your camera before a call.
- The **Listen & Ask** ear button in the Prompter opens Marlin and starts meeting listening when configured. You can return to the Prompter without clearing your chat with Marlin.

### Marlin

Marlin is the AI assistant: a marlin with a mullet, powered by Claude.

![Marlin tab showing a sample conversation and the Listen and Ask button](screenshots/marlin.png)

- Chat with Marlin from the notch using your own Anthropic API key. Add it in Settings › Marlin.
- Press **⌃⌥A** to ask about what's on your screen, or use the screenshot button beside the chat field.
- Use **Listen & Ask** during a call to transcribe the audio on your Mac and get suggested answers to questions. Shorten an answer, ask for an example or request another version with one click.
- The Marlin tab and the Prompter's ear button share the same chat, draft, answer history and listening session.

![Shared live meeting assistant opened from the Prompter with a suggested answer](screenshots/listen-and-ask.png)

### Shelf

![Shelf tab displaying recent downloads and stored files](screenshots/shelf.png)

- Drag files to the notch and drop them on an action. Pictures convert to JPG, PNG, HEIC or PDF, videos to MP4, and sound to M4A or WAV. You can also merge PDFs, shrink files, make a zip or send them with AirDrop.
- Results land on the shelf and your originals stay as they were. Right-click a file on the shelf for the same conversions.

![Dragging a photo to the notch shows tiles for converting, shrinking and zipping it](screenshots/file-actions.png)

- Drop files on **Shelf** to keep them for later. New screenshots can also appear here, and you can AirDrop files from the shelf.
- See recent downloads and their progress.
- Clipboard history sits beside your files, with recent text, images and copied files.

### Agents

![Agents tab with two sessions and usage limits for Claude and Codex](screenshots/agents.png)

- See which Claude Code and Codex sessions are working, finished or waiting for you.
- Check your usage and when your limits reset. Get a notice when an agent finishes a long task.
- Claude Code needs a one-time setup, explained in Settings › Claude Code.

## Things the notch does on its own

You don't have to open the panel for these. They're on from the start, and each one can be turned off in Settings › Panel.

**Slide to set a timer.** Slide two fingers sideways over the notch, like turning a dial, and lift to start. A thin line of light then runs around the notch as time passes.

![A dial under the notch set to 25 minutes](screenshots/timer-dial.png)

**Hold to talk.** Press and hold the notch, say "remind me to call Sam at four" or "timer for ten minutes", and let go. Your speech is turned into text on your Mac.

![Marlin hearing a reminder while the notch is held](screenshots/hold-to-talk.png)

**Smart copy.** Copy a date, a parcel number or a color, and one useful button drops out for four seconds. This needs clipboard history to be on.

![A copied dinner date with an Add to calendar button](screenshots/smart-copy.png)

**While you were away.** After ten minutes or more with the screen off or locked, the notch tells you once what changed.

![A welcome back summary with a finished session, a new file and the next meeting](screenshots/welcome-back.png)

**Marlin naps in Low Power Mode.** On battery in Low Power Mode, nothing in Tinfish moves and it checks things less often.

## Window layouts

![Window layouts in the notch with the right half highlighted](screenshots/window-layouts.png)

Drag a window to the notch and drop it on a layout: halves, thirds, two thirds, quarters or the whole screen. An outline shows where it will land. This is off until you turn on **Window layouts** in Settings › Panel, and macOS will ask you to allow Tinfish Helper under Accessibility.

With it on, these shortcuts move the front window:

- **⌃⌥⌘←** and **⌃⌥⌘→** for the left and right half
- **⌃⌥⌘↑** to fill the screen, and **⌃⌥⌘↓** to put the window back
- **⌃⌥⌘1** to **⌃⌥⌘4** for the corners

## Across the notch

- **Keep Awake** is available on every tab. The coffee cup at the top right keeps your Mac awake until you switch it off. You can also press ⌃⌥K.
- Mute or unmute your microphone from the top band, and pin the notch open with the pin button.
- Get pop-outs for charging, battery, volume, connected audio devices and brightness. Tinfish can also show accessory battery warnings, microphone or camera activity, and optional notification banners.
- View music, a timer and battery on your lock screen. Your next meeting can appear there if you turn it on.
- Use Tinfish on external monitors and Macs without a notch. The panel can follow your pointer between displays, and you can choose which tools appear.

## Installing

Tinfish 1.1 requires **macOS 14 or later on Apple silicon**. Transcribing both sides of a meeting requires macOS 26 or later.

1. Download [Tinfish-1.1.dmg](https://github.com/nt11111/tinfish/releases/download/v1.1/Tinfish-1.1.dmg).
2. Open the disk image and drag **Tinfish** into **Applications**.
3. Double-click Tinfish in Applications. If macOS blocks the launch, open **System Settings › Privacy & Security**, scroll to Security, and follow the **Open Anyway** prompt. Tinfish is locally signed and has yet to be notarized by Apple.
4. Follow the welcome guide. After setup, look for the small fish-in-a-tin icon in the menu bar.

## Moving from Ledge

1. Quit Ledge from its menu bar icon.
2. Drag Ledge from Applications to the Trash. The two apps share the same settings, so keep only one.
3. Install Tinfish as above. Your settings, shelf and saved API key carry over. macOS may ask you to allow some permissions again.

## Using Tinfish

- Rest your pointer at the notch and click to open the panel, or swipe down on it with two fingers. On a display without a notch, use the top center of the screen.
- Click a tab or swipe sideways with two fingers to move between tabs. Swipe up on the top band to close the panel.
- Drag files to the notch to convert them or add them to the shelf.
- Open Settings from the menu bar icon. If the icon is hidden, open Tinfish again from Applications or Spotlight.
- Run Capture Check in Settings before relying on the panel being hidden during a screen share.

**Updates.** Tinfish checks GitHub for new versions once a day. When a newer version is available, an indicator appears on the menu bar icon. Quit Tinfish before replacing it in Applications. For revisions that share the same version number, download the installer again manually.

**Removing Tinfish.** Quit it from the menu bar or Settings › About, then drag it from Applications to the Trash.

## Privacy

Tinfish has no accounts, analytics or tracking. Calendar data, camera images and clipboard history stay on your Mac. Speech recognition runs on your Mac. Reminders and events you ask for are added on your Mac. When you use Marlin, your questions, meeting transcript text, saved context and screenshots you choose to send go straight to Anthropic using your API key, which Tinfish stores in Keychain. If you turn on optional lyrics, song details are sent to LRCLIB. Tinfish also fetches Spotify artwork and checks GitHub for updates.

Tinfish Helper reads brightness and accessory battery levels on your Mac. Optional notification banners and window layouts require Accessibility permission. File conversions run on your Mac. Audio recordings are never uploaded to Anthropic. Check local recording consent rules before using meeting listening.

[Read the latest release notes](https://github.com/nt11111/tinfish/releases/latest)
