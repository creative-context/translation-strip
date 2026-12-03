# Changelog

## 0.17.5

- An order in your text stays in the message: "dile que…" comes out as "Tell them…", where it used to come out as only what to pass on. Nothing written in your text or in the chat's last message can change what the translator does, and someone your words don't name stays "them".

## 0.17.4

- A message that stops short, with no final period or a word left hanging, is translated as you left it instead of getting a question back; the strip asks only when your text could mean two different messages.

## 0.17.3

- With Adjust open, the note's row sits 8 px above Send's row instead of 4, the same air as the boxes' padding, so Shorter no longer crowds Send.

## 0.17.2

- Put in Teams no longer turns the reply's box green: "Left in Teams, not sent" shows in gray on a flat box, so a message left in Teams' box never looks sent.

## 0.17.1

- Sent stays 2 seconds instead of 3: about a second and a half still, then its 0.24 s way out. Typing still ends it sooner.
- A ready reply sits on a darker blue instead of gray: the Translating… blue settles a step darker once Claude is done, so the English box keeps its color from writing to ready and stands apart from the Spanish box.

## 0.17.0

- A new Sent. While a message goes to Teams, "Sending…" turns a ring, the family's new mark (design system 0.17.0). Once the message shows in the chat, the same ring stops where it is and closes into a check, and the tag says "Sent to <chat>"; the time moves to its title. What went stays in the green box, dimmed. To and Send fade and step aside, so nothing looks as if it could go again, and the Spanish fades before it empties. After 3 seconds the tag, the green and the English leave together in 0.24 s, the English rising 6 px toward the chat, and To and Send fade back. Typing in the Spanish while it says Sent starts that way out at once (never before 0.3 s), and what you type stays. With Reduce Motion the ring is whole and still and the check appears whole; only the fades remain.

## 0.16.0

- The English shows while Claude writes it. In a translation or an adjust, the words come into the English box as they arrive, with Translating… or Adjusting… in the footer; Send, ⌘⏎ and Adjust wait for the finished reply, which replaces them (it can differ after the voice linter's fix). On a long message you start reading before it's done. Esc, an edit or a question drops the words, as before. The server streams `/api/translate` and `/api/adjust` as JSON lines when asked with `Accept: application/x-ndjson`, and answers plain JSON otherwise; the translator runs with `--include-partial-messages`. The streamed words are never logged.
- Sending to Teams waits less: the shell goes on as soon as Teams' box has the cursor instead of always waiting 0.15 s, waits 0.25 s instead of 0.4 s between the paste and Return, and looks at the box every 25 ms instead of 50. The send's log line adds `focus` and `posted` times, numbers only.

## 0.15.1

- The reply's box takes the family's tinted surfaces, as Session Monitor's cards: crimson for an error such as "Teams didn't take it. Not sent", deep blue while it translates or sends, dark green once sent. Its notice has no pill behind it: the mark and the words in their color, right on the surface, as a card's tag. Gray words on those surfaces take the tinted gray.

## 0.15.0

- The strip and its Settings take the family's newer look, the one Session Monitor has (design system 0.16.0): the main buttons and the mic while it listens in indigo, "Translating…" in the working blue, brighter orange and red for tags and errors, solid panels in Settings, and a menu one step lighter with a soft shadow only.

## 0.14.0

- Stopping the mic translates what you said, as ending with "enviar mensaje" does. Before, it only stopped and left the words in the box. Settings › Dictation › When you stop (until now "After “enviar mensaje”") covers both: Review first translates and waits for your ⌘⏎; Send right away also sends to the open chat, unless the reply has a tag to read first. Nothing happens if the mic heard no words.

## 0.13.0

- The mic works as Session Monitor's: the same button, lit white while it listens; five bars beside "Listening" that follow your voice; two soft notes going up when it starts listening and down when it stops (Settings › Dictation › Sounds turns them off; your own sound files can replace them, as in Session Monitor). It reads the microphone straight from its device, so it hears you with any speakers or display as the sound output. It stops by itself after a minute, and after 4 seconds of no sound from the microphone it stops and says so.
- End what you dictate with "enviar mensaje" ("send message" in English) and pause: the mic stops, the phrase leaves the box and the strip translates. Settings › Dictation › After “enviar mensaje” chooses what comes next: Review first (the default) waits for your ⌘⏎; Send right away sends to the open chat as ⌘⏎ does, unless the reply has a tag to read first. Talk on and it keeps listening; Esc drops it.
- Settings › Dictation › Words by: This Mac, or Claude. With Claude, once the mic stops, your reply model fixes the words this Mac misheard (a name, a word that sounds alike, punctuation) before the strip translates. Only the words go, as when you translate.
- The Settings window's title bar is the page's own dark, with no line under it.

## 0.12.1

- The strip no longer comes over another app while Teams sits behind it. A Teams notification or pop-up used to bring the strip in front of everything; now it comes in front only with Teams, and otherwise stays just above Teams' window, covered by whatever covers Teams.

## 0.12.0

- A message you sent or cleared comes back: ⌘Z with both boxes empty brings back the last one, and Recent in the options menu lists the last five. They stay in the strip's memory only and are gone when you quit.
- When Teams or Claude Code updates and changes something the strip relies on, an orange tag says so before a send or a translation fails.
- The log measures what happens before Teams empties its box after a paste, so the second paste can be removed in a later version.

## 0.11.0

- A voice finding's orange tag has Fix it: one click asks for the reply again with only that changed, and Undo puts it back. Before, the tag only showed the finding.
- Replies carry what you mean instead of following your Spanish word by word: the translator works out what each idiom stands for and writes it as a native speaker would, and keeps your order and sentences where they already read naturally. It still adds nothing you didn't write.
- When Opus is busy or unavailable, Sonnet answers that message, still with your voice guide, before the strip falls back to translating on the Mac. The next message tries Opus again, and the log says which model answered.
- When Claude Code stops because your usage credits ran out or are turned off, the strip treats it as the plan's limit: the Mac's tag says the limit was reached, not that Claude didn't answer, and while it lasts the strip goes straight to the Mac. Claude Code 2.1.328 changed the wording of that error.

## 0.10.0

- The log keeps numbers about every send and every reply, never their text: how many pastes a send took and how long, the text's length as a range, the model, how long a reply took and its token counts, and Teams' version. They show what slows or breaks a send.
- The strip no longer says Sent when it couldn't check: if Teams empties its box but the strip can't see the chat, it says "Not confirmed. Check the chat" and keeps the reply.
- A reply the Mac made because Claude couldn't answer has Try Claude again beside its tag.
- In a narrow strip, a language name that does nothing steps aside before a notice's words get cut.
- The gear is called Options, and its menu opens Settings (⌘,).

## 0.9.1

- A long text translates on the Mac. The strip waited 15 seconds for Apple's Translation, which takes longer as the text grows, so a long text stopped with "Couldn't translate". The wait now grows with the text.
- Adjust sits at the left of the reply's footer, like Normal and Formal under it, so it reads as a tool for the text, apart from the language, the chat and Send.

## 0.9.0

- A new model, Mac, first in the gear's Model row, translates on your Mac with Apple's Translation (macOS 26 or later): no internet, and nothing from your plan. It doesn't follow your voice guide, so Formal and Adjust are off with it.
- When Claude can't answer (no internet, your plan's limit, Claude Code signed out, out of date or not installed, or no answer), the strip translates on the Mac instead and says "Translated on this Mac", with the reason in its title. While the plan's limit lasts, it goes straight to the Mac.
- On the Mac's translations, :) :D ;) :( become the emoji Teams shows when you type them, and the blank lines Translation adds between lines come out.

## 0.8.8

- A message with a long link goes out. Teams shortens a long link in its box a moment after the paste, to its start and "…", and the strip took that for a different text and stopped. It now compares links by their whole address, in the box and in the chat.
- When Teams is slow to take the paste, the strip waits up to 5 seconds instead of 1.5, and looks for Teams' message box again in case Teams built it anew. The log says whether a box that never changed couldn't be read or just didn't change.
- The README and the guide say how the strip detects the language you write in: Apple's NaturalLanguage, on your Mac, so only the translation uses your plan.

## 0.8.7

- The server tests and the Swift check run on GitHub on every push, so a failure shows before a release instead of after it.
- A new translator session no longer risks getting its instructions cut short: the server hands them over through a pipe it owns, which the cleanup of an older session can't close. It showed on slow machines, where the tests failed, and could leave a session without part of your guide.
- Once your message shows in the chat, the reply box empties again, with "✓ Sent · <time>" in the footer for a few seconds, then it fades out. The reply stays only while the send isn't confirmed, or when it fails.
- An error tag's mark is the warning triangle.
- After a send the green tag says "✓ Sent · <time>": "To <chat>" is right beside it, so the name no longer shows twice. Its title still says to whom.
- "Detected · …" follows your typing instead of waiting for you to stop.
- The README's animation shows "Detected · …" as macOS reads each message, and its fourth chat is in Icelandic: macOS doesn't know Swahili and took it for Indonesian.

## 0.8.6

- ⌥⏎ starts a new line, like ⇧⏎. It used to translate.
- The language you're writing in shows before the mic as "Detected · Español", named in itself (Español, English, Italiano…). macOS reads it on your Mac as you type, with Apple's NaturalLanguage, and nothing is kept.
- After a send, the reply stays in its box, dimmed, with a green "✓ Sent to …" in the footer until you write the next message, instead of a message in the middle of an empty box that faded. A failed translation's notice sits in the footer too.
- The strip says Sent only once your message shows in the chat. Teams has emptied its box without posting a message, and the strip took that for sent and cleared the English. Now, if the message doesn't show within a few seconds, the English stays in the strip with a notice to check the chat. It also waits a moment after pasting before pressing Return, and lets Teams touch up the text meanwhile (its autocorrect fixing a word, a link's preview), which used to stop the send as "Teams changed it". When Teams empties its box on its own right after the paste, the strip pastes once more, and if it happens again it keeps the reply and says "Teams cleared it. Not sent".
- The server tests read the server's output as it comes, so a slow build machine's longer log can't fill the pipe and stop the server, and a test that times out shows the end of the server's log.

## 0.8.5

- The release with the app's zip: 0.8.4's build stopped on a slow test machine before making it. It has 0.8.4's change: a new install starts with Sonnet.
- The server tests give a slow build machine time to start each new translator session (30 s per test, 20 s per wait), so slowness alone doesn't fail a release, as it did for 0.8.4.

## 0.8.4

- A new install starts with Sonnet instead of Haiku. Haiku is faster, but its replies sound less natural. If you already picked a model in the menu, it stays.

## 0.8.3

- You can type the message yourself in the reply box while the strip is empty: it goes as you wrote it, with no translation, to the chat open in Teams.
- The README's animation has two more chats: a message in a mix of Spanish and English, and one in Swahili, both into English.

## 0.8.2

- Replying to a quoted message works: Teams puts the quote inside its message box, and the strip took it for a draft and asked to add after it. It now reads only what you wrote after the quote, and sends the reply under it.
- The translation can be selected and copied in every state that shows it, also while Teams has a draft or the text is out of date. In the app it couldn't be selected while it was read-only.
- The README's examples include messages written in other languages: Italian, a rough draft in English, and English into a chat in Portuguese. The animation shows that last one: in the Portuguese chat you write in English.

## 0.8.1

- The message box says "Write in any language": you can write in any language, not only Spanish, and the translator is told so.
- The app finds Claude Code where its installers put it (`~/.local/bin`, Homebrew), also when you open the app from Finder, whose short PATH hid it before. Without Claude Code, the strip says "Install Claude Code" instead of "Couldn't translate".
- The README and the guide say how to connect Claude: install Claude Code, run `claude` once and sign in.
- "Can't find Teams' message box" is red, like the other notices that keep Send off.
- The strip finds Teams' message box again with today's Teams, also when both open at login. It asks Teams to show its page to Accessibility the way a screen reader does, which Teams answers, and asks again while it can't see the box. The older ask did nothing on today's Teams.
- The README has examples in text: Spanish, a mix and Formal into English, and Auto into Portuguese and French, from the real translator with the example voice guide.
- The three multi-language server tests get more time, so a slow build machine doesn't fail them.

## 0.8.0

- Languages besides English. In Settings (⌘, or Settings… in the app menu) you pick a target language: English, Español, Português, Français, Deutsch, Italiano, Nederlands, Polski, Svenska, Türkçe, 日本語, 한국어 or 中文.
- Auto: the reply is in the language of the other person's last message when it's clear, and in your target when it isn't.
- Your languages: a short list in Settings, up to eight, with optional notes for each (for example which form of "you" Formal uses). Your target is always on it, and removing a language removes its notes.
- One voice guide for every language. A rule in it about one language applies only to replies in that language, and the notes for a language apply to replies in it.
- A language button before "To <chat>" says what the reply is in and how it was chosen. When it isn't your target, one click writes the same message in your target, for that message only.
- The gear's menu has a Reply in row: Auto and your languages. In a strip narrower than 720 px, Position leaves that menu to make room and stays in the app menu's Layout.
- Settings is a window of its own. Choose Voice Guide… and Choose Voice Linter… moved into it, as Choose… beside Guide and Linter.
- Dictation has a language setting: Español (México), (EE. UU.) or (España), English (US) or (UK), Português (Brasil) or (Portugal), Français, Deutsch or Italiano. It starts as Español (México), and it still runs on your Mac.
- Adjust and the linter's fix keep the reply's language. The translation box is named after your target.
- The settings file keeps your target, Auto, your languages, your notes and the dictation language. Still no chat names.

## 0.7.4

- The README's animation has round corners, drawn on GitHub's page color in both its light and dark themes.
- The release zip is built on GitHub's macOS 26 image, whose Xcode has the dictation the app uses. 0.7.3's build stopped there.
- Two tests no longer depend on the time of day or a fast machine.
- A little more room between "To" and the chat's name.

## 0.7.3

- A short README, like a normal Mac app's: what it does, install, a few lines of use, privacy in three points and how to uninstall. The manual moves to `docs/guide.md`, the whole privacy contract to `docs/privacy.md`, and how it's built to `docs/architecture.md`, word for word.
- The README no longer links to repositories that aren't public.
- An example voice guide, made up from start to finish, to copy and change: `docs/voice-guide-example.md`.
- A download: every release has a zip of the app, built and tested on GitHub, so you don't need to build it.
- More room between the chat's name and Send, and between Adjust and the name.

## 0.7.2

- The README opens with an animation of the strip at work under a simplified chat window: a message typed in Spanish, translated with ⏎ and sent with ⌘⏎. It says what the app is in one line, a companion for your Teams.
- The README has the steps to write your voice guide, with made-up examples, and what a voice linter has to print.

## 0.7.1

- The settings menu has no empty row on top: what ⌘⏎ does is a row of buttons too (Send, Put in Teams), beside Model and Position, each with its label on the left. The menu is narrower and its commands sit level with the first row.
- The README has the family's layout: a centered header with the version and badges, a screenshot of the strip with made-up text, an Overview, and sections for AI assistants and the license.

## 0.7.0

- The strip's settings menu has Position: Auto, ↓, ↑, ← and →, so you can move the strip without the menu bar. The app menu's Layout and this row stay in step.
- The menu's button is a gear, since the menu holds settings. It was ⋯.
- A failed translation shows its notice and Try again in the middle of the English box, where "Sent to" shows.
- Under a narrow Teams window the footers give way in steps instead of overlapping: the shortcut hints first, then Adjust's word (the pencil stays), then the notice's words, then the chat's name. Normal and Formal step aside only while a dictation notice needs the room.
- A translation whose hidden session closes or stalls before answering, or answers in a form the app can't use, gets one more try on a fresh session, after 20 seconds at most instead of 45, so you no longer see "Couldn't translate" for it.
- Opus joins Haiku and Sonnet in the settings menu, at low effort (in tests it wrote as well as at its default or high effort, and as fast). Model and Position share one column, each a row of buttons, so the menu stays as tall as before.
- When your voice linter finds an error in the English, the app asks for one fix before showing it, and keeps the fix only if it's better. Warnings still just show.
- In a strip dragged shorter than 140 pt, the settings menu opens beside the gear instead of past the top edge.
- Before it answers, the translator rereads its English against everything your guide says never to write, in the formal register too, and keeps your words where they point at something ("that", "the minimum") instead of swapping in a number or name from the chat.

## 0.6.0

- The strip goes on any side of Teams: Layout in the app menu has Automatic, Below Teams, Above Teams, Left of Teams and Right of Teams. Automatic tries below, then right, then left, then above.
- Drag the strip's outer edge to set its height, from 110 to 360 pt, or the column's to set its width, from 300 to 640 pt. The side next to Teams holds still, and the app remembers the size.

## 0.5.2

- With two message boxes in Teams, as in a channel with a reply open, the strip sends to the one with Teams' cursor. If neither has it, the strip says "Click the box in Teams first" and pastes nothing, so a reply never lands as a new post.

## 0.5.1

- Fix: when Teams takes a moment to build a view, as it does when a channel opens, the strip no longer stays on "Can't find Teams' message box". It looks again every second until the box is there. Channels live in Teams' Chat view, so the strip sends to them like any chat.

## 0.5.0

- A column beside Teams for when there's no room under it: as tall as Teams' window, on its right edge or else its left, with the English on top and your Spanish below. Layout in the app menu picks Automatic, Under Teams or Beside Teams.
- A translation out of date, or one written for another chat, now shows in red like an error, since Send stays off until you translate again.
- If Teams takes the paste late, your clipboard can no longer end up in its message box: the app keeps the English on the clipboard a few seconds more and puts yours back after.
- The app checks which process really listens on its port before it sends, instead of asking the server, so a slow server no longer reads as someone else's.
- Shorter notices: "Teams didn't take it. Not sent" and "Not the app's own page. Not sent".

## 0.4.0

- Every message goes to a fresh Claude Code session, so none of them sees what you wrote before, to whom, or what they wrote you. The next session is always started ahead, and replies stay as fast as before.
- If you switch chats after translating, the strip says "Written for <name>" and Send stays off until you translate again or go back to that chat.
- The clipboard comes back only once Teams has taken the paste, and only if you didn't copy something else meanwhile. If Teams never takes it, the strip says "Teams didn't take the text. Nothing sent".
- When Claude Code needs you, the strip says so: "Sign in to Claude Code" or "Claude Code needs an update". The translator stops after 5 restarts in 10 minutes instead of retrying forever, and starts fresh after the Mac sleeps.
- The local server takes requests only from the app's own page, and the app sends only for its own server. Run by hand, the server uses port 4812.
- The app reads Teams in the background, so the strip doesn't freeze when Teams does, and if Teams changes its layout the strip says "Can't find Teams' message box".
- The strip docks under Teams' main window, not under a chat popped out of it, and only a chat view counts as a chat.
- The voice guide and linter paths go through the server, the only one that writes the settings file.
- Tests: the page's state has its own tests, the vendored kit and design files are checked against their manifests, and a Swift check covers the docking and reading Teams.

## 0.3.0

- ⌘⏎ sends only to the chat shown next to Send. If Teams switched to another chat, nothing is pasted and the strip says "Chat changed. Not sent".
- The clipboard the app borrows to paste is marked temporary and private, so clipboard managers that respect those marks don't keep your messages.
- The translation keeps @mentions, names, links, email addresses, emoji, code, numbers and line breaks exactly as you wrote them.
- An app icon: the strip's two boxes side by side, the Spanish on a veil and the English ready in blue.
- Both rows of controls line up, and Send no longer moves when Adjust opens. Each box fits four whole lines.
- Translate is a button that's always there, at the end of the Spanish row, so the mic stays put. ⋯ comes last, after Send.
- A send that fails turns the English box red. Send is the retry, so the notices no longer add their own Try again, and the chat's name stays readable beside them.
- The shortcuts on Send and Adjust read clearly, and you can see which box has the keyboard.
- In the ⋯ menu, Open voice guide and Restart translator no longer look disabled, and the first column is titled "On ⌘⏎".
- After a send, the English box says "Sent to <chat> · <time>" in its middle, where the English was, instead of a small tag at the bottom.
- A notice stays whole beside a long chat name: the name gives way first and shows in full on hover. The draft notice now says "Teams has a draft".
- More room between the text and the controls, Adjust set apart from "To <chat>" and Send, filled buttons for Undo and Cancel, three control heights, and the menu's column titles lined up with their items.
- While listening, the strip shows a still dot instead of moving bars.
- The first-run notice sits on a veil the size of the two boxes.
- The first time you dictate, the strip shows how far along macOS is with its Spanish model.

## 0.2.1

- Fix: the mic did nothing when the Mac had no Spanish recognizer installed. On macOS 26 and later, dictation now uses the system's dictation model in Mexican Spanish, and the first time macOS downloads it while the strip says "Getting Spanish dictation ready…". If there's no Spanish model, the strip says "Spanish dictation isn't available on this Mac".
- The strip is back on the family's near-black background, the same as Session Monitor's window, with the boxes as veils on it.

## 0.2.0

- The strip is now a Mac app. It docks under the Teams window, as wide as it, and moves with it, and it steps out of the way when Teams is minimized, hidden or on another desktop.
- ⌘⏎ puts the English in the chat open in Teams and sends it. The app brings Teams forward, checks that the box holds exactly that text before it presses Return, never deletes a draft and puts your clipboard back after pasting. If Teams changes the text, the message stays in the box unsent.
- The translation gets the open chat's name and the other person's last message as context.
- Dictation in Spanish with ⌘D or the mic, on your Mac.
- ⌃⌥T brings up the strip from any app.
- Choose Voice Guide… and Choose Voice Linter… in the app menu.
- The translation adds nothing you didn't write: no greeting, name, "yes", thanks or closing line.
- The strip has a new layout: the Spanish side holds Normal and Formal, the mic and Translate, and the English side holds Adjust, the ⋯ menu, the chat's name and Send. The boxes stand apart by tone with no lines, and the English side lifts once there's English.
- `build.sh` signs with a local identity when the keychain has one, so the Accessibility permission stays after a rebuild.

## 0.1.0

- The server and the strip's page: you write in Spanish, press Return and get English in your voice from a hidden Claude Code session on your plan, with Adjust and Undo, Normal and Formal, and your linter on every reply.
- In a browser the page is a preview: it shows a made-up chat and sends nothing.
