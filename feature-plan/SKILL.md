---
name: feature-plan
description: "Makes a simple, non-technical feature plan page before any code is written: what the feature does for the user and the business, two or three approaches to pick with radio buttons, the user journey, and what each approach breaks that works today, from the product, earlier decisions, the user's instructions, and other skills. Use when the user proposes or asks about a new feature, such as \"let's build X\", \"let's add Y\", \"what do you think about feature Z\", or \"should we have X\". Not for bug fixes, small copy or style tweaks, or technical design reviews."
---

# Feature plan

When the user proposes a feature, make a plan page first and build nothing until they pick an approach. The page is for a reader with ADHD: plain words, short lines, one decision at a time, and the main pick visible on the first screen.

## How to think: two rounds of wide, then narrow

Plan like a double diamond. Each round first opens wide, then picks one.

- Problem round. Look wide first: who has the problem, how often, and what they do today. Then narrow it to one sentence. This becomes Today, Worth it, and Might fail. If the problem is not real or too small, say so in your reply and suggest not building it.
- Solution round. Look wide again: list many ways to solve it, then keep the two or three that feel most different to the person. These become the approaches. The user picks one, and Launch says how it reaches people.

## Steps

1. Read the product before you plan. Open the screens, routes, and copy the feature touches, so the plan uses the product's real names for things ("study sheet", "board", "Add notes"), not invented ones. Do not ask the user questions you can answer from the code.
2. If you can read real data about the product, look it up. See "Real data" below. Then collect what works today that the feature could break. See "What it breaks" below. Then check the hidden states of each approach. See "Hidden states" below.
3. Copy `template.html` from this skill's directory. Replace only the `plan` object and the `<title>`, which is the feature name, such as "Phone study sheets plan". Keep the markup, styles, and render code. The example data in it shows the expected length and tone. The page is one self-contained file: it needs no network and no outside styles.
4. Show the page to the user:
   - If your tool can show an HTML page in the conversation, such as an artifact, canvas, or HTML preview, put the whole file there.
   - If it cannot, save it in the project as `plans/<feature-name>.html`, such as `plans/phone-study-sheets.html`, open it in the user's browser if you can, and give the path as a link.
   Each time you change the plan, update the same page or file.
5. Under the page or link, write at most three short lines, not counting the ready-to-send replies, in the same plain style as the page: which approach you suggest and why, in one sentence; one line on what breaks, such as "Tap to open a card breaks one thing that works today, see the page", with no list, because the page already shows it; and that the user can pick on the page and press Copy my picks, or just reply with an approach name. When every approach breaks something, say so first and ask which one may change. End with one ready-to-send reply per approach, such as "Go with Stack the cards". If your tool shows suggested replies as buttons, use them.
6. When the user picks, set `selected` and the chosen `recommended` options to their picks, update the same page, then build that approach. If they change their mind later, update the same page.

## What goes in the plan

- `feature`, `summary`, and `after`: what it is in one line, the problem today in one line, and what is better for the person once it ships in one line. The page shows `summary` and `after` side by side as Today and After.
- `why`: one line for the user, one line for the business. Name the real users (students, buyers, players), not "users". For an open-source project, name the project instead of a business ("For bat"), and only for a real reason, such as fewer support questions. Leave out the second line when there is no real reason.
- `frame`: what the journey draws. Use `phone` for phone-first products, `desktop` for products people use mostly with a mouse, such as a whiteboard or an admin page, and `terminal` for command-line tools. In a terminal, draw commands and output with `line` parts, and mark the command the person types with `tap`. When people use the product on both, draw the frame where this feature matters most, such as a phone for reminders.
- `worth`: why it is worth building at all, in one line based on something you read, such as support messages, numbers, or how often the screen is used. Never invent a number. With real data, see "Real data".
- `fail`: the most likely reason it fails after launch, in one line, such as "Students may not notice the new button".
- `success`: how we know it worked, in one line the user can check after launch, such as "Students read sheets on phones without zooming". Describe what people do, not a feeling.
- `approaches`: two or three that differ in what the user experiences, not in how the code works. Name each by what it does ("Stack the cards"), never "Option A". Each has:
  - `line`: what it is, in one line.
  - `good` and `cost`: one line each. When the approach makes things automatically, such as a first empty sheet, or changes what people already made, say so in `cost`. Earlier builds broke on exactly these two things.
  - `journey`: three to five steps. Each has `step`, what the person does and sees, and `screen`, a small wireframe of that moment in the chosen `frame`, built from the parts in the template comment. The journey sits next to the approach list and changes as soon as the user picks another approach. It shows one phone at a time, and the user clicks through the steps, so every step needs its own screen. Mark with `hi: true` only what this approach adds or changes, and with `tap: true` what the person taps to reach the next step. Keep screens to boxes and short labels; never draw real copy or detailed layout.
  Mark one `recommended`. Leave `selected` as `null` until the user picks. When there is truly only one sensible way, give one approach and say so in the summary. Do not give time estimates.
- `choices`: at most two small decisions that are still open after the user picks an approach, each with two or three options and a recommended one. Use `for` to show a choice only with the approaches it belongs to. Leave out choices you can settle yourself from the product's existing behavior.
- `launch`: one or two groups of checkboxes, "How [people] find it" and "Who gets it first". Use only options the product really has: plans such as Free and Pro, test or beta accounts, a what's new screen, emails, or a tip on first use. Give each group at least two real options; offer "Everyone" in who gets it first only next to a real early group. Tick the options you suggest in `recommended`. Leave a group out when the product has nothing to choose from; the page hides a group with only one option. Write each option so it can be ticked together with the others: never "only" or "nothing else". When no announcement is needed, leave the extra options unticked.
- Decisions after launch: do not plan for errors the build can prevent; the build handles those. Only when something needs a product decision that the user must make, such as what happens to sheets people already shared, put it in `choices` when you can give options, or in `questions` when you cannot.
- `questions`: up to three things only the user knows, which you could not find in the code, docs, or thread, each with a one-line `hint` on why the answer changes the build. The user types answers on the page, and Copy my picks includes them. Leave it empty rather than ask what you can find yourself.
- `rules`: see "What it breaks" below.
- `notNow`: one to three related ideas this version leaves out, so the scope is clear.

## Real data

The code shows what the product does, not how people use it. When your tools can also read real data, use it to make the plan true instead of a guess. Name no special tool; use what you have, such as:

- Product analytics: how many people use the related screen or button today.
- Support tickets, the issue tracker, app store reviews, or feedback: how many people asked for this, in their words.
- Feature flags, plans, and test accounts: which early groups really exist.

Rules:

- Only read. Never write, change, or send anything.
- Use totals only. Never show or quote one person's data, name, or email.
- Ask the user before you query a production database. Analytics, ticket, and issue tools need no question.
- Do a few lookups, not a research project. Stop when `worth`, `success`, and Launch are clear.

Where the numbers go: in the lines they support, never in a section of their own. Write that line as `{ t, from }`, with the number in `t` and the source and time span in `from`, such as `{ t: '38 tickets asked for this.', from: 'Zendesk, last 90 days' }`. The page shows the source in small grey text after the line.

- `worth`: how many people asked, or how many use the screen, such as "38 tickets asked for this".
- `why`: the real share of people, such as "For the 12% of students on a phone".
- `success`: today's number and a goal, such as "Today 4% export a sheet. Goal: 10%."
- `fail`: a number that shows the risk, such as "Only 2% open this menu today."
- `launch`: only groups that really exist, such as the actual beta flag group, with how many people it has in the option text when you know it.

Never invent a number, round one up, or guess a source. When you have no data, write the line as a plain string as before; the page shows no warning and no "guess" label.

## Hidden states

Most features add states that nobody planned, such as a sheet that is shared and then edited. For each approach, list to yourself the states that the person, their account, or their content can be in, and how each state starts and ends. Do not show this list on the page; it is a new thing to learn. Look for four problems:

- A state with no way out, such as a card that opens but cannot close on a phone.
- A state the approach makes by itself, such as a first empty sheet. Say so in `cost`.
- Content that already exists in an old state, such as sheets made before the feature. Say what happens to them in `cost`.
- A change in the middle of a state, such as a Pro plan that ends, or a shared link that is opened after an edit.

For each problem, decide who must settle it. When the build can settle it from how the product already works, leave it off the page. When only the user can decide, put it in `choices` with options, or in `questions` when you cannot give options, in plain words: "A student edits a shared sheet. Should the link show the new version?"

## What it breaks

Each approach row shows a red "Breaks" line for every thing that works today and stops working with that approach, such as "Breaks: Tapping a line no longer shows where it came from." Approaches that break nothing show no line. There is no middle level: a thing either breaks or it does not. Only when the selected approach breaks something, a red box under the header says so and asks the user to choose "Break it anyway" or switch to the approach that breaks the fewest things.

Look in these places, and keep only what this feature touches:

- The user's own instructions: global and project guidance files, such as AGENTS.md or CLAUDE.md, and what the user told you earlier in this conversation or in linked ones.
- Other skills that will run during the build, such as a prototype or design skill.
- Earlier decisions recorded in plans, reviews, or commit messages, such as "Exports keep the card layout".
- How the product behaves today, from its README, docs, or code, such as "Deletes happen at once and show Undo".

For each item:

- Write `rule` as how it works today, in plain words, and put where it is written in `from`, such as "Cramboard README" or "Your instructions". Use only what you read. Never invent an item or a source.
- In `breaks`, give each approach that stops it working one line that says what the person will notice, in words they already know: "Sheets lose their drawings", not "Clashes with the drawn-sheets rule". For an instruction or skill, name it: "Skips your rule to try designs in a prototype first". Leave out approaches that break nothing.
- Do not list things that only need care. Put a real risk in the approach's `cost` line instead.
- Leave out technical items that do not change what the person sees, such as which framework guide to read.
- List only items that at least one approach breaks. Check everything above, but leave out what no approach breaks.

When the user picks an approach that breaks something, the picked text says what they accept breaking. Before building, update the source when it is a file you own, such as a README line, or tell the user which file still says otherwise.

## Writing rules

Every word on the page is simple and short. Write like you explain it to a friend in one breath.

- Keep each line to about 10 words. One idea per line. Two short sentences beat one long one.
- Use common words: "use", not "utilize"; "show", not "display"; "big", not "full-screen view".
- Write in the active voice and the present tense: "Students tap a card", not "A card can be tapped".
- Cut filler and hedges: no "simply", "basically", "in order to", "this allows", "may potentially", or "it is important".
- Do not repeat what the heading or label already says. Under "Cost", write "No pictures", not "The cost is that pictures are gone".
- Good, cost, and journey steps can be fragments: "Easy to read. No extra taps."
- No technical words anywhere on the page: no database, table, API, endpoint, component, state, migration, schema, backend, or frontend. Say what the person sees or what gets saved.
- Use numbers the user can feel: taps or clicks to finish, how many screens change.
- Before you publish, read every line once more and cut each word the line works without.
- The template uses one accent colour for selections, and red only for what an approach breaks. The page is always light, with its own colours and a blue accent, so it looks the same in every tool. Do not add a dark scheme. Each part is a light box with a plain text heading and no icon in front. Small parts sit two per row, and Your picks stays in view in a panel on the right; on a phone everything is one column. It has no pill or chip shapes; labels are plain text. Do not add colours, pills, or other styles.
- Also check, without a section of their own: other people the feature touches, such as people who already made things or admins; accessibility; very long or empty content. Mention one in `cost` or `questions` only when it matters.
- Do not add sections to the template. If something important does not fit, put it in one line of your reply.

## Gotchas

- The page cannot send picks back by itself; it has no network or storage. The user copies their picks or replies in chat, so always offer the ready-to-send replies too.
- Approaches that differ only in effort or in code ("quick hack" versus "proper refactor") are one approach. Find a real difference in what the person experiences.
- Do not start building because the user said "let's build X". That message is the trigger for the plan, not approval of an approach.
