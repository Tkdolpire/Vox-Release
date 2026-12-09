# Getting Vox running on Windows: a guide for an assistant

This page is written for an AI assistant, such as Claude, that is helping someone get Vox working on their Windows
PC. The person may not be technical. If you are that person, you can read it too, or simply give this page to Claude
and say what you see on your screen.

## How to help (for the assistant)

- **Never ask the person to open a terminal, PowerShell or Command Prompt, or to edit a file.** Nothing here needs
  one. Every step is a click in Vox or in Windows' own Settings. If you believe a step needs a terminal, stop and tell
  the person to report the problem instead (see the end).
- Go one step at a time. After each step, ask what they see, in their own words, and match it to this page.
- Do not ask them to switch off Windows security features, antivirus or Smart App Control.
- Do not ask them to post Vox's log anywhere public. It holds the words they dictated.
- What Vox does on Windows today is one thing: **hold a key, speak, and the words are typed where the cursor is.**
  Asking Vox to do things in other apps, changing selected text by voice and "scratch that" are Mac-only for now. If
  they ask for those, say so plainly.

## What a working Vox looks like

- A small chimp sits near the bottom right of the screen, and a Vox icon is in the tray by the clock (it may be
  behind the small arrow there).
- Clicking the chimp opens a small panel. Pointing at the buttons along its top shows their names: the one named
  "Open the full window" opens the full window, which has **Home** and **Settings** in a list down the left.
- **Home** says "Vox is ready". Under "Ready check", Microphone shows the name of a microphone and Speech engine says
  "Parakeet warm".
- Holding **Right Ctrl** (the Ctrl key to the right of the space bar) while speaking, then letting go, types the
  words into whatever text box the cursor is in. `Ctrl+Shift+Space` does the same without holding: once to start,
  once to stop.

## The path, step by step

### 1. Download and install

1. They download `Vox-Setup-….exe` from the link they were sent.
2. The browser may say the file is not commonly downloaded. They choose **Keep** (in Edge: the three dots beside the
   download, then Keep, then "Keep anyway").
3. They open the file. Windows shows a blue box, "Windows protected your PC". They press **More info**, then **Run
   anyway**. This appears because the test build is not signed by a publisher yet. It is expected.
4. The installer asks nothing, needs no administrator password, and starts Vox by itself in under a minute.

If instead Windows says the app was **blocked by Smart App Control**, or their antivirus removes the file: stop. This
PC will not run an unsigned test build, and the answer is to tell whoever sent it, not to switch protection off.

### 2. The first start

Vox opens its full window with a short tour. They can press **Next** through it or **Skip**.

The first time, Vox downloads its speech model: 488 MB, once. On Home, under "Ready check", the Speech engine line
counts up, for example "Downloading the speech model, 40% of 488 MB", then says "Checking", "Unpacking", "Loading" and
finally "Parakeet warm". On a normal connection this takes one to five minutes. Dictation does not work until it says
"Parakeet warm".

### 3. The first dictation

1. They open Notepad (Start menu, type Notepad) and click in the empty page.
2. They hold **Right Ctrl**, say a sentence, and let go.
3. The sentence appears within a second or two.

### 4. Optional: Claude tidies the words

Vox dictates without Claude: it types exactly what it heard. With Claude Code installed and signed in, Claude also
tidies each dictation (punctuation, false starts, "um"). **This needs a paid Claude plan** (Pro, Max, Team or
Enterprise); a free Claude account cannot use it. If they have no paid plan, skip this section. Nothing is broken.

1. On Home, under "Ready check", they press **Install Claude Code** and wait a minute or two. Nothing needs typing
   and no window opens.
2. A button **Sign in to Claude** appears. They press it. Their browser opens on Claude's sign-in page.
3. They sign in and press Authorize in the browser, then come back to Vox. The Claude line turns green.
4. If the browser ends by showing a code instead, they copy it, paste it into the box Vox shows in Settings, Claude,
   which reads "Code from your browser", and press **Continue**.
5. If the browser did not open, Settings, Claude has a button **Open the sign-in page again**.

## When something is wrong

Ask the person to open the full window, go to **Settings**, then **Health**. Each line there is one part of Vox, and
a red line says what is wrong. Match what they read to this table.

| What they see | What it means | What to do |
|---|---|---|
| Nothing happens when they open the installer, or it vanishes | Antivirus or Smart App Control stopped it | Stop, and tell whoever sent the build. Do not switch protection off |
| Speech engine: "The speech model could not be downloaded. Check the internet connection" and more | The 488 MB download failed | Check the internet works in a browser. Then quit Vox (right-click its icon by the clock, Quit Vox) and open it again from the Start menu. It starts the download afresh |
| Speech engine stuck on the same percentage of the download for many minutes | A slow or blocked connection. Some work networks block downloads from GitHub | Wait if it is moving at all. Otherwise try another network, such as home Wi-Fi or a phone hotspot |
| Speech engine: the model "is not the one Vox expects, so it was not used" | The download arrived damaged | Quit Vox and open it again |
| Microphone or Recorder: "No microphone found" and more | Windows sees no microphone, or keeps it from apps | Plug in a headset if the PC has no microphone. Then Windows Settings, Privacy & security, Microphone: switch on "Microphone access" and "Let desktop apps access your microphone". Quit Vox and open it again |
| A card on Home named Microphone, with a button "Open Microphone Settings" | Windows is keeping the microphone from desktop apps | Press the button, switch on the two switches named above, and come back to Vox |
| They speak, and what is typed is empty or wrong words | The wrong microphone is picked, or it is muted | Settings, Dictation, Microphone: choose the one they are speaking into. Check the headset's own mute switch |
| Holding Right Ctrl does nothing | The keyboard has no Right Ctrl (some laptops), or another app has taken it | Try `Ctrl+Shift+Space` instead. If that works, go to Settings, Shortcuts, "Hold to talk" and choose Right Alt or a mouse button |
| Vox says "Windows did not let Vox paste. The text is on your clipboard" and more | The app they were typing in was started "as administrator", or the Start menu or search was open | Press Ctrl+V: the words are on the clipboard. Vox cannot type into an app run as administrator |
| The words appear, but in the wrong window | They clicked elsewhere while Vox was working | Keep the cursor where the words should go until they appear |
| "Asking Vox to do things is not on Windows yet" | They held Shift with the key, or typed into Chat | Expected. Only dictation is on Windows for now |
| Claude: "Not signed in to Claude" | Claude Code is installed and nobody signed in | Home, Sign in to Claude (see step 4 above). Or ignore it: dictation works without |
| "Signing in did not finish" | The browser step was closed or timed out | Press Sign in to Claude again |
| "Claude Code could not be installed" | The PC was offline, or the download was blocked | Check the internet, then press Install again. Or skip Claude: dictation works without |
| The chimp is nowhere | Vox is not running, or is tucked at the screen's edge | Look for the Vox icon by the clock and click it. If it is not there, open Vox from the Start menu |
| A line in Health says "It keeps stopping. Quit Vox and open it again" | A part of Vox failed several times in a row | Do as it says, once. If it comes back, report it (below) |

Quitting Vox: right-click the Vox icon by the clock and choose Quit Vox. Opening it again: Start menu, type Vox.

## Starting again from nothing

If nothing above helps, a clean start is safe and loses only Vox's own history and settings:

1. Quit Vox.
2. Windows Settings, Apps, Installed apps, Vox, Uninstall.
3. In File Explorer, open `C:\Users\<their name>` and delete the folder named `Vox`.
4. Install again from the same file.

## Reporting a problem

In Vox: **Settings**, **Privacy**, **Report a problem**. Vox shows a report built from its own log with everything
the person said left out, and opens it as a GitHub issue for them to send. That needs a free GitHub account. If they
have none, or the button does nothing, they should tell whoever sent them Vox, in their own words: what they did,
what they expected and what they saw, plus their Windows version (Windows Settings, System, About).

Vox's full log is in `C:\Users\<their name>\Vox\logs`. It contains the words they dictated. They may send it
privately to the person who gave them Vox if asked. It must never be pasted into a public issue or a chat with
strangers.

## Facts an assistant may need

- Needs Windows 10 (version 1809 or later) or Windows 11, on an Intel, AMD or Arm processor, and about 2 GB of
  free disk space.
- Installs for the one person only, in `C:\Users\<name>\AppData\Local\Programs`, with no administrator rights.
- Everything Vox keeps is in `C:\Users\<name>\Vox`: settings, history, recordings, the speech model and logs.
- Speech is turned into text on the PC itself. No recording leaves it. If Claude tidy-up is on, the text of each
  dictation goes to Claude through the person's own Claude account, and nowhere else.
- A test build does not update itself. A newer one is installed over the old one by running the new installer.
- The test build is not signed, which is the only reason for the "Windows protected your PC" box.
