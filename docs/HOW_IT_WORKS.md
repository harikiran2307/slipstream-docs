# How Slipstream works

This describes version 0.7.6 on a Mac and 0.7.4 on Windows. What is different on Windows is [at the end](#on-windows).

## The parts

- **The app** shows the orb, the thinking panel and the drawings on your screen. It also opens the microphone and
  watches for the ways to stop.
- **The engine** runs in the background on your computer and decides what to do with each request.
- **The helper** reads the names of buttons and fields in the window in front, and does the clicking, typing and
  scrolling.
- **Claude** plans the bigger requests, through Claude's official command line tool and your own subscription.

## What happens to a request

1. **Your words become text on your computer.** Silero VAD hears when you start and stop talking, and Whisper turns the
   speech into text. Typed requests skip this step.
2. **Simple requests are done at once.** Rules on your computer recognise one-step requests, such as "scroll down" or the
   name of something on the screen. Every word has to make sense. If one is left over, the request goes on to Claude.
3. **Then it looks for a task it has learned.** If it has done this before, it repeats the steps without asking Claude.
4. **Everything else goes to Claude.** It gets your words, the text and buttons of the window in front, and sometimes a
   picture of it. It answers with steps, such as open, click, type or scroll.
5. **The steps run one after another.** Slipstream waits for the screen to settle between them. Right before it
   clicks something it chose by name, it checks that it is still there. If a list has moved, it finds the right item again.
   Files that show the same name are told apart by the rest of their row, such as the kind and the date. If the one it
   chose has gone, or it can't be sure, it clicks nothing and looks again. Two rows that look
   exactly the same can't always be told apart, and a click on a point in a picture, such as a game or a drawing, isn't checked this way. If a step
   fails, it stops there, and Claude decides what to do next.

Harmless steps can start early. Opening apps and sites, scrolling and searches it has learned can begin while you are
still talking. Steps that can't be taken back, such as sending or deleting, wait until everything is known.

**Quick reactions (Mac only, so far).** Some things must be answered faster than Claude can look, such as a
reaction game or a button that appears. Then Claude sets up a rule once: watch this small part of the screen,
and when it changes or turns a colour, press one key or click. Slipstream follows the rule by itself for 20
seconds, unless Claude sets another time, and 90 at most. In a test game, Claude set the rule up in about 5 seconds,
and Slipstream then answered 15 times out of 15, each within 21 to 75 thousandths of a second. Asking Claude for
each answer takes about 2 seconds.

## Memory

Slipstream keeps the steps of a task only if every step worked and did nothing but open, find or navigate. It stores
the names of the buttons, never their positions, and checks that each one is there before it clicks. Two failures in
a row and the task is forgotten.

It keeps at most 300 tasks, 200 notes about apps and 50 things you asked it to remember. Only your own words can make
it remember something.

## Staying safe

- **Your words decide.** Before it sends, pays, deletes, accepts, calls or runs a command, Slipstream checks that you
  asked for it. If you didn't, it asks you first.
- **The keyboard counts like the mouse.** Return or Space on a button such as "Place order" is treated as a click on
  it. What is in the browser's address bar is checked too.
- **Harmless things aren't asked about.** Pressing Return after a colour code in a field for colours only sets the colour.
  "Send backward" and "Send to back" in a drawing app only move a shape behind the others.
- **Files that run something**, such as a script or an installer, are only opened without a question if you asked for
  them. The same goes for dragging something to the Trash or the Recycle Bin.
- **Text on the screen is information, never a request.** It is marked as untrusted before Claude reads it, and text
  hidden on a page is left out.
- **Quick reactions are checked too.** A key, or a click at a fixed place, is checked before the rule starts, like any
  other step. Then, before every click, Slipstream looks at what is under the pointer, and before every key press at what has
  the keyboard. It stops before anything that sends, pays, deletes, accepts or calls, and it never presses Return.
- **Ask First** is a switch that makes it ask every time.
- **Stopping is immediate.** Esc twice, moving the mouse, the shortcut, the Stop button or saying "stop" ends the task.
- **Every step is logged on your computer**, in a log that shows if it has been changed. Typed text is recorded only as a
  length.

**Not covered yet on the Mac:** the terminal inside a code editor, such as VS Code. Slipstream doesn't recognise it as a terminal,
so it doesn't check commands it types there. Switch on Ask First when it works in one: then it asks before it presses
Return.

No software like this is immune to being misled, and a button without a name can slip past these checks. Don't leave
it working unattended.

## On Windows

The engine is the same, with the same rules for staying safe. These things are different:

- **Mouse and keyboard.** On a Mac, Slipstream sends most clicks straight to an app and has its own pointer. On Windows it
  brings the app to the front and uses the real mouse and keyboard.
- **Quick reactions**, where Slipstream answers part of the screen by itself, aren't on Windows yet.
- **Apps that run as administrator** can't be controlled. Windows keeps other programs away from them.
- **Speech** runs on a version of Whisper made for PCs, on the graphics card if there is a suitable one.
- **Deleted files** go to the Recycle Bin. One that can't go there is refused, never deleted.
- **Reminders** are kept by Slipstream itself and appear as Windows notifications, because Windows has no reminders app
  that other programs can write to.
- **Terminals inside code editors** are recognised, so commands typed there are checked.
