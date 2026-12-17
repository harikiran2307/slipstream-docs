# Slipstream

Tell your computer what to do, by voice or by typing, and watch it happen. Slipstream clicks, types and
switches apps for you, on a Mac or a Windows PC.

> "Open Music and play my liked songs" · "In WhatsApp, tell Jasmine I'll be ten minutes late" ·
> "Find flights to Paris in Safari" · "Show me where the export button is" · "Put a clock on the screen"

![Slipstream drawing a sailing boat at sunset in Excalidraw](images/slipstream.jpg)

See it working on the [website](https://slipstreamai.in).

**On Windows?** Follow the [guide for Windows](docs/WINDOWS.md). The rest of this page is about the Mac.

Here you'll find the guides, the [list of changes](CHANGELOG.md), [how it works](docs/HOW_IT_WORKS.md) and its
[license](LICENSE). The app and its code aren't here: Slipstream is **by invitation for now**.
To ask for one, [request access](https://github.com/harikiran2307/slipstream-docs/issues/new?template=request-access.yml).

## What you need on a Mac

- a Mac with **Apple silicon** (M1 or newer), **macOS 14** or newer, and about 6 GB of free space;
- a paid **Claude subscription** (Pro or Max). Slipstream thinks with your own subscription, through
  Claude's official command line tool. There are no API keys and no extra charges from Slipstream.

## Setting it up

If you're invited, you get an installer. It downloads about 2.5 GB, installs
Claude's command line tool if you don't have it, and asks you to sign in to Claude in your browser.

Then, in **System Settings › Privacy & Security**, switch on **Slipstream** under **Accessibility**
(macOS 27.3 and later: **System & App Protection Override**) and **Screen & System Audio Recording**, and choose *Quit & Reopen* if macOS offers it. Press
**⌥⇧Space**, allow the microphone, and talk.

## Before you use it

**Unless you switch on Ask First, Slipstream acts at once and never asks "are you sure?"** That covers sending messages, buying,
deleting, changing settings and running commands. It does what it understood, which isn't always what
you meant. Watch it, especially at first.

- **Ask First**, in the menu, makes it ask before it sends, pays, deletes or runs a script. It goes by the
  names of buttons, so it can miss one with an unusual name. It is off until you switch it on.
- **Stop it:** press **Esc twice**, move the mouse while it works, or say "stop".
- To move the mouse without stopping it, switch off **Moving the Mouse Stops the Task** in the menu. Don't
  click into another app while it works, though: it works in the app in front.
- **Only your own words are commands.** Text on web pages, in emails or documents is treated as information. If
  something on the screen leads it towards sending, paying, deleting, agreeing to something or running a command that
  your words didn't ask for, it stops and asks you. Text that is hidden on a page is left out. No software like this is
  immune to being misled, though: don't leave it working unattended.
- It doesn't recognise the terminal inside a code editor, such as VS Code, yet, so it doesn't check commands it types
  there. Switch on Ask First when it works in one: then it asks before it presses Return.
- It can't tell your voice from someone else's in the room. With other people or a TV around, switch on Ask First.
- Files go to the Trash unless you say "permanently".
- While it is on, it listens all the time, and speech it can't act on by itself uses your Claude
  allowance. Turn its voice or Slipstream itself off when you don't need it.

## Using it

A small blue orb at the top of the screen shows that it is on, and what it is doing. While it works, a
little panel at the right says what it is thinking and shows each step; answers and summaries appear
there too, and it fades away by itself. Opening apps and sites, scrolling and searches it has learned
start while you are still talking.

| To | Do |
|---|---|
| Turn it on | **⌥⇧Space**, the Dock icon, or the menu bar icon › Start Session |
| Ask | Just speak (there is no wake word), or click the orb and type |
| Stop the task | **Esc twice**, move the mouse while it works, ⌥⇧Space, or say "stop" |
| Click, scroll, switch | Any way you like: "can you open up my albums", "back to the top", "right-click the budget file" |
| Change course | Say it while it works: "no, the first one" |
| Turn it off | "turn off" or "hang up", or right-click the orb › Turn Off Slipstream |
| Move the panel, or let it go | Drag it anywhere; click it |
| Switch the panel off | Right-click the orb › Thinking Panel |
| Hide the orb | The ✕ on it; ⌥⇧Space brings it back |
| Voice off, typing only | Click the orb, then the waveform |
| Go faster or slower | "go faster", "slow down" |
| Choose the Claude model | Right-click the orb, or the menu bar icon › Model |
| Be asked before it sends, pays or deletes | "ask me first", or the menu › Ask First; "turn off ask first" |
| Click many times | Point at it: "click 300 times", "click as fast as you can for 10 seconds" |
| See your desktop, even from a full-screen app | "go back to my desktop"; "bring my windows back" |
| Undo | "go back" or "undo" |

Simple one-step requests like these are done at once, without asking Claude, when the name you say is on the
screen. Anything more goes to Claude, which takes a couple of seconds.

**Model** starts on Automatic, the recommended choice: Slipstream picks the model by the speed you chose and how hard the
task is. You can also pick Haiku, Sonnet, Opus or Fable yourself, and your choice is kept. Fable needs Claude Max, because on
other plans it would cost extra. If you use up your plan's Fable for the week, Slipstream goes back to Automatic and tells you.

## It learns

When something you ask for works, Slipstream keeps the steps. Next time it does them itself, without
asking Claude: about half a second instead of two or three. "In Music, search for Adele" teaches it
to search for anything in Music. If the screen has changed, it asks Claude as before.

- It only repeats steps that **open, find or navigate**. Messages, purchases, deletions, settings and
  questions always go to Claude, with your exact words.
- Say **"remember that I use Apple Mail for email"** and it keeps that in mind. "Forget that", "forget
  about Apple Mail" and "what do you remember?" work too.
- If it gets something wrong, say **"no, not that"**: it unlearns it.
- **Memory…** in the menu shows everything it has learned. You can delete any of it there, or switch
  learning off.

It is kept only on your Mac, in `~/.slipstream/memory`, without passwords or messages. What you asked
it to remember, and hints about the app you are in, go to Claude along with your requests.

## Privacy

- Your speech becomes text **on your Mac**; the sound is never stored or sent.
- To work out what to do, Claude gets your words, the text and buttons of the window in front, and
  sometimes a picture of it. That goes through your own Claude account.
- Slipstream collects nothing. What it learns stays on your Mac; hints about the app you're using,
  and things you asked it to remember, go to Claude with your requests. Its log of what it did stays in `~/.slipstream/logs`, with typed text
  and passwords recorded only as a length.

## Updates

Slipstream looks for a new version on GitHub a few times a day. When there is one, its menu shows
**Update to …**; nothing is installed until you choose it. While Slipstream is by invitation, that opens your
download page, where you get the new installer. To stop it looking, choose *Edit Settings…* in the menu and add:

```yaml
updates:
  check: false
```

What changed in each version is in [CHANGELOG.md](CHANGELOG.md).

## If something doesn't work

```bash
~/.slipstream/venv/bin/slipstream doctor
```

This checks the installation and says how to fix what it finds. If Slipstream does nothing, the two
switches in Privacy & Security are the usual reason.

## Uninstall

```bash
bash ~/.slipstream/uninstall.sh --purge
```

It lists what it will remove and asks first. Claude's command line tool stays.

## Settings

*Edit Settings…* in the menu opens `~/.slipstream/config.yaml`. Add only what you change:

```yaml
session:
  speed: fastest          # default | fastest
  model: auto             # auto | haiku | sonnet | opus | fable (also in the menu, under Model)
  voice: true             # false: typing only, the microphone stays off
  voice_replies: false    # true: it also speaks short replies
  cursor: normal          # slow | normal | fast | instant: how fast its pointer moves
  require_prefix: ""      # "slipstream": only act on speech that starts with that word
mac:
  browser: safari         # the browser web pages open in
hotkeys:
  session: alt+shift+space
```

## Report a problem

Open an [issue](https://github.com/harikiran2307/slipstream-docs/issues). Anyone can see issues, so please
don't include passwords, contact details or personal messages.

## Speech models

Speech runs on models by others, downloaded from their own pages during setup:
[Whisper](https://github.com/openai/whisper) (MIT, in
[MLX form](https://huggingface.co/mlx-community)), [Silero VAD](https://github.com/snakers4/silero-vad)
(MIT) and [Kokoro](https://github.com/thewh1teagle/kokoro-onnx) (Apache 2.0).

## License

Copyright © 2026 Hari Kiran Vallabhajosyula. **All rights reserved.** Slipstream is not open
source. If the owner gave you a copy, you may run it for yourself; you may not copy, share or change it,
or build anything on it.
The full terms are in [LICENSE](LICENSE). Software and speech models made by others keep their own licenses.

Slipstream is an independent project, not made or endorsed by Anthropic, OpenAI, Apple or Microsoft.
