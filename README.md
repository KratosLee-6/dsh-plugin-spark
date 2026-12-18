<p align="center"><img src="studio/mark.svg" width="72" alt="Spark logo"></p>
<h1 align="center">Spark · Let skills grow.</h1>
<p align="center">A local-first skill composition plugin for DeepSeek Harness.<br>Bring two skills together. Keep the evidence. Grow a new starting point.</p>
<p align="center"><a href="README.zh-CN.md">简体中文</a> · <a href="#quick-start">Quick start</a> · <a href="docs/TESTING.md">Test evidence</a> · <a href="docs/ARCHITECTURE.md">Architecture</a></p>

> **Repository scope:** this repository contains the Spark DSH plugin and its companion Studio. Full-product research, UI/VI planning, standalone application development and Windows/Android/iOS delivery belong to [flashpoint](https://github.com/KratosLee-6/flashpoint), which hosts the complete project publicly since December 2026. See [repository ownership](REPOSITORY-SCOPE.md). Plugin releases and test results cover the plugin only.

![Spark Studio — real application screenshot with original synthetic examples](docs/screenshots/studio-en.png)

**Two skills are more useful when their connection is explicit.** Spark finds declared handoffs, shows what is missing, keeps both sets of constraints, and turns a saved composition into a new Skill draft that can participate in the next collision.

> Spark is a **deterministic composition workbench** (since v0.3.0), not an autonomous skill executor or an AI discovery benchmark. A matching label is a lead to investigate, not proof of compatibility. Studio is a standalone companion UI using the same engine as the DSH tools; the screenshot is not an embedded DSH panel.

## What makes a spark?

- **Compose, then grow.** Research Synthesis → Prototype Builder produces a draft; that draft can meet Accessibility Review in a second generation.
- **Choose the lineage.** A grown draft declares its relationship: combine both parents, extend one side (the other stays inspiration), or stand alone with an author-supplied contract. Parent skills are sources and inspiration, never a bloodline constraint — and both parents' constraints stay attached under every relationship.
- **Keep the roots.** Every collision stores source snapshots, an engine version, a content fingerprint, constraints and parent IDs.
- **Make gaps useful.** Missing downstream inputs become explicit bridge requirements, not invented success scores. Since 0.4.0 a human can approve a typed bridge (A output → B input, with a note); it is recorded as a declaration, never as a verified conversion.
- **Own your workspace.** SQLite on your device, no telemetry, no external fonts, no runtime CDN and no model key required for Spark's engine or Studio.
- **Use it your way.** Seven native DSH tools, a bilingual Studio, and `SKILL.md` export. A quiet, cancellable collision animation respects reduced motion; there is no navigation sound.

## Quick start

Prerequisites: **Node.js 22.19+** with `node:sqlite` available (Node 24 recommended), npm, Git. Initial dependency installation needs network access; installed Spark runs locally. Older Node 22 builds may print an experimental SQLite warning.

```sh
git clone https://github.com/KratosLee-6/dsh-plugin-spark.git
cd dsh-plugin-spark
npm ci
npm run build
npm run studio
```

Open **http://127.0.0.1:4317**. Select Research Synthesis and Prototype Builder, describe a goal, then **Create a spark → Save this spark → Grow a Skill → Export SKILL.md**. Select the grown Skill as A and Accessibility Review as B to continue growing.

Four original, synthetic examples are included. Import your own structured JSON from [the example contract](examples/skill.json). Existing IDs are immutable: identical imports are idempotent; changed content needs a new ID. For SKILL.md, choose Markdown, preview the mapping, fill missing contracts, and confirm the reviewed fields. Unknown content is shown explicitly and is not saved automatically. [Supported syntax and review guide](docs/IMPORT.md).

### Load into DeepSeek Harness

Compatibility: **`@deepseek-ai/dsh >=0.2.2-rc.1 <0.4.0`**, declared as `engines.dsh`; `@deepseek-ai/cordis >=4.1.0 <5.0.0`. DSH evaluates `engines.dsh` first and ignores `peerDependencies` when it is present, and prereleases participate in ranges, so one plugin release spans the 0.2.2 and 0.3.0 rc lines. Verified on 0.2.2-rc.1, rc.3, rc.5 and 0.3.0-rc.3. DSH is a developer preview: a new 0.4 line needs a new plugin release. This repository is an independent community plugin, not an official DeepSeek product.

From this cloned and built repository:

```sh
node dist/cli.js patch --output spark.patch.yml --data-dir .spark
npx --no-install dsh web --patch spark.patch.yml
```

The helper writes an absolute plugin path and absolute database directory for your machine. It refuses to overwrite an existing patch. Move the checkout? Generate a fresh patch. **Do not commit your generated patch**: it contains local paths. The development dependencies include the pinned DSH CLI so the command does not silently download a different version.

The package declares a bundle manifest, so a profile installs it in one command:

```sh
dsh plugin --profile web add dsh-plugin-spark   # or Plugins → Discover → Install
```

Published on npm as [`dsh-plugin-spark`](https://www.npmjs.com/package/dsh-plugin-spark) with a SLSA provenance attestation from GitHub Actions. The install writes the dependency, adds the package to `dsh.profile.bundles`, and the bundled [`cordis.patch.yml`](cordis.patch.yml) mounts the plugin; the first boot creates `$DSH_HOME/spark/spark.db`. If your npm points at a mirror that has not synced yet, append `--registry=https://registry.npmjs.org`. Installing straight from Git works too — `dsh plugin --profile web add github:KratosLee-6/dsh-plugin-spark` — because the `prepare` script builds `dist/` during install. pnpm 11 blocks build scripts by default, so the installer will print the exact `allowBuilds` key to add to the profile's `pnpm-workspace.yaml`; approve it and re-run. To use a separate DSH installation with a generated patch instead, pass its absolute path to that installation's `dsh web --patch` command; the host runtime must satisfy the declared `engines.dsh` range.

Try this prompt in your configured DSH session:

> Use spark_search to find research and prototype skills. Inspect both, then use spark_collide to draft a plan for an accessible prototype. Show missing inputs and constraints. Do not save until I ask.

**Offline boundary:** Spark tools perform local operations. DSH's conversational agent still needs a configured model. If you use a cloud model, Skill content returned to that agent can be sent to the provider. Fully offline agent use needs a separately configured compatible local model; that model path is not validated here.

## Bring your existing Skills

Import a local Markdown file (up to 64 KB), inspect what was mapped, and edit each contract item before saving. A source change invalidates the previous review. Preview never writes to your library. Exported Spark drafts retain tags and parent IDs when re-imported.

![English reviewed Markdown import](docs/screenshots/import-review-en.png)

In DSH, call `spark_preview_import` with `markdown`, show the draft and unmapped content to the user, then call `spark_import` with reviewed `skill_json` only when requested. Preview is not a security certification or proof that the Skill works.

## Tool surface

| Tool                   | Behavior                                                      | Writes?                |
| ---------------------- | ------------------------------------------------------------- | ---------------------- |
| `spark_preview_import` | Preview SKILL.md, unmapped lines and incomplete contracts     | No                     |
| `spark_search`         | Search names, descriptions, tags and declared contracts       | No                     |
| `spark_inspect`        | Read a Skill, constraints and lineage                         | No                     |
| `spark_import`         | Validate and import one structured Skill JSON                 | Yes, on request        |
| `spark_collide`        | Compose A → B; report handoffs, gaps, plans and checks; optional author-approved bridges close name-match gaps | Only with `save: true` |
| `spark_grow`           | Grow a saved collision into a reusable draft with an explicit relationship — `derived_from_parents` (default), `novel_extension` (`extend: "a"\|"b"`) or `independent_new_skill` (author-supplied draft); return SKILL.md | Yes, on request        |
| `spark_history`        | Read up to 100 saved collisions with source snapshots         | No                     |

Language argument: `en` (default) or `zh`. Names match after Unicode NFKC normalization, trimming and case normalization. The engine does **not** infer synonyms, parse actual output formats, resolve constraint conflicts or execute Skill instructions. User goals guide the human-readable draft and its identity, not an AI planner.

## See the connection

![Chinese collision result, generated by the running Studio](docs/screenshots/collision-zh.png)

![Author-approved bridge closing a name-match gap, from the running Studio](docs/screenshots/bridge-en.png)

<details><summary>Mobile-width Studio screenshot</summary>

<img src="docs/screenshots/mobile-en.png" width="390" alt="390px Studio with an explicit missing-input bridge">

</details>

The mobile layout is browser-tested at 390 px. This is **not** an iOS or Android native package or a phone-resident DSH runtime.

## Data and trust

`--data-dir` / plugin `dataDir` controls the local SQLite directory. When a DSH profile mounts the bundle without a `dataDir`, the default is `$DSH_HOME/spark`, falling back to `~/.dsh/spark`; the Studio `--data-dir` flag still defaults to `.spark` in the launching directory. Studio and DSH can share the same directory; SQLite serializes committed writes and duplicate saves are idempotent. Use a local disk, not a network-mounted database. Stop both processes before copying `spark.db` for a backup; restore into an empty directory with both stopped. The database is not encrypted.

Studio binds only to `127.0.0.1`, validates Host/Origin and uses a per-process write token. It serves an explicit asset allowlist with a restrictive CSP. This reduces browser-origin attacks; it is not a sandbox against other processes running as your user. Do not expose its port publicly.

Imported instructions are untrusted data. Spark never executes them, installs generated drafts, uploads files or scans your directories. A human must review a grown Skill before installing or using it elsewhere. Public examples and screenshots contain no customer records.

## Develop and verify

```sh
npm ci
npm run check
npx playwright install chromium
npm run test:ui
npm pack
```

On a Windows machine with Edge already installed, browser tests can use:

```powershell
$env:SPARK_BROWSER_CHANNEL = 'msedge'
npm run test:ui
```

See [test scope and evidence](docs/TESTING.md) for measured coverage, environments and what remains untested. Coverage is a regression signal, not a perfection claim. CI exercises the core on Windows/Linux and browser flows on Linux. The npm archive allowlist excludes databases, tests, screenshots and local settings.

## Help the next spark grow

Useful feedback includes a **synthetic pair of Skill contracts**, the expected handoff, what Spark reported, the host/Node version and steps to reproduce. Please avoid API keys, personal records and proprietary Skill content. See [contributing](CONTRIBUTING.md) and [security](SECURITY.md).

Next candidates: evidence for bridge verification, portable workspace backup/restore, optional model-assisted suggestions with evidence, and a native DSH result renderer. These are proposals, not shipped features.

[Delivery roadmap and acceptance gates](docs/ROADMAP.md).

MIT licensed. Original Spark code and artwork © 2026 KratosLee-6. Runtime peer packages retain their own licenses. [Third-party notices](THIRD_PARTY_NOTICES.md).

## Audit hardening / 审计整改

Version 0.2.1 fixes Markdown contract round-tripping, discloses growth capacity before saving, handles escaped transport sizes, and distinguishes committed writes from refresh failures. Oversized compositions stay visible but cannot grow until their parent contracts are split or shortened; content is never silently truncated. See the [bilingual audit and regression evidence](docs/AUDIT-2026-09-20.md).

0.2.1 修复 Markdown 契约往返、提前披露生长容量、转义后的请求体限制及保存成功后的刷新提示。超限组合仍可查看，但需拆分或缩短父级才能生长，不会静默截断内容。审计依据、整改与回归证据见上述双语报告。
