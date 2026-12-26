# Verify Reel Claims

> Stop building on guessed lists. Extract the exact items a video mentions and verify every claim against the primary source.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-blue.svg)](#install)
[![Stars](https://img.shields.io/github/stars/huzicuvas/verify-reel-claims?style=social)](https://github.com/huzicuvas/verify-reel-claims/stargazers)

![Verify Reel Claims](docs/hero.png)

## Why this exists

A 60-second video says '4 banned books'. Your agent guesses 10 classics and builds a podcast on the wrong list. This skill forces exact extraction first.

## What it does

- Checks price/plan/input on the vendor's own site, not the caption
- Resolves gated/truncated links to the exact repo before installing
- Extracts exact mentioned items in order, with count, before any derivative work
- Never substitutes a likely/classic list for the video's actual list

## Install

### Muse / Muse

```bash
git clone https://github.com/huzicuvas/verify-reel-claims.git
cp -r verify-reel-claims ~/.muse/skills/verify-reel-claims
```

Or copy this folder into your project's `.muse/skills/` directory.

### Any agent that reads SKILL.md

Copy `SKILL.md` (and `examples/`, `templates/`, `scripts/` if present) into your agent's skills folder, then restart / reload skills.

## Use

Say: **"verify this reel"**

## Examples

See [`examples/`](examples/) for fictional, copy-ready examples.

## Requirements

- An AI agent that can read `SKILL.md`
- The reel/video link (Instagram, TikTok, YouTube) or the video file
- Web access for the agent to check the primary source (vendor site, repo, official page)
- No API keys required

## Install — step by step

1. Clone this repo: `git clone https://github.com/huzicuvas/verify-reel-claims.git`
2. Copy the folder into your agent's skills directory (for Muse: `cp -r verify-reel-claims ~/.muse/skills/verify-reel-claims`), or into your project's `.muse/skills/`.
3. Restart the agent / reload skills so it picks up `SKILL.md`.
4. Test it with one of the trigger phrases below. If the agent answers without following the skill's structure, the folder is in the wrong place — check the path in step 2.

## Before / after

**Before:** Video says “4 banned books”. Agent guesses 10 classics and builds a podcast on the wrong list.

**After:** Agent extracts the exact 4 titles from frames/transcript, verifies each “banned” claim against sources, and reports: 1 prison-restricted, 3 no ban evidence — marketing, not fact.

## Trigger usage

Say any of these to your agent:

- "verify this reel"
- "check this claim before we build"
- "extract the exact list from this video"


## Star this repo

If this saved you one bad output, a star helps other builders find it. ⭐

## License

MIT — see [LICENSE](LICENSE).

## Use with any AI

This skill is AI-agnostic. The same instructions work in Muse, ChatGPT, Gemini, Cursor, Windsurf, Copilot, or any chat AI — pick your route:

### Claude Code / Claude.ai
Copy this folder into your skills directory (Claude Code: `~/.claude/skills/verify-reel-claims/`), or upload `SKILL.md` as a Claude.ai Skill / project knowledge. Trigger it by name: “verify-reel-claims”.

### ChatGPT (Custom GPT / Instructions)
Create a Custom GPT (or paste into Custom Instructions) and paste the full contents of [`PROMPT.md`](PROMPT.md) as its instructions. No code needed.

### Gemini (Gems)
Create a Gem and paste the full contents of [`PROMPT.md`](PROMPT.md) as the Gem's instructions.

### Cursor / Windsurf
Add `PROMPT.md` as a rule: Cursor → `.cursor/rules/verify-reel-claims.mdc`; Windsurf → `.windsurf/rules/verify-reel-claims.md`. Or reference it with `@PROMPT.md` in chat.

### Muse
Paste `PROMPT.md` into `.github/muse-instructions.md`, or attach it in Copilot Chat.

### Any other AI (generic system prompt)
Paste the full contents of [`PROMPT.md`](PROMPT.md) as the system prompt / first message, then give your request. Works with any model that follows instructions.

> `SKILL.md` is the canonical version (standard skill frontmatter). `PROMPT.md` is the same behaviour as a copy-paste prompt with no platform-specific wording.
