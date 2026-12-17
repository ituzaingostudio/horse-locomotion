# horse-locomotion

Not a game: a reusable, plug-and-play library that gives any game a horse that moves with
pure realism, with RDR2's horses as the bar. An engine-agnostic C core (one public
header, plain Makefile) plus thin engine adapters (Godot first), riderless, driven by
published equine biomechanics. Lightweight: at most 0.5 ms and 16 MB per horse.

The spec is `docs/BRIEF.md`; decisions are in `docs/DECISIONS.md`. Research behind them:
`docs/refs/reports/` (approaches compared; MVP gaps: which constants are sourced, which
must be tuned, footage and tooling).

## Not doing

- Not a game itself.

## Constraints

- Development costs $0 (workspace rule).
- Lightweight, low RAM use, but more flexible than Caballus's limits.
- Original work: nothing taken from RDR2 or other games (assets, animation data, code);
  RDR2 is only the bar for realism.

## Rules

- **The repo is public and MIT.** Only MIT-compatible code and only public-domain or CC0
  data and footage go in. PFERD mocap and CC BY/other video are for local comparison only:
  never commit them or anything derived from them beyond compared numbers.
- **Every constant is logged** as sourced (with its citation) or tuned by eye; a tuned
  value is replaced when data appears.
- Self-merge once `local-ci` passes (workspace default).
- **Refresh the progress page after each merge**
  (https://horse-locomotion.ntfifwyb.workers.dev, a Cloudflare Worker of static files,
  deployed with wrangler). Its numbers are counted from the repo and the benchmarks, not
  typed; its media (films and stills of each gait beside Muybridge, release by release)
  are rendered headless from the viewer. Theme: `docs/design/progress-page-theme.dc.html`
  (field notebook; keep it away from the cream-and-serif look).
