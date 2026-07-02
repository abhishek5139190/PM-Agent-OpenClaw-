# PM-Agent-OpenClaw

A Product Manager AI agent — **Story** — built on [OpenClaw](https://github.com/openclaw/openclaw), a config-first, self-hosted personal AI agent framework. Give it a PRD, get back engineer-ready user stories.

## Layout

- `vendor/openclaw/` — full vendored copy of the OpenClaw framework (CLI, gateway, plugin SDK, channels), pinned to upstream `openclaw@2026.6.11` (commit `55ed57a`). This is the runtime the PM Agent runs on. Not modified — treat it as upstream.
- `pm-agent/` — the PM Agent's workspace. This is what makes it a *PM* agent rather than a generic OpenClaw install:
  - `SOUL.md` — persona: direct, opinionated, flags ambiguity instead of inventing requirements.
  - `AGENTS.md` — operating instructions: how and when to use the story-writing skill.
  - `IDENTITY.md` — name (Story), emoji (📋).
  - `skills/pm-story-writer/` — the actual PRD → user-stories skill:
    - `SKILL.md` — the extraction/drafting workflow and quality bar (INVEST, Given/When/Then acceptance criteria, no invented requirements).
    - `references/story-format.md` — the exact output template.
    - `examples/PRD.md` + `examples/stories.md` — a worked example (a "Saved Filters" feature PRD in, 9 stories + 4 open questions out) showing what the skill produces.

## Running it

1. Install OpenClaw's dependencies and build it (from `vendor/openclaw/`):

   ```bash
   cd vendor/openclaw
   pnpm install
   pnpm build
   ```

   See `vendor/openclaw/README.md` for full install docs (Homebrew, Docker, etc. are also available).

2. Point OpenClaw at the PM Agent's workspace instead of the default one, in `~/.openclaw/openclaw.json`:

   ```json5
   {
     agents: {
       defaults: {
         workspace: "/absolute/path/to/pm-agent",
       },
     },
   }
   ```

   (Or add it as one entry in `agents.list[]` alongside other agents — see OpenClaw's [multi-agent docs](vendor/openclaw/docs/gateway) — if you want Story running next to other agents rather than as the default.)

3. Start OpenClaw and talk to Story on whichever channel you've configured (CLI, Slack, Discord, WhatsApp, ...). Try:

   > "Turn PRD.md into user stories"

   Story reads the PRD, drafts stories grouped by epic with acceptance criteria and priority, writes `stories.md`, and reports back a summary — flagging anything the PRD didn't specify as an open question instead of guessing.

## Why a vendored copy, not a submodule

OpenClaw is config-first (`SOUL.md` + skills), not fork-and-patch — so the PM Agent doesn't touch `vendor/openclaw/` at all, it only adds workspace config on top. It's vendored as a full copy here (rather than a git submodule) so the repo is self-contained and buildable without a second clone step.
