# SkillPath Guard v0.4.0

Fewer false alarms: the default scan now fails only on findings that are very likely real.

## Install

```sh
npx --yes skillpath-guard@0.4.0 scan path/to/your/skills
```

```yaml
- uses: actions/checkout@v4
- uses: ClarrieO5/skillpath-guard@v0.4.0
  with:
    path: skills
```

## What changed
- **Shared links are warnings by default.** A link that leaves the skill folder but whose target exists in the repository is a `SHARED_REFERENCE` warning, not a `PATH_ESCAPE` error. Use `--no-allow-shared` (Action: `allow-shared: 'false'`) if people install your skills one at a time.
- **Missing bare paths are warnings.** `Run scripts/x.py` with no such file is a `MISSING_REFERENCE` warning. A missing linked file (`[guide](references/x.md)`) is still an error.
- **New error:** an unquoted frontmatter value that contains `: ` (colon and space) or ends with `:` is reported as `FRONTMATTER_UNSUPPORTED`. PyYAML, js-yaml and yaml reject the whole frontmatter. Quote the value or use a block scalar (`description: >-`).
- **False positive removed:** `[LABEL]: some prose` is no longer read as a Markdown link definition.

On 25 public repositories (1,797 skills), errors go from 406 to 56 and failing repositories from 17 to 8, and every earlier finding is still reported. See `docs/REAL_WORLD_VALIDATION.md`.

## Migrating from 0.3.3
- To keep the old behaviour for shared links, pass `--no-allow-shared` or `allow-shared: 'false'`. `--allow-shared` is still accepted.
- To fail on warnings, use `--strict`.
- Baselines from 0.3.3 keep passing without `--strict`. With `--strict`, regenerate them.
- A repository with an unquoted `: ` in its frontmatter will newly fail.

## Known limitations
6 of the 56 missing bare paths in that corpus were real breaks, and they now only warn. YAML is parsed as a subset, and allowed fields are not checked.
