# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2027-01-01

The first stable release. The inputs and outputs are the same as in 0.1.1, and breaking changes come with a new major version only.

### 1. Added

- The floating tag `v1` always points at the latest 1.x release.

### 2. Changed

- Bumped the pinned [`spreen-pr`](https://github.com/hayat01sh1da/spreen-pr) version 0.1.2 -> 1.0.0.
- `README.md` links to the repository of the package and uses `@v1` in the examples.
- Renamed the GitHub Actions workflows to the job-first naming convention: files `<ecosystem>--<job>.yml` -> `<job>--<ecosystem>.yml` (e.g. `ci--action.yml`) and workflow names `<Ecosystem> - <Job>` -> `<Job> - <Ecosystem>` (e.g. `CI - Action`), with the README status badges updated to match.
- The daily workflow runs [`runtime-and-dependency-bump-action`](https://github.com/hayat01sh1da/runtime-and-dependency-bump-action) instead of the shell scripts under `.github/scripts/`, which are removed.

## [0.1.1] - 2026-08-06

### 1. Changed

- Bumped the interpreter provisioned by `actions/setup-python` 3.14.6 -> 3.14.7, picking up the CPython patch release of 2026-08-05 — notably the `tarfile` extraction-filter bypass (`gh-151558`) and the `html.parser` / `xml.etree.ElementTree` quadratic-parsing denial-of-service fixes (`gh-153030`, `gh-152674`).
- Bumped the pinned `spreen-pr` version 0.1.1 -> 0.1.2, keeping the pin on the current release per the per-release pinning policy.
  The packaged `pr-title` behaviour is unchanged, so consumer runs differ only in the interpreter.
- `README.md` pins `@v0.1.1` in the usage examples and the versioning-policy note.

## [0.1.0] - 2026-07-31

### 1. Added

- Initial composite action **PR Title from Branch**: installs the pinned [`spreen-pr`](https://pypi.org/project/spreen-pr/) PyPI package (0.1.1), derives the title and labels from the pull request's head branch (`branch-name` overridable) via `pr-title --format json`, and applies them to the pull request through the API.
- Inputs `github-token`, `apply-title` (default `true`), `apply-label` (default `false`), `create-label` (default `false`) and `overwrite` (default `false` — the title is only applied on `opened` runs so manually edited titles are never clobbered on `synchronize`).
- Outputs `title` and `labels` for compute-only (outputs-driven) usage.
- `Action - CI` workflow dry-running the derivation against the standard, hotfix and malformed branch shapes with `apply-title: 'false'`.
- `README.md` with usage, inputs/outputs, token & permissions guidance, and versioning policy; MIT `LICENSE.txt`.
