# OpenDataSuite (ODS)

A Rust-first, provider-neutral control plane for analytics engineering. It starts with dbt
and Databricks, and every decision it makes can be explained.

> **Status:** very experimental, pre-alpha. The latest release,
> [v0.1.4](https://github.com/buchochelliq-labs/open-data-suite/releases/tag/v0.1.4),
> updates dependencies with security advisories, among them the bundled SQLite. v0.1.3
> draws failures as diagnostics and run progress live on a terminal, signs in to
> Databricks (`ods doctor --connect`), and publishes the crates to crates.io. v0.1.1 completed
> the `ods serve` dashboard: every screen of its design, configurable health
> checks with plugins, and dark mode. `ods state`, the dashboard, column-level lineage,
> ERDs and an MCP server work as previews; everything may change.
>
> **Documentation:** https://buchochelliq-labs.github.io/open-data-suite/ (built from
> `docs/` with Zensical: `pip install -r requirements-docs.txt && python -m zensical serve`).
>
> **Install:** `pip install opendatasuite` puts `ods` on your PATH next to dbt, or
> `brew install buchochelliq-labs/tap/ods`. `cargo binstall`, direct downloads and
> building from source: [`docs/install.md`](docs/install.md).

`ods state build` runs `dbt build` on only what changed (code, or upstream data), shows
each node's result as it finishes, and explains why each one ran:

![ods state build after an edit to stg_orders: 8 nodes build, 6 are reused, with each node's time, rows and reason](docs/assets/recordings/state-build/state-build.gif)

`ods serve` is a read-only dashboard of the project and its state: the plan, the runs
with each node's stats, lineage coloured by what the next run does, and the catalog.

![A tour of ods serve: Home, the Runs page and a partial run's nodes](docs/assets/recordings/dashboard/runs/runs.webp)

```sh
cd my-dbt-project
ods doctor                       # can ODS work here?
ods state plan                   # what would build, what would be reused, and why
ods state build                  # dbt build, on only what needs it; records the run
ods state explain customers      # why a node builds, traced to the root cause
ods state history --run <run_id> # one run's per-node stats, from its journal
ods state retry --failed         # build only what failed, or was skipped because of it
ods serve                        # the dashboard, on http://127.0.0.1:8765/
```

These recordings are the real `ods` on the demo project in `fixtures/`, with a fake dbt;
[`docs/recordings.md`](docs/recordings.md) says how they're made and checked.

| Module | What it does | Target |
|---|---|---|
| `ods state` | Incremental, explainable "what needs to run", handed back to dbt with exact selection; per-node run stats and a run journal | v0.0.1 |
| `ods serve` dashboard | Read-only web view of State, runs, lineage and the catalog; every screen of the design | v0.1.1 (complete; first screens in v0.0.1) |
| `ods lineage` | Column-level lineage, change impact, an offline explorer and OpenLineage export | preview |
| `ods erd` / `ods usage` | Entity-relationship model and real consumer usage | v0.3.0 (`ods erd generate` is a preview today) |
| `ods ci` | Change impact, selective CI, and PR reports | v0.4.0 |
| `ods lsp` + VS Code | Clean-room language server and editor extension | v0.5.0 |
| `ods agent` | Policy-controlled analytics-engineering agent and skills; `ods mcp` serves the engines to agents today | v0.6.0 |

v0.1 marks the complete dashboard; v0.1.1 is its first release (0.1.0 was skipped). Each
later milestone ships as the next minor version, with v0.1.x patch releases in between.

- Roadmap, milestones, and releases: [`docs/ROADMAP.md`](docs/ROADMAP.md)
- Command reference: [`docs/cli.md`](docs/cli.md)
- Contributor and AI-agent guide: [`AGENTS.md`](AGENTS.md)
- Architecture decisions: [`docs/adr/`](docs/adr/)

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).
