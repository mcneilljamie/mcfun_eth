# Project memory

## Product intent & audience

- **Jamm** — decentralized token launchpad and trading platform (Vite + React).
- Features: token creation, trading, AMM on Ethereum and Base; token locking/burning with on-chain tracking; price charts with high-frequency snapshots and historical data.
- Backend: Supabase, with migrations covering indexing, price history, locks/burns, and platform stats.
- Audience: crypto users/degen traders deploying and trading tokens across chains.

## Brand personality & voice

- Not yet established; no explicit branding cues from user so far.

## Visual design & UX direction

- No visual decisions made yet. Follows Tailwind CSS, lucide-react icons, React hooks per template defaults (see `.bolt/prompt` for global design instructions).
- Multi-language support exists (16 languages) — i18n should be considered for any new UI text.

## Decisions, constraints & rationale

- Stack: Vite + React, Supabase backend.
- Project root contains many one-off scripts and docs (potentially worth organizing in a cleanup effort).
- Current session is in plan mode — explore/plan only until user implements.

## Open questions & assumptions

- No explicit brand/design system defined yet — may need to infer from existing components before making design choices.
- Scope of supported chains beyond Ethereum/Base unknown.
- Whether root-level scripts/docs are still maintained or legacy/obsolete is unclear.