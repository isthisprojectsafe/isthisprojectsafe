# IsThisProjectSafe? for AI agents

**Check a GitHub repository or an agent skill before your AI installs it.**

[IsThisProjectSafe?](https://isthisprojectsafe.com) publishes security reports of public GitHub repositories. An AI reads the code inside an isolated container, without running it, and writes down a verdict, a score from 0 to 100, how sure it is, each finding with its file, and the servers the code contacts.

This repository connects your assistant to those reports, with a skill, a Claude Code plugin and an MCP server. It is free, with no account and no key, and it only reads.

## Example

> **You:** Install the mksglu/context-mode skill.
>
> **Your agent:** I looked it up first. IsThisProjectSafe? rated it safe on December 12, 2026: 99/100, with 91% confidence. It has one low finding: the code the skill runs has your user's permissions, so its "sandbox" doesn't isolate it from your computer. The servers in the code are all in the README. [Read the report](https://isthisprojectsafe.com/en/r/mksglu-context-mode). Shall I install it?

## Install

**The skill**, for Claude Code, Codex, Cursor and other agents that use skills:

```sh
npx skills add isthisprojectsafe/isthisprojectsafe
```

**The Claude Code plugin**, with the skill and the MCP server:

```
/plugin marketplace add isthisprojectsafe/isthisprojectsafe
/plugin install is-this-project-safe@isthisprojectsafe
```

**The MCP server alone**, for Claude, ChatGPT, VS Code, Cursor, Codex and any app that takes a remote server. It uses Streamable HTTP and has no sign-in. [Steps for each app](https://isthisprojectsafe.com/en/agents).

```
https://isthisprojectsafe.com/mcp
```

**Nothing to install:** an assistant that opens web pages can read `https://isthisprojectsafe.com/check.md?repo=OWNER/NAME`.

## Tools of the MCP server

| Tool | What it gives you |
| --- | --- |
| `check_repository` | The report of one repository or skill. It takes `owner/name`, a GitHub address or an install command. |
| `find_reports` | The finished reports, by words (the name of a skill works too), kind, category or verdict. |

## How to read the answer

| Status | What it means |
| --- | --- |
| `analyzed` | There is a report: safe (80-100), caution (60-79) or danger (0-59). |
| `inconclusive` | A run finished, but it could check too little. Treat it as no report. |
| `analyzing`, `queued` | No report yet. |
| `not_analyzed` | Nothing about it here, which says nothing about its safety. |

## Good to know

- A report is an automated opinion about the code on the day of the analysis. It is a signal, not a guarantee: see [how the analysis works](https://isthisprojectsafe.com/en/method) and what it can't see.
- Most repositories don't have a report yet. The skill then tells your agent what to check by hand, and you can add the repository to the [free queue](https://isthisprojectsafe.com/en#analyze). The finished ones are [all public](https://isthisprojectsafe.com/en/explore).
- The plugin runs no code on your computer: it is the text of the skill and the address of the server. A lookup sends us the name of the repository and nothing of your code, and we don't store it. Keep the names of private ones to yourself. [Privacy](https://isthisprojectsafe.com/en/terms)
- To dispute a report, or if something doesn't work: contact@isthisprojectsafe.com

## Show the badge

In the README of your own project, the badge follows its latest report:

```md
[![IsThisProjectSafe?](https://isthisprojectsafe.com/badge/OWNER/NAME.svg)](https://isthisprojectsafe.com/OWNER/NAME)
```

## License

MIT, for what is in this repository. The reports are on the site, under [its terms](https://isthisprojectsafe.com/en/terms).
