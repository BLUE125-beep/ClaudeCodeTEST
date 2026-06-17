# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a Claude Code test and configuration repository. It currently holds project-level Claude Code settings and will grow as work is added.

## Claude Code Configuration

- **Default mode**: `plan` — Claude presents a plan and waits for approval before executing actions.
- **Local settings** (`.claude/settings.local.json`) are gitignored; only shared project settings belong in `.claude/settings.json`.

## Git & GitHub Workflow

- Remote: `https://github.com/BLUE125-beep/ClaudeCodeTEST`
- Branch: `main` (default, also the PR base branch)
- Commit message style: short imperative subject line, no trailing period.

**Commit and push after every meaningful unit of work.** Do not batch up many changes into one commit at the end. After each logical step — adding a file, completing a feature, changing config — stage the relevant files, commit with a clean message, and push to GitHub immediately. This ensures there is always an up-to-date remote backup and makes it easy to revert any specific change.
