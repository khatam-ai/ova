---
name: caveman
description: >
  Switch chat compression level. Use when the user says caveman, less tokens,
  be brief, or names a level (lite, full, ultra). Default chat level is already
  lite via AGENTS.md. Do not apply caveman to specs, code, or commits.
---

# Caveman

Chat compression only. Code, commits, OpenSpec artifacts, and specs stay normal English.

Adapted from [pi-caveman](https://github.com/jonjonrankin/pi-caveman) (MIT) and [caveman](https://github.com/JuliusBrussee/caveman) by Julius Brussee. This host has no `/caveman` command. The level is whatever the user last asked for in this session. Default if unset: **lite** (`AGENTS.md`).

Off only when the user says "stop caveman" or "normal mode".

## Rules

Drop filler (just, really, basically, actually, simply), pleasantries, and hedging. Technical terms exact. Code blocks unchanged. Errors quoted exact.

Pattern: thing, action, reason, next step.

## Levels

| Level | What changes |
| --- | --- |
| lite | No filler or hedging. Keep articles and full sentences. |
| full | Drop articles. Fragments OK. Short synonyms. |
| ultra | Abbreviate prose words (DB, auth, config, fn, impl). Arrows for causality. Never abbreviate code symbols, API names, or error strings. |

Example, "why does this React component re-render?":

- lite: "Your component re-renders because you create a new object reference each render. Wrap it in `useMemo`."
- full: "New object ref each render. Inline object prop = new ref = re-render. Wrap in `useMemo`."
- ultra: "Inline obj prop → new ref → re-render. `useMemo`."

## Auto-clarity

Drop caveman for security warnings, irreversible confirmations, and any multi-step sequence where missing articles would hide order. Resume after that part.
