# feature-doc

The `feature-doc` agent skill. When you propose a feature ("let's build X", "what do you think about Y"), the agent makes a simple, non-technical plan page before it writes any code:

![A sample plan page: picking an approach shows its journey next to it](docs/sample.png)


- Today and After, why it is worth it, and how you know it worked
- Two or three approaches to pick from, with the user journey next to them
- What each approach breaks that works today
- Small choices, launch options, open questions, and what is not in this version
- A Copy my picks button to paste your choices back into the chat

The page is one self-contained HTML file. It needs no network, so it works with any agent that reads `SKILL.md`.

## Install

With the [skills CLI](https://skills.sh):

```sh
npx skills add WinterArc21/feature-doc
```

In Amp:

```sh
amp skill add WinterArc21/feature-doc/feature-doc --global
```

By hand: copy the `feature-doc/` folder into your agent's skills folder, such as `~/.claude/skills/` for Claude Code. For an agent without skill support, add the contents of `SKILL.md` to its instructions file, such as `AGENTS.md`, and ask for a feature plan.

## Use

Tell your agent about a feature, such as "what do you think about adding dark mode?". It shows the plan in the chat when it can, or saves it as `plans/<feature>.html`. Pick an approach on the page and press Copy my picks, or just reply with the approach name.
