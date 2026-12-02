# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is the **Yak specification** repository — it defines a spec for a tool that checks whether specific
files are present in a repository, and whether their contents match an expected checksum, local template
file, or remote URL (typically used to enforce presence/consistency of files like `CODE_OF_CONDUCT.md`,
`.github/dependabot.yml`, etc., as a complement to Dependabot/Renovate).

**There is no implementation code in this repository.** The spec itself lives in `README.md`, which is
also the content rendered by the published GitHub Pages site (via the `jekyll-theme-cayman` Jekyll theme
configured in `_config.yml`). Editing `README.md` *is* editing the specification — treat prose changes to
it with the same care as a spec/API change, not as documentation-only edits.

Known implementations of the spec (maintained in separate repositories, not here):

- Perl implementation: [App::Yak](https://github.com/jonasbn/perl-app-yak) (alpha)
- [GitHub Action wrapper](https://github.com/jonasbn/github-action-yak) around App::Yak (alpha)

Key spec concepts to know when editing `README.md`:

- Config file: `.yaksums.json` — maps `filename => boolean | checksum | filename | URL`.
- Ignore file: `.yakignore` — gitignore-syntax file to exclude paths from checks.
- Checksums are SHA256 (`sha256sum`).
- Three check kinds: **boolean** (present/not present), **file/checksum** (`file://` reference, matches by
  computed checksum), **URL** (`http://`/`https://` reference, matches by fetched checksum). The outcome
  matrix table in `README.md` is the canonical success/failure state table for all three.

## Working with the site locally

This is a standard GitHub Pages Jekyll site.

```shell
bundle install
bundle exec jekyll serve
```

This serves the rendered site (built from `README.md` + `_config.yml` + `assets/css/style.scss`) locally
for previewing layout/theme changes. Ruby version is pinned in `.ruby-version` (3.1.2).

Notable Gemfile pins (see comments in `Gemfile` for the reasons/advisories):

- `webrick` pinned to `1.9.2` (Snyk advisory)
- `uri` pinned to `1.1.1` (GHSA-22h5-pq3x-2gf2)

## CI checks (GitHub Actions, run on every push)

- **Markdownlint** (`.github/workflows/markdownlint.yml`) — lints all Markdown against
  `.markdownlint.json` (default rules, with `line-length` disabled). Run locally with any markdownlint-cli
  compatible tool against that config if you want to check before pushing.
- **Spellcheck** (`.github/workflows/spellcheck.yml`) — runs `rojopolis/spellcheck-github-actions`
  (pyspelling + aspell, English) against all `**/*.md` except `CLAUDE.md` (excluded in `.spellcheck.yaml`,
  since it's guidance for Claude Code, not user-facing spec prose), using `.spellcheck.yaml` as config.
  Code/pre blocks are excluded from spellchecking. Unknown-but-valid words (proper nouns, project-specific
  terms, etc.) go in `.wordlist.txt` — add new terms there alphabetically rather than rewording the spec to
  dodge a false positive.

Both workflows pin actions to a commit SHA with a version comment (e.g. `actions/checkout@<sha> # v7.0.1`)
— when bumping via Dependabot or by hand, update both the SHA and the trailing version comment together.

## Repo governance files

- `.github/dependabot.yml` — weekly updates for `github-actions` and `bundler` ecosystems.
- `.github/CODEOWNERS` — `@jonasbn` owns everything.
- `.github/auto_assign.yml` — auto-adds `@jonasbn` as reviewer/assignee on PRs.

These are config-only; changes here affect repository automation/process, not the spec itself.
