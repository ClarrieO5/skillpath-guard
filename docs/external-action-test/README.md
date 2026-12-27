# Consumer test kit for the SkillPath Guard Action

Purpose: run the Action from a **separate repository**, as a real user would (never done yet). Status: run on GitHub 2026-11-10; results and run URLs in `docs/VALIDATION.md`.

## Steps
1. Create a new public repository under your account, e.g. `skillpath-guard-consumer-test` (empty, no README).
2. Copy this folder's contents into it, renaming `dot-github` to `.github`:
   `skills/`, `shared/`, `broken/`, `vendored/`, `.github/workflows/skillpath-guard.yml`.
3. Push to `main`. The workflow runs on push (or use **Actions > skillpath-guard-consumer-test > Run workflow**).
4. After the v0.3.0 tag exists, change `@main` to `@v0.3.0` in the workflow and run again.

## Expected (all 6 jobs green; "fails" jobs assert the Action step failed)
| Job | Checks |
|---|---|
| `valid-passes` | valid skill: Action succeeds |
| `broken-fails` | broken link: Action step fails, annotation `MISSING_REFERENCE references/missing.md` on `broken/broken-skill/SKILL.md` line 8 |
| `shared-default-passes-allow-shared-false-fails` (v0.4.0 defaults) | `../../shared/common.md`: `SHARED_REFERENCE` warning by default, `PATH_ESCAPE` error with `allow-shared: 'false'` |
| `exclude-works` | `vendored/` fails alone; passes when excluded (blank-padded line is trimmed) |
| `summary-on`, `summary-off` | Action outcome is `failure` in both. Content cannot be asserted (the runner deletes each step's summary file); compare the two jobs' Summary tab by eye: on shows the report, off shows none |

Record each run URL and the actual result in `docs/VALIDATION.md`. If a job is red, record that too.
