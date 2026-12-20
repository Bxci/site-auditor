# Site Auditor, AI Website QA & Audit Skill for Claude Code

**Site Auditor** is a free, open-source [Claude Code](https://claude.com/claude-code) skill (Agent Skill) that audits any website, a live URL or a local build, like a real visitor would, and returns a **prioritized fix list** plus a ready-to-paste fix prompt.

Built for Hebrew / RTL sites, but works on any website, landing page, or demo before you ship it or send it to a client.

> בודק אתרים אוטומטי עם AI: עברית, RTL, רספונסיביות, כפתורים וטפסים, לפני שמעלים לאוויר.

## What it checks

| Area | What Site Auditor looks for |
|---|---|
| **Hebrew copy & RTL** | Spelling, gender/number agreement, machine-translated phrasing, inconsistent terms, numbers/phones/prices rendering in the wrong direction, missing `lang="he"` / `dir="rtl"` |
| **AI-slop design** | Purple gradients, glassmorphism, emoji icons, stock heroes, cliché copy, filler sections, distorted AI images, generic card grids |
| **Content depth** | Missing pricing, process, FAQ, reviews, contact/hours/location, can a visitor decide and act? |
| **Responsive layout** | Screenshots at phone (390px), laptop (1280px), desktop (1440px): overlap, cut-off text, horizontal scroll, small tap targets |
| **Functionality** | Every button, link, anchor, form, WhatsApp / `tel:` / `mailto:` link, console errors, broken images and assets |
| **SEO basics** | Page `<title>`, meta description, alt text |

## Output

Findings grouped by severity, **Blockers**, **Quality**, **Polish**, each with what is wrong, where (section + viewport), why it hurts, and the exact fix. Ends with an English fix prompt you can paste straight back into Claude. No invented problems: if the site passes, it says so.

## Install

```bash
git clone https://github.com/Bxci/site-auditor ~/.claude/skills/site-auditor
```

## Usage

In Claude Code, just ask:

- "Audit https://example.com before I send it to the client"
- "QA my local build"
- "בדוק לי את האתר"

or run `/site-auditor`.

Works with the Claude built-in browser, Claude in Chrome, Playwright MCP, or Chrome DevTools MCP.

## Why

AI-built websites ship fast but often look generic, have awkward Hebrew, dead buttons, and broken mobile layouts. Site Auditor is a ruthless website QA reviewer that catches all of it in one pass.

## License

MIT
