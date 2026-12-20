# Contributing

Thanks for helping. Contributions are welcome in English, Azerbaijani or Russian.

## Where to send what

| You want to | Go to |
|---|---|
| Fix or improve an existing skill | That plugin's repository: [anti-slop-skills](https://github.com/samigiman/anti-slop-skills), [ui-craft-skills](https://github.com/samigiman/ui-craft-skills), [shorts-video-skills](https://github.com/samigiman/shorts-video-skills), [design-workflow-skills](https://github.com/samigiman/design-workflow-skills), [phone-use-skills](https://github.com/samigiman/phone-use-skills) |
| Report a skill that triggered at the wrong time or gave a bad result | An issue in that plugin's repository, with the prompt you used and what happened |
| Propose a new skill or plugin for the catalog | An issue here, using the **New skill** template |
| Fix the catalog (install problems, README, marketplace.json) | A pull request here |

## Good contributions

- **A failing example.** "I asked for X, the skill did Y." This is the most useful thing you can send, because skills improve from real misses.
- **A narrower trigger.** If a skill's `description` makes it fire on unrelated tasks, propose tighter wording.
- **A translation** of a skill's examples or of a README.
- **A new skill** that came from a problem you solved more than once.

## Writing a skill

A skill is a folder with a `SKILL.md`:

```markdown
---
name: my-skill
description: Use when <concrete situation>. Does <what>. Not for <nearby case>.
---

# My skill

Steps, rules and examples the agent should follow.
```

Rules for this catalog:

1. **The description is the trigger.** Say when to use it and when not to.
2. **Instructions, not marketing.** No "powerful", "seamless" or invented numbers.
3. **No private data.** No client names, account IDs, phone numbers, tokens or local paths.
4. **Credit upstream.** If you adapted someone else's skill, keep their license and link it at the top.
5. **Test it once.** Install it locally (`/plugin marketplace add ./path`) and run one real prompt before opening the PR. Say in the PR what you tried.

## Adding a plugin to the catalog

Add an entry to `.claude-plugin/marketplace.json` that points at the plugin's own public repository, then run:

```
claude plugin validate .
```

Include the validation output in the PR.
