# ig-template-aphp-v2

Preview of the next template for the FHIR Implementation Guides of AP-HP. Guides in production still use `aphp/ig-template-aphp`: don't present this version as its replacement yet.

Edit this file, not `CLAUDE.md` or `GEMINI.md`: they only import it.

## Layout

- `includes/`: HTML and Liquid fragments. `_append.*` files add to the base template; the others replace its fragments.
- `content/assets/`: CSS, JavaScript, fonts and images. The `prism-lang-fml` and `prism-lang-fsh` files are built in `aphp/prism-lang-fml` and `aphp/prism-lang-fsh`: change them there, then copy the result.
- `package/package.json` and `package-list.json`: identity, version and base of the template.

## Checks

The Playwright tests in `tests/` run on real guides built with the local template. The [README](README.md#tests) explains how to build them. Any change in `includes/` needs a rebuild. If you can't run the tests, say so in the pull request.

## Git and commits

- Create a branch from `main` and open a pull request. Never push to `main`, force-push or merge a pull request: a maintainer merges it.
- Use [Conventional Commits](https://www.conventionalcommits.org/), with a header of 100 characters at most.
- Sign off every commit with `git commit -s` (DCO).
- Check `git status --short` before editing and preserve unrelated changes. For parallel tickets, follow the [worktree guide](docs/agents/worktrees.md).

## Skills

The [Matt Pocock skills](.agents/skills/) are vendored in this checkout. If your tool does not discover them, open `.agents/skills/<name>/SKILL.md` when a skill is requested and resolve its supporting files from that folder. The skills are written for Claude Code; read them this way:

- "the Skill tool", or `/<name>`: open `.agents/skills/<name>/SKILL.md` and follow it.
- A sub-agent: if your tool has none, do its brief yourself, one sub-agent after another, and keep each report separate.
- `/clear` or a fresh session: drop what you no longer need, or start a new session.

Don't edit `.agents/`, `.claude/skills/` or `skills-lock.json` by hand: `tools/sync-skills.py` manages them, and CI fails on any drift. See [docs/agents/skills.md](docs/agents/skills.md).

## Agent skills

### Issue tracker

Issues and specs are tracked in GitHub Issues on `aphp/ig-template-aphp-v2` (via the `gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` + `docs/adr/` at the repo root, created when first needed. See `docs/agents/domain.md`.
