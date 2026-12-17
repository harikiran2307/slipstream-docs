# Slipstream on Windows

Tell your PC what to do, by voice or by typing, and watch it happen. This is the guide for Windows; the one for the Mac
is [here](../README.md).

Slipstream is **by invitation for now**. To ask for one,
[request access](https://github.com/harikiran2307/slipstream-docs/issues/new?template=request-access.yml).

## What you need

- **Windows 11**, or **Windows 10** version 2004 or newer, on an ordinary (x64) PC;
- a paid **Claude subscription** (Pro or Max). If Claude's command line tool isn't on your PC, Slipstream offers to get it
  and to sign you in;
- for voice, a microphone and a download: 1.4 GB with an NVIDIA graphics card, 0.7 GB without. Slipstream asks first, and
  you can type meanwhile.

Slipstream isn't signed yet, so it can't run on a PC with **Smart App Control** switched on.

## Setting it up

1. If you're invited, you get a link to a setup program. Open it and choose **Install**.
2. If Windows says **"Windows protected your PC"**, choose **More info**, then **Run anyway**.
3. Slipstream opens by itself. A blue orb appears at the top of the screen, and one next to the clock.
4. Press **Alt+Shift+Space**, and talk or type.

## Before you use it

**Unless you switch on Ask First, Slipstream acts at once and never asks "are you sure?"** That covers sending messages,
buying, deleting, changing settings and running commands. It does what it understood, which isn't always what you meant.
Watch it, especially at first.

- **Stop it:** press **Esc twice**, move the mouse, press **Alt+Shift+Space**, or say "stop".
- **Ask First**, in the menu, makes it ask before it sends, pays, deletes or runs something. It goes by the names of
  buttons, so it can miss one with an unusual name.
- **Only your own words are commands.** If something on the screen leads it towards sending, paying, deleting or running
  something you didn't ask for, it stops and asks you. No software like this is immune to being misled, so don't leave it
  working unattended.
- **It uses your real mouse and keyboard** while it works, in the app in front. Let it finish before you click somewhere
  else.
- It can't tell your voice from someone else's in the room. With other people or a TV around, switch on Ask First.
- Files go to the Recycle Bin. One that can't go there isn't deleted.
- Before it clicks something it chose by name in a list, it checks that it is still there. Two rows that look exactly the same
  can't always be told apart, so if one of them matters to you, delete it yourself.

## Using it

Right-click either orb for the menu.

| To | Do |
|---|---|
| Turn it on | **Alt+Shift+Space**, or click the orb next to the clock |
| Ask | Just speak (there is no wake word), or click the orb and type |
| Change course | Say it while it works: "no, the first one" |
| Go faster or slower | "go faster", "slow down" |
| Choose the Claude model | The menu › Model. Automatic is the recommended choice; Fable needs Claude Max |
| Undo | "undo" |
| Voice off, typing only | Click the orb, then the microphone |
| Turn it off | "turn off", or the menu |
| Have it ready after you sign in | The menu › Start with Windows. It waits next to the clock and doesn't listen until you turn it on |

These are done at once, without asking Claude:

- **Apps and folders:** "open Notepad", "hide Chrome", "open my downloads folder", "go back to my desktop"
- **Music and videos:** "pause", "next song", "what song is this?", "set Spotify's volume to 30"
- **The PC:** "volume up", "dark mode on", "make the screen brighter", "take a screenshot", "lock the PC"
- **Notes and reminders:** "take a note saying buy milk", "remind me tomorrow at 9 to call Raj", "show my reminders"
- **Time and sums:** "set a timer for 10 minutes", "how many km is 12 miles"
- **WhatsApp:** "open my WhatsApp chat with Jasmine"

Anything more goes to Claude. A reminder appears as a Windows notification, and Slipstream has to be running for that. If
it was off, the reminder appears when it next starts. Repeating reminders aren't possible yet.

## It learns

When something you ask for works, Slipstream keeps the steps and does them itself next time. It only repeats steps that
open, find or navigate. Say "remember that I use Outlook for email" and it keeps that in mind. **Memory…** in the menu
shows everything it has learned. You can delete any of it there, or switch learning off.

## Privacy

- Your speech becomes text **on your PC**; the sound is never stored or sent.
- To work out what to do, Claude gets your words, the text and buttons of the window in front, and sometimes a picture of
  it. That goes through your own Claude account.
- Slipstream collects nothing. What it learns, your reminders and its log stay in the `.slipstream` folder in your user
  folder. The log records typed text and passwords only as a length.

## Updates

When there is a new version, the menu shows **Update to …**. While Slipstream is by invitation, that opens your download
page. Download the new setup program and open it: your settings and what it has learned stay.

## Settings

**More › Edit Settings…** in the menu. Add only what you change, then quit Slipstream and start it again:

```yaml
session:
  speed: fastest          # default | fastest
  voice: true             # false: typing only
  cursor: normal          # slow | normal | fast | instant
mac:
  browser: chrome         # the browser web pages open in (the name "mac" is right here too)
updates:
  check: true             # look for new versions
```

## If something doesn't work

- **It says Claude isn't available:** choose More › Set Up Claude… in the menu.
- **It can't hear you:** look in Windows' Settings, Privacy & security, Microphone.
- **It can't control an app:** Windows keeps other programs away from apps that run as administrator.
- **Windows blocks it and gives no way on:** that is Smart App Control.
- For anything else, More › Open Logs shows what happened. You can also
  [report a problem](https://github.com/harikiran2307/slipstream-docs/issues). Anyone can see issues, so please don't
  include passwords, contact details or personal messages.

## Uninstall

In Windows' Settings, choose Apps, Installed apps, Slipstream, **Uninstall**. It asks whether to remove your settings, its
memory and speech recognition too.

## Not on Windows yet

Spoken replies, a shortcut of your own, and the command line.
