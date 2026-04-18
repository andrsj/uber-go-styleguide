# Uber Go Style Guide — source pinning

The rule content under `skills/review/{intro.md,guidelines/,performance/,style/,patterns/,linting/}` is copied verbatim from [uber-go/guide](https://github.com/uber-go/guide) and preserved under the original Apache 2.0 license (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).

## Pinned revision

| Field | Value |
|---|---|
| Repository | https://github.com/uber-go/guide |
| Commit SHA | `1d60a91aa5e87d443002e23c21903c49489dbde5` |
| Commit date | 2026-04-15 |
| Commit subject | `docs: update Russian translation link (#256)` |

## Why pinning matters

Uber's guide evolves — rules get rewritten, added, or removed. Pinning to an exact commit makes the plugin reproducible: a user reviewing against `v0.N.M` today sees the same rules as a user reviewing next year with the same plugin version.

## How to bump the pin

1. Fetch the latest uber-go/guide: `git clone --depth 1 https://github.com/uber-go/guide.git /tmp/uber-go-guide`
2. Diff the `src/` tree against the pinned commit: `git -C /tmp/uber-go-guide diff 1d60a91aa5e87d443002e23c21903c49489dbde5..HEAD -- src/`
3. Copy any added/renamed/updated rule files into the matching section folder under `skills/review/`.
4. Update the SKILL.md index if sections or rules changed.
5. Update this file's pinned commit SHA + date + subject.
6. Bump `version` in `.claude-plugin/plugin.json` (minor bump for rule additions, patch for edits).
7. Commit, push, users run `/plugin marketplace update andrsj-skills`.
