# uber-go-styleguide — build progress

## Plan

Create a Claude Code plugin wrapping [uber-go/guide](https://github.com/uber-go/guide) as a single `review` skill with per-section subagent fan-out.

Source pin: `uber-go/guide@1d60a91aa5e87d443002e23c21903c49489dbde5` (2026-04-15).

## Layout

```
uber-go-styleguide/
├── .claude-plugin/plugin.json
├── LICENSE       (Apache 2.0 — matches Uber source)
├── NOTICE        (attribution to Uber)
├── UBER_SOURCE.md (pinned commit info)
├── README.md
├── progress.md
└── skills/review/
    ├── SKILL.md
    ├── intro.md          (philosophical)
    ├── guidelines/       (26 rules, actionable)
    ├── performance/      (4 files: intro + 3 rules, actionable)
    ├── style/            (25 rules, actionable)
    ├── patterns/         (2 rules, actionable)
    └── linting/          (1 rule, tooling)
```

Total: 59 rule files distributed into 5 section folders + 1 intro.

## Steps

- [x] Clone Uber guide to /tmp/uber-go-guide
- [x] Inspect structure (59 rule files + intro)
- [x] Scaffold local repo dir + section folders
- [x] Create progress.md (this file)
- [ ] Copy rule files from /tmp/uber-go-guide/src/ into the right section folders
- [ ] Write LICENSE (Apache 2.0) + NOTICE
- [ ] Write UBER_SOURCE.md
- [ ] Write plugin.json
- [ ] Write SKILL.md (index + workflow + model-selection prompt)
- [ ] Write README.md (install + update flow)
- [ ] git init + initial commit
- [ ] Create GitHub repo andrsj/uber-go-styleguide (public) + push
- [ ] Add plugin to andrsj-skills hub marketplace.json, commit, push hub
- [ ] User runs /plugin marketplace update + /plugin install

## Deviations

_(none yet)_
