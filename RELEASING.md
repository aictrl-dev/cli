# Releasing aictrl CLI

1. Prepare a PR against `main` with the fixes, the version bump in
   `packages/cli/package.json`, and the matching `packages/cli` workspace
   version in `bun.lock`. Run `bun install --frozen-lockfile`. In `CHANGELOG.md`,
   retitle `## Unreleased` to `## <version> (<date>)`.
2. Run the release regressions from `packages/cli`:

   ```bash
   bun test test/cli/run-mcp-discovery.test.ts test/mcp/discovery-recovery.test.ts test/cli/publish-workflow.test.ts test/cli/run-provider-finish.test.ts test/cli/run-signal-cancellation.test.ts test/cli/classify-session-error.test.ts test/session/idle.test.ts test/session/processor-idle.test.ts
   ```

   Before publication, run the separate current-versus-previous native release
   comparison. Prepare and review explicit candidate and previous published binary
   artifacts, their SHA256/version/provenance pins and one existing immutable
   fixture image using [the manifest contract](script/token-budget/release-fixtures/README.md).
   Provision the pinned Python counter in a fresh directory (requires Python3.12
   and network access during setup only), then capture and count offline:

   ```bash
   python3.12 -I -B script/token-budget/setup.py --directory /absolute/new-counter-env
   bun run --no-install --no-env-file script/token-budget/release.ts /absolute/release-inputs.json /absolute/new-release-evidence
   /absolute/new-counter-env/venv/bin/python3 -I -B script/token-budget/release-count.py /absolute/new-release-evidence/campaign.json
   ```

   Run these commands from the repository root. Require valid current-default and
   previous-default task runs, raw requests/responses and actual Read-result
   evidence, verified versions/binary hashes, successful cleanup and
   `release-comparison.json`. Review first-input and session input/output/total
   deltas before publication and record any accepted regression with rationale.
   Minimal arms are measured only when each actual binary advertises `--tools`;
   an unsupported previous arm must be labeled UNSUPPORTED, never synthesized
   through permission settings. This scripted reference-token gate is separate
   from source CI token budgets and from provider billing or model-quality claims.

   Wait for CI build, workspace typecheck and tests to pass and address reviews.

3. Merge the approved PR and record the resulting `main` commit SHA. Confirm
   its package version matches the intended tag. Publish the release against
   that exact commit, using reviewed notes:

   ```bash
   gh release create v<version> --repo aictrl-dev/cli --target <merged-main-SHA> --title v<version> --notes-file <notes-file>
   gh run list --repo aictrl-dev/cli --workflow publish.yml --limit 3
   ```

   Do not use the legacy `script/release` or `script/publish.ts`; they refer to
   retired branches/workflows and do not implement these gates.

4. Require the **Publish to npm** workflow to be green. It checks the tag
   against the wrapper package version before building, publishes the platform
   packages and wrapper, then retries npm installation through its propagation
   window and verifies the installed binary version. If publishing partially
   succeeds, inspect the failure before rerunning: npm versions are immutable.
5. Independently install `@aictrl/cli@<version>` in a temporary directory and
   verify `./node_modules/.bin/aictrl --version` equals `<version>`.
6. Refresh the pinned [released consumer smoke](examples/released-smoke/README.md)
   in a follow-up CLI PR once the new packages are visible on npm. Update the
   package versions and Linux x64 baseline binary SHA-256 in the active workflow,
   the example workflow, and the example README's local command. Update the root
   README's PR-review recipe to the same version. Update the runner's expected
   version and release commit, then run the fixture against a fresh install of
   the pinned native package.
7. In a separate aictrl application PR, update `docker/executor/Dockerfile` to
   the published version. Build the executor image and rerun the headless
   discovery and idle-stream fixtures against its binary. Promote through
   `sandbox` before `main`; verify a sandbox review persists MCP findings and
   a stalled stream reports a timeout rather than waiting for the job limit.

Record each candidate's verification evidence in its release PR.

## Platform packages

`packages/cli/script/build.ts` builds one binary per OS, CPU and libc, and the
publish workflow publishes each as a platform package. It then lists them in
the wrapper's `optionalDependencies`:

| Package                               | `os`   | `cpu` | `libc` |
| ------------------------------------- | ------ | ----- | ------ |
| `@aictrl/cli-linux-x64-baseline`      | linux  | x64   | glibc  |
| `@aictrl/cli-linux-x64-baseline-musl` | linux  | x64   | musl   |
| `@aictrl/cli-linux-arm64`             | linux  | arm64 | glibc  |
| `@aictrl/cli-linux-arm64-musl`        | linux  | arm64 | musl   |
| `@aictrl/cli-darwin-x64-baseline`     | darwin | x64   |        |
| `@aictrl/cli-darwin-arm64`            | darwin | arm64 |        |
| `@aictrl/cli-windows-x64-baseline`    | win32  | x64   |        |

npm installs only the package that matches the host. Every x64 package is the
baseline (no AVX2) build: Bun ships the same binary for its baseline and AVX2
targets. The AVX2 names (`@aictrl/cli-linux-x64`, `-linux-x64-musl`,
`-darwin-x64`, `-windows-x64`) were last published with 0.5.2. Before adding
or renaming a platform package, update `bin/aictrl`'s `platformPackageNames`
and its tests. The smoke job waits until every package in this table is visible
on npm before it installs `@aictrl/cli`.

## Bun version

The compiled binary embeds the Bun runtime that built it, so the Bun version is
part of the release. The root `package.json` `packageManager` field is the only
place it is set:

- CI and the publish workflow read it through `bun-version-file: package.json`.
- `.husky/pre-push` and `@aictrl/script` (imported by
  `packages/cli/script/build.ts`) reject a local Bun outside `^<version>`.
- `packages/containers/script/build.ts` passes it to the `bun-node` image as
  `BUN_VERSION`; the Dockerfile has no default.

Bump it deliberately, in its own PR, never as a side effect of another change.
Before merging the bump, build the binary with the old and the new Bun and
compare time to first response and RSS: run a one-turn `aictrl run` against a
stub model in a fresh, CPU- and memory-limited container, several times each.
Moving from Bun 1.3.10 to 1.4.3 alone changed them by about 85 ms and 85 MB.
