<div align="center">

# crafting-bookmarklets

**Say what you want. Get a one-click tool for any web page.**

An agent skill that turns a sentence into a bookmarklet anyone can install,<br>
for everyday browsing, writing, studying and work.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![Node 18+](https://img.shields.io/badge/node-%3E%3D18-339933)
![Zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)

[Install](#install) · [What you can ask for](#what-you-can-ask-for) · [Patterns](#six-patterns) · [How it works](#what-the-agent-takes-care-of)

<img src="docs/demo.png" alt="An article with two bookmarklets running: a floating Word count panel showing 52 words, 210 characters, 1 min to read for the selected paragraph, and orange labels naming the site each outside link leads to" width="820">

</div>

## Why

You keep doing the same small things on web pages: darkening a page that is too bright, counting the words in a draft, copying a table into a spreadsheet. A browser extension is too much for that, and writing a bookmarklet that survives real websites is fiddly.

Bookmarklets are not new: every desktop browser has run them for more than twenty years, with no store and no review. What kept most people away was writing one that survives real websites. That part is now the agent's job.

Tell your agent what you want instead. This skill has it pick the right kind of bookmarklet, build it, test it on a real page, and hand you **one HTML file**. Open it, drag the button to your bookmarks bar, done. Send the same file to family, classmates or colleagues and they install it the same way.

- **Nothing to install.** No store, no account, no permission prompts.
- **Works on any site.** It runs on the page you are looking at.
- **One file to share.** The tool and everything it needs (sounds, icons, word lists) live inside it.
- **Delete it and it is gone.** Nothing runs in the background and nothing is left behind.

## Install

Works with any agent that reads [Agent Skills](https://agentskills.io) (`SKILL.md`): Codex, Cursor, Gemini CLI, GitHub Copilot, Claude Code, OpenCode and more.

**[skills](https://github.com/vercel-labs/skills) CLI**:

```bash
npx skills add runkids/crafting-bookmarklets
```

**[skillshare](https://github.com/runkids/skillshare)**, to sync it to every agent you use:

```bash
skillshare install runkids/crafting-bookmarklets
skillshare sync
```

**By hand**: copy `skills/crafting-bookmarklets` into your agent's skills folder.

```bash
git clone https://github.com/runkids/crafting-bookmarklets
cp -R crafting-bookmarklets/skills/crafting-bookmarklets ~/.agents/skills/   # or your agent's folder below
```

| Agent | Skills folder |
|---|---|
| Shared (Codex, Amp and others scan it) | `~/.agents/skills` |
| Codex | `~/.codex/skills` |
| Cursor | `~/.cursor/skills` |
| Gemini CLI | `~/.gemini/skills` |
| GitHub Copilot | `~/.copilot/skills` |
| Claude Code | `~/.claude/skills` |
| OpenCode | `~/.config/opencode/skills` |
| Windsurf | `~/.codeium/windsurf/skills` |

Then ask your agent: *"Make me a bookmarklet that …"*

## What you can ask for

No coding needed. One sentence, one bookmark:

| | You say | You get |
|---|---|---|
| 🏠 Everyday | *"Dark mode on any website"* | Click to darken, click again to restore; pictures keep their colours |
| 🏠 Everyday | *"Show me where a link goes before I click it"* | Every outside link labelled with the site it leads to |
| 🏠 Everyday | *"Work out the price per 100 g while I shop"* | The unit price shown beside each price |
| ✍️ Writing | *"Count the words in what I select, and the reading time"* | A live panel; CJK text counted by character |
| ✍️ Writing | *"Copy this page as a citation"* | Title, site, link and date copied in one click |
| 🎓 Study | *"Hide the answers until I click them"* | Quiz yourself; click again to show everything |
| 🎓 Study | *"Read the paragraph I select out loud"* | The browser's built-in speech, one click away |
| 💼 Work | *"Save this table as a file Excel can open"* | A CSV download with non-Latin text intact |

More ideas, grouped by area: [`references/ideas.md`](skills/crafting-bookmarklets/references/ideas.md)

## Using what you get

1. Open the install page the agent gives you.
2. Drag the button to your bookmarks bar (no bar? <kbd>⌘</kbd> <kbd>⇧</kbd> <kbd>B</kbd> / <kbd>Ctrl</kbd> <kbd>⇧</kbd> <kbd>B</kbd>).
3. Go to any page and click the bookmark.

On a phone or tablet, tap **Copy the code** on the install page and follow its steps to paste it into a bookmark. Install pages come in English, Traditional Chinese and Simplified Chinese.

## Six patterns

The agent matches your request to one of six patterns. Each ships with a working tool you can install as is.

| Pattern | Behaviour | Included tool |
|---|---|---|
| **One-shot** | Does one thing, shows a toast that fades | Copy the page's title and link |
| **Toggle** | Click on, click off; the page goes back to normal | Dark mode for any site |
| **Panel** | A floating window with inputs and live results | Word count and reading time |
| **Overlay** | Labels over the page that follow scrolling | Where outside links lead |
| **Extract** | Turns page content into a file or the clipboard | Table to spreadsheet (CSV) |
| **Loader** | Loads a script you host, so updates need no reinstall | A tool a whole class or team shares |

## What the agent takes care of

- **Packs assets in**, so the tool works offline with no server.
- **Isolates its UI** in a Shadow DOM, so the site's styles and the tool's never clash.
- **Checks the site's security rules** (CSP, Trusted Types) and avoids what they block.
- **Tests on the real page**, then clicks a second time to make sure it switches off cleanly.
- **Talks to people, not developers**: every message appears on the page, in their language.
- **Writes the hand-over**: install steps for desktop and phone, and what the tool changes or sends.

When a bookmarklet is the wrong tool (it must run without a click, needs another site's data, or many people depend on it long term), the agent says so and recommends an extension instead.

## Build by hand

```bash
cd skills/crafting-bookmarklets
node scripts/build.mjs patterns/panel.js --title "Word count" --lang en --out word-count.html
open word-count.html
```

| Option | Purpose |
|---|---|
| `--asset name=path` | Pack a file in: `.json` becomes data, text stays text, anything else becomes a Blob via `assetBlob(name)` |
| `--title`, `--about` | Button label and the install page's description |
| `--lang` | Install page language: `en`, `zh-Hant`, `zh-Hans` (add one in `COPY`) |
| `--emit-js` | Write the exact script the bookmark runs, for testing |

The build prints the bookmarklet's size and warns past Chrome's 2 MB limit.

<details>
<summary>Repository layout</summary>

```text
skills/crafting-bookmarklets/
├── SKILL.md                     the workflow the agent follows
├── patterns/*.js                one working tool per pattern
├── references/ideas.md          requests by area, mapped to patterns
├── references/page-interop.md   typing into framework inputs, files, the page's own API
├── references/limits.md         size, CSP, Trusted Types, browsers and phones
└── scripts/build.mjs            source + assets → install page
docs/demo.png                    the screenshot above
```

</details>

## License

[MIT](LICENSE)
