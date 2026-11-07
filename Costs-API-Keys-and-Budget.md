# Costs, API Keys & Budget

![The Settings page's BYOK overrides](images/settings.jpg)

## What's free

The scanner is 100% free and local: module discovery, every XML/composer/PHP
parser, the dependency graph, and the entire
[quality and security toolchain](Quality-and-Security-Checks) run with no
AI involved and no API key at all. You can run the whole stack with every
key left blank and still get a fully populated [Modules](Modules) list,
[Stats](Stats) dashboard, [Repos](Repos) view, and every quality badge.

## What costs money, and why

Two things call a real, paid third-party API:

1. **The AI-written part of a module's page** — the Overview, Features,
   Risks, and everything else described in
   [The Module Page](The-Module-Page). One LLM call per changed file, plus
   one to synthesize them together into the final README.
2. **[Chat](Chat)** — one LLM call per message, plus a one-time embedding
   call per analyzed chunk so the hybrid search has something to retrieve
   from.

Both go through [LiteLLM](https://docs.litellm.ai/) (bring-your-own-key —
no shared or free tier bundled with the project), which is why
`ANTHROPIC_API_KEY` and `OPENAI_API_KEY` exist in `.env.example`: Anthropic
Claude for the two write-ups above and chat, OpenAI for embeddings.
DeepSeek and a local Ollama model are wired as dormant, cheaper/free BYOK
alternatives.

## Real measured cost

Against a real 760-module store: roughly **$0.002** per changed file and
**$0.002–0.08** per module synthesized (the higher end only if you enable
the optional stronger `SYNTHESIS_MODEL` for better reliability at real
fleet scale — see `CLAUDE.md`). Chat costs one LLM call per message, same
budget pool as the above.

## Changing keys without restarting

The **Settings** page lets you override the model and API key for chat/
analysis and for embeddings independently, live, without touching `.env` or
restarting any container. Leaving a field blank keeps the current value;
"Reset to .env default" clears an override and falls back to what's
configured in `.env`. Changing the embedding model here is validated with
one real, tiny live call before it's saved, so a model with a different
output dimension than what's already stored can't silently corrupt search.

## The budget cap

`LLM_MONTHLY_BUDGET_USD` (default $20) is a hard safety cap, not just an
estimate: every AI call checks spend-so-far first, and once the cap is hit,
affected modules move to a `paused_budget` state — visible directly in the
[Modules](Modules) list's State column and reflected in the
"Have an AI-generated doc" ring on [Stats](Stats) — instead of silently
continuing to spend. Raise the cap in `.env` and restart the `worker`
container, then run `resume-budget` (a CLI command, not automatic — a plain
rescan preserves a paused module's unanalyzed state rather than silently
re-queuing it) to pick every paused module back up.
