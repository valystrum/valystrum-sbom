# Changelog

Each release is a tag of this repository, and `v2` moves to the newest v2 release (`v1` stays on v1.2). Use `@v2` to
get fixes as they ship, or a release tag or its commit SHA to stay on one. Up to v1.1 the action was published as
`valystrum/sbom-action`.


## v2.0.0 (2026-12-06)

- A complete SBOM carries the branch the run built and the repository's default branch (the run's own, and the default branch from the event or the clone). With Valystrum
  v0.27.0 and later, only a run of the default branch removes components: a complete upload from another branch, or
  from an earlier release of this integration, adds its components, removes none, and the log says why.
- The SBOM upload sends, with a complete SBOM, the run's number (`github.run_id`) and the commit's time. With Valystrum v0.22.0 and
  later, a complete upload from an older run that finishes after a newer one is ignored (the log says so) instead of
  putting the older set back.
- npm packages nested under another package are inventoried: `cyclonedx-npm` runs with `--flatten-components`, and a
  merge of several ecosystems reads nested components too.
- Go modules carry their licences: `cyclonedx-gomod` runs with `-licenses`. With Valystrum v0.22.0 and later, a
  component with no licence reported (Python's, read from a lock file) is shown as such and raises no finding.
- With Valystrum v0.22.0 and later, an upload's answer says whether its components were linked to an asset, not the
  asset's id.
- An upload whose `source` is the repository (the default) names the repository's host and GitHub's own id for it
  (`repositoryProvider: github`, and `repositoryId` from `github.repository_id`, which a rename keeps). With Valystrum
  v0.50.0 and later the upload is filed under the repository's GitHub record, never another host's record of the same
  name; the id only confirms a record that already holds it under that name, and never renames one. An earlier
  Valystrum ignores both.
- The upload gives up after 120 seconds (10 to connect) instead of waiting on a stalled connection. The answer of a
  refused upload, and the note of the components Valystrum skipped, reach the log as one printable line, so neither
  can issue a log command.
- A Yarn or pnpm project gets an SBOM: beside a `yarn.lock` or a `pnpm-lock.yaml` (and no `package-lock.json`) the
  npm generator reads the `node_modules` the project's install left, so install first. With no `node_modules` (Yarn
  Plug'n'Play installs none) the step fails and says so; a pnpm workspace (`pnpm-workspace.yaml`) gives its root
  package's dependencies only, with a warning.
- The CycloneDX generators move to their newest majors, `@cyclonedx/cyclonedx-npm` 7.0.1 (it writes CycloneDX 1.7 by
  default) and `cyclonedx-bom` 9.0.2, each with its whole tree locked again by version and hash. Valystrum reads their
  SBOMs as before.

## v1.2 (2026-10-29)

For Valystrum v0.21.0 and later.

- Published as `valystrum/valystrum-sbom`: change `uses: valystrum/sbom-action@v1` to
  `uses: valystrum/valystrum-sbom@v1`.
- New `complete` input: set it to `true` when the step's SBOM is the whole of the source, and the components it no
  longer lists are removed in Valystrum, with their CVE and licence findings resolved. New `removed` output, also
  counted in the job summary.
- Each CycloneDX generator is pinned to an exact release and checked before it runs: `@cyclonedx/cyclonedx-npm` 6.0.1
  and `cyclonedx-bom` 7.6.0 with their whole dependency trees locked by hash (in `locks/`, which has to stay beside
  `action.yml`), `cyclonedx-gomod` 1.12.0 (needs Go 1.26 or later on the runner) and `cyclonedx-maven-plugin` 2.9.3
  with `--strict-checksums`. In v1.1 they floated to their latest releases.
- Python projects work again: v1.1 passed the Python generator an option its current release refuses, so any Python
  manifest failed the step. The generator now runs in a virtual environment, so the runner needs `python3` with
  `venv` instead of `pipx`.

## v1.1 (2026-09-28)

- The stamped signature, `X-CS-Signature: t=<unix seconds>,v1=<HMAC-SHA256 over "<t>.<body>">`, signed again on
  every retry. Valystrum has refused the earlier `sha256=` form since 2026-09-28, so a release before v1.1 fails.
- Licensed under the Apache License 2.0.

## v1

The first release: a CycloneDX SBOM from npm, Python, Go and Maven projects, uploaded to your Valystrum software
inventory.
