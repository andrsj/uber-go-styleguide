# uber-go-styleguide

A [Claude Code plugin](https://code.claude.com/docs/en/plugins) that reviews Go code against [Uber's Go Style Guide](https://github.com/uber-go/guide) — 59 rules across Guidelines, Performance, Style, Patterns, and Linting. Rule content is copied verbatim from Uber's source (Apache 2.0, pinned to a specific commit) and reviewed via a parallel fan-out of per-section subagents.

## Install

This plugin is distributed via the [`andrsj-skills`](https://github.com/andrsj/andrsj-skills) marketplace. Three install paths:

### Option 1 — Via the marketplace (recommended)

Inside any Claude Code session:

```text
/plugin marketplace add andrsj/andrsj-skills
/plugin install uber-go-styleguide@andrsj-skills
/reload-plugins
```

The plugin registers globally (user scope by default). The skill appears namespaced as `/uber-go-styleguide:review`.

To pull updates, run `/plugin marketplace update andrsj-skills` + `/reload-plugins`. Claude Code only re-fetches plugin code when `plugin.json`'s `version` field has increased — so `marketplace update` only re-pulls on a version bump, not on every repo commit. To force a refresh regardless of version, uninstall and reinstall.

### Option 2 — `--plugin-dir` (for development / live-edit)

```bash
git clone https://github.com/andrsj/uber-go-styleguide.git
claude --plugin-dir ./uber-go-styleguide
```

Edits to any skill file pick up live with `/reload-plugins`.

### Option 3 — Standalone copy (no namespace)

```bash
git clone https://github.com/andrsj/uber-go-styleguide.git
cp -R uber-go-styleguide/skills/review ~/.claude/skills/uber-go-styleguide
# then edit ~/.claude/skills/uber-go-styleguide/SKILL.md — change `name: review` to `name: uber-go-styleguide`
```

The skill then activates as `/uber-go-styleguide` (un-namespaced).

## How a review works

1. You ask Claude to "review with Uber Go guide" (or `/uber-go-styleguide:review`).
2. The skill asks which model to use for subagents (`opus` / `sonnet` / `haiku`) — narrow per-section checks usually don't need Opus.
3. The main agent identifies the `.go` files in scope and dispatches **5 subagents in parallel**, one per section (Guidelines, Performance, Style, Patterns, Linting).
4. Each subagent loads only its own section folder, reads the code, and returns findings as `<file>:<line> — <rule-slug> — <observation>` or `no findings`.
5. The main agent groups results by section and produces the final report.

Partial reviews (single section or single rule) and single-rule explanations work too — see [`skills/review/SKILL.md`](skills/review/SKILL.md) for the full workflow.

## Skill structure

```
skills/review/
├── SKILL.md          # index + workflow + model-selection prompt
├── intro.md          # Uber's guide intro (philosophical, not dispatched)
├── guidelines/       # 26 rules (interfaces, concurrency, errors, globals, …)
├── performance/      # 3 rules + 1 intro (strconv, string-byte, container capacity)
├── style/            # 25 rules (naming, nesting, struct init, formatting, …)
├── patterns/         # 2 rules (test tables, functional options)
└── linting/          # 1 rule (golangci-lint config — tooling)
```

## Categories

| Category | Count | Behaviour during review |
|---|---|---|
| `actionable` | 55 | Per-line findings emitted |
| `tooling` | 1 | Verifies `golangci-lint` config presence, no per-line findings |
| `philosophical` | 2 | Skipped during review; informs judgement |

## Source & licensing

Rule content is copied verbatim from [uber-go/guide](https://github.com/uber-go/guide), licensed under Apache License 2.0. The repo is pinned to commit `1d60a91aa5e87d443002e23c21903c49489dbde5` (2026-04-15) — see [`UBER_SOURCE.md`](UBER_SOURCE.md) for the pin and the bump procedure.

Both the copied rule content and the plugin wrapper (SKILL.md, plugin.json, README.md) are licensed under Apache 2.0 — see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).

## Related

- Sister plugin: [`google-go-styleguide`](https://github.com/andrsj/google-go-styleguide) — reviews against Google's Go Style Guide framework. Different lens on overlapping topics.
- Sister plugin: [`go-proverbs-review-skill`](https://github.com/andrsj/go-proverbs-review-skill) — reviews against Rob Pike's Go Proverbs. Higher-level principles.

## License

Apache 2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
