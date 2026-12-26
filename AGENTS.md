# AGENTS.md — yoker-writing-assistant

## Positioning

`yoker-writing-assistant` (PyPI: `yoker-writing-assistant`, v0.1.5) is a
**yoker plugin** that runs *inside* a yoker chat loop: it provides the
writing-assistant agent and its `writing-*` skills (developmental editing,
voice checking, continuity, mistake flagging, idiom correction, splitting,
reordering, platform-specific copy adaptation). It is a plugin/demo package
in the yoker work order (W2) — **not a satellite** — and its flat import
package name `yoker_writing_assistant` stays unchanged (owner ruling DEC-20,
consistent with other flat plugin names such as `pkgq`). The sister project
`yoker-assistant` demonstrates the yoker-as-SDK mode; this package
demonstrates yoker-as-runtime.

## Ecosystem ties

- Depends on the **yoker** SDK via the `yoker` aggregator pass-through
  (`yoker>=0.13` — floor from pyproject.toml; the SDK is published from
  `yoker-core`).
- Hosted/used **inside yoker chat sessions**: the plugin is loaded with
  `--with yoker_writing_assistant --agent-name
  yoker_writing_assistant:writing-assistant` (or simply by running the
  `yoker-writing-assistant` entry point).
- Showcased on **yoker.dev** as part of the yoker 1.0 showcase packages.

## Standards

Conform to `STANDARDS.md` (local copy in this repo; the normative program
master lives at `../STANDARDS.md` in the program level).

## Runbook

| Task | Target |
|---|---|
| Set up | `make env-dev` |
| Run | `make run` |
| Test | `make test` (optional: `TEST=file\|file:test_name`) |
| Coverage | `make test-cov` |
| All Pythons | `make test-all` |
| Format | `make format` / verify: `make format-check` |
| Lint | `make lint` |
| Typecheck | `make typecheck` |
| All quality checks | `make check` |
| Docs | `make docs` / view: `make docs-view` |
| Build | `make build` |
| Publish | `make publish` (runs `pre-publish`; owner-gated) |
| Clean | `make clean` / `make clean-all` |

## Management

- Git: `christophevg/yoker-writing-assistant` (master). Issues:
  https://github.com/christophevg/yoker-writing-assistant/issues
- `SESSION.md` (gitignored) carries session continuity notes; never commit it.
