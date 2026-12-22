<h1 align="center">Claude Code Skills - Slash Command Workflow Pack for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0969da?style=flat" alt="Version 2026"></p>

<p align="center"><i>Claude Code Skills - slash commands, reusable workflows, coding agent, Windows CLI</i></p>

<p align="center"><img src="./assets/cover.png" alt="Claude Code Skills on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🔧 Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://margaretthompson1990.github.io/claude-code-skills/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend developer who has been using Claude Code Skills for about eight months, mostly on Node and Go services. They keep a small set of slash commands on hand for scaffolding endpoints, reviewing diffs, and writing release notes.

## Opening question

> Q: What does a normal day with Claude Code Skills actually look like?

Most days start with `/scaffold` for whatever module I am touching, then I stay in the same session and run `/review-diff` after every few commits. The rest is just talking to the agent normally. The skills mostly stop me from retyping the same long prompts.
​
## On the workflow

> Q: How do you start a new project?

I run `/init-project` and answer two or three prompts about stack and folder layout. It writes a config file that every other skill reads. Skipping that step is a mistake I only made once, because the later commands fall back to generic defaults that do not match my conventions.

> Q: What happens in the middle of a long session?

When context gets messy, I run `/checkpoint` before cleaning up. It saves a short summary of what changed and what is still open. Twenty minutes later I can run `/resume` and get it back instead of scrolling through a hundred messages trying to remember what broke.

> Q: How do you finish and hand work off?

`/handoff` is the one I use most. It produces a short markdown summary, list of touched files, and anything left unfinished, all in one file I can drop into a pull request. It saves me writing release notes by hand at the end of a sprint.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Long prompts | mostly redundant once skills exist |
| Config file | worth learning early |
| Prompt stacking | overrated in 2025 |
| Default review | best kept at defaults |
| Session resets | cheaper than you think |

## Closing question

> Q: What would you tell someone starting with Claude Code Skills today?

Write the project config file on day one and commit it. Everything else in the pack reads from it, and a shared config means the skills behave the same way for the whole team instead of drifting per machine.

## Notes

Claude Code is a product of Anthropic. Claude Code Skills is a separate skill pack and is not affiliated with or endorsed by Anthropic. Behavior may differ across Claude Code versions.

<!-- m:b10aa03b64 -->

