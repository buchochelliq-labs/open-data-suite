# Changelog

All notable, user-visible changes to ODS. The format follows
[Keep a Changelog 1.1](https://keepachangelog.com/en/1.1.0/), and ODS follows
[Semantic Versioning](https://semver.org/). [ADR-0019](docs/adr/0019-release-and-versioning.md)
defines what counts as breaking, the compatibility rules for each interface, and the
deprecation policy.

Before 1.0, a minor release may break. **While versions are 0.0.x, every release may
break**, even though 0.0.1 → 0.0.2 looks like a patch: it may change interfaces or
migrate the state store. Every break is listed under **Breaking**, with what to do.

## [Unreleased]

## [0.1.4] - 2026-12-24

A security release: it updates the dependencies with published advisories, among them
the SQLite that `ods` bundles. Nothing here breaks a script, and the state store isn't
migrated.

### Changed

- Building ODS from source, or using its crates, needs Rust 1.94 or newer (was 1.90),
  which `sqlx` 0.9 requires. The released binaries are unaffected (#509, #508).

### Security

- The state store bundles a SQLite fixed for CVE-2026-119375 (RUSTSEC-2026-0459): opening
  a crafted database and `-wal` file could return stale process memory (#509, #508).
- `timeout` settings are read with `jiff` in place of `humantime`, which is no longer
  maintained (RUSTSEC-2026-0542). The documented forms (`30s`, `2m`, `1h`) are unchanged
  (#509, #508).
- Updated dependencies with published advisories: `serde_json` 1.0.157
  (RUSTSEC-2026-0649, -0650, -0659), `url` 2.5.9 (RUSTSEC-2026-0592) and `parquet`
  60.2.0 (RUSTSEC-2026-0595) (#509, #508).

## [0.1.3] - 2026-11-04

The first M2 release: failures are drawn as diagnostics and run progress live on a
terminal, the Databricks provider signs in to the workspace (`ods doctor --connect`),
secret references are resolved by secret providers, producing code can be referenced
and retrieved, and the crates are published to crates.io. Releases are cut with
rab. Nothing here breaks a script; unknown Databricks settings are deprecated.

0.1.2 was prepared (its version and notes were merged on 2026-11-03) but never
published; its changes are in this release, under Changed.

### Added

- The crates are published to crates.io with each release, at the release's version
  ([ADR-0035](docs/adr/0035-publish-crates-to-crates-io.md)): `ods-cli` (`cargo install
  ods-cli` installs `ods`), the SDK, the modules and the providers, so Rust tools can
  use ODS's types, such as `ods-erd`'s ERD model, and plugin authors can build against
  `ods-sdk`.
- The Databricks provider can sign in to the workspace itself (#297,
  [ADR-0021](docs/adr/0021-databricks-authentication.md), now accepted): with a
  service principal's OAuth secret (`auth = "m2m"`, narrowest scope first) or a static
  token (`auth = "pat"`). Secrets are references, tokens stay in memory, and only
  HTTPS hosts are used.
- `ods doctor --connect` signs in to the warehouse for each provider that sets `auth`
  (`connectivity.warehouse_login`, #297) and shows the method, principal, scopes,
  expiry and whether it was verified, never the token. New codes: `ODS-E0608` (can't
  be set up), `ODS-E0609` (refused), `ODS-E0610` (unreachable), `ODS-U0611` (a static
  token, not verified). Without `--connect` the check is skipped, like the other live
  checks.
- Warehouse plugins can sign in (`WarehousePlugin::credentials`); `ods plugin list`,
  `ods version` and `ods doctor` list it for Databricks as `sign_in` (`credentials`
  contract).
- SDK 0.11: the `credentials` contract 0.1 (how a provider signs in, never its token),
  its conformance suite (`ods_sdk::conformance::credentials`) and `FakeCredentials`.
- Secret references are resolved by secret providers, one per scheme (#126,
  [ADR-0032](docs/adr/0032-secret-providers.md)). `env:` is built in. A custom `ods`
  adds others, such as an OS keychain or a cloud secret store, with
  `Ods::secret_provider`. A value is resolved only where its credential is used, kept
  in memory for that use alone, and never written to configuration, state, logs or
  output; a missing or empty secret is an error, never an empty credential.
  Nothing reads a credential through them yet: Databricks authentication (#297) is
  the first.
- `ods version`, `ods plugin list` and `ods doctor` (`capabilities.plugins`) list
  secret providers, `env` among them.
- SDK 0.10: the `secret_provider` contract 0.1, its conformance suite
  (`ods_sdk::conformance::secrets`) and `FakeSecrets` in `ods-provider-fake`.
- Provider-neutral producing-code references, scoped declared mappings and a dbt
  source metadata adapter (part of #462,
  [ADR-0033](docs/adr/0033-producing-code-references.md)). Metadata lookup only; process-plugin
  transport is not yet implemented. Local retrieval is available through the separate
  reader contract.
- Opt-in immutable code retrieval through a provider-neutral reader and approved
  local Git repositories or credential-free HTTPS fetches, with run/revision
  checks, byte limits and deadlines (part of #462,
  [ADR-0034](docs/adr/0034-local-immutable-code-retrieval.md)). No push API or
  worktree source reads; private authentication requires read-only credentials.

### Changed

- The docs site is built with Zensical, the successor to Material for MkDocs, in place
  of MkDocs and Material (`zensical.toml` replaces `mkdocs.yml`;
  `python -m zensical serve` to preview). Its pages, links and look carry over, with
  Zensical's header and search.
- On a terminal, failures are drawn as diagnostics (#447): `error[code]: what failed`,
  the file it is about (`--> models/….sql`), then `note:` and `help:` lines with the
  same redacted facts as before. When several nodes fail, a summary by file comes
  first. An error ODS reports itself is drawn the same way, its hint as `help:`.
  Plain and JSON output, and what the MCP tools return, are unchanged.
- On a terminal, `ods state build` (and `run`, `seed`, `snapshot`, `compile`) draws
  its progress live (#446): each dbt command and its nodes in a tree redrawn in place,
  dbt's lines printed above it, and a summary of the nodes (succeeded, failed, skipped)
  when the run ends. Piped or redirected, and with `-q` or `-v`, progress is the plain
  `ods ▸` lines it was. The report, JSON output, run events and journal are unchanged.
- Releases open a pull request on the Homebrew tap with the new formula, so
  `brew upgrade ods` gets each release once that is merged (maintainers set up a token:
  see "For maintainers" in `docs/install.md`).
- Releases are cut with [rab](https://github.com/buchochelliq-labs/release-asset-bundle), the Release Asset Bundle
  (ADR-0019 §5). The GitHub release, its `vX.Y.Z` tag, its archives, `SHA256SUMS`,
  attestations and `ods.rb` are as before, but wheels are now on PyPI only, not
  attached to the GitHub release, and `cargo binstall ods-cli` finds the archives from
  crates.io. The Homebrew formula and the Chocolatey package are made by rab
  from the same templates. Maintainers: see "For maintainers" in `docs/install.md` for the new
  `crates-io` environment and the `release-*` tags.

### Deprecated

- An unknown setting under a `[providers.<name>]` with `kind = "databricks"` is still
  ignored, but now with a warning on stderr that names it; from 0.2.0 it is a
  configuration error (`ODS-E0102`). Fix or remove the key the warning names. The
  settings are listed in [docs/databricks.md](docs/databricks.md#settings) (#297).

## [0.1.1] - 2026-11-01

The dashboard is complete: every screen in its design is built (#309), so this is the
first 0.1 release (ADR-0019 §1a). 0.1.0 was prepared but never released; 0.1.1 is that
release, with security updates to its dependencies and a new look for the docs site.
Beside the dashboard, health checks become configurable and pluggable, and ODS takes
plugins, built into a custom `ods` or run as programs of their own. **It changes SDK contracts and the health record's format:** see **Breaking**.

- **The rest of the dashboard:** Settings and About, the Semantic layer placeholder,
  the Run page's Threads tab with the critical path, saved table versions as freshness
  evidence, and dark mode checked on every screen.
- **Health checks you configure:** declared checks, coverage targets, read-only SQL
  probes under a login shown to only read, script checks, and `[health] after_run` to
  check after every build. Anything a project defines that runs code or SQL runs only
  once trusted with `ods health trust`.
- **Plugins:** health checks and warehouse plugins in a custom `ods` (`ods_cli::Ods`),
  or out of process in any language (`[plugins.<name>]`); `ods plugin list`, `show`
  and `test`. Databricks is now a built-in warehouse plugin, and DuckDB a second one.
- **SDK 0.9.** Rebuild out-of-process plugins and custom `ods` builds against it.

### Breaking
- The `error_catalogue` contract is 0.5 (#415): `ErrorCatalogue::classify_attributed`
  names the catalogue that recognised an error, for a catalogue that consults others.
  It has a default, so **what to do:** nothing beyond rebuilding against this SDK.
- `SDK_VERSION` is now 0.9 (#392): the `health_check` contract is 0.2, as `NodeFacts`
  gains `test_types`, `described` and `constraints` (all default when absent). **What
  to do:** rebuild out-of-process plugins against SDK 0.9; a check needs no other change.
- The `relation_probe` contract is 0.3 (#392, ADR-0030 §5, §4e). 0.3: a probe statement
  can name the relation's parts as string literals (`ProbeStatement::by_name`,
  `{database}`, `{schema}`, `{name}`); an implementation that can't write a part as a
  literal safely answers unknown and runs nothing (conformance case
  `a_name_that_cant_be_a_literal_is_never_probed`). 0.2: `RelationProbe::probe` takes
  `ProbeTarget`s (an id and a name, for any node with a relation, not only sources) in
  place of `RequestedSource`s, `ProbeReport::sources` is `targets`, a `ProbeRequest` can
  carry a timeout, and statements run only against the requested targets' relations.
  The dbt provider now passes the requested ids to `dbt show` (several calls for a long
  list) instead of running the statements against every source. **What to do:** a
  provider implementing `RelationProbe` takes `&[ProbeTarget]`, runs nothing against a
  relation it wasn't asked about, and honours `ProbeRequest::timeout`.
- `ods_cli::plugins::Origin` holds owned names (`Cow<'static, str>`), so an
  out-of-process plugin can have one, and is no longer `Copy`. **What to do:** build one
  with `ods_cli::origin!()` or `Origin::new(name, version)`, and clone it where you
  copied it.
- The health record's format is 1.2, as a check's source can be `declarative`, `probe`
  or `script` and a report holds its coverage targets' verdicts. ODS 0.0.2
  doesn't read 1.1 or 1.2 records: run `ods health check` again after going back to it.

### Added
- `[health] after_run = true` (#392, ADR-0030 §6): every `ods state` command that builds
  runs the health checks once it succeeded and is recorded, as `ods health check`
  would, and records them for the dashboard. The report ends with their counts and
  names what fails at severity `error` (`health` in `--json`). Their verdict never
  changes the build's exit status: gate CI with `ods health check`. Off by default.
- An out-of-process warehouse plugin gives everything a built-in one does (#392,
  ADR-0031 §3d): "Open in warehouse" links (`link`, asked for every relation of the
  project by `ods state`, `ods health check` and `ods lineage`), error explanations
  (`classify`, asked for a failed run's errors before dbt's catalogue), observed
  lineage (`observed_lineage`, for `ods lineage compare --observed`), its SQL dialect,
  and probes over its own connection (`probe` and `privileges`, with `[health.probes]
  plugin = "<name>"` in place of `target`; the login it reports is the login it probes
  with). The dashboard and MCP never start a plugin: the commands that run one keep its
  links and explanations beside the state store (`<state db>.plugins/`, format 1.0),
  and they read them from there. A plugin's link must be a safe `https://` URL, or the
  relation has none (`NoRelationLink::NotAnswered`, new). `ods plugin test` runs the
  link, catalogue (`--errors`) and lineage (`--export`) suites too. `ods_sdk::protocol`
  gains the requests and answers; the probe and privilege types are serde types, read
  only through their checked constructors.
- Out-of-process plugins (#392, ADR-0031 §5): `[plugins.<name>]` with a `command` (never
  run through a shell) and a `timeout` declares a program, in any language, that speaks
  the plugin protocol over stdin and stdout. ODS asks it to `describe` itself, refusing
  it when a contract it implements was built against a version this `ods` can't accept,
  then calls it: its health checks run in `ods health check` (tuned with
  `[health.plugins.<id>]`), and a warehouse it serves gives the `ods state` commands
  that build their sources' data versions, of the kind its `capabilities` name
  (`relation_versions` or `source_freshness`). A plugin a project declares runs only once
  trusted with `ods health trust`, or with `--allow-scripts` (now also on the `ods
  state` commands that build) for one run. One that can't run fails `ods health check`
  (`ODS-E0802`) and is a warning in `ods state`; a call that fails makes what it was
  asked about *unknown*. `ods plugin list` lists the declared plugins; `ods plugin test
  <name>` runs the SDK's conformance suites against one (`ODS-E0803` when a case fails).
  `ods_sdk::protocol` gains `DescribeRequest`/`DescribeResponse` and
  `VersionsRequest`/`VersionsResponse`; `RequestedSource` and `SourceVersion` are serde
  types.
- Script checks (#392, ADR-0030 §4): `[[health.checks]]` with `kind = "script"` runs a
  `command` you name (never through a shell) in `ods health check`, writing the selected
  nodes to its stdin and reading its findings from its stdout as JSON, the script
  protocol 1.0 (`ods_sdk::protocol`). It takes `params` and a `timeout` (60 seconds by
  default). A project's scripts run only once trusted with `ods health trust`, which now
  shows each script's command; trust also covers the files the command names in the
  project, so a commit that changes one needs trust again; a script that fails, times out or answers with anything
  but the protocol makes its nodes *unknown*, never a pass; a timeout stops every
  process it started. The dashboard shows what the
  last run recorded. The new `ods-provider-process` crate is the only code that starts
  one.
- `DuckDB` is the second built-in warehouse plugin (#415, ADR-0031 §3a), in
  `ods-provider-duckdb`: `DuckDB`'s error patterns, recorded from real dbt-duckdb runs,
  and the `duckdb` dialect. It offers no source versions (`DuckDB` has no table version
  to read), so `ods state` reads `sources.json` alone, as before. `ods plugin list`,
  `ods version` and `ods doctor` list it.
- A probe check's `sql` may give a query per warehouse kind, with a `default` (#415,
  ADR-0031 §3b): `sql = { databricks = "…", default = "…" }`. The query for the
  project's warehouse runs, else one for a warehouse it is built on, else `default`;
  with none, the probe is *unknown*, never run with a guess. Each query is checked as
  read-only in its own warehouse's dialect, and trust covers them all. A probe with one
  query is unchanged and stays trusted. Findings' evidence names the warehouse the query
  was given for (`sql_for`); `ods health trust --json` gives `sql` as configured (a
  string, or a table by warehouse), and the dashboard shows the query for the project's
  warehouse.
- A probe's query in its warehouse's own SQL (e.g. Databricks' `version as of`) is no
  longer refused before the project is read (`ods serve`, `ods health trust`): a query
  for every warehouse must then be one read-only query in some dialect ODS knows, and
  `ods health check` checks it in the project's own dialect before it runs.
- `ods plugin list` and `ods plugin show <name>` (#415, ADR-0031 §3c): the plugins this
  `ods` runs with and what each offers, detected by asking it, in human, plain and
  `--json` forms. `show` gives each feature's contract and version, and a warehouse's
  parents and what it inherits from them. An unknown name is a usage error
  (`ODS-E0801`, exit 2) listing the plugins there are. The MCP server's
  `ods_list_plugins` tool answers the same, and `docs/plugins.md` lists the built-in
  warehouses from the same detection (a test keeps them in step).
- The dashboard's **About** page (`/settings/about`, #415, ADR-0031 §3c): this `ods`'s
  version and SDK version, and each plugin with what it offers, from the same detection
  as `ods plugin list`. It names the plugin serving the project's warehouse, or says
  that none does and what ODS then knows less about. A feature the configuration
  can't use says why, never with a setting's value. `/api/settings/about` returns the
  same view model.
- The dashboard's **Settings** page (`/settings`, #351): the effective configuration
  as `ods config explain` lists it (secrets as references, credentials in values
  removed as `ods doctor` removes them), the project, target and state store a run
  resolves, the configured providers and their capabilities, `ods doctor`'s checks
  that only read (no dbt, no connection), and the Server mode placeholders. Nothing on
  it writes; beyond loopback it shows no value, path or check detail.
  `/api/settings` returns the same view model.
- The dashboard's **Semantic layer** page (`/catalog/semantic`, #352), a read-only
  placeholder. It lists the semantic models and metrics `manifest.json` declares:
  - each semantic model's model, measures, dimensions and entities;
  - each metric's type, what it is computed from, its dimensions, and the models it
    depends on.

  A project without a semantic layer gets an empty state. Artifacts that can't record a
  semantic layer (the Information Schema) say so instead, and a definition that can't be
  read is named rather than dropped. Nothing is queried or validated.
  `/api/catalog/semantic` returns the same view model.
- The Run page's **Threads** tab (`/state/runs/<run>?tab=threads`, #355): the run by
  thread, a bar per node coloured by outcome and the idle stretches between them, with
  the critical path (the chain of dependencies that set the run's length) outlined and
  named. A bar opens the replay on the DAG at the node's start, with the node selected.
  A journal rebuilt from final results has no start times, so it gets no bar: the tab
  says so and lists when each node finished. `/api/state/runs/<run>` has the same view
  as `threads`.
- **Saved table versions** (#388, ADR-0022 §7): `ods state build` and `run` (and their
  `--dry-run`) save the sources' table versions they read in
  `<state-db>.versions.json`. `ods state plan`, `ods state explain` and the dashboard,
  which never connect, now decide with them and say which command read them and when;
  the Freshness evidence screen shows them as the evidence now. A version read before
  a model's last build still says nothing about data since, so its readers build until
  `ods state build --dry-run` reads the versions again.

- Plugins in a custom `ods` (#392 phase 6, #387, ADR-0031). `ods_cli::Ods` is the
  released CLI as a library: a crate of your own adds health checks
  (`Ods::health_check`) and warehouse plugins (`Ods::warehouse`) and runs it.
  - **Warehouse plugins:** a `WarehousePlugin` serves one warehouse kind (dbt's
    `adapter_type`). Over dbt's own connection it gives `ods state` a source-version
    provider and probe checks a login check; from the warehouse's `[providers.<name>]`
    settings it builds "Open in warehouse" links; it reads observed lineage exports;
    its error catalogue is asked before dbt's when a node fails; and it names the SQL
    dialect column lineage parses in (#415, ADR-0031 §3a). As dbt's adapter dispatch
    does, a warehouse inherits error patterns and the dialect from the warehouses it is
    built on: its plugin's `parents` (Databricks: Spark), or
    `[warehouses.<kind>] extends` in configuration (§3b). A cycle is a configuration
    error. What a
    plugin offers is detected by calling it, never declared (§3c). Databricks is now
    the built-in plugin, and behaves as before. `ods version` and `ods doctor` now also
    list its links and observed lineage. With several plugins that read observed
    lineage, `--observed` uses the project's warehouse's, and a project on any other
    warehouse is told which plugins read exports.
  - **Plugin checks:** they run with the others in `ods health check`.
    `[health.plugins.<id>]` sets their `severity` (or `off`), `select` and `exclude`; an
    id that names no plugin check is a configuration error.
  - **Visibility:** `ods version` (`plugins` in `--json`) and `ods doctor`
    (`capabilities.plugins`) list every plugin, saying which are built in.
    `ods doctor --provider plugin` selects the checks about a custom build's warehouse
    plugin.
  - **SDK:** `PrivilegedProbe`, one object that probes and reports its login's
    privileges, and `Provider` and `RelationProbe` for `Arc<T>`, so a plugin can wrap
    the connection it is given.

  `examples/custom-ods` is a complete custom `ods`, with a health check and a
  source-version provider that pass their conformance suites. `docs/plugins.md` shows
  how to write one.
- Probe checks on Databricks check their login in Unity Catalog (#392, ADR-0030 §4e):
  `ods health check` reads `system.information_schema` through the probe target's own
  connection and runs a probe only on a managed table, view or materialized view whose
  login (or its groups) owns none of the relation, schema, catalog or metastore, holds
  nothing on them beyond `SELECT`, `BROWSE`, `USE CATALOG` and `USE SCHEMA` (nor on
  the metastore beyond the default `USE MARKETPLACE ASSETS`), and isn't a workspace
  admin; anything it can't read, and any external
  table, is *unknown*. Known limits (e.g. account admins aren't visible) and how they
  will be fixed are listed in ADR-0030 §4e. The Databricks provider has `UnityCatalog`,
  a `relation_probe` that also reports `relation_privileges`.
- Probe checks run (#392, ADR-0030 §4c): on their own dbt target, `[health.probes]`
  `target` (and optional `profile`), never the build's; without one they don't run.
  dbt probes sources, models, seeds and snapshots, matching the query's columns whatever
  their case. Every probe is refused (*unknown*) unless its login is shown to only read,
  which no provider reports yet; `ods health check --allow-elevated-login` runs them
  anyway, at the user's own risk, warning on every run with the login and what was
  found (in `--json`, a `warning` diagnostic `ODS-W0704`), and marking each such
  finding `login_check: overridden`. A probe reads only the relation the build made: a
  node dbt resolves elsewhere under the probe target is *unknown*. A probe target equal
  to the build's is a configuration error, and the trust digest covers `[health.probes]`,
  and the dbt `program`, `project_dir`, `profiles_dir` and `profile` configuration
  sets, so pointing trusted probes at another target or login needs trust again. A node
  the manifest names no relation for (e.g. ephemeral) is never probed; sources can't be
  probed yet, and a probe that selects nothing is reported (`ODS-W0705`) and fails
  `--strict` at severity `error`. `ods health check`
  takes `--dbt`, `--profiles-dir`, `--dbt-profile`, `--vars` and `--dbt-output`.
- A `ProbeTarget` can name the relation it must be (`expecting`); `relation_probe`
  answers *unknown* for a node it finds elsewhere, and its conformance suite checks it
  when a harness has such a target (`ProbeHarness::elsewhere`).
- The `relation_privileges` contract and capability (#392, ADR-0030 §4c), with a fake
  (`FakeRelationPrivileges`) and a conformance suite: a provider reports whether its
  login can only read each relation, or what it holds beyond reading. The health engine
  asks it just before every probe, refuses a probe whose login can do more than read or
  can't be shown to only read (*unknown*, naming the login and what it found), and judges
  `pass` on the row a probe returns. A run that allows an elevated login marks each such
  finding `login_check: overridden` and keeps the login and what was found in the report
  and health record (`elevated_login`). `ods health check` wires a probe connection in
  the next step of #392.
- Probe checks and the trust store (#392, ADR-0030 §4a–§4d): `[[health.checks]]` with
  `kind = "probe"`, `select`, `sql` (one read-only query with `{relation}`) and `pass`
  (e.g. `n > 0`). A probe whose SQL could write, lock or change a session is a
  configuration error before anything connects (exit 4). A probe a project defines runs
  only once `ods health trust` has trusted that exact definition for that project; trust
  is kept in `trust.json` in your own configuration directory, a changed query is
  untrusted again, `ods health trust --revoke` forgets a project, and
  `ods health check --allow-scripts` trusts for one run only. Until then a probe is
  *unknown*, never a pass. Probes run under a read-only login in the next step of #392.
- Declared health checks (#392, ADR-0030 §2–3): `[[health.checks]]` in `ods.toml` with an
  `id`, `select`/`exclude`, `require` (`description`, `tests`, `test:<type>`,
  `constraints`, `tag:<tag>`) and a `severity` (default `warn`). They run on the
  project's metadata in the dashboard's badges and in `ods health check`'s gate, and
  name what each failing node is missing. A check that can't run as written is a
  configuration error (exit 4).
- Coverage targets (#392, ADR-0030 §3): `[health.coverage.<measure>]` with a `target`
  share and a `severity` (default `warn`) for Home's measures (`tests`,
  `descriptions`, `constraints`, `source_freshness`). Home draws each target on its bar
  and says whether it is met (`target` on each `/api/home` coverage row), and
  `ods health check` lists them (`coverage` in `--json`) and, for one missed at
  `error`, exits 5. Nothing to measure is unknown, never met.
- The dashboard counts the checks `ods health check` recorded (#392, ADR-0030 §6): it
  works the built-in checks out itself, and takes every other check's findings from the
  newest health record for its scope, in the badges and counts on Home and in the
  Catalog. The "how" text names those checks and when they ran, `/api/home` and
  `/api/catalog` give the time as `health_recorded_at`, and a node the record doesn't
  cover is *unknown* for them, never healthy. A new record reloads the page.
- The docs site has a *Meet the gang* page (Project): Memo, the purple elephant who is
  ODS's mascot, her daughter Tui, and Tui's Nana and Grandpa. Tui also keeps the site's
  404 page.

### Changed
- The dashboard meets WCAG AA contrast on every screen, light and dark (#353). Three
  light colours are darker than before:
  - the faint grey (separators, `—`);
  - success green;
  - warning amber.

  The ERD legend's `?` is no longer black in dark mode. A browser test measures every
  screen, and each screen has a dark still in the dashboard tours.
- dbt's error catalogue is at version 8 (#415): dbt-databricks's own messages (unavailable
  compute, timeouts, missing credentials) are now the Databricks plugin's catalogue
  (`databricks` 1), and `DuckDB`'s (`Binder Error`, `Catalog Error`, `Conversion Error`
  and the rest) the `DuckDB` plugin's (`duckdb` 1). Each is asked first on its own
  warehouse's project, and after dbt's on any other (a run before dbt names the
  warehouse, or from before a project moved), so explanations recognise what they did.
  An explanation names the catalogue whose pattern recognised the error (`databricks`
  1, `duckdb` 1 or `dbt` 8), and a warehouse's message reads as its adapter's
  (`dbt-duckdb said:`).
- The docs site has one roadmap page, `/ROADMAP/` ("Roadmap" in the navigation), in place
  of "Overview" (`/roadmap/`) and "Full plan" (`/ROADMAP/`), which had become copies of
  each other. `/roadmap/` redirects to `/ROADMAP/`.
- The README, the docs' Home and Install pages and the roadmap say v0.0.2 is released;
  the install commands use `0.0.2` as the example version.
- `ods health trust` highlights each probe's SQL on a terminal: keywords, strings,
  comments and dbt's Jinja blocks in the standard terminal colours. Plain and JSON
  output are unchanged.
- The docs site has a new look and layout: top-level tabs (Get started, Guides,
  Reference, Architecture, Contributing, Project) in place of one long sidebar, a slate
  and teal theme with a logo, a new home page, and one dismissible pre-alpha banner.

### Fixed
- `ods serve` bound to loopback but behind a proxy (`--allow-host`) no longer shows
  local paths, configuration values or error text: requests may come from elsewhere,
  so every page treats it as beyond loopback (#351).
- The docs site's CLI reference showed a backslash before each `|` in table cells
  (`ods state compile\|run`); it shows `ods state compile|run`, as on GitHub.

### Security

- Dependencies with RustSec advisories published since 0.0.2 are updated: tokio 1.54.1
  (RUSTSEC-2026-0386), zstd 0.14.3, zstd-safe 8.2.0 and zstd-sys 2.1.2
  (RUSTSEC-2026-0391, RUSTSEC-2026-0398, RUSTSEC-2026-0403, RUSTSEC-2026-0410), and
  pulldown-cmark 0.13.6 (RUSTSEC-2026-0414).

## [0.0.2] - 2026-10-06

The second release: dashboard screens backed by real signals, configurable health
checks with a CI gate, what reuse saves, and failures explained node by node. **It
migrates the state store and changes the dashboard's JSON APIs:** see **Breaking**.

- **Health:** each node gets a health badge (*failing*, *warning*, *healthy* or
  *unknown*) from checks `[health]` configures, with the findings and evidence behind
  it; `ods health check` gates CI on them, and the `health_check` SDK contract lets
  checks be added. Home shows coverage of tests, descriptions, constraints and source
  freshness.
- **New dashboard screens:** Freshness evidence, the ERD page and the Impact simulator.
- **What reuse saved:** every run says so, and `ods state savings` totals it, as time
  and, with `[state.cost]`, as cost, from a run ledger in the state store.
- **Why it failed:** `ods state explain-failure` explains one node's failure, and
  Databricks failures are checked against messages recorded from a real warehouse.
- **Install:** Homebrew and Chocolatey packages, beside PyPI and the release archives.

### Breaking
- The dashboard's JSON view models (`/api/home`, `/api/catalog`, `/api/shell` and the
  other page APIs) are now at `schema_version` 3 (#354): a Catalog row's `health` is an
  object (`health`, `reasons`) instead of `null`, Home's `coverage` rows replace
  `placeholder` with `how` and `uncovered`, and its count rows gain `of`, `how`, `href`
  and `note`. **What to do:** a script reading these APIs reads the new fields; the
  live stream (`/api/runs/live`, `live_schema_version`) is unchanged.
- The SQLite state database migrates to version 2 the first time an `ods state`
  command that opens it for use (`run`, `build`, `plan`, `history`, `test`, `export`, …)
  runs (a new `runs` table, the run ledger, ADR-0029); a copy of version 1 is kept beside
  it. `ods state savings` and `ods state doctor` read it without migrating. **What to
  do:** nothing, unless you go back to an older `ods`, or the database is read-only: an
  older `ods` refuses the migrated database, so restore the copy (`ods state doctor`
  lists it); a read-only one must be migrated where it is writable first.
- `SDK_VERSION` is now 0.8 (0.0.1 shipped 0.6). The `state_store` contract is 0.3, with
  `record_run` and `runs` (the run ledger) behind the new capability `run_ledger`; both
  default to `Unsupported` (#210). The `health_check` contract 0.1 is new (#392, under
  **Added**). **What to do:** rebuild out-of-process plugins against SDK 0.8; a store
  that keeps no ledger needs no other change.

### Added
- `ods health check` runs the health checks `[health]` configures and gates CI on them:
  exit 5 when a check at severity `error` fails, and with `--strict` also when one
  couldn't decide; `--json` for one document. Each run is kept beside the state store as
  a versioned health record (`<state db>.health/`, the newest 20), unless `--no-record`
  ([docs](docs/cli.md#ods-health-check)) (#392)
- The `health_check` SDK contract 0.1 (capability `health_check`), with a fake and a
  conformance suite: checks registered through it run beside the built-ins, under a
  timeout, and one that errs, times out, skips a node or answers about one it wasn't
  asked about is *unknown*, never a pass. Findings carry machine-readable `evidence`
  (sorted keys and values) beside their reason, in the dashboard's `findings` too.
  `SDK_VERSION` is now 0.8 (#392)
- `[health]` in `ods.toml` tunes the dashboard's health checks
  ([ADR-0030](docs/adr/0030-configurable-and-pluggable-health-checks.md)): turn each
  built-in check (`built`, `last_run_failed`, `last_run_skipped`, `tests_required`,
  `tests_passed`) off or set its severity (`error`, `warn` or `info`), scope it with
  `select`/`exclude` by resource type, tag, path glob or name, and choose whether a check
  that couldn't decide counts as unknown or a warning. Each badge now lists its
  `findings`, one per check ([docs](docs/cli.md#health-settings-in-odstoml)) (#394, #392)
- Health and coverage on the dashboard from real signals, replacing the `[n]`
  placeholders. Each node in the Catalog has a health badge (*failing*, *warning*,
  *healthy* or *unknown*), with its reasons and a `health` filter. Home counts nodes by
  health, stale nodes and runs with failures, and shows coverage of tests, descriptions,
  column constraints and source freshness, each listing what it misses. What ODS can't
  measure reads *not measured*, never 0
  ([docs](docs/cli.md#the-catalog-and-model-pages)) (#391, #354)
- The dashboard's **Freshness evidence** screen (`/catalog/sources`, under Catalog):
  for each source and seed, the evidence ODS has about its data now, its grade
  (*exact*, *semantic*, *proxy*, *inferred*, *unknown*), what its readers were last
  built from, their decisions with a link to **Why**, and every node downstream. Unknown evidence always means build. Its numbers are the plan's, as
  `ods state explain` gives them; `/api/catalog/sources` returns the same view
  ([docs](docs/cli.md#the-catalog-and-model-pages)) (#386, #350)
- In a terminal that follows hyperlinks, the run's journal path (`ods state run`,
  `build`, `seed`, `snapshot`, `test`, `retry`, `ods state history --run`) is a link to
  the file. ODS only links paths and pages it builds itself; set `FORCE_HYPERLINK=0` to
  turn links off, or `1` to force them (#379)
- Conformance suites for the `sql_lineage` and `observed_lineage` contracts, so every
  contract in `ods-sdk` now has one; the SQL parser (in every dialect), the Unity
  Catalog lineage export reader and the fakes run them. A new guide, Writing a provider,
  shows how a provider built outside this repository runs the suites
  ([docs](docs/plugins.md)) (#373, #99)
- What reuse saved, as a cost: `[state.cost] rate_per_hour` and `unit` in `ods.toml`
  make `ods state savings` add the cost avoided at that rate, per run and in total (an
  estimate, like the time). The dashboard's Runs page shows what reuse saved, from the
  run ledger (`savings` in `/api/state/runs`) ([docs](docs/cli.md#what-reuse-saved))
  (#371, #210).
- `ods state savings [--since DATE] [--limit N]`: what reuse saved, per run and in
  total, as estimates from each build's last measured time. It reads a new run ledger in the state
  database, to which every run that goes ahead adds an entry, a run with nothing to build
  included ([docs](docs/cli.md#what-reuse-saved),
  [ADR-0029](docs/adr/0029-build-timings-and-the-run-ledger.md)) (#370, #210).
- `ods state explain-failure <node> [--run <id>]`: why one model, seed, snapshot or test
  failed in the last run (or any run whose journal is kept), with the evidence and what
  to try, as `ods state history --run` explains it. A node that didn't fail says how it
  ended, and a skipped one what blocked it. `ods mcp` gains the matching
  `ods_explain_failure` tool and a `--state-db` option
  ([docs](docs/cli.md#ods-state-explain-failure)) (#368, #348).
- `ods state run`, `build`, `seed`, `snapshot` and `retry` say what reuse saved:
  `saved: ~2.3s of build time (estimate, serial: 9 of 13 nodes reused)`, and `savings`
  in JSON (also in `ods state plan`, for what a run would save). Each build's time is
  recorded with its state and kept while it is reused; reused nodes without a time are
  counted, not guessed ([docs](docs/cli.md#what-reuse-saved),
  [ADR-0029](docs/adr/0029-build-timings-and-the-run-ledger.md)) (#369, #210).
- The ERD page on the dashboard (`/erd`): the project's entities, keys and relationships
  as `ods erd generate --infer` finds them. Each edge is drawn by its evidence (tested,
  declared, joined in SQL, or inferred), with cardinality where keys prove it. Click an
  edge for its evidence, scope it with `--select` and a depth, hide inferred edges or
  non-key columns, and export SVG. Each untested relationship comes with the
  `relationships` test to paste. `/api/erd` returns the same as JSON
  ([dashboard](docs/cli.md#the-erd-page)) (#366, #64).
- The Impact simulator on the dashboard (`/lineage/impact`): propose a rename, type
  change or drop of one or more columns and see which models must run (the same set as
  `ods lineage impact`), which would break because their SQL names a column that goes
  away, which only lose it through `select *`, and which can't be told because their
  lineage is unknown; plus what can be skipped, the column trail, the `ods state build -s …`
  command for exactly what must run, and the tests that run. Opened from a column's *Simulate* link on its Model page or the
  explorer's *Impact* tab; `/api/lineage/impact` returns the same as JSON
  ([dashboard](docs/cli.md#the-impact-simulator)) (#365, #347).
- Homebrew: `brew install buchochelliq-labs/tap/ods` installs the release binary on
  macOS and Linux ([Install](docs/install.md)) (#362, #212).
- Chocolatey: each release is packaged as `opendatasuite` and pushed to the Chocolatey
  community repository, where it is listed once Chocolatey approves it
  ([Install](docs/install.md)) (#363, #212).

### Changed
- `ods state plan` and `ods state build --dry-run` list what is built first, then what
  is reused, each in plan order, as separate sections of the table, with a footer of
  totals in the terminal. Run results tables end with a totals row too. Plain output
  keeps its table shape; only the row order of plans changes (#377)
- Each failure under **Why it failed** is framed in the terminal, titled with what failed
  (`customer_segments failed`, `test not_null on customers.customer_id failed`). In plain
  output that title replaces the `failed:`/`failed test:` line (#378)
- Failure explanations on Databricks are checked against messages recorded from a real
  dbt-databricks run on a SQL warehouse (error catalogue version 6). A model contract's
  `not_null` or `check` constraint that the model's rows break is now recognised as a
  constraint violation, and a Spark error's position (`line 31 pos 4`) gives the failing
  line. A table in a missing schema is explained as a missing table, as Databricks
  reports it ([reference](docs/reference/error-patterns.md)) (#383, #349)

### Fixed
- A carriage return in a value shown in the terminal (a node name, an engine's message or
  output line) is now shown as a line break: on its own it moved the cursor back, so a
  value could overwrite what was printed before it (#375, #192)
- Error summaries no longer keep a quoted value written straight after a word: a prefixed
  literal (`X'…'`, `r'…'`, `E'…'`) or a value glued to a word (`v'…'`) can't be told from
  an apostrophe, so the rest of the line is removed from there. Property tests over `ods-core`'s graph order, fingerprints,
  timestamps, strategy choice and redaction found it (#374, #192)

## [0.0.1] - 2026-10-04

The first public release: the State MVP and the first dashboard screens.

- **`ods state`** decides what a dbt project needs to build, and why, from its code
  *and* its data: a model whose code and upstream data haven't changed since its last
  successful build is reused, with each decision explained (`plan`, `explain`,
  `why-build`, `why-skip`, `diff`, `history`). It runs dbt on exactly that selection
  (`run`, `build`, `seed`, `snapshot`, `test`, `retry`), keeps state per target in a
  local SQLite store, and never lets a failed run replace the last good state. Upstream
  data is read from dbt's source freshness and, on Databricks, Delta table versions,
  with per-node staleness tolerance and dbt's own `state:` and `build_after` settings.
- **Runs are recorded and explained**: each node's time, rows and outcome, a journal of
  every run, and failed nodes and tests explained in plain language with ODS's own
  evidence.
- **`ods serve`**, a read-only dashboard: Home, the Catalog and Model pages, the Plan
  and Why, Runs and Run pages, and the Lineage page with the State overlay, a live view
  of a run and run playback.
- **Column-level lineage** (`ods lineage`), **ERDs** from tests and constraints (`ods
  erd generate`), **`ods mcp`** for AI agents, and **`ods doctor`**.
- Binaries for Linux, macOS and Windows: `pip install opendatasuite`, `cargo binstall`,
  or a download with checksums and provenance ([Install](docs/install.md)).

Everything is a preview: while versions are 0.0.x, any release may break. The entries
below record the changes since the changelog was introduced, before this first release;
**Breaking** ones only affect builds from source made before it.

### Breaking
- An unreachable warehouse, cluster or server is explained in a new category,
  `connection`, no longer `timeout` ("timeout or lock") (#323). Explanations are
  `schema_version` 1.3, which also adds the symptoms `missing_schema` and
  `missing_function`. **What to do:** where you match an explanation's `category` (in
  `--output json`'s `failures` or the dashboard's API), expect `connection` for
  `symptom: warehouse_unavailable`, and accept the new symptoms.
- `SDK_VERSION` is now 0.6 (#323): the `error_catalogue` contract is 0.4 (an
  `ErrorSummary` may carry `outer_kind`, the kind the tool around the engine gave, which
  patterns may match on; the symptoms `missing_schema` and `missing_function`).
  **What to do:** rebuild out-of-process plugins against it; an executor that wraps the
  engine's message in its own header can keep that header's kind with
  `ErrorSummary::with_outer_kind`.
- `SDK_VERSION` is now 0.5 (#323): the `error_catalogue` contract is 0.3 (a
  `ProjectIndex` node may say other nodes refer to it by name,
  `IndexedNode::referable`). **What to do:** rebuild out-of-process plugins against it;
  a catalogue that indexes a project marks the nodes a reference can name (for dbt:
  models, seeds and snapshots) with `IndexedNode::referable()`, or leaves them unmarked
  and gets no did-you-mean for missing references.
- `--output json` of `ods state run`, `seed`, `snapshot`, `build`, `test` and `retry`
  lists tests by their handle, `check-<12 hex digits>`, instead of dbt's id for them,
  which holds a generic test's arguments (an `accepted_values` test's id names the
  values it accepts) (#323): `execution.checks_failed`, and each node's and source's
  `checks_failed`, `checks_skipped` and `checks_passed`, are still arrays of strings.
  `ods serve`'s live stream (`/api/runs/<run_id>/events`, and with `?since=`) sends a
  `check_finished` event's `check` as the handle too. So the `--output json` envelope
  is now `schema_version` 1.0 (was 0.1; `ods version` reports it), and the stream's
  messages, and `/api/runs/live`, are `live_schema_version` / `schema_version` 2 (was 1):
  every stream message's data now carries `live_schema_version`. The journal on disk
  (`<state-db>.runs/<run_id>.jsonl`) keeps dbt's id. **What to do:** accept output
  schema 1.x and live schema 2; match a failed
  test to its explanation by the handle (`failures[].node`), whose `check` says what it
  tests (`test`, `column`, `covers`); to find a test from its handle, compute it from
  the manifest's ids: `check-` and the first 12 hex digits of the SHA-256 of the id.
- `ods state retry` needs `--vars` and the arguments after `--` given again when the
  last run had them (#321). **What to do:** pass the same `--vars` and `-- …` that the
  run had, e.g. `ods state retry --vars '{…}' -- --threads 8`; without them, or with
  ones the run didn't have, `retry` exits 2 (`ODS-E0403`) and says what to add. The
  last-run file (`<state-db>.last-run.json`, now format 1.3) no longer stores their
  values, which may hold secrets, or a digest of them: only that they were given
  (`withheld`). A file written by an older ODS is read without those values, and
  rewritten without them the first time `retry` reads it (a dry run too); one with an
  option this ODS doesn't know is removed. To clear an older file's secrets now, run
  `ods state retry --dry-run` once, or delete the file.
- In `ods state test --output json`, a model whose test failed is no longer in
  `failures` as a failed model (#323): the failed test is, with its own explanation
  (`node` is the test's handle, `check-<12 hex digits>`, and `check` says what it tests).
  A model that failed with an error of its own is still listed as before. **What to
  do:** read failed tests from the entries with a `check` (`check.covers` names the
  models they test) instead of looking for the model's entry.
- `SDK_VERSION` is now 0.4 (#323): the executor contract is 0.6 (a run's
  `check_finished` event may carry `failures`, the rows a failed check found, and
  `error`, its redacted message), and the `error_catalogue` contract is 0.2 (a
  `ProjectIndex` node may say what it checks, `IndexedNode::check`, including whether it
  is a `singular` test, and a pattern may offer a step that runs what failed again with
  an engine argument, `PatternMatch::rerun`). **What to do:** rebuild out-of-process
  plugins against it; one that builds `RunEventKind::CheckFinished` sets the two new
  fields (`None` when it doesn't know).
- `SDK_VERSION` is now 0.3 (#323): the executor contract is 0.5 (an `ErrorSummary` may
  carry the `line` the engine reported), the SQL lineage analyzer contract is 0.2 (an
  opaque `QueryLineage` names the columns it couldn't resolve, `unresolved`), and there
  are two new contracts, `error_catalogue` (0.1) and `relation_linker` (0.1, #329).
  Out-of-process plugins must be rebuilt against it.
- `ods serve`'s dashboard JSON (`/api/shell`, `/api/home`, `/api/state/…`,
  `/api/catalog…`) is now `schema_version` 2: a run in `/api/state/runs` may have no
  snapshot (a failed run listed from its journal), so its `snapshot`, `recorded_at` and
  `kept` can be `null`, and `at` is the time it is listed by. Its `outcome` can also be
  `partial`, `unknown` or `unfinished` (#322).
- `SDK_VERSION` is now 0.2, as ADR-0019 bumps it whenever a contract changes (here the
  executor contract, #322). Out-of-process plugins must be rebuilt against it.
- The executor contract is now version 0.4: `Executor::execute_with_events` reports a
  run's events, and `ExecutionRequest` carries the state `scope` they are for. The
  method has a default, so an executor only changes to report events live.
  Out-of-process executor plugins must be rebuilt against the current SDK, whose
  `EXECUTOR` contract is 0.4 (#322, ADR-0024).
- The executor contract is now version 0.3: an `ExecutionRequest` carries the sources
  whose tests to run, and an `ExecutionReport` returns their outcomes. Out-of-process
  executor plugins must be rebuilt against the current SDK, whose `EXECUTOR` contract
  is 0.3 (#288, #232).
- `ods serve` now opens on the dashboard's Home page; the lineage explorer moved from
  `/` to `/lineage` (under `--base-path`, from `<base>/` to `<base>/lineage`). Update
  bookmarks and links to the explorer. Its API routes are unchanged (#310).

### Added
- The docs list every dbt error pattern ODS recognises, with the symptom each means,
  the text it matches, where that text comes from, and whether it was recorded from a
  real dbt run ([dbt error patterns](docs/reference/error-patterns.md)); a test keeps
  the page in step with the code (#357).
- Run playback ([ADR-0026](docs/adr/0026-run-playback.md)): `ods serve` replays any run
  whose journal it keeps on the Lineage page (`/lineage?replay=<run_id>`, *Replay on
  the DAG* on the Run page, or *Replay* when a live run finishes). Play, pause, step
  event by event, change speed (0.25× to 64×) or drag the play bar to any moment, as on
  a video, with the keys a video player has; a band over the bar shows how many nodes
  ran at each moment, with markers for failures. `&t=<seconds>` links to a moment.
- A failure from a `ref()` to a model that doesn't exist suggests the project's models,
  seeds and snapshots with a close name, at most three, closest first ("Did you mean
  `customers`?"), as a guess that doesn't raise the confidence; the name the `ref()`
  used is never shown (#323). The dbt error catalogue is version 3.
- A missing schema and a missing SQL function are recognised as such (#323), from
  DuckDB, PostgreSQL and Spark (`SCHEMA_NOT_FOUND`, `UNRESOLVED_ROUTINE`), with their own
  steps, and never confirmed by what confirms a missing table or an undefined macro.
  dbt's own error kind (`Database Error`) is kept in the run journal beside the
  message's (`outer_kind`, journal format 1.2), so an error no pattern knows is
  categorised by it rather than as `unknown`. The dbt error catalogue is version 5.
- More dbt failures on Databricks are explained (#323): a cluster that can't be
  started, or a connection that can't be made, reads as *warehouse unavailable* with
  `dbt debug` to try; a command or Python model run that timed out as a *query
  timeout*; OAuth or client credentials missing from the profile as *credentials
  missing*; Spark's and Delta's `CHECK` and `NOT NULL` constraint violations too. The dbt error catalogue is
  version 4.
- A failure of dbt's profile, target or credentials is explained with `ods doctor`'s
  local configuration checks (`config.load`, `config.values` for credentials,
  `config.resolution`), as evidence marked `[ods doctor]` (`source: doctor`, with
  `data.kind: doctor_check`, `check` and `status`, in `--output json`). Explanations are
  `schema_version` 1.2 (#323, #181).
- `ods doctor`'s `config.resolution` warns (`ODS-W0510`) when the profiles directory
  given to dbt (`--profiles-dir`, `DBT_PROFILES_DIR` or `profiles_dir`) has no
  `profiles.yml`; an explanation of a missing profile counts that as confirming it
  (`known pattern + evidence`). Only the file's presence is checked (#181).
- A failed test is explained (#323, ADR-0025): `ods state build`, `ods state test`
  and `ods state history --run` say which test failed, on which column of which model,
  and how many rows don't pass ("The `not_null` test on `customer_id` of `customers`
  failed: 5 rows don't pass"), with what changed in the run, whether the test failed
  before, and what to try: `ods state test --select <model> -- --store-failures` to keep
  the failing rows, then `ods state test --select <model>`. The count comes from dbt
  (`failures`); when dbt didn't give one, the headline says so, never `0`. A test that
  couldn't run (e.g. a compile error in it) is explained as that error, not as failing
  rows; a test that only warned isn't explained. A test is named by its kind, column and
  model, never by its arguments (e.g. the values `accepted_values` accepts), which dbt
  puts in the test's name and id. In `ods state test`, a model untested because its
  test failed is explained by the test, not as a failed model (see **Breaking**).
  `--output json`'s `failures` include them, with `node` (the test's handle,
  `check-<12 hex digits>`: the same for the same test in every run, never its id) and
  `check` (`covers`, `test`, `column`), and evidence `data` of kind `failing_rows`
  (`rows`) and `test_target` (`test`, `column`, `node`); explanations are now
  `schema_version` 1.1. `ods serve` shows them under each node a failed test checks
  (`failed_tests` on each node in `/api/state/runs…`), and a failed test that checks no
  node the run shows in a "Failed tests" section of the Run page (`failed_tests` in
  `/api/state/runs/<run_id>`). The run journal is now format 1.1: a `check_finished`
  that didn't pass may carry `failures` and `error` (redacted); 1.0 journals read as
  before.
- The live run view (#322): `ods serve`'s Lineage page shows a run as it goes
  (`/lineage?live=<run_id>`), with each node's state, time and rows, the run's progress
  and events, and each node's stats card (the Run page's, with a failed node explained).
  Follow mode keeps the running nodes in view (never below 60% zoom; one focus node,
  edge chips and a minimap when they are too far apart), turns off on any pan, zoom, Fit
  or node click, and back on with *Follow run* or `F`. The node menu (right-click, the
  menu key or Shift+F10) follows a node and its downstream, its upstream, or just it
  (`&follow=<node>:down|up|self`). Home shows a *Run probably in progress* banner
  (inferred from the run's journal), and an
  unfinished run's page links to the live view.
- `ods serve` streams a run while it goes (#322, ADR-0024): `/api/runs/<run_id>/events`
  sends the run's journal as Server-Sent Events, from the start and then each event as
  `ods state run`, `build` or `test` writes it, ending with `end`; ids are journal line
  numbers, so a reconnect with `Last-Event-ID` resumes. `?since=<n>` answers the same as
  JSON lines for clients without `EventSource`, and `/api/runs/live` lists the runs that
  are probably running (inferred from a journal that changed recently and doesn't say it
  finished). Every event is redacted again as it is read; at most 16 streams are open at
  once.
- A failed node is explained (#323, ADR-0025): `ods state run`, `seed`, `snapshot`,
  `build`, `test` and `ods state history --run` end with **Why it failed**, and
  `--output json` with `failures`. Each explanation has a plain-language headline, a category (e.g.
  `database error · missing column`), how sure ODS is (`known pattern + evidence`,
  `known pattern` or `not recognised`), why ODS thinks so, from its own evidence (column
  lineage showing the column an upstream no longer produces and what it was renamed to,
  the manifest's macros, what changed in the run, new upstream data, and earlier runs),
  where (the file, and the line dbt's adapter reported), what to try with real commands
  to copy (`ods lineage impact --column …=removed`, `ods state retry --failed`,
  `dbt deps`), the nodes it blocked, and dbt's own message, redacted. An error ODS
  doesn't recognise never gets a guessed cause: it lists what ODS knows. A command that
  fails before any node runs (e.g. `dbt compile` can't find a macro) is explained too,
  with outcome `failed_before_running`. Explanations are computed when shown, so older
  runs get them. `ods serve` shows them on the Run page's Nodes tab and in the Runs side
  panel, as board 9 of the live-run design, with Copy buttons for the commands
  (`explanation` on failed nodes in `/api/state/runs…`).
- An `error_explain` capability and `ErrorCatalogue` SDK contract (#323, ADR-0025):
  providers classify a failed node's redacted error summary into ODS's neutral
  taxonomy, with a fake and a conformance suite. The dbt provider's catalogue
  recognises dbt's own errors (an undefined macro, a ref to a missing node, packages not
  installed, a missing profile or target, Jinja syntax, a Python model's exception, a
  failed test), DuckDB's (missing column, table or view, conversion, constraint,
  dependent entries, conflicts and locks), PostgreSQL's documented messages, and Apache
  Spark's and Delta Lake's error classes as Databricks reports them.
- An **Open in warehouse** link for a model's relation. With a Databricks
  target and the workspace `host` configured (`[providers.<name>] kind =
  "databricks"`, or `DATABRICKS_HOST`), the dashboard's model page has an **Open in
  Catalog Explorer ↗** button to
  `https://<host>/explore/data/<catalog>/<schema>/<table>?o=<workspace id>`, with the
  workspace id from the provider's `workspace_id` setting or an Azure or GCP host that
  contains it (left out when neither gives it); the lineage explorer's side
  panel and a run's Nodes table have the same link. `ods lineage graph --format json`,
  `ods lineage columns --output json` and `/api/catalog/<id>` add `relation_url` and
  `relation_url_label`, or `relation_url_unavailable` with the reason there is no
  link: another warehouse, no host, or a relation that isn't fully qualified. The link
  is the relation's expected location, not proof it exists, and never carries a token.
  `/api/state/runs/<run>` adds `relation_links` by node. Plugin authors get the
  `relation_link` capability and the `relation_linker` 0.1 contract, with a fake and a
  conformance suite (ADR-0006 §7). The lineage graph document keeps `schema_version`
  1: the new fields are optional, and a single-integer version can't mark a minor
  change (#329).
- The dashboard's Runs and Run pages (`ods serve`) show each run's outcome, duration,
  node counts and rows from its run journal (#322, ADR-0024): *succeeded*, *partial*,
  *failed*, or *unknown* / *running or stopped without finishing* when the journal
  doesn't say it ended (*probably stopped*, marked inferred, after 10 quiet minutes),
  never a success; an executor's "succeeded" with a node whose outcome isn't known
  reads *unknown*. A failed run that recorded no snapshot is
  listed too. The Run page's timeline draws when each node started and finished, its
  Nodes tab lists each node's status, start, time taken (compile and execute), rows,
  thread, tests and why it ran, and a failed node shows its redacted error summary.
  A stat that isn't reported reads `—` with the reason, never `0`; a rows total reads
  "at least N" when some nodes didn't report. A run without a journal says so. The
  `?outcome=` filter uses these outcomes. The `[duration]`, `[wall clock]` and
  `[start time]` placeholders are gone.
- `ods state run`, `seed`, `snapshot`, `build` and `test` show each node's stats
  (#322, ADR-0024): result, time taken, rows affected (`—` when dbt's adapter doesn't
  report them, never `0`), and a failed node's error with quoted values, numbers and
  SQL removed. Each node's result is a step line on stderr as it finishes, the report's
  table has *took* and *rows* columns, and the summary gives the run's totals, with
  "at least N" rows when some nodes didn't report. `--json` includes them under
  `run_stats`. The dbt executor reads them from dbt's structured log
  (`--log-format json --log-level debug`) as dbt runs, and from `run_results.json`.
- Every run that runs dbt appends its events to a journal,
  `<state-db>.runs/<run_id>.jsonl`, as they happen: one JSON event per line, with
  its `schema_version`, under the run id `.last-run.json` keeps (`journal` in the
  report). A failed run keeps its journal. It holds no SQL, `--vars` values or
  secrets. The 50 most recent journals are kept.
- `ods state history --run <run_id>` shows one run's per-node stats from its journal,
  also for a failed run that recorded nothing; `ods state history` shows each
  snapshot's run time and rows where its journal is kept (`run_stats` in JSON) (#322).
- Run events and per-node run stats in the SDK (#322, ADR-0024): an executor reports
  `run_started`, `node_queued`, `node_started`, `node_finished`, `check_finished` and
  `run_finished` as a run goes, each with the run id, scope and a millisecond
  timestamp. A finished node carries its status, start and end, time taken (compile and
  execute when timed), rows affected, the engine's other reported values, thread, test
  counts and, when it failed, a one-line error summary with quoted values, numbers and
  SQL removed (read failing closed: an apostrophe in `can't` opens no quote, and a line
  whose quoting can't be read loses everything from its first quote; any SQL statement
  or clause start is cut, after colour codes are removed; unquoted values after `=`
  are removed). The engine's
  other values and the thread are redacted too. A stat that isn't reported is missing,
  never zero, and the rows total says `rows_at_least` when any node that ran, or may
  have, didn't report rows. Executors with the new
  `run_events` capability report events live; for others they are rebuilt from the
  final report, without timing or rows. The fake executor simulates a run on parallel
  workers, and the executor conformance suite checks the events (14 cases).
- `ods serve` hosts the first slice of the ODS Dashboard (#310): the shell (navigation
  with every section of the design, planned ones greyed; project and target; search;
  the current snapshot; a *Local · read-only* badge) and Home. Home shows the planned
  nodes, what the last run built and which nodes kept an earlier build, the recent runs from the state store,
  the nodes that need attention (changed code, missing evidence, opaque lineage, from
  the plan against the latest snapshot) with a count of every planned build by reason,
  `[n]` placeholders for health and coverage, and which modules are ready or
  available. A run's nodes read *built* or *kept earlier build*, since a snapshot
  can't tell reuse from a node left out or failed. The plan is made again on every
  request, as lag tolerances expire with time. Without a state store it says how to
  record a first run; if the project's files can't be read, it says that instead. It
  never writes: the state database is opened read-only and is never created or
  migrated. New `serve` options `--state-db`, `--environment`, `--target` and
  `--sources` pick the state shown, as for `ods state plan`; the server also reloads
  when the state database or the source freshness results change.
- Two JSON routes return the dashboard's view models at `schema_version` 1:
  `/api/shell` and `/api/home`. Beyond loopback, `/api/home` omits the store's path and
  error text (#310, ADR-0009).
- The dashboard's Lineage page (#312): `ods serve` shows the lineage explorer at
  `/lineage` inside the dashboard's shell, restyled to the design, with a *State
  overlay* that colours each node by what the next run does with it: build, reuse,
  never built, or unknown (the evidence to reuse it is missing, so it builds). The
  decisions are `ods state plan`'s, made again on every request; without a state store
  every node shows as never built. Opaque nodes, such as Python models, are drawn
  dashed. A side panel gives the selected node's decision and reason chain, the
  readers that build with it, and links to its Model page (`/catalog/<id>`) and to its
  decision on the State plan page (`/state/plan?node=<id>`); its other tabs keep the
  explorer's details, columns and impact. `/lineage?node=<id>` selects a node. The
  overlay can be switched off. The page doesn't check the warehouse, so it says reuse
  is taken on trust, as `ods state run` does. A column trace that reaches an opaque
  node names where it stops and shows everything past it as *may change*. Nodes and
  columns can be reached and selected from the keyboard. A new JSON route,
  `/api/lineage/overlay`, returns the overlay at `schema_version` 1; beyond loopback it
  omits error text (ADR-0009).
- The dashboard uses IBM Plex Sans and Mono (SIL Open Font License 1.1), vendored and
  served by `ods serve` from `/assets/fonts/`; the Content-Security-Policy adds only
  `font-src 'self'`, so no font CDN is contacted (#310, ADR-0009).
- The dashboard's State pages (#311). **Plan** (`/state/plan`) lists every planned node,
  builds first, with its Build or Reuse pill and reason, filters by action, and opens a
  **Why** panel for the selected node (`?node=<id>`): its recorded build, which
  fingerprint parts changed, what it reads (parents' decisions, and each source's
  version with its strategy and origin, graded exact, semantic, proxy, inferred or
  unknown), the relation check, the decision and the reason chain, which is exactly
  `ods state explain`'s. The plan is made offline, so reused relations read *not
  checked*. **Runs** (`/state/runs`) lists the recorded runs, newest first, with
  outcome, target and date filters and counts; nodes read *built* or *kept earlier
  build*. Failures are known only for the last run, from the file `ods state retry`
  keeps beside the store, and only for the target it ran for: the page shows the nodes
  that failed or weren't recorded, the skipped ones, the state kept and
  `ods state retry --failed`. **Run** (`/state/runs/<run_id>`) shows a timeline of built
  and kept nodes, why each was built from what the snapshots record, and the earlier
  runs. Durations, start times and users read as placeholders; CI runs are a *Planned*
  tab. The State section lists its pages in the navigation, and Home's *All runs* and
  last run link here. JSON routes `/api/state/plan`, `/api/state/plan/<node>`,
  `/api/state/runs` and `/api/state/runs/<run_id>` return the same view models at
  `schema_version` 1 (`GET` only; beyond loopback without paths or error text). A
  command line shown there keeps option names but redacts their values (except the
  selection and target) and everything after `--`. The plan is made at most every 30
  seconds per reload, and the server also reloads when the last run's file changes.
- The last-run file beside the state database (`<state-db>.last-run.json`) is now at
  version 1.2: it also keeps the state scope the run was for and its run id, so the
  dashboard shows a run only for its own target and ties it to its snapshot.
  `ods state test` now keeps how its run ended too, as `run` and `build` do. Older
  files still read (#311, ADR-0009).
- The dashboard's Catalog and model pages (#313). `/catalog` lists every model, seed
  and snapshot with facets (resource type, layer from the model's folder, materialization,
  tags, next-run decision from the plan, lineage confidence) whose selections, search and
  sort are kept in the URL, each node's next-run pill and last successful build, and a
  `[n]` health placeholder (#117). `/catalog/<unique_id>` has Overview, Code, Columns,
  Lineage, State and Tests tabs; column types are shown only when the artifacts record
  them (warehouse types as of the catalog's date), inferred layers and column lineage
  are marked, and a test reads *passed* only while the checks that passed are still the
  node's checks. Compiled SQL is never served, as it can contain resolved secrets: the
  Code tab shows the code as written. A *Reuse* says its relation isn't checked by the
  offline plan. Without a state store every node reads *never built*. `/api/catalog` and `/api/catalog/<unique_id>` return the same view
  models at `schema_version` 1 (ADR-0009).
- `ods doctor` checks that ODS can work in the current project: configuration (files,
  profile, every effective value and where it came from, credentials only as
  references and connection strings without their user, query or options), the dbt
  project and its manifest (found, readable, a supported schema, named, not older than
  the project's files), dbt and its adapter, the target dbt builds in, the state
  database (the same check as `ods state doctor`) and what the providers can do, with
  the consequence of what's missing. By default ODS runs no warehouse query: it runs
  `dbt --version` and has dbt render the profile, which doesn't connect (dbt's own
  version check and usage statistics may use the network). `--connect` adds the
  relation check and, on Databricks, the table-version probe, through dbt.
  `--project` and `--provider dbt|databricks|sqlite` narrow it; `--strict` fails on
  warnings. Each check is `ok`, `warning`, `error`, `unknown` or `skipped`, with a
  stable code, evidence and a hint, in human, plain and JSON output
  (`command: "doctor"`); a check that couldn't conclude is never `ok`. It exits 0 when
  healthy or with warnings only, and 5 (`ODS-E0501`) when a check fails or a required
  check can't conclude. Invalid configuration is reported as a finding rather than
  stopping it. The new codes (`ODS-U0001`, `ODS-E0204`–`U0207`, `ODS-E0501`–`E0509`,
  `ODS-W0601`–`U0607`) are listed in `docs/cli.md` (#181, ADR-0023).
- On Databricks, `ods state run`, `build`, `seed`, `snapshot` and `compile` (with or
  without `--dry-run`) read each source's Delta table version through dbt's own
  connection, in one `dbt show` query, and reuse the models reading a source only while
  its version (`<table id>/<version>`, exactness `exact`, origin `delta_history`) is
  unchanged. `loaded_at_field` is no longer needed for data-aware reuse there. A table
  version wins over `max_loaded_at`; a source that isn't a Delta table falls back to
  it; if the query fails, a warning names dbt's error and those sources count as
  changed. The
  first run after upgrading builds the readers of these sources once, since versions
  from different origins never compare equal. `ods state plan` and `ods state explain`
  stay offline and say they read no table versions (#308, #17, ADR-0022).
- Two plugin contracts for reading sources' data versions: `ChangeProvider` 0.1 reports
  each source's current data version, or why it can't; `RelationProbe` 0.1 runs a few
  read-only statement templates against each source's relation and returns their first
  rows. The `relation_probe` capability is new. Both have fakes and conformance suites
  (#17, #16, ADR-0022).
- `ods state explain` and plan JSON say where each source's data version came from:
  `source_version_strategy` names the strategy chosen (`relation_versions`,
  `source_freshness` or `no_version`), `source_version_origin` the version's own origin
  (e.g. `sources.json max_loaded_at`), and `source_version_skipped` says why a
  preferred strategy that could have applied wasn't used (#307, #17, ADR-0022).
- `ods state export --dbt-state <dir> --upstream <state dir>` writes a dbt state
  directory for `dbt retry --defer-state <dir>` and other runs with
  `--defer --favor-state`: the upstream `manifest.json` (e.g. prod's), in which the
  nodes ODS recorded as built in this target, and whose tables a warehouse check shows
  are still there, point at this target. Every other node keeps the upstream pointer,
  with a reason (`--output json`). It fixes a retry after a failure building on prod's
  copy of a model this target just built. New error code `ODS-E0406` for a held lock
  or a failed write (#304, #296).
- `ods-export.json`, written next to the exported `manifest.json`, is a new ODS
  document at `schema_version` 1.0: when and from which snapshot and target the export
  was made, the SHA-256 of the manifest it describes, and each node's choice and
  reason (#304, #296).
- A "State on Databricks" docs page shows `ods state` on a real Databricks workspace:
  after one model changes, only it and the view reading it are rebuilt. Its screenshots
  come from the nightly Databricks CI job (#302, #294).
- `ods state retry --failed` reruns the last command, but builds only the nodes that
  failed, or were skipped because of a failure, and tests only the sources whose tests
  failed, as `dbt retry` does. They are still planned: a node the plan now reuses is
  reused, with why; a node whose parent isn't built with it is held back rather than
  run on stale input. Nodes that changed since aren't built, and are listed as
  "changed since, not retried". If the last run succeeded, or kept no outcome,
  `--failed` says so and exits with `ODS-E0403` without running dbt. JSON output gains
  a `retry` object (#292).
- `ods state build` (with tests) and `ods state test` run the tests defined on sources,
  as `dbt build` does, but only when they could find something new: the source has new
  data, its data version is unknown, its tests changed, or they haven't passed yet. A
  failing source test fails the command and skips the models that read the source.
  Sources can be tested before anything is built. JSON output gains `source_tests`,
  `execution.sources` and `record.source_tests`; `based_on` is `null` when nothing was
  recorded yet (#288, #232).
- `ods state test` runs `dbt source freshness` first, as the documentation said;
  `--no-source-freshness` skips it (#288).
- CI runs the real dbt + DuckDB integration tests against dbt 1.11 and 1.12 on every
  pull request (#287, #233).
- A release and versioning policy: one version for `ods`, a version for each interface,
  this changelog, and a deprecation window (#101).
- Release builds of `ods` for Linux (x86_64 and arm64, static), macOS (Intel and Apple
  silicon) and Windows, from the first release on. Install with `pip install
  opendatasuite`, `cargo binstall` or a direct download; each archive comes
  with `SHA256SUMS`, a build provenance attestation, the licence and third-party licence
  notices. See the Install page of the documentation (#212).

### Changed
- The terminal names a failed or skipped test by what it tests, never by dbt's id or a
  generic test's name (#323): `failed: accepted_values on orders.status` on the node's
  line of `ods state test` and on a source's line, `warning: failed checks: …` after
  `ods state build`, a singular test by its own name, and any other test as `a test on
  orders (check-…)`. The live view announces a failed test as `A test on orders failed
  (check-…)`.
- `ods serve`'s Run pages say *the node didn't build* for a failed or skipped node's
  rows (`rows_missing` in `/api/state/runs/<run_id>`), instead of *not reported by the
  adapter* or *didn't run* (#322).
- `ods lineage impact --column MODEL.COLUMN=removed` accepts a column that is already
  gone when some model still reads it, and reports what reads it (#323).
- A failed Python model's error summary is its exception (`Python model failed:
  KeyError: [value removed]`) and the line it was raised at, instead of dbt's
  `Python model failed:` alone (#323).
- `ods state run`, `build` and `test` show dbt's output from its structured log, as
  `HH:MM:SS  message` with the time in UTC, from the level dbt would show (`info`, or
  `DBT_LOG_LEVEL`, `-- --log-level` or `-- --quiet`, which only filter what is shown:
  dbt always streams at debug so node progress keeps coming), never its debug lines,
  which hold SQL and options (`--debug` shows `info` and above). A structured line that can't be read, or has no level, shows as a
  placeholder rather than its text. Pass `-- --log-format text` for dbt's own output,
  without live stats (#322).
- `--vars` values no longer appear in what `ods state` prints, logs or reports: the
  command lines logged with `-v`, the report's `dbt` and `ran` lines, `execution.command`
  and the `dbt` settings in `--json`, and the "compiled with vars" warning show them as
  `[value removed]`. dbt still receives them (Part of #321, #322).
- The release plan: the first public release is 0.0.1 (the State MVP and the first
  dashboard screens), and 0.1.0 ships once every dashboard screen is built. `ods state`
  help and "not implemented yet" hints now name "M1 State MVP (v0.0.1)" (#309).
- The last-run file beside the state database (`<state-db>.last-run.json`) is now
  format 1.1: it also keeps which nodes failed or were skipped, and which sources'
  tests failed. Files written at 1.0 still read; an older ODS refuses a 1.1 file, as
  written by a newer ODS (#292).
- State snapshots are now schema version 1.2: they record each source's last passing
  tests against its data version. Snapshots written at 1.0 and 1.1 still read (#288).
- `ods state test` names failed checks by test name rather than by their hash (#288).
- `Timestamp` values are parsed with `jiff`. Impossible dates such as `2026-02-30` are
  now rejected (#283).
- Dependency cycles are reported as the cycle itself, e.g. `a → b → a`, instead of every
  node that couldn't be ordered (#281).
- The lineage explorer lays out graphs with dagre, which shortens edges and reduces
  crossings (#282).
- The offline explorer (`ods lineage view`, and `--site`) has the dashboard's look:
  nodes coloured by kind, the same toolbar, legend and side panel. It still works
  offline from one file, with the graph only: the State overlay and impact need
  `ods serve` (#312).
- The terminal renderer is `rs-rich` 0.0.9, built without its syntax-highlighting and
  Markdown support, which ODS doesn't use. The `ods` binary is about 140 KB smaller
  (stripped, Linux x86_64), and the dependency tree no longer carries `syntect`,
  `pulldown-cmark`, a second `fancy-regex` or the unmaintained `bincode` 1.x. Output is
  unchanged (ADR-0003).

### Fixed
- Two of the dbt error catalogue's PostgreSQL patterns never matched (#323): an invalid
  input (`invalid input syntax for type …:`) and a failed connection (`could not
  connect to server:`) are now recognised. The pattern for `cannot drop … because other
  objects depend on it` is removed: that message never reached the catalogue, since
  the summary removes its `drop …` as SQL.
- dbt 1.12's missing-packages error ("dbt expects 1 package(s) based on packages
  specified in packages.yml, but found only 0…") is recognised again as packages not
  installed, with `dbt deps` to try (#323). The error catalogue is now version 2, and
  its tests check every recorded message on dbt 1.10, 1.11 and 1.12.
- Lineage diagnostics no longer quote the SQL they couldn't analyze. The SQL is dbt's
  compiled code, which can hold values resolved from `env_var()`, `var()` or macros,
  credentials included, and the diagnostics reach `ods lineage` output, the offline
  explorer (`ods lineage view`), and `ods serve`'s `/api/graph`, `/api/node`, Lineage
  page and Home. A diagnostic now names the construct (e.g. "unsupported FROM source:
  a `TableFunction`") and, for SQL that doesn't parse, only where it failed (#312).
- `ods config explain` no longer shows a one-element array such as `["env:X"]` as the
  secret reference `secret(env:X)`. Only the table form `{ secret = "<scheme>:<name>" }`
  is a secret reference, as ADR-0005 says; any other value, in configuration or
  anywhere else ODS reads a reference, is not taken for one. A credential given as an
  array is still refused as a plaintext credential, without its value.
- `ods state run` and `ods state build` no longer say that ODS doesn't check the
  warehouse when they reuse nodes: they do check, and say reuse is taken on trust only
  when the check didn't run. `ods state plan`, which doesn't check, now points to
  `ods state build --dry-run`, which does (#301).
- From dbt 1.11, every dbt setting can also be spelled `DBT_ENGINE_<name>`, and dbt
  prefers that spelling. ODS now treats those names as the setting they spell, so
  e.g. `DBT_ENGINE_DEFER` and `DBT_ENGINE_SAMPLE` no longer get past its checks. The
  `DBT_ENGINE_` spelling of a variable ODS reads as a default for its own options
  (`DBT_TARGET`, `DBT_PROFILE`, …) is refused with a message (#287).
- The settings dbt 1.11 and 1.12 added are classified (#287).
- `ods state` could fail on Windows to set a damaged state database aside, because a
  database connection was still open after the store closed (#279).
- A lag tolerance longer than the last representable date is now reported as
  "never due", not as a date in the year 9999 (#283).
- The lineage graph now links a node to every parent it declares, not only to those
  its SQL reads, so a Python model is no longer drawn apart from what it reads. Impact
  already counted those parents. This adds edges to `ods lineage graph` in every format
  and to the explorers, and `--focus` with `--upstream`/`--downstream` can now keep
  more nodes. Each JSON `node_edges` entry (and `/api/graph`) gains `via`: `sql`, or
  `declared` when only declared. A declared-only edge is dashed in DOT (`dot` and
  `dot-columns`, where it runs node to node since no column edge covers it) and
  dotted in Mermaid; GraphML gives it an edge of kind `declared` (#312).
