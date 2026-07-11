# swiftui-claude-factory

A personal Claude Code factory for building SwiftUI iOS apps end-to-end — from a validated idea to a merged, simulator-tested app — through an orchestrated pipeline of specialized agents, with a single human checkpoint instead of manual prompting at every step.

## Why

Shipping a previous SwiftUI app end-to-end with Claude Code took a lot of manual, ad-hoc prompting: raising tickets, dispatching subagents one at a time, babysitting builds, remembering to test in the simulator, remembering to merge sequentially to avoid conflicts. Along the way a lot of hard-won operational knowledge accumulated — worktree isolation, simulator contention, build DB corruption recovery, sequential merging, resource-aware concurrency — that shouldn't have to be relearned from scratch on the next app.

This repo turns that knowledge into a reusable factory: a Claude Code plugin that any SwiftUI project can install, so building the next app is closer to one prompt and a single approval, not a season of manual orchestration.

## How it works

1. **Research & GTM** (Stage 0) — market/competitor research (including App Store competitor research and user-supplied visual references), positioning, monetization direction, ASO angle. You review and approve the strategy — this is the only step that blocks on a human.
2. **Product → UX → Engineering → Adversarial Review → QA** (Stages 1–5) — fully automated. A Manager agent orchestrates a ticket board, dispatches specialized subagents per stage per ticket in isolated git worktrees, runs every change through an adversarial review (Codex first, Claude fallback), verifies UI changes in the iOS Simulator, and merges sequentially as tickets pass.
3. You get notified (if configured) when the strategy needs approval, when something's stuck and needs you, and when the final product is ready to review.

## Status

Early / personal use. Public repo, but built for one person's workflow — expect sharp edges.
