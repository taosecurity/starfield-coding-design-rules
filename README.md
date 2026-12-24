# Starfield Coding Design Rules

Coding Design Rules lists the rules we follow when we write code for Starfield: command-line tools, mod scripts, web pages and small helper scripts. It gives ten tenets, twelve core rules, four chapters of rules for each kind of code, and five guardrails for AI coding agents, each with the reason for it and how it is checked.

Open the site: https://taosecurity.github.io/starfield-coding-design-rules/

For AI assistants: [AGENTS.md](AGENTS.md) describes the files in this repository.

## Example

Say you want your own AI coding agent to follow the same core rules.

1. Open the site and scroll to "Copy the core rules" on the home page.
2. Click **Copy** and paste the block into your agent's instructions file.
3. Your agent now starts each job with the twelve core rules, from C1 "Do the job first" to C12 "Review what ships".

## What's on the site

- **Home.** The ten tenets, the twelve core rules at a glance, how the rules are used, a block of the core rules to copy, and the five guardrails for AI agents.
- **Core rules.** C1 to C12, which apply to every kind of code.
- **Tools and libraries.** The rules for our public command-line tools and libraries.
- **Mod code.** The rules for the scripts and records of a Starfield mod. The [Mod Design Rules](https://taosecurity.github.io/starfield-mod-design-rules/) page says what a finished mod must be, and this chapter covers how its code is written.
- **Web pages.** The rules for our web pages and their scripts.
- **Scripts and hooks.** The rules for the small helper scripts and agent hooks that run our own work on Windows.

Every rule has a short ID, such as C3 or T7, so a code review can name the rule behind each finding.

What's new: see the top of the [live page](https://taosecurity.github.io/starfield-coding-design-rules/).

## How the rules were made

The rules come from a month of building and reviewing our own Starfield tools, mods and sites with Claude Code, from late November to mid-December 2026. Each rule traces back to a real problem a review or a test found. The guardrails are shared word for word with the Guardrails page of the [PMT Guide](https://taosecurity.github.io/starfield-pmt-guide/).

## Found a mistake?

Open an issue: https://github.com/taosecurity/starfield-coding-design-rules/issues

## Credits and license

Richard Bejtlich of [Richard Presents Starfield Essentials](https://www.youtube.com/@RichardBejtlich) made this site with Claude, Anthropic's AI model. The tools it names are on the [Richard Presents Development Hub](https://taosecurity.github.io/).

This is an unofficial site, not made or endorsed by Bethesda. Starfield is a trademark of ZeniMax Media.

The site is static HTML with its own CSS and scripts, and it loads nothing from other sites. Its code (layout, menu and Copy button) is under the MIT license; see [LICENSE](LICENSE). Starfield and its names, text and data belong to their owners.
