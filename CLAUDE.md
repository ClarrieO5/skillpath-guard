# SkillPath Guard: notes for Claude sessions

Planning notes, drafts and patches for other projects are local only, in `maintainer/` (git-ignored), and exist only in the maintainer's own copy. If the folder is there, start with `maintainer/STATUS.md` and update it before ending a session. Never commit it.

- Rules: do not merge, publish, tag, submit external issues or PRs, or contact maintainers without the maintainer's explicit approval. No low-value PRs. Never fabricate results.
- Check before pushing: `npm test` and `npm run verify` (Node 20+, no dependencies). Add a regression test in `tests/regressions.test.mjs` for every behaviour change.
- Status of every external contribution: `maintainer/CONTRIBUTION_LEDGER.md`. Do not repeat research in `maintainer/CONTRIBUTION_RESEARCH_2026-11.md` unless upstream changed.
- Releases: follow `docs/RELEASE.md`; lowercase `v` tags.
