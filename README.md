# Learning Mode — Cursor Plugin

AI coding assistants are incredible for velocity, but they can be terrible for skill acquisition. If you are trying to learn a new language, framework, or architectural pattern, watching an AI instantly write 400 lines of perfect code doesn't help you learn.

**Learning Mode** is a [Cursor plugin](https://cursor.com/docs/plugins) that forces the AI to stop acting like a code dispenser and start acting like a senior engineering mentor.

It handles the boilerplate, sets up the architecture, and leaves `// TODO(you)` scaffolds where the actual learning happens. You do the hard part; the AI reviews it.

## Features

- **Scaffolding, not solving:** The AI writes the imports, types, and function signatures, but leaves the core logic blank for you.
- **Strict hint escalation:** If you get stuck, the AI won't just give you the code. It gives a conceptual nudge, then a syntax hint, and only gives the full solution if you explicitly demand it.
- **Cleanup pass:** When the task is done, tell the AI to "clean up," and it will automatically strip all the learning artifacts, leaving you with clean, production-ready code.

## Plugin structure

This repo follows the [Open Plugins](https://open-plugins.com) standard:

```text
learning-mode-cursor-rule/
├── .plugin/
│   └── plugin.json          # Vendor-neutral manifest
├── .cursor-plugin/
│   └── plugin.json          # Cursor manifest
├── rules/
│   └── learning-mode.mdc    # The learning mode rule
├── example-usage.md
├── CHANGELOG.md
├── LICENSE
└── README.md
```

## Installation

### Option 1: Install as a plugin (recommended)

1. Clone or copy this repository.
2. For local testing, place the plugin folder in `~/.cursor/plugins/local/learning-mode/`.
3. Restart Cursor or run **Developer: Reload Window**.
4. Enable the plugin in **Settings → Plugins**.

To publish to the Cursor Marketplace, submit this repo at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).

### Option 2: Copy the rule manually

If you prefer not to use the plugin system:

1. Create a `.cursor/rules` directory in your project root.
2. Copy `rules/learning-mode.mdc` into that folder.

## How to use

When you want to learn rather than just ship, open Cursor Chat (Cmd/Ctrl + L) and type:

> "Let's build the user authentication flow in learning mode."

Or, use the strict session opener:

> "Task: Build the user authentication flow. Deliver: scaffold + numbered TODO(you) comments. I'll implement top-to-bottom."

### Start with a plan

Learning Mode works best when the AI has a clear architectural roadmap to follow. If you are building a complex feature, do not jump straight into code.

1. Have the AI generate a step-by-step implementation plan first and save it (e.g. `.cursor/plans/auth-plan.md`).
2. Point the AI to that plan when you open your session: *"Using the auth plan, scaffold Task 1 in learning mode."*
3. Execute the plan one slice at a time.

See [example-usage.md](./example-usage.md) for a full breakdown of how a session looks.

## Contributing

Feel free to open a PR if you have ideas on how to refine the prompting to make the AI an even better teacher!
