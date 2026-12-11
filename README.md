<a href="https://lennix1337.github.io">
  <img src="./assets/banner.webp" width="100%" alt="lennix: an obsidian core with glowing orange veins, bound by slowly turning steel chains" />
</a>

<p align="center">
  <a href="https://lennix1337.github.io"><b>Open the 3D site</b></a> and scroll to break the chains.
</p>

I build the tools AI agents use to read, map and change real codebases.

The language is a detail. The work is the spec, the contracts, the failure modes
and the proof that the deploy did what it said.

## What's running right now

An engineering team of AI agents that I designed, run and keep tuning. It lives on an always-on server,
reports to me on Slack, and uses every package below on itself, every day:

- **A lead agent with memory that never resets** ([pi-optchat](https://github.com/lennix1337/pi-optchat)). It keeps every decision from months of work, writes contracts for the workers, reviews their diffs and ships them through CI.
- **A fleet of workers on Claude, Codex and Gemini**, each in its own git worktree, routed by the job and by the quota each account has left ([pi-subagents](https://github.com/lennix1337/pi-subagents), [pi-multi-account](https://github.com/lennix1337/pi-multi-account)). Project bots with their own names and avatars answer in their Slack channels and hand work back to the lead.
- **Tools the fleet runs on:** [axish](https://github.com/lennix1337/axish) is the fast shell and MCP server for agents on Windows, [ripwire](https://github.com/lennix1337/pi-ripwire-but-better) maps the code before any edit, [pi-agent-desktop](https://github.com/lennix1337/pi-agent-desktop) drives native apps, and [Genexus18MCP](https://github.com/lennix1337/Genexus18MCP) lets them work inside GeneXus knowledge bases.
- **CI that wakes the agent up** ([pi-gitwatch](https://github.com/lennix1337/pi-gitwatch)): a red check, a merge conflict or a green build triggers the next move, with no polling.
- **Guardrails that hold:** a failing test before the fix, a model reviewer on every PR, secrets the model never sees ([pi-vault](https://github.com/lennix1337/pi-vault)), and production deploys or anything that spends money still wait for my yes.
- **It measures itself:** memory, latency, tokens and quota per delivery are tracked, and every day ends with a retro that ships fixes for what went wrong.

The board is live data from those repos, refreshed every six hours by a GitHub Action.

<img src="./assets/board.svg" width="100%" alt="Split-flap departures board: last push, version, pull requests merged in 30 days and CI status of each project" />

## Published on npm

Packages people install, with live monthly downloads.

| Project | What it is | Stack |
| --- | --- | --- |
| **[Genexus18MCP](https://github.com/lennix1337/Genexus18MCP)** <br> ![npm](https://img.shields.io/npm/dm/genexus-mcp?style=flat-square&label=npm%2Fmonth&labelColor=000000&color=ff5a1f) | MCP server for working inside GeneXus knowledge bases: native SDK support for 16–18 and basic legacy compatibility back to 8, plus an independent Rust engine for a bounded portable subset. `npx genexus-mcp@latest init` | C#, Rust, TypeScript |
| **[axish](https://github.com/lennix1337/axish)** <br> ![npm](https://img.shields.io/npm/dm/@lennix1337/axish?style=flat-square&label=npm%2Fmonth&labelColor=000000&color=ff5a1f) | Windows-native shell, resident daemon and MCP server for coding agents, built on AXI (Agent eXperience Interface): no PowerShell cold starts, in-process ripgrep and coreutils, process trees killed on timeout, compact output with the full log on disk. | Rust |
| **[pi-agent-desktop](https://github.com/lennix1337/pi-agent-desktop)** <br> ![npm](https://img.shields.io/npm/dm/@lennix1337/pi-agent-desktop?style=flat-square&label=npm%2Fmonth&labelColor=000000&color=ff5a1f) | Computer use for the Pi coding agent: drive native Windows, macOS and Linux apps through the accessibility tree. | TypeScript |
| **[pi-vault](https://github.com/lennix1337/pi-vault)** <br> ![npm](https://img.shields.io/npm/dm/@lennix1337/pi-vault?style=flat-square&label=npm%2Fmonth&labelColor=000000&color=ff5a1f) | Secrets for agents without the model seeing them: named credentials injected into one command, output redacted. | TypeScript |
| **[pi-ripwire-but-better](https://github.com/lennix1337/pi-ripwire-but-better)** <br> ![npm](https://img.shields.io/npm/dm/@lennix1337/pi-ripwire-but-better?style=flat-square&label=npm%2Fmonth&labelColor=000000&color=ff5a1f) | Ripwire code navigation inside Pi: flows, callers and impact before an edit, explicit project checks, bounded evidence. | TypeScript |

Upstream: I wrote the [native Windows port](https://github.com/redhat-et/ripwire/pull/44) of **[ripwire](https://github.com/redhat-et/ripwire)**, the zero-dependency C++23 code-map CLI these tools use: 8,900 lines across 175 files on Clang and the MSVC ABI. [Case study](https://lennix1337.github.io/ripwire-windows-port.html)

These days mostly **TypeScript, Rust and C#**, with C++, PowerShell, Node.js, PostgreSQL, Docker and GitHub Actions around them,
and a fleet of Claude, Codex and Gemini agents doing the typing while I write the specs and review.

<a href="https://lennix1337.github.io">
  <img src="./assets/summon.webp" width="100%" alt="The chains re-form into a summoning circle around the glowing core" />
</a>

<p align="center">
  <b>Summon me:</b>
  <a href="https://lennix1337.github.io">lennix1337.github.io</a>
</p>
