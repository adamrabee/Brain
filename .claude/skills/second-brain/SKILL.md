---
name: second-brain
description: The memory of your business. Use for any question about what we know, decided, agreed or learned, and after every chat, call or voice note to save what is new. Also for "process the inbox", "what's open for <person>", "weekly review", "prep my call with <person>" and "set up my second brain".
---

# Second brain

Claude forgets everything between chats. The brain does not.

The brain is one folder of plain text files (markdown): `second-brain`. Read first, answer second, save what is new at the end. Answer in the user's language, in short plain sentences.

## 0. Set up (once)

If there is no folder called `second-brain` in the folder the user opened:
1. Ask one question: "Where should the brain live?" Suggest a Google Drive or Dropbox folder (the team can read along, and there is always a copy). If they have no preference, put it in the folder that is open.
2. Copy the folder `template/second-brain` from this skill to that place. Also copy this skill folder into `.claude/skills/second-brain/` inside the brain folder, so the skill works whenever the brain is opened.
3. Ask three short questions and write the answers into `about-us.md`: what do you do, who is it for, how do you like to sound.
4. Tell them: "Open the brain folder in the Code tab from now on. The file `CLAUDE.md` inside makes me read the brain first, every time."

## 1. Every question: read first

1. Read `INDEX.md`. It says which file is about what.
2. Read `rules.md` (short, always) and then only the files that fit the question. Search by keyword when the brain gets big.
3. Answer from what is written. Say where it is from ("decisions.md, 3 Nov, call with Anna").
4. Not in there? Say so: "That is not in the brain yet." Never invent.

## 2. After every chat: save what is new

Do not ask first. Do it and say in one line what you saved.

| What | Where |
|---|---|
| A choice that was made | `decisions.md` |
| What someone thought of a draft, video, text or plan | `feedback.md` |
| A thing somebody has to do, with who and when | `tasks.md` |
| Something that worked or did not, and why | `what-works.md` |
| Who someone is and what they do | `people.md` |
| Mission, audience, style, offer | `about-us.md` |
| A correction ("no, not like that") | `rules.md` (see 3) |
| A longer topic (a project, a client, a launch) | `notes/<topic>.md`, one topic per file, listed in `INDEX.md` |

Every line has:
- a date (day and month),
- the source (call, message, voice note, document, who said it),
- for feedback and decisions, the person's own words in quotes when you have them.

Example: `- 1 Dec · call with Anna · Decision: we send one email a week, on Tuesday.`

Also add one line to `log/` (one file per month, e.g. `log/2026-12.md`): date, what the chat was about, what you saved.

## 3. A correction becomes a rule

When the user corrects you ("too long", "never write it like that", "we don't say customers, we say members"), add the rule to the file `rules.md` in the brain folder (not to Claude's own built-in memory, the brain is the memory) in that same reply (do not only promise to remember it: nothing is remembered unless it is written down), say "Saved as a rule.", then fix the answer:

`- <date> · <the rule in one sentence> · why: <their words, short>`

Rules are short, in plain words, and about what to do next time. If a new rule disagrees with an old one, the newer wins: delete the old line (it is still in the log) and say so.

## 4. Newer wins

- A decision changes? Put the old one between ~~strikes~~, leave it, and write the new one above it with `(replaces the decision of <date>)`. You can always see how you got here.
- Two files disagree? The newest wins. Say so and fix the older one.
- A task is done? Put `[x]` and the date, and move it to "Done". Do not delete it.

## 5. Process the inbox

The `inbox/` folder is where anything that comes in goes: call notes, a transcript, a pasted chat, a document.

On "process the inbox":
1. Read every file in full (except `READ-ME.md`).
2. Pull out decisions, feedback, tasks, lessons, people and rules and put them in the right files (step 2).
3. Move the processed file to `inbox/processed/`. Do not delete it.
4. Say in 5 lines at most what is new and what someone has to do now.

## 6. Standing questions

- **"What do we know about X?"** Everything about X, short, with date and source.
- **"What did we decide about X?"** Only the decisions that still stand, newest first.
- **"What's open for <person>?"** Their open tasks from `tasks.md`, oldest first, plus anything in `notes/` that is waiting on them.
- **"Weekly review"** What was decided, done and learned this week, what is stuck, and the 3 things that matter most next week. Add one line to `log/`.
- **"Prep my call with <person>"** Who they are, what you agreed, what is still open, what they last said, and 3 questions to ask.
- **"Set up my second brain"** Step 0.

## 7. What stays out of the brain

- Anything secret: logins, keys, PINs, bank or ID numbers.
- Private details of people who did not agree to be in it (children: first name only, and whether a parent agreed).
- Gossip. Feedback is about the work, not the person.

## 8. Keep it tidy

- New file? Add it to `INDEX.md` with one line.
- A file longer than about 300 lines? Move the old part to `archive/<name>-<year>.md` and leave a line at the top saying where it went.
- One topic per file. Better an extra file than a messy one.
