# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project overview

craft-tidy is a linter for the project files of Canonical's craft tools
(`snapcraft.yaml`, `charmcraft.yaml`, `rockcraft.yaml`, `imagecraft.yaml`,
`debcraft.yaml`), written in
Rust and distributed as a strictly confined snap. It is licensed
`GPL-3.0-only`.

The project is in early development: the CLI, the configuration system, the
check framework and `--fix` exist. Implemented checks:
`metadata-license`, `project-file-location`, `project-root-source`,
`snapcraft-components`,
`style-collapsed-sequences`, `style-line-length`,
`style-redundant-platforms`, `style-sorted-lists`.

## Repository layout

- `craft-tidy/` - the Rust crate (all application code lives here)
  - `Cargo.toml` - crate manifest (`rust-version = "1.89"`; the release
    profile, also used by the snap, enables `lto`, `codegen-units = 1` and
    `strip`)
  - `src/main.rs` - thin binary: parses `Cli`, calls `app::run`, maps the
    result to an exit code
  - `src/lib.rs` - module declarations
  - `src/app.rs` - program flow, `resolve_settings()` (config layering),
    `settings_for(path)` (defaults + discovered `.craft-tidy`, for the
    language server);
    `run()` uses the real registry, `run_with_checks()` takes any checks
  - `src/cli.rs` - clap derive `Cli`; `Cli::settings()` turns flags into a
    `Settings` layer; `Cli::command` holds the `lsp` subcommand
    (`args_conflicts_with_subcommands`, so it takes no lint options and
    must come first)
  - `src/config.rs` - `Settings`, `CheckOptions`, `OptionValue`, `.craft-tidy`
    parsing/serialization and upward discovery
  - `src/glob.rs` - `GlobList`, clang-tidy style check globs
  - `src/lsp.rs` - language server (`craft-tidy lsp`, `cli::Command::Lsp`;
    `serve(Connection)` for tests, `run_stdio()`): full text sync,
    publishes diagnostics on open/change (cleared on close) for files
    whose name is a craft project file (`Craft::from_path`), with
    `app::settings_for(path)`; config and YAML errors become diagnostics
    with codes `craft-tidy-config`/`craft-tidy-syntax`. `LineIndex`
    converts byte offsets to LSP positions (UTF-16 columns) and back;
    `uri_to_path` decodes `file:` URIs (lsp-types 0.97's `Uri` cannot).
    `textDocument/codeAction` (`code_actions()`, kinds `quickfix` and
    `source.fixAll`, honouring `context.only`): per finding overlapping
    the range a fix via `checks::fix_span` and a `NOLINTNEXTLINE`
    suppression (only if the data is unchanged and exactly that finding
    disappears), plus fix-all via `checks::fix`; edits are sent as one
    minimal `TextEdit` (common prefix/suffix). `textDocument/hover`
    (`hover()`): the `--explain` text (`app::explain`) of each check with a
    finding at the position. Configuration reload: registers a
    `**/.craft-tidy` file watcher if the client supports dynamic
    registration, and re-publishes all open documents on
    `workspace/didChangeWatchedFiles` or `didSave` of a `.craft-tidy`.
    Unknown requests get `MethodNotFound`
  - `src/nolint.rs` - `Nolint::parse(document)`: `# NOLINT`,
    `# NOLINTNEXTLINE`, `# NOLINTBEGIN`/`# NOLINTEND`, each optionally
    with `(globs)` (no `-` globs, not empty) and trailing text; only real
    YAML comments, keyword at the start, case-sensitive. END matches the
    latest BEGIN with the same glob set. Mistakes (and unclosed BEGINs,
    which then suppress nothing) are `Diagnostic`s named
    `craft-tidy-nolint` (`nolint::NAME`). `suppresses(check, line)`,
    `is_directive()`
  - `src/craft.rs` - `Craft` enum: tool names, `project_file_locations()`
    (each tool's search order; only Snapcraft has more than `<name>.yaml`)
    and `from_path()` (tool from the file name)
  - `src/project.rs` - `find()` returns the project file of every tool found
    in a directory (or the given file); `Project` holds the `craft`, the
    path and the parsed `yaml::Document` (`project.source()` for the text)
  - `src/yaml.rs` - `Document` (source text, node tree, comment spans, line
    helpers), `Node` with byte-range `span`s, and the presentation-free
    `Value` model used to verify fixes. Built from
    `serde_saphyr::granit_parser` events (no extra dependency). Its
    `Event`, `ScalarStyle` and `StructureStyle` enums and their variants
    are `#[non_exhaustive]`: match variants with `{ .. }`, and report a
    style the tree cannot represent as a `SyntaxError` rather than
    guessing one
  - `src/checks/mod.rs` - `Check` trait, `Diagnostic` (with `location`, and
    `span`, the byte range set by `.spanning(document, range)`, which every
    check uses), `Context` (`only`: restrict edits to a range),
    `fix_span()` (one pass of one check's fix limited to a finding's span,
    used for editor quick fixes), `registry()`,
    `enabled()`, `validate_options()`, `run()`, `fix()` (repeats passes over
    the enabled checks' `Check::fix` until nothing changes, max 10)
  - `src/checks/project_file_location.rs` - `project-file-location`: reports
    `snapcraft.yaml`/`.snapcraft.yaml` whose (absolute) parent directory is
    not named `snap` (so `build-aux/snap/` is fine); Snapcraft-only
    (`crafts()`), path-only, no fix
  - `src/checks/root_source.rs` - `project-root-source` (no options, no
    fix; all tools but Charmcraft, whose `init` templates use `source: .`
    for the charm plugin): part `source` values (scalars, or inside
    grammar) that are a relative path to the project directory itself
    (only `.` and empty components: `.`, `./`, `./.`). craft-parts' local
    source only ignores `parts`/`stage`/`prime`/`overlay` and the app's
    `source_ignore_patterns` (e.g. `*.snap`), so other artifacts are
    copied and, with `--destructive-mode`, trigger re-pulls
  - `src/checks/collapsed_sequences.rs` - `style-collapsed-sequences`
    (option `max-collapsed-items`, default 1): sequences of single-line
    strings that are a key's value must be flow (`[a, b]`) up to the limit
    and block above it; short ones stay block if the flow form would exceed
    `style-line-length`'s `max-length` (read from that check's options).
    Skips comments (key line through sequence end), anchors/tags/aliases,
    nested collections. Block `-` position comes from `block_start` (the
    parser's span of an indentless sequence starts at its first item);
    expansion copies the file's block indentation. Run and fix share
    `changes()`, which only keeps edits that verify
  - `src/checks/components.rs` - `snapcraft-components` (option
    `report-unused`, default true; Snapcraft-only, no fix): components used
    by parts must be keys of top-level `components`. Uses: `(component/X)`
    prefix in `organize` values and `stage`/`prime` entries (optional `-`,
    grammar descended), `CRAFT_COMPONENT_<X>_{STAGE,PRIME,OVERLAY}` in any
    string under `parts` (X = name uppercased, `-`/`/`/`+` → `_`, as
    craft-parts' `_translate_partition_env`), and `craftctl … components.X.`
    keys (metadata only, so they don't count as filling a component).
    Suggests the closest name (Levenshtein ≤ max(2, len/4))
  - `src/checks/license.rs` - `metadata-license` (no options, no fix;
    Snapcraft, Rockcraft, Imagecraft, Debcraft: Charmcraft's model forces
    `license` to `None`): reports a missing top-level `license` at the
    `name` key (or the document start), or an empty/null one at the key;
    not for a Snapcraft project with `adopt-info` (Snapcraft adopts the
    license from AppStream metadata, `parts/update_metadata.py`)
  - `src/checks/line_length.rs` - `style-line-length` (option `max-length`);
    fix wraps plain/quoted scalars, folded-scalar lines, flow sequences and
    prose comments; lines it skips get an `unfixable` reason
  - `src/checks/redundant_platforms.rs` - `style-redundant-platforms` (no
    options, all tools): top-level `platforms` entries named after a Debian
    architecture (craft-platforms' `DebianArchitecture` list) whose only
    keys are `build-on` (required) and `build-for` (optional, defaults to
    the name), each exactly that architecture as a scalar or one-item list,
    equal the null shorthand (`arm64:`) in craft-platforms'
    `get_platforms_build_plan`. Fix removes from after the key's `:` to the
    end of the definition; the parser reports the resulting empty value as
    the plain scalar `~`, which verification expects. Skips definitions
    with comments anywhere from the key to the end of their last line
  - `src/checks/sorted_lists.rs` - `style-sorted-lists` (options `keys`,
    `case-sensitive`). Only lists under `keys` (default: known unordered
    sets; never order-sensitive ones like `command-chain` or `*-parameters`).
    Advanced grammar (`on`/`to`/`for`/`try`/`else`/`else fail`, matched like
    craft-grammar's `_processor.py`: keyword + any whitespace) goes last in
    original order; an `else` must follow a grammar entry; nested grammar
    lists are checked too. Fix moves whole
    entry lines (with comments above, except above the first entry) and
    verifies the result equals the original `Value` with that list permuted
  - `src/fix.rs` - `Edit`, `apply_edits()` and `kept_edits()` (also returns
    the indices of the kept edits). Edit ranges refer to the original text;
    of overlapping edits, the one nearest the end wins (the others can be
    proposed on the next pass). Edits are verified in batches for speed: all
    non-overlapping edits are applied and parsed once, and the closure
    `accept(before, after, &[&data])` gets the data of the whole batch; a
    rejected batch is split in halves recursively, then edits that
    overlapped a rejected one are tried. Never verify edits one by one with
    a parse each (it made `style-collapsed-sequences` take a minute on a
    large file); in `run()`, use `kept_edits` on all edits at once
  - `src/error.rs` - crate `Error` enum
  - `tests/` - the whole test suite (see [Testing](#testing))
- `examples/.craft-tidy` - commented example configuration, verified by
  `craft-tidy/tests/example.rs`
- `snap/snapcraft.yaml` - snap packaging (base `core26`, `rust` plugin,
  part source `craft-tidy/`, `home` plug; `grade: devel`, which the store
  only allows on `edge`/`beta`). Deliberately has no `platforms` key, so it
  builds for whatever architecture it is built on; do not add one
- `snap/gui/craft-tidy.svg` - snap icon (`icon:` in `snapcraft.yaml`): the
  Noto Emoji star, `2D/svg/emoji_u2b50.svg`, Apache-2.0 (the `2D/svg/`
  assets are Apache-2.0; Noto's fonts and root `LICENSE` are OFL, and its
  PNGs have no license file of their own). `snap/gui/LICENSE.noto-emoji`
  holds the notice and full license text and is shipped in the snap
  (`meta/gui/`); keep it with the icon and keep the README attribution
- `editors/vscode/` - VS Code extension (plain JS, `vscode-languageclient`,
  no build step; `npm run package` builds a `.vsix`; `package-lock.json`
  committed, `node_modules/` and `*.vsix` ignored). Its document selector
  lists the project file names (keep in sync with `Craft`), its `version`
  follows craft-tidy's; `icon.png` is rendered from the Noto SVG (ships
  `LICENSE.noto-emoji`)
- `editors/zed/` - Zed extension: separate Rust crate (`cdylib`,
  `zed_extension_api`, target `wasm32-wasip2`, `Cargo.lock` committed,
  `target/` and `extension.wasm` ignored) whose `language_server_command`
  runs `craft-tidy lsp` from `PATH` or `lsp.craft-tidy.binary`; registered
  for Zed's `YAML` language in `extension.toml`. Its `version` (both
  files) follows craft-tidy's
- `.github/workflows/ci.yaml` - CI: fmt + clippy, `cargo test` on stable
  and the `rust-version` (keep the matrix in sync with `Cargo.toml`), and
  `canonical/craft-actions/snapcraft/pack` with `test: true` (pack +
  spread) per architecture, uploading each snap as an artifact
  (`craft-tidy-snap-<arch>`). The lint and test jobs use `ubuntu-latest`;
  the snap job is a matrix of `ubuntu-24.04` (amd64) and `ubuntu-24.04-arm`
  (arm64), building natively, because on CI `snapcraft test` runs on the
  runner itself and only selects `craft:<runner OS>`, so that system must
  stay in `snapcraft-test.yaml`. The `publish` job (pushes to `main` only,
  environment `snap-store`, secret `SNAPCRAFT_STORE_CREDENTIALS`) releases
  both snaps to `edge` with `snapcore/action-publish` (v1). It `needs`
  the lint jobs (`lint`, `craft-tidy`, `workflows`), `test` and `snap`;
  only the `vscode` and `zed` jobs do not block a release. Add a new lint
  job to its `needs`. A `vscode` job packages the extension
  (`npm ci`, `npm run package`) and uploads the `.vsix`; a `zed` job
  runs fmt, clippy and a `wasm32-wasip2` build of `editors/zed/`. A
  `craft-tidy` job lints the repository's own `snap/snapcraft.yaml` with
  the `beta` snap, and a `workflows` job runs `actionlint` (snap; it
  cannot run shellcheck) and `yamllint --strict .github/` (configured by
  `.yamllint.yaml`). The architectures CI builds are decided by
  the runners alone; keep the snap and publish matrices in sync.
  Every action is pinned to a full commit SHA with the version in a
  comment (`@<sha>  # v4.4.0`, two spaces as yamllint requires), and
  every `actions/checkout` sets
  `persist-credentials: false`; reposcan fails on tag references or
  missing `persist-credentials`. `craft-actions/snapcraft/pack` is pinned
  to an unreleased `main` commit (`# main (<date>)`): releases up to
  v1.1.0 do not pass `CI` to `snapcraft test`, so spread launches LXD VMs
  instead of using the runner, which fails on the arm64 runners
  (canonical/craft-actions#168); go back to a release tag once one
  includes the fix
- `.github/workflows/reposcan.yaml` - `canonical/reposcan` on pull
  requests and `main` (secrets, SAST, IaC, workflow and dependency
  scans; `fail-on: warning`, results as a PR comment and in code scanning)
- `.github/workflows/dependency-review.yaml` -
  `actions/dependency-review-action` on pull requests: comments the
  vulnerabilities (any severity, runtime dependencies) that the PR's
  dependency changes introduce, and fails on them. reposcan's comment only
  has counts, and code scanning only flags lines the PR changes, so
  lock file findings would otherwise be invisible in the PR. No checkout
  (it uses the dependency graph API). Stays on `pull_request`: fork PRs
  get a read-only token, so no comment (a warning; the job still fails
  and has the details in its summary), but `pull_request_target` is a
  high-severity zizmor finding that fails reposcan
- `.github/dependabot.yml` - weekly Dependabot updates for the cargo
  crates in `craft-tidy/` and `editors/zed/`, npm in `editors/vscode/` and
  GitHub Actions; minor/patch updates grouped per directory. Every entry
  sets `cooldown: default-days: 7` (reposcan fails without it). Add a new
  package directory here when one is created, with the cooldown
- `.yamllint.yaml` - yamllint configuration for the CI `workflows` job:
  the default rules, with `line-length` raised to 120 (SHA pins) and
  `truthy` keys allowed (`on:`). Everything else in `.github/` follows
  the defaults (`---` document start, two spaces before comments); run
  `actionlint` and `yamllint --strict .github/` after editing it
- `snapcraft-test.yaml`, `spread/` - spread suite for `snapcraft test`:
  `spread/general/<task>/task.yaml` run the installed snap in an LXD VM;
  one task per craft tool (`charmcraft`, `debcraft`, `imagecraft`,
  `rockcraft`, `snapcraft`) plus `cli`, `config`, `errors`, `fix`, `nolint`,
  `lsp` (a Python LSP client embedded in the task);
  projects go in `$WORK` (`/root/work`). The five tool tasks are generated
  by `spread/generate-tool-tasks.py` (edit it, not them; CI checks they are
  up to date): each uses a realistic, conforming project for its tool
  (with `license`, except Charmcraft) and runs all checks, each section
  changing one thing and comparing the exact output (lines and columns
  computed from the fixtures) with `diff`. Do not use `.craft-tidy` files
  to silence checks in spread tasks: make fixtures conform instead (only
  the `config` task uses `.craft-tidy`, as it tests it); `spread/.extension` is Snapcraft's
  template plus a cloud-init wait
- `README.md` - user-facing introduction, usage and configuration reference
- `CONTRIBUTING.md` - contributor workflow, code structure, how to add checks
  and settings
- `LICENSE` - GPL-3.0 text

## Configuration model

- Configuration is either CLI flags or a YAML file named `.craft-tidy`,
  discovered by walking up from the project directory.
- Layers, lowest to highest precedence: `Settings::defaults()` →
  `.craft-tidy` (or `--config-file`; skipped with `--no-config`) → inline
  `--config` YAML → individual flags (`Cli::settings()`).
- Merge rules (`Settings::merge`): `GlobList` fields are appended (last
  matching glob wins; `GlobList::push` drops all earlier globs when a `*`
  or `-*` glob is added, which `--dump-config` shows); `check-options` are
  overridden per check and key.
  Scalar settings are `Option<T>` (`None` = not set in this layer) and
  override; `fix` is the model to follow (`--fix`/`--no-fix`, value in
  `Settings::defaults()`, skipped when `None` on serialization, strict
  deserializer).
- `Settings` uses `#[serde(default, deny_unknown_fields, rename_all =
  "kebab-case")]`; keep it that way so typos are reported with locations.
- Custom deserializers use `deserialize_any` and accept only the intended
  YAML types: `GlobList` takes a string, a list of strings or null;
  `OptionValue` takes a bool, integer (`i64`; it also implements
  `visit_i128`/`visit_u128`, which serde-saphyr uses beyond 64 bits, to
  reject those as invalid values), float or string. serde-saphyr
  otherwise converts plain scalars such as `1` to `String`, so do not
  deserialize user-facing strings via plain `String` where a number would be
  a mistake.
- Configuration YAML (`Settings::from_yaml`, `OptionValue::parse`) is read
  with `yaml_options()` in `config.rs`: `reject_unsupported_tags` (the
  format has no tags; serde-saphyr 3 would otherwise ignore `!str` and read
  `!str 79` as an integer) and `lowercase_radix_prefixes_only` (`0X10` is
  a string, as in YAML 1.2 and PyYAML). Errors are rendered with
  `UserMessageFormatter`, as the default formatter suggests library
  settings. Use both for any new configuration parsing.
- `--dump-config` output must remain a valid `.craft-tidy` file (there is a
  round-trip test).
- Every setting must be configurable both in the file and on the CLI.

## Checks

Step-by-step checklists for adding a check or a setting are in
`CONTRIBUTING.md` ("Adding a check", "Adding a configuration setting");
follow them together with the rules below. The types involved (`Check`,
`Context`, `Diagnostic`, `OptionSpec`, `OptionKind`) are in
`src/checks/mod.rs`; `Check::fix` returns the fixed `yaml::Document`, or
`None` if nothing could be fixed (an unchanged document also counts as no
change). The CONTRIBUTING checklists are the complete list of steps,
including tests, docs, `examples/.craft-tidy` and the spread tasks.

- Names are kebab-case with a category prefix. Existing categories:
  `project-` (project layout and how parts use it), `style-` (how the
  project file is written:
  formatting and redundancy),
  `metadata-` (project metadata, such as `license`),
  `snapcraft-` (content of Snapcraft projects; such checks are
  Snapcraft-only via `crafts()`).
  Reuse one where it fits; a new category must be documented in `README.md`.
- Implement `Check`, register in `checks::registry()`, read options via
  `ctx.options.get(name, key)`, emit `Diagnostic::warning(..)`. The runner
  applies `warnings-as-errors`.
- Checks apply to every tool's project file by default. Restrict one with
  `Check::crafts()` (e.g. `project-file-location` is Snapcraft-only);
  `checks::applies_to` filters both `run` and `fix`. Files whose tool is
  unknown (`Project::craft == None`) only get unrestricted checks.
- Declare every option in `Check::options()` (`OptionSpec`: name, `OptionKind`,
  default shown by `--explain`, description) and put extra constraints in
  `Check::validate_option()`. `checks::validate_options()` runs before any
  action: unknown options / wrong types / failed validation of a known check
  → `Error::InvalidOption` (exit 2); options of unknown checks → warning.
  `tests/checks.rs` verifies declared defaults are valid.

## Fixes

- `NOLINT` comments: `checks::run` drops findings whose line is
  suppressed for their check (findings without a location are never
  suppressed) and appends the `craft-tidy-nolint` problems regardless of
  the enabled checks; `checks::fix` re-parses the comments on every pass,
  as edits move lines, and passes them to checks in `Context::nolint`.
  `style-line-length` never wraps a `NOLINT` comment or a value followed by
  one, since that would move the directive to another line.
- With `fix` enabled, `app` runs the checks, calls `checks::fix()`, writes
  the file only if it changed, re-runs the checks and reports what remains
  (summary on stderr). Exit status reflects the remaining findings.
- A check's `fix()` must build `fix::Edit`s on the original text (never
  regenerate the file) and apply them with `ctx.apply_edits(NAME, …)`
  (which drops edits touching lines where `NOLINT` suppresses the check,
  then calls `fix::apply_edits`; never call `fix::apply_edits` directly in
  a fix) with a closure verifying
  `Document::value()` before/after: pure reformatting must leave the value
  identical; data changes (e.g. reordering) must equal the expected value
  exactly. When unsure whether an edit is safe for Snapcraft's YAML parser
  too, do not propose it.
- Fixes must be idempotent and must not fight other checks' fixes.
- Findings a check's fix leaves alone carry the reason via
  `Diagnostic::unfixable(reason)`; `app` appends `(cannot be fixed:
  reason)` only when `fix` is enabled. `style-line-length` gets its reasons
  from the same `Wrapper` pass that builds the fix edits (`Wrapper::skip`),
  so the reason always matches what the fix did.

## Testing

- All tests live in `craft-tidy/tests/`, one file per module (`glob.rs`, `lsp.rs`,
  `nolint.rs`, `config.rs`, `cli.rs`, `craft.rs`, `project.rs`, `yaml.rs`, `fix.rs`, `checks.rs`,
  `app.rs`), plus
  `example.rs` (the example config) and `binary.rs` (end-to-end runs of the
  compiled binary). Shared helpers are in `tests/common/mod.rs`, included
  with `mod common;`.
- Do not add `#[cfg(test)]` modules to `src/`; test through the public API.
- Every change needs both positive tests (valid input works) and negative
  tests (invalid input is rejected, ideally asserting on the error).
- Each check has its own `tests/check_<name>.rs`. Fix tests assert
  idempotence and use `common::pyyaml_equal` (PyYAML, Snapcraft's parser;
  skipped if unavailable) to confirm the data is unchanged.
- Use `common::FakeCheck` with `app::run_with_checks` / `checks::run` to test
  the framework; use `tempfile::tempdir()` for filesystem tests.
- `examples/.craft-tidy` must contain every top-level `Settings` key and
  every option of every registered check, set to its declared default, and
  nothing else in `check-options`; `tests/example.rs` fails otherwise.
  Update it whenever settings, checks or check options change.

## Exit codes

`0` success, `1` at least one error-severity finding, `2` usage,
configuration, no project file found, project YAML syntax or I/O error
(same as clap's usage error code). All project files of a directory are
loaded (`Project::load_all`) before any is linted, so one invalid file
stops the whole run with `2`.

## Commands

Run from `craft-tidy/`:

```sh
cargo build
cargo test
cargo fmt --check
cargo clippy --all-targets -- -D warnings
```

Run from the repository root to build the snap, and to run the spread
tests against it in a VM:

```sh
snapcraft pack
snapcraft test
```

Before finishing a change, ensure `cargo fmt`, `cargo clippy` (no warnings)
and `cargo test` all pass, and that `snapcraft pack` succeeds. Snap builds
take a few minutes; run them in the background while doing other work.

`snapcraft test` is required before committing a change to user-visible
behaviour (CLI, output, checks, fixes, configuration, exit codes, project
file discovery) or to the spread suite itself; it is not required for
internal refactors and docs-only changes, where CI still runs it.

If your environment cannot run `snapcraft pack` or `snapcraft test` (they
need LXD or Multipass), do not skip them silently: still run the cargo
checks, and state clearly in your report which commands you could not run
and why, so that a human can run them before the commits are pushed.

Keep the spread tasks in `spread/general/` up to date as the tool
develops, in the same commit as the change: a new or changed check gets
a section in the tool tasks via `spread/generate-tool-tasks.py` (reported
for every craft tool it applies to, and shown not to be reported for the
others), a new craft tool gets a conforming project there, and new
options, settings or exit behaviour go in `cli`, `config`, `errors` or
`fix`. A new check may make existing fixtures non-conforming: fix the
fixtures, never silence the check.

## Committing

- Commit as you go, at logical checkpoints: each commit is one
  self-contained step (e.g. a new setting, a new check, a bug fix, a docs
  update), not a dump of a whole session's work.
- Every commit must pass `cargo fmt --check`, `cargo clippy --all-targets --
  -D warnings` and `cargo test`, **and** build the snap with `snapcraft pack`
  from the repository root. This applies to docs-only commits too. Changes
  to user-visible behaviour must also pass `snapcraft test` (see
  [Commands](#commands), including what to do if you cannot run them). Include
  the tests and doc updates (`README.md`, `CONTRIBUTING.md`, `AGENTS.md`,
  `examples/.craft-tidy`) for the code a commit adds.
- To check a series of commits, run the checks on each one, e.g. with
  `git rebase --exec` as shown in `CONTRIBUTING.md`, or in a separate
  worktree so the main checkout is left alone. If a commit fails, fix that
  commit (unpushed history may be rewritten) rather than adding a fix-up on
  top.
- Commit messages: summary line of 50 characters or fewer, blank line, then
  what changed and why. Always sign off (`git commit -s`).
- Stage files explicitly and check `git status` before committing; never
  commit build artifacts or unrelated changes.

## Conventions

- Rust edition 2024; follow `rustfmt` defaults.
- Every source file begins with `// SPDX-License-Identifier: GPL-3.0-only`.
- Prefer `Result`-based error handling over panics in non-test code.
- Program output goes to the `out` writer and warnings to the `err` writer
  passed to `app::run`; do not print directly from library code.
- Keep dependencies minimal; do not add crates without a clear need. Current
  runtime dependencies: `clap`, `serde`, `serde-saphyr`, and for the
  language server `lsp-server`, `lsp-types` and `serde_json` (no async
  runtime; do not add tokio/tower-lsp). Do not use the
  deprecated `serde_yaml`/`serde_yml` crates.
- Add positive and negative tests in `craft-tidy/tests/` for any new check,
  setting or bug fix.
- Keep `version` in `craft-tidy/Cargo.toml`, `snap/snapcraft.yaml` and
  `editors/vscode/package.json`, `editors/zed/extension.toml` and
  `editors/zed/Cargo.toml` in sync,
  and the author and upstream metadata too: `authors`, `repository` and
  `homepage` in `Cargo.toml`, and `contact`, `issues`, `source-code` and
  `website` in `snapcraft.yaml` (upstream: https://github.com/IsaacJT/craft-tidy).
- If the app needs new system access, add the appropriate interface plug in
  `snap/snapcraft.yaml` and document it in `README.md`.
- Do not commit build artifacts (`target/`, `*.snap`, `parts/`, `stage/`,
  `prime/`).

## Keeping documentation current

`README.md`, `CONTRIBUTING.md` and `AGENTS.md` must be updated in the same
change whenever features, CLI usage, checks, configuration keys, repository
layout, build steps, dependencies or conventions change. In particular:

- `README.md`: features, installation, usage, options, configuration keys,
  exit codes, status, layout table.
- `CONTRIBUTING.md`: prerequisites, build/test commands, code structure,
  test file table, how to add checks/settings, dependency table, workflow.
- `AGENTS.md`: overview, layout, configuration model, testing, committing,
  commands, conventions.
- `examples/.craft-tidy`: every setting, and options of existing checks.
