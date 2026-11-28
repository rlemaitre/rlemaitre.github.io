---
title: claude-plugins
summary: Claude Code plugins for developing with AI agents, with a pre-PR review gate, PR follow-up, and repeated review comments turned into rules.
repo: https://github.com/rlemaitre/claude-plugins
tags: [AI, Claude Code, Tooling]
order: 0
---

My plugin marketplace for Claude Code, installed with `claude plugin marketplace add rlemaitre/claude-plugins`.
pr-flow runs reviews and a comprehension check before a PR, follows the PR once it is open, and turns the review comments that keep coming back into rules.
kaizen gives each task (a fix, a review, a new feature) its own workflow, and other plugins cover IntelliJ, worktrees and spreadsheets.
