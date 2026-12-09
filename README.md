# Vox

Vox is a voice-first desk assistant for macOS. It floats on your screen, types what you say into the app you are working in, and carries out tasks on your Mac when you ask.

- **Dictate.** Hold `Fn`, speak, let go. Your words are tidied and pasted where your cursor is.
- **Instruct.** Hold `Fn` + `Shift` and say what you want done. Vox opens apps, presses buttons, fills in fields and answers questions about what is on your screen.
- **Change it by voice.** Select some text, hold `Fn` + `Option` and say how to change it: "make this shorter", "more formal". Say "scratch that" to take the last dictation out again.
- **Translate.** Hold `Control` and `Fn` together and the bubble shows your languages. Scroll to one and let go: from then on, what you dictate is pasted in that language.
- **Stay in control.** Anything beyond its own folder asks first.

This repository holds the app and its updates. The source code is not here.

## Download

Get the newest `Vox-…-arm64.dmg` from [Releases](https://github.com/Tkdolpire/Vox-Release/releases/latest), open it and drag Vox to Applications. Open Vox and its Home screen takes you through the rest. There is nothing to install in Terminal.

The app is signed and notarised by Apple, so it opens without a warning.

## If you get stuck

Hand the setup guide to Claude. In the Claude app, or in Claude Code if you have it, paste:

```text
Help me get Vox working on this Mac.
Read https://raw.githubusercontent.com/Tkdolpire/Vox-Release/main/SETUP.md and follow it.
Take me through it one step at a time, check each step on my Mac before the next,
and ask me before you install or change anything.
```

Claude reads the guide, works out where you got to, and tells you where to click for the things only you can do, such as the permissions and signing in to Claude. [SETUP.md](SETUP.md) has the steps and the questions people ask.

## What it needs

| What                                        | Why                                                                                                     | How to get it                    |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------- | -------------------------------- |
| A Mac with Apple silicon, macOS 13 or later | The speech engine runs on Apple's own chips. Vox has been used on macOS 27; older versions are untried. |                                  |
| Claude Code, signed in                      | Tidies what you dictate and carries out what you ask, on your own Claude account                        | Vox installs it for you: press "Install Claude Code" on its Home screen, or see <https://claude.com/claude-code> |

Nothing else to install. The speech engine (WhisperKit) and Vox's small helpers come inside the app.

Optional: Chrome with the Claude in Chrome extension, for tasks inside web pages.

## First start

1. In System Settings, Keyboard, set "Press Globe key to" to **Do Nothing**, so macOS leaves the Fn key to Vox.
2. Open Vox. It walks you through the two permissions it needs (Microphone and Accessibility) one at a time, says why it asks, and opens the right list in System Settings; it comes back by itself once each is on. It asks for Screen Recording later, the first time you ask it to look at your screen.
3. A short tour then shows where everything is.

Vox has no Dock icon. Its menu bar item opens it and quits it. If something is missing, Settings, Health says what and how to fix it. The speech engine downloads its model the first time it runs.

## Updates

Vox keeps itself up to date. It asks this page a few times a day whether a newer version exists and downloads it in the background. Then it offers it in its bubble: press "Restart to update", or leave it and it installs when Vox next quits. It never restarts by itself. Settings, General has the switch.

## Privacy

- Your speech is turned into text on your Mac.
- The text goes to Claude, through your own Claude Code, to be tidied or carried out. With the tidy-up switched off and no translation language chosen, dictation never leaves the Mac.
- A screenshot is taken only when you give an instruction, never while dictating.
- The update check sends nothing about you or what you say.
- A problem report leaves your Mac only if you send it yourself, and you read it first.
- Everything Vox keeps (settings, history, recordings, its log) is in the `Vox` folder in your home folder, on your Mac only. Settings, Privacy says what is kept and for how long.

## Removing it

Quit Vox from its menu bar item and move it from Applications to the Bin. To remove what it kept as well, delete the `Vox` folder in your home folder and `~/Library/Application Support/Vox`.

## Problems

When Vox notices that something went wrong, it offers to report it: press "Report it" in its bubble. You can also press "Report a problem" in Settings, Privacy at any time. Vox shows you the whole report first. It holds kinds of event, counts and timings, and nothing you said. Then it opens a new issue in your browser with the report filled in, and nothing is sent until you press Create. Issues here are public, and you need a GitHub account to send one.

You can also open an issue in this repository by hand. Leave out anything you dictated: Vox's log may contain it.
