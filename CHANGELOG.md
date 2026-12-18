# Changes

## 0.7.6 (2026-12-18)

Instant reactions. Slipstream can now watch part of the screen by itself and answer at once, without asking Claude each time, for things that need a quick hand, such as clicking a box the moment it turns green. In a simple reaction game it caught 15 of 15, each within a few hundredths of a second; asking Claude for every click takes about two seconds. Before every click or key press it checks what would be pressed, and stops instead of pressing anything that sends, pays, deletes, accepts or calls. It never presses Return, watches for 90 seconds at most, and stops at once when you stop Slipstream.

## 0.7.5 (2026-12-17)

The menus work in full screen. With another app in full screen, clicking the Slipstream icon in the menu bar seemed to do nothing: its menu opened on the desktop behind. It now opens over the full-screen app, and so does the right-click menu of the pop-up. Slipstream also calls the Accessibility permission by its new name on macOS 27.3 and later, System & App Protection Override, so it is easier to find. And one more rare mix-up in lists is gone: a new file that says nearly the same as the chosen one, and takes its place just before the click, is left alone. (There is no 0.7.4 for the Mac.)

## 0.7.4 (2026-12-17, Windows only)

The list of installed apps is read reliably. Right as Slipstream opened, reading the apps on the PC could fail, and then it didn't know them by name. Now it reads them one at a time, and if that ever fails it tries again and says so in its log.

## 0.7.3 (2026-12-17)

Safer clicks in lists, the rest of it. Slipstream now also notices when a new file or message with the same name comes in just as the chosen one goes, and when every row of a list looks the same: then it looks again instead of clicking. Buttons that delete, send or pay are only pressed when their whole row is still exactly the same.

## 0.7.2 (2026-12-17)

Much safer clicks in lists. When the file, message or chat Slipstream chose has gone or moved, it never takes another one with the same name instead. It now compares the whole row, such as the kind and the date next to a file's name, and clicks only when it is sure. Otherwise it looks again. This is tried on thousands of random lists before every release. It also stops more reliably when you stop it twice in a row.

## 0.7.1 (2026-12-17)

Fewer needless questions, and safer clicks on things with the same name. Setting a colour, such as typing a colour code while Slipstream draws, no longer makes it ask first, and neither does putting a shape behind others. Everything else is still asked about as before. And when several files in a list show the same name, Slipstream tells them apart by what stands next to them, such as their kind. If nothing does and the list has changed, it looks again instead of clicking.

## 0.7.0 (2026-12-17)

Safer clicks, and you choose the model. Slipstream now checks right before every click that it is still the thing it chose. Before, when it worked through a list, such as moving two files to the Trash one after the other, the list could move up and the next click could land on the wrong one. Now it finds the right one again, or stops. Clicking a file by name in the Finder is faster too. And there is a new Model menu: leave it on Automatic, or pick Haiku, Sonnet, Opus or, with Claude Max, Fable.

## 0.6.2 (2026-12-16)

Sees what is open on top. Slipstream now always sees an open drop-down menu, a small panel or a web page's own dialog, even in a very crowded window or on a very long page, and looks at it first. It also clicks in the right place on text in menus and panels: before, with one of them open, it could aim beside the text, or take a button in it for invisible.

## 0.6.1 (2026-12-16)

Safer still. Slipstream now also checks risky steps done with the keyboard: Return or Space on a button like “Place order” or “Send”, in whatever way it is pressed, counts as a click on it, so if you didn't ask for it, Slipstream asks first. It also looks at what is really in the browser's address bar, and asks before opening a file that runs something, such as a script or an installer, or dragging something to the Trash. What you ask for still runs at once. Copies of invited people now hear of new versions too.

## 0.6.0 (2026-12-16)

Safer against hidden instructions. Slipstream now checks every risky step (sending, paying, deleting, accepting, calling, running commands) against your own words: if something on a web page, in an email or in a document leads it somewhere you didn't ask for, it stops and asks you. Text hidden on a page is left out, invisible buttons can't be clicked by name, and a request heard while a video is playing needs a click. What you do ask for still runs at once. Tasks it has learned are now repeated however you word them, without asking Claude.

## 0.5.0 (2026-12-16)

Simple requests are much faster. Say what you want in your own words, like "can you open up my albums", "back to the top" or "right-click the budget file": when it is one step and the name is on the screen, Slipstream does it at once, without asking Claude. "Type pasta recipes and press return" now presses Return instead of typing those words. The line under the orb is clear Liquid Glass on macOS 26 and later.

## 0.4.2 (2026-12-16)

Say "go back to my desktop" and Slipstream shows your desktop, even from a full-screen app; "bring my windows back" undoes it. Fixed: leaving a full-screen app while Slipstream was running could pull you straight back into it. Slipstream also no longer closes Finder, which macOS needs for the desktop.

## 0.4.1 (2026-12-16)

Moving the mouse no longer has to stop a task: switch off "Moving the Mouse Stops the Task" in the menu. It is on until you change it, and Esc twice, the shortcut, Stop and saying "stop" always work.

## 0.4.0 (2026-12-15)

Slipstream starts sooner: it opens apps and sites, scrolls and does searches it has learned while you are still talking, and your words are ready about half a second sooner after you stop. Ask First, a new switch in the menu, makes it ask before it sends, pays, deletes or runs a script; it is off until you switch it on. Clicking is faster: "click 300 times" clicks ten times a second, and different buttons in a row no longer wait for the whole screen to settle.

## 0.3.0 (2026-12-15)

A live thinking panel. A small card at the right of the screen, with a friendly face, shows what Slipstream is thinking and each step as it happens. Answers and summaries appear there in full, and it fades away by itself. Drag it anywhere, or switch it off in the menu. Slipstream also starts on the first step while Claude is still writing the rest.

## 0.2.3 (2026-12-15)

Faster, and it works over full-screen windows. Slipstream now answers as soon as a task has worked instead of waiting for the screen to settle, and no longer sits through fixed pauses. "Pause the video", "play the next video" and "back to Safari" happen without asking Claude. Its pointer, highlights, replies and the Memory window now show when an app is full screen.

## 0.2.2 (2026-12-15)

Simple requests are done directly instead of with scripts. Quitting apps, changing the volume and hiding windows are now ordinary steps, and "scroll down", "close Music and Safari", "set Music's volume to 80" and "take a screenshot" happen at once without asking Claude. Slipstream also no longer says an app has quit when it is still open.

## 0.2.1 (2026-12-15)

Fixes: Slipstream no longer ends up looking at itself after an app quits, "click the first one" goes straight to Claude, and one mouse movement counts as one stop.

## 0.2.0 (2026-12-15)

Slipstream now learns. Tasks that worked are repeated in about half a second without asking Claude, it remembers what you tell it ("remember that I use Apple Mail for email"), and Memory… in the menu shows everything it has learned, with a button to delete each item and a switch to turn it off.

## 0.1.0 (2026-12-15)

The first public version: control your Mac by voice or typing, with a one-line install.
