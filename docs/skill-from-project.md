# Turning project work into a skill

Each skill in this catalog started as a fix during a real project. This is the process.

## 1. Notice the repeat

A skill is worth writing when one of these happens:

- You gave the agent the same correction for the second time ("no purple gradients", "check the price before generating").
- A task took several tries until a specific order of steps worked.
- A client rejected work for a reason you can write down as a rule.

## 2. Write it down while it's fresh

At the end of the session, write:

- **Trigger:** the situation, in words a user would actually type.
- **Steps:** the order that worked.
- **Rules:** what to always do and what to never do, each with a one-line reason.
- **Example:** one real before/after, with client details removed.

## 3. Strip anything private

Before the skill leaves the project, remove client and brand names, account, ad, sheet and phone IDs, internal URLs, local paths and prices. Replace them with placeholders such as `<BRAND>` and `<ACCOUNT_ID>`.

Search for leftovers:

```
grep -rniE '@|\+994|token|secret|/Users/|http' skills/my-skill
```

## 4. Make it general

Ask: would someone who has never seen this project still use this skill? If it only applies to one client, keep it private in that project's `.claude/skills/` folder.

## 5. Put it in a plugin and test it

Add the skill to the plugin it fits, or start a new plugin repository. Install it from a local path, run one real prompt, and fix the trigger if it fires too often or too rarely.

## 6. Publish and list it

Push the plugin repository, then add or update its entry in [`.claude-plugin/marketplace.json`](../.claude-plugin/marketplace.json). Follow the [contributing guide](../CONTRIBUTING.md#adding-a-plugin-to-the-catalog) to validate the catalog, and update the matching plugin table in the [README](../README.md#plugins).
