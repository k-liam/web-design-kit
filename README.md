# Web Design Kit

Six skills that help Claude design and build better-looking websites, in one install.
A skill is a set of instructions Claude reads when a job calls for it.

## Install

You need [Claude Code](https://claude.com/claude-code). Open the Terminal app and run these two lines, one at a time:

```bash
claude plugin marketplace add k-liam/web-design-kit
```

```bash
claude plugin install web-design-kit@web-design-kit
```

Then start a new Claude Code session.

Python 3 is also needed for the style search in `ui-ux-pro-max`. If it is missing, ask Claude to help you install it.

## Use it

Just describe what you want. Claude picks the right skill. For example:

- "Design a homepage for a family-owned landscaping company."
- "This page looks generic. Give it more personality."
- "Check my site for accessibility and phone layout problems."
- "Suggest colors and fonts for a law firm website."
- "Rewrite the About page so it doesn't sound like AI."

To choose one yourself, type its name, such as `/web-design-kit:frontend-design`.

## What's inside

| Skill | What it helps with | Made by | License |
|---|---|---|---|
| `frontend-design` | The overall look: layout, type, color | [Anthropic](https://github.com/anthropics/skills) | Apache 2.0 |
| `ui-ux-pro-max` | Searchable styles, palettes, font pairings, usability rules | [nextlevelbuilder](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | MIT |
| `antialgorithm` | Avoiding the generic AI look | [mankidev](https://github.com/mankidev/antialgorithm) | MIT |
| `canvas-design` | Posters and graphics as PNG or PDF | [Anthropic](https://github.com/anthropics/skills) | Apache 2.0 |
| `react-best-practices` | Faster sites built with React or Next.js | [Vercel](https://github.com/vercel-labs/agent-skills) | MIT |
| `humanizer` | Website copy that sounds like a person | [blader](https://github.com/blader/humanizer) | MIT |

## Credits

The skills belong to the authors above and keep their own licenses. This repo only bundles them.
Changes from the originals: script paths in `ui-ux-pro-max` were updated to work in this bundle, and files not needed to run the skills (such as READMEs and tests) were left out.
