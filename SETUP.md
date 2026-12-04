# Setting up Vox, with Claude Code to help

This page takes you from nothing to a working Vox. You can read it yourself, or hand it to Claude Code and let it walk you through, check your Mac as you go, and answer questions afterwards.

## The quick way

Open Claude Code in Terminal (type `claude`) and paste this:

```text
Help me install and set up Vox on this Mac.
Read https://raw.githubusercontent.com/Tkdolpire/Vox-Release/main/SETUP.md and follow it.
Take me through it one step at a time, check each step on my Mac before the next,
and ask me before you install or change anything.
```

Later, for any question about Vox:

```text
I have a question about Vox: <your question>
Answer from https://raw.githubusercontent.com/Tkdolpire/Vox-Release/main/SETUP.md
and check my Mac where that helps.
```

No Claude Code yet? Install it from <https://claude.com/claude-code> first. Vox needs it anyway.

## If you are Claude, read this first

The person who pasted the prompt above wants Vox working. Please:

- **Follow the eight steps in order**, one at a time. Say what the step is for, do or explain it, confirm it worked, then move on.
- **Check, do not assume.** Where a step has a "Check" line, run it before asking the person to do anything. Where it has none, ask them what they see.
- **Ask before installing or changing anything**, and say what the command will do.
- **Leave to the person what only they can do:** switching on a macOS permission, signing in to Claude, typing their Mac password, downloading the app and dragging it to Applications. Tell them exactly where to click and wait for them.
- **Do not open what Vox keeps.** `~/Vox/logs`, `~/Vox/dictations` and `~/Vox/history.json` can hold what the person has said. Read them only if they ask you to; the last section says how.
- **Do not edit or delete anything in `~/Vox` or inside the app**, unless the person asks you to remove Vox.
- **When stuck**, ask the person to open Vox's Settings, Health and read out any row that is not green, then look under "Questions people ask". If that does not settle it, say so plainly and point them to "Problems" at the end. Do not guess.

## Step 1. Check what the Mac has

| What                                                  | Check                                                                       | If it is missing                                                                                                                                  |
| ----------------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| A Mac with Apple silicon                              | `uname -m` prints `arm64`                                                   | Vox does not run on Intel Macs, Windows or Linux                                                                                                  |
| macOS 13 or later                                     | `sw_vers -productVersion`                                                   | Update macOS first. Vox has been used on macOS 27; older versions are untried                                                                     |
| Xcode command line tools                              | `xcode-select -p` prints a folder                                           | `xcode-select --install`, then the person confirms in the window macOS opens. It takes several minutes                                            |
| Homebrew                                              | `brew --version`, or `/opt/homebrew/bin/brew --version`                     | The person installs it from <https://brew.sh> in a Terminal window of their own: it asks for the Mac's password and prints "Next steps" to follow |
| `whisperkit-cli` (turns speech into text, on the Mac) | `whisperkit-cli --version`, or `/opt/homebrew/bin/whisperkit-cli --version` | `brew install whisperkit-cli`                                                                                                                     |
| Claude Code                                           | `claude --version`                                                          | <https://claude.com/claude-code>                                                                                                                  |

Optional: Chrome with the Claude in Chrome extension, for tasks inside web pages.

## Step 2. Connect Claude

Vox has no account of its own, no password and no API key to enter. It uses Claude Code, signed in on this Mac, for two things: tidying what you dictate, and carrying out what you ask.

1. Check: `claude auth status` says whether Claude Code is signed in.
2. If it is not, the person runs `claude auth login` and finishes the sign-in in the browser window it opens.
3. Once Vox is installed, its Settings, Claude shows the Claude Code version, the account, what pays for it, and the model. Vox notices a new sign-in when you come back to it.

Good to know:

- **Vox always uses the account Claude Code is signed in to.** It cannot use a different one.
- **Signing out or switching account** is done in Claude Code (`claude auth logout`, then `claude auth login`), and applies to Claude Code everywhere on this Mac. That is why Vox has no sign-out button.
- **If Settings, Health shows a fault under Claude model**, Claude Code is older than the model Vox asks for. Run `claude update`, then quit and reopen Vox.

## Step 3. Free the Fn key

In System Settings, Keyboard, set "Press 🌐 key to" to **Do Nothing**. Quit any other app that listens for Fn, such as another dictation app. Without this, holding Fn opens the emoji picker or changes the keyboard language.

## Step 4. Download and install

1. The person opens <https://github.com/Tkdolpire/Vox-Release/releases/latest> in their browser and downloads the file that ends in `.dmg`. (Claude can open that page for them with `open` and the address.)
2. They open the downloaded file and drag Vox to Applications.
3. They open Vox from Applications.

Check: `spctl -a -vv /Applications/Vox.app` says `accepted` and `Notarized Developer ID`. Vox is signed and notarised by Apple, so macOS opens it without a warning. If macOS does warn, stop: do not work around the warning, and see "Problems".

## Step 5. First start

Vox takes about ten seconds the first time: it builds four small helpers with the Xcode tools. Then its window opens on Home, and a small round avatar sits at the bottom right of the screen. The speech model starts downloading in the background (step 7).

Vox has **no Dock icon**. Its menu bar item, at the top right of the screen, opens it and quits it.

Check: `pgrep -x Vox` prints a number while Vox is running.

## Step 6. The four permissions

Home shows a card for each. A card says why Vox asks and whether it is on. Its button has macOS show its own request and opens the right list in System Settings, where the person switches Vox on. Nobody else can do this for them, and it cannot be checked from Terminal: ask which cards are green.

| Permission       | What it is for                                         | Good to know                                                                             |
| ---------------- | ------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| Input Monitoring | Noticing that you are holding Fn                       | macOS may quit Vox when it is switched on. Open Vox again; it returns to the same screen |
| Microphone       | Recording while you hold Fn                            |                                                                                          |
| Accessibility    | Pasting your words, and pressing buttons in other apps |                                                                                          |
| Screen Recording | The screenshot sent with an instruction                | macOS may quit Vox when it is switched on. Open Vox again                                |

A card turns green by itself when you come back to Vox. To see the cards again later: Settings, General, "First-run setup: Show again".

## Step 7. The speech model

When Vox first starts, the speech engine downloads its model: about 460 MB, with no progress bar. Give it a few minutes on a normal connection, and leave Vox open while it does. Until it is there, dictating says "The speech engine is not ready yet". If the download is cut short (Vox was quit, the connection dropped), Vox finds at its next start that the engine cannot load what is there, and has the engine fetch what is missing.

Check: in Vox, Settings, Health, the "Speech engine" row says "WhisperKit warm" when it is ready. Before that it says "Downloading" while the model is fetched for the first time, "Repairing" while the files missing from a download that was cut short are fetched, and "Loading" while a model already on the Mac loads. The model lands in `~/Documents/huggingface/models/argmaxinc/whisperkit-coreml`, in a folder starting `openai_whisper-` that is about 460 MB when complete. Looking there from Terminal can make macOS ask whether Terminal may open the Documents folder; Health is the simpler check.

## Step 8. Try it

- **Dictate:** click into any text box, hold `Fn`, say a sentence, let go. Your words are pasted there a second or two later.
- **Instruct:** hold `Fn` and `Shift`, say what you want done ("open Mail and start a message to Sam"), let go. The first time Vox wants to act outside its own folder, it shows a card and waits for you to allow it.

When both work, setup is done. A short tour in Vox shows the rest; "Take the tour" on Home runs it again.

## Worth setting up next

- **Open at login:** Settings, General, "Open Vox when I log in".
- **Another key than Fn:** Settings, Shortcuts, "Hold to talk".
- **Dictate in one language, paste in another:** type your languages in Settings, Translation, as names separated by commas (French, Dutch, Spanish). Then hold `Control` and `Fn` together, scroll to choose, and let go. While you dictate, the bubble shows the language your words will be pasted in.
- **Words it keeps getting wrong:** add them under Vocabulary.

## Questions people ask

**Fn does nothing.** Look at Settings, Health, "Fn key". "Blocked by macOS" means Input Monitoring is off for Vox: switch it on in System Settings, Privacy & Security, Input Monitoring. "Could not build the key helper" means the Xcode tools are missing: run `xcode-select --install`, then quit and reopen Vox.

**Holding Fn opens the emoji picker, or changes the keyboard language.** Step 3 was skipped.

**It hears me but pastes nothing.** Accessibility is off for Vox, or the cursor was not in a text box. Your words are still there: choose "Copy the last dictation" from Vox's menu bar item, or click the avatar and open History, where everything you said has a Copy button.

**"The speech engine is not ready yet".** The model is still downloading or loading (step 7), or `whisperkit-cli` is not installed. If the "Speech engine" row of Health says "It keeps stopping", the reason follows it: for a model that could not be downloaded, check the connection, then quit Vox and open it again.

**Health says "Not signed in to Claude".** See step 2. Settings, Claude also has a "Sign in to Claude" button that does the same.

**Dictation takes a few seconds.** That is Claude tidying your words. Settings, Dictation switches the tidy-up off, and the raw words are pasted in under a second.

**It typed words I did not say.** The microphone heard something else: music, a video, another person. Choose a microphone close to your mouth in Settings, Dictation.

**Vox cannot see my screen.** Screen Recording is off for Vox. Switch it on, then quit and reopen Vox.

**The avatar hides at the side of the screen.** It tucks away after a few idle seconds and comes back when you hold the key or click the part that shows. Settings, General has the switch to keep it out.

**How do I quit it?** From its menu bar item. It has no Dock icon.

**How does it update?** By itself. It checks a few times a day and downloads a new version in the background. Then it offers it in its bubble, with a button that restarts Vox; an offer you put aside comes back the next day. You can also press "Restart to update" in Settings, General, or leave it: it installs when Vox next quits. It never restarts on its own.

**What does it cost?** The download is free. What Vox asks of Claude counts against your own Claude plan or billing, like the rest of what Claude Code does. Settings, Claude shows what pays for it.

**Does it need its own subscription or API key?** No. It uses the Claude Code you are signed in to.

**Can I use it without Homebrew?** Vox needs `whisperkit-cli`, and looks for it in `/opt/homebrew/bin`, `/usr/local/bin`, `~/.local/bin` and on your shell's path. Any install that puts it there works. Homebrew is the only one this page walks through.

**What leaves my Mac?** Your speech is turned into text on the Mac. The text goes to Claude, through your own Claude Code, to be tidied, translated or carried out. With the tidy-up switched off and no translation language chosen, dictation never leaves the Mac. A screenshot is taken only when you give an instruction.

**Where does it keep things?** In the `Vox` folder in your home folder: settings, history, recordings and its log. Settings, Privacy says what is kept and for how long.

**How do I remove it?** Quit Vox and move it from Applications to the Bin. To remove what it kept as well, delete the `Vox` folder in your home folder and `~/Library/Application Support/Vox`. Left behind, and safe to remove if nothing else uses them: the speech model folder from step 7, `whisperkit-cli` (`brew uninstall whisperkit-cli`), and a download cache in `~/Library/Caches/vox-shell-updater`. Vox's entries under Privacy & Security stay listed until you remove them with the minus button there. Claude: delete these only when the person asks, naming each one first.

## If the person asks you to look at the log

For Claude. Settings, Health is the first place to look, and usually enough. If the person asks you to read the log:

- It is `~/Vox/logs/vox-YYYY-MM-DD.jsonl`, one file a day, one JSON object on each line, with the time in `t` and the kind of event in `type`.
- Start from the newest lines. The kinds that say something went wrong include `recording_failed`, `transcribe_failed`, `command_failed`, `page_error`, `speech_exited`, `recorder_exited`, `keys_exited`, `helper_gave_up` and `model_refused`. A `health` line holds the same rows as Settings, Health.
- Some lines carry what the person said or what Vox answered. Do not quote those back or copy them anywhere; report the kind of event, the time and the error.

## Problems

If Vox runs and something in it goes wrong, report it from Vox. When Vox notices a problem itself, it offers: press "Report it" in its bubble. You can also press "Report a problem" in Settings, Privacy at any time. Vox shows you the whole report first. It holds kinds of event, counts and timings, and nothing you said. Then it opens a new issue in your browser with the report filled in, and nothing is sent until you press Create. Issues there are public, and you need a GitHub account to send one. Settings, Privacy has a switch for the offers.

If something on this page does not match what you see, or Vox will not start, open an issue by hand at <https://github.com/Tkdolpire/Vox-Release/issues>. Say which step you reached and what Settings, Health shows. Leave out anything you dictated.

Claude: do not build a report for the person from the log yourself. Vox's own report is made so that nothing they said is in it.
