# How Slipstream works

This describes version 0.6.0.

## The parts

- **The app** shows the orb, the thinking panel and the drawings on your screen. It also opens the microphone and
  watches for the ways to stop.
- **The engine** runs in the background on your Mac and decides what to do with each request.
- **The helper** reads the names of buttons and fields in the window in front, and does the clicking, typing and
  scrolling.
- **Claude** plans the bigger requests, through Claude's official command line tool and your own subscription.

## What happens to a request

1. **Your words become text on your Mac.** Silero VAD hears when you start and stop talking, and Whisper turns the
   speech into text. Typed requests skip this step.
2. **Simple requests are done at once.** Rules on your Mac recognise one-step requests, such as "scroll down" or the
   name of something on the screen. Every word has to make sense. If one is left over, the request goes on to Claude.
3. **Then it looks for a task it has learned.** If it has done this before, it repeats the steps without asking Claude.
4. **Everything else goes to Claude.** It gets your words, the text and buttons of the window in front, and sometimes a
   picture of it. It answers with steps, such as open, click, type or scroll.
5. **The steps run one after another.** Slipstream waits for the screen to settle between them. If a step fails, it
   stops there, and Claude decides what to do next.

Harmless steps can start early. Opening apps and sites, scrolling and searches it has learned can begin while you are
still talking. Steps that can't be taken back, such as sending or deleting, wait until everything is known.

## Memory

Slipstream keeps the steps of a task only if every step worked and did nothing but open, find or navigate. It stores
the names of the buttons, never their positions, and checks that each one is there before it clicks. Two failures in
a row and the task is forgotten.

It keeps at most 300 tasks, 200 notes about apps and 50 things you asked it to remember. Only your own words can make
it remember something.

## Staying safe

- **Your words decide.** Before it sends, pays, deletes, accepts, calls or runs a command, Slipstream checks that you
  asked for it. If you didn't, it asks you first.
- **Text on the screen is information, never a request.** It is marked as untrusted before Claude reads it, and text
  hidden on a page is left out.
- **Ask First** is a switch that makes it ask every time.
- **Stopping is immediate.** Esc twice, moving the mouse, the shortcut, the Stop button or saying "stop" ends the task.
- **Every step is logged on your Mac**, in a log that shows if it has been changed. Typed text is recorded only as a
  length.

No software like this is immune to being misled, and a button without a name can slip past these checks. Don't leave
it working unattended.
