# Setting up Vox, with Claude Code to help

This page takes you from nothing to a working Vox. You can read it yourself, or hand it to Claude Code and let it walk you through, check your Mac as you go, and answer questions afterwards.

## The quick way

1. Download the newest Vox from <https://github.com/Tkdolpire/Vox-Release/releases/latest>: the file that ends in `.dmg`.
2. Open it and drag Vox to Applications. Open Vox from Applications.
3. Vox's Home screen takes you through the rest: two permissions to switch on, then "Install Claude Code" and signing in to Claude. Nothing needs typing in Terminal, and there is no Homebrew or anything else to install.
4. Leave Vox open for a few minutes the first time, while it downloads its speech model.

## If you get stuck

Hand this page to Claude. In the Claude app, or in Claude Code if you have it, paste:

```text
Help me get Vox working on this Mac.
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

## If you are Claude, read this first

The person who pasted the prompt above wants Vox working. Please:

- **Assume the person is not technical.** Use plain words, say exactly where to click, and do not ask them to type in Terminal when Vox has a button for it. If you cannot run commands on their Mac yourself, skip the "Check" lines and ask what they see on screen instead.
- **Find where they are first.** Ask which version of Vox they have (Settings, General shows it) and what Home's ready check shows. Then start at the step that matches, not at step 1.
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
| Claude Code                                           | `claude --version`                                                          | Nothing to do yet: Vox installs it in step 6                                                                                                       |

Nothing else is needed. The speech engine (`whisperkit-cli`) and Vox's four helpers come inside the app, built and signed, so there is no Homebrew and no Xcode tools to install. A Mac that already has `whisperkit-cli` from Homebrew can keep it; Vox uses its own.

Optional: Chrome with the Claude in Chrome extension, for tasks inside web pages.

## Step 2. Free the Fn key

In System Settings, Keyboard, set "Press 🌐 key to" to **Do Nothing**. Quit any other app that listens for Fn, such as another dictation app. Without this, holding Fn opens the emoji picker or changes the keyboard language.

## Step 3. Download and install

1. The person opens <https://github.com/Tkdolpire/Vox-Release/releases/latest> in their browser and downloads the file that ends in `.dmg`. (Claude can open that page for them with `open` and the address.)
2. They open the downloaded file and drag Vox to Applications.
3. They open Vox from Applications.

Check: `spctl -a -vv /Applications/Vox.app` says `accepted` and `Notarized Developer ID`. Vox is signed and notarised by Apple, so macOS opens it without a warning. If macOS does warn, stop: do not work around the warning, and see "Problems".

## Step 4. First start

Vox takes a few seconds the first time: it puts its four small helpers in place. Then its window opens on Home, and a small round avatar sits at the bottom right of the screen. The speech model starts downloading in the background (step 7).

Vox has **no Dock icon**. Its menu bar item, at the top right of the screen, opens it and quits it.

Check: `pgrep -x Vox` prints a number while Vox is running.

## Step 5. The permissions

Home shows the two Vox needs now, one at a time: Microphone, then Accessibility. A card says why Vox asks and whether it is on. Its button has macOS show its own request and opens the right list in System Settings, where the person switches Vox on. Nobody else can do this for them, and it cannot be checked from Terminal: ask which cards are green.

| Permission       | What it is for                                                       | Good to know                                                                    |
| ---------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Microphone       | Recording while you hold Fn                                          |                                                                                 |
| Accessibility    | Noticing that you are holding Fn, pasting your words, pressing buttons | Vox comes back to the front by itself once it is on                           |
| Screen Recording | The screenshot sent with an instruction                              | Asked for the first time you give an instruction. macOS may quit Vox: open it again |

Input Monitoring is not needed. A card turns green by itself, and the next one comes up. To see the cards again later: Settings, General, "First-run setup: Show again".

## Step 6. Connect Claude

Vox has no account of its own, no password and no API key to enter. It uses Claude Code, signed in on this Mac, for two things: tidying what you dictate, and carrying out what you ask.

1. On Home, the ready check has a Claude row. If Claude Code is not on the Mac yet, press "Install Claude Code". It takes a minute or two, needs no Mac password, and uses Anthropic's own installer.
2. Then sign in: Settings, Claude has a "Sign in to Claude" button. It opens Claude's sign-in page in the browser; sign in there with the person's own Claude account, and Vox notices by itself. If the browser shows a code instead of saying it is done, Vox has a box for it next to the button. Some versions of Vox open a Terminal window for this instead, running `claude auth login`: it is the same sign-in, so follow the steps it shows, then close it.
3. Settings, Claude shows the Claude Code version, the account, what pays for it, and the model.

Check: `claude auth status` says whether Claude Code is signed in (it shows `loggedIn` as `true`).

Good to know:

- **Vox always uses the account Claude Code is signed in to.** It cannot use a different one.
- **Signing out or switching account** is done in Claude Code (`claude auth logout`, then `claude auth login`), and applies to Claude Code everywhere on this Mac. That is why Vox has no sign-out button.
- **If Settings, Health shows a fault under Claude model**, Claude Code is older than the model Vox asks for. Run `claude update`, then quit and reopen Vox.

## Step 7. The speech model

When Vox first starts, the speech engine downloads its model: about 460 MB. Home's ready check counts the megabytes as they arrive. Give it a few minutes on a normal connection, and leave Vox open while it does. Until it is there, dictating says "The speech engine is not ready yet". If the download is cut short (Vox was quit, the connection dropped), Vox finds at its next start that the engine cannot load what is there, and has the engine fetch what is missing.

Check: in Vox, Settings, Health, the "Speech engine" row says "WhisperKit warm" when it is ready. Before that it says "Downloading" while the model is fetched for the first time, "Repairing" while the files missing from a download that was cut short are fetched, and "Loading" while a model already on the Mac loads. The model lands in `~/Vox/models`, in a folder starting `openai_whisper-` that is about 460 MB when complete. On a Mac that used Vox 0.22.3 or older, a model may already be in `~/Documents/huggingface/models/argmaxinc/whisperkit-coreml`, and Vox uses it from there. Looking in Documents from Terminal can make macOS ask whether Terminal may open the Documents folder; Health is the simpler check.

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

**Fn does nothing.** Look at Settings, Health, "Fn key". "Blocked by macOS" means Accessibility is off for Vox: switch it on in System Settings, Privacy & Security, Accessibility. "Could not build the key helper" should not happen with the app, which carries its helpers built; it means a Vox page newer than the app is trying to build its own, and the Xcode tools are missing: run `xcode-select --install`, then quit and reopen Vox.

**Vox asks for Homebrew, or Health says "whisperkit-cli not found".** This is Vox 0.22.3 or older, from before the app carried its own speech engine. Do not install Homebrew. Download the newest Vox (step 3) and drag it to Applications, choosing Replace. An older Vox that is left open also updates itself within a few hours.

**macOS asks whether Vox may access files in the Documents folder.** Older versions of Vox kept the speech model there. Press Allow: with Don't Allow, the speech engine cannot load. The newest Vox keeps it in its own folder and does not ask on a new Mac.

**"Install Claude Code" did not work.** The Mac may be offline: check the connection and press it again. If it still fails, install Claude Code from <https://claude.com/claude-code>, then press "Check again" in Settings, Claude.

**It says it is an Intel Mac, or the app will not open at all.** Vox needs a Mac with Apple silicon (M1 or newer): Apple menu, About This Mac, "Chip". It cannot run on an Intel Mac.

**Holding Fn opens the emoji picker, or changes the keyboard language.** Step 2 was skipped.

**It hears me but pastes nothing.** Accessibility is off for Vox, or the cursor was not in a text box. Your words are still there: choose "Copy the last dictation" from Vox's menu bar item, or click the avatar and open History, where everything you said has a Copy button.

**"The speech engine is not ready yet".** The model is still downloading or loading (step 7), or `whisperkit-cli` is not installed. If the "Speech engine" row of Health says "It keeps stopping", the reason follows it: for a model that could not be downloaded, check the connection, then quit Vox and open it again.

**Health says "Not signed in to Claude".** See step 6: Settings, Claude also has a "Sign in to Claude" button.

**Dictation takes a few seconds.** That is Claude tidying your words. Settings, Dictation switches the tidy-up off, and the raw words are pasted in under a second.

**It typed words I did not say.** The microphone heard something else: music, a video, another person. Choose a microphone close to your mouth in Settings, Dictation.

**Vox cannot see my screen.** Screen Recording is off for Vox. Switch it on, then quit and reopen Vox.

**The avatar hides at the side of the screen.** It tucks away after a few idle seconds and comes back when you hold the key or click the part that shows. Settings, General has the switch to keep it out.

**How do I quit it?** From its menu bar item. It has no Dock icon.

**How does it update?** By itself. It checks a few times a day and downloads a new version in the background. Then it offers it in its bubble, with a button that restarts Vox; an offer you put aside comes back the next day. You can also press "Restart to update" in Settings, General, or leave it: it installs when Vox next quits. It never restarts on its own.

**What does it cost?** The download is free. What Vox asks of Claude counts against your own Claude plan or billing, like the rest of what Claude Code does. Settings, Claude shows what pays for it.

**Does it need its own subscription or API key?** No. It uses the Claude Code you are signed in to.

**Can I use it without Homebrew?** Yes. The app carries its own `whisperkit-cli` and uses it first. Only without the app's copy does Vox look in `/opt/homebrew/bin`, `/usr/local/bin`, `~/.local/bin` and on your shell's path.

**What leaves my Mac?** Your speech is turned into text on the Mac. The text goes to Claude, through your own Claude Code, to be tidied, translated or carried out. With the tidy-up switched off and no translation language chosen, dictation never leaves the Mac. A screenshot is taken only when you give an instruction.

**Where does it keep things?** In the `Vox` folder in your home folder: settings, history, recordings and its log. Settings, Privacy says what is kept and for how long.

**How do I remove it?** Quit Vox and move it from Applications to the Bin. To remove what it kept as well, delete the `Vox` folder in your home folder and `~/Library/Application Support/Vox`. Left behind, and safe to remove if nothing else uses them: a speech model in `~/Documents/huggingface` from an older Vox, a `whisperkit-cli` installed earlier with Homebrew (`brew uninstall whisperkit-cli`), and a download cache in `~/Library/Caches/vox-shell-updater`. Vox's entries under Privacy & Security stay listed until you remove them with the minus button there. Claude: delete these only when the person asks, naming each one first.

## If the person asks you to look at the log

For Claude. Settings, Health is the first place to look, and usually enough. If the person asks you to read the log:

- It is `~/Vox/logs/vox-YYYY-MM-DD.jsonl`, one file a day, one JSON object on each line, with the time in `t` and the kind of event in `type`.
- Start from the newest lines. The kinds that say something went wrong include `recording_failed`, `transcribe_failed`, `command_failed`, `page_error`, `speech_exited`, `recorder_exited`, `keys_exited`, `helper_gave_up` and `model_refused`. A `health` line holds the same rows as Settings, Health.
- Some lines carry what the person said or what Vox answered. Do not quote those back or copy them anywhere; report the kind of event, the time and the error.

## Problems

If Vox runs and something in it goes wrong, report it from Vox. When Vox notices a problem itself, it offers: press "Report it" in its bubble. You can also press "Report a problem" in Settings, Privacy at any time. Vox shows you the whole report first. It holds kinds of event, counts and timings, and nothing you said. Then it opens a new issue in your browser with the report filled in, and nothing is sent until you press Create. Issues there are public, and you need a GitHub account to send one. Settings, Privacy has a switch for the offers.

If something on this page does not match what you see, or Vox will not start, open an issue by hand at <https://github.com/Tkdolpire/Vox-Release/issues>. Say which step you reached and what Settings, Health shows. Leave out anything you dictated.

Claude: do not build a report for the person from the log yourself. Vox's own report is made so that nothing they said is in it.
