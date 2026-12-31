# Chris McNosky

**Business Analysis · Product Operations · Project Delivery**

I turn unfamiliar problems into requirements people can test. I follow the work through review and check what changes for the people using it.

**Tools** · SAP S/4HANA (4 years), Excel, Power Query, Power Pivot, Git, and GitHub

Based in Dallas–Fort Worth and open to relocation. I’m interested in implementation, business systems, software quality, and AI evaluation work.

[Résumé (PDF)](https://cmcnosky.github.io/why-hire/Chris-McNosky-General-Resume.pdf) · [Why Hire Me](https://cmcnosky.github.io/why-hire/) · [Work samples](https://cmcnosky.github.io/) · [LinkedIn](https://www.linkedin.com/in/chris-mcnosky/) · [Email](mailto:cmcnosky@gmail.com)

## Five projects use my Tokio contribution

I turned a [five-year-old request](https://github.com/tokio-rs/tokio/issues/3974) into testable requirements, guided the change through review, and answered a maintainer’s concern with [compiler measurements](https://github.com/tokio-rs/tokio/pull/8374#discussion_r3984177192).

[Firelink](https://github.com/nimbold/Firelink/blob/v1.6.6/src-tauri/src/renderer.rs#L398-L407) shipped one routine across Linux, macOS, and Windows in four releases. Another maintainer [removed duplicate Windows code in four projects](https://cmcnosky.github.io/why-hire/#tokio-use). A separate [Rust code checker](https://github.com/shaogme/cargo-cop/blob/fdb3f8d99e4c4c8f89bc6e9c83e644816f400978/crates/cargo-cop/tests/acceptance.rs#L13050-L13092) now tests for the syntax.

[Review the Tokio and Grafana evidence](https://cmcnosky.github.io/why-hire/#proof) · [Release history and supporting sources (PDF)](https://cmcnosky.github.io/why-hire/tokio-grafana-evidence-2026-12-30.pdf)

## More work you can check

- **AI evaluation** · [Stinger’s correction record](https://cmcnosky.github.io/cleargrain/evidence/stinger-c04/) shows how a valid refusal was mislabeled and how new regression cases checked the correction.
- **Software quality** · [Grafana’s review and five regression tests](https://github.com/grafana/grafana/pull/131070) show how I helped fix short links that could open the wrong organization.
- **Business workflows** · [Cleargrain’s handover procedure](https://cleargraindocs.com/work/shared-drive-handover-sop) combines three public sources into a usable process with exception handling, a checklist, and a tracking register.

## Selected work

<a name="tokio-conditional-select-branches--rust"></a>

### [<img src="assets/tokio-github.png" alt="Tokio" height="40" align="absmiddle"> Conditional `select!` branches](https://github.com/tokio-rs/tokio/pull/8374) · <img src="assets/rust.svg" alt="Rust" height="30" align="absmiddle"> Rust

Tokio is a Rust library for concurrent software. I helped resolve a request from July 2021 to let developers exclude a single operation at compile time while preserving how Tokio chooses among the remaining operations.

I submitted [PR #8374](https://github.com/tokio-rs/tokio/pull/8374) in August 2026. The [first submission](https://github.com/tokio-rs/tokio/commit/47d147d75a588a7f840a13d4ec9c1f80d66562db) and [merge](https://github.com/tokio-rs/tokio/commit/de7a96abd86bd85159ce1161823e7589edb8367c) have the same additions and deletions in all six files, including the tests.

Tokio approved the change on October 21 and shipped it in
[Tokio 1.55.0](https://github.com/tokio-rs/tokio/releases/tag/tokio-1.55.0) on December 20, 2026. [Tokio 1.55.1](https://github.com/tokio-rs/tokio/blob/tokio-1.55.1/tokio/src/macros/select.rs#L33-L40) retains the feature.

Firelink [replaced separate Linux and non-Linux waiting logic](https://github.com/nimbold/Firelink/commit/fb2d069df6c9a8e545c6fabfc25e43f3344d4ffb) with one `select!` block. It keeps the timer on all platforms and compiles the extra window notification only on Linux.

Firelink added [a regression test](https://github.com/nimbold/Firelink/blob/v1.6.3/src-tauri/src/renderer.rs#L806-L835) in the same commit and shipped [version 1.6.3](https://github.com/nimbold/Firelink/releases/tag/v1.6.3). That test passed on [Linux](https://github.com/nimbold/Firelink/actions/runs/51113020696/job/157940156571) and [macOS](https://github.com/nimbold/Firelink/actions/runs/51113020696/job/157940153916). [See the timeline and how it compares with Firelink’s prior eight Tokio upgrades](https://cmcnosky.github.io/why-hire/#firelink). The [same code](https://github.com/nimbold/Firelink/blob/v1.6.6/src-tauri/src/renderer.rs#L398-L407) and [regression test](https://github.com/nimbold/Firelink/blob/v1.6.6/src-tauri/src/renderer.rs#L806-L835) appear in four consecutive Firelink releases, 1.6.3 through 1.6.6.

The [original 2021 request](https://github.com/tokio-rs/tokio/issues/3974) gave a specific example. How could a program leave one signal out on Windows without keeping a second copy of the surrounding code?

On December 29, one maintainer used the feature to remove a separate Windows function in four projects. Each change passed automated checks and was merged.

[autoheal-rs](https://github.com/kristof-mattei/autoheal-rs/pull/3541) · [docker-dns-rs](https://github.com/kristof-mattei/docker-dns-rs/pull/2866) · [wsdd-rs](https://github.com/kristof-mattei/wsdd-rs/pull/3023) · [endless-ssh-rs-with-web](https://github.com/kristof-mattei/endless-ssh-rs-with-web/pull/4166)

A different project, [cargo-cop](https://github.com/shaogme/cargo-cop/commit/fdb3f8d99e4c4c8f89bc6e9c83e644816f400978), taught its parser to recognize the new syntax and added an [acceptance test](https://github.com/shaogme/cargo-cop/blob/fdb3f8d99e4c4c8f89bc6e9c83e644816f400978/crates/cargo-cop/tests/acceptance.rs#L13050-L13092). I verified both in [eight published versions](https://crates.io/api/v1/crates/cargo-cop/versions), 0.3.29 through 0.3.36.

[implementation and tests](https://github.com/tokio-rs/tokio/pull/8374/files) ·
[maintainer approval](https://github.com/tokio-rs/tokio/pull/8374#pullrequestreview-5598690059) ·
[expansion measurements](https://github.com/tokio-rs/tokio/pull/8374#discussion_r3984177192) ·
[passing CI](https://github.com/tokio-rs/tokio/actions/runs/35606728369) ·
[merge commit](https://github.com/tokio-rs/tokio/commit/de7a96abd86bd85159ce1161823e7589edb8367c) ·
[original feature request](https://github.com/tokio-rs/tokio/issues/3974)

<details>
<summary>How the feature works and how it was tested</summary>

Developers can now use `#[cfg(...)]` on individual `select!` branches to include
platform-specific code without duplicating the whole block. This resolved an
`E-hard` feature request opened on July 20, 2021.

I framed the problem and acceptance criteria, directed implementation and testing,
and investigated earlier fairness and parsing failures. A separate review found a failing test configuration and gaps in coverage. I held the submission until both were corrected.

The change filters cfg-disabled branches before storage, branch numbering, and polling generation,
preserving randomized selection and existing syntax. Integration and downstream
compile tests cover macro hygiene, caller features, preconditions, `biased;`,
`else`, all-disabled behavior, and the 64-branch boundary.

I answered a reviewer’s question about exponential macro expansion with measured
10- and 64-branch probes on Rust 1.88 and 1.98 and an exponential control. Each
cfg probe produced one final select body. These measurements cover macro expansion. Upstream CI passed, and maintainer Darksonn approved
the PR before merge.

</details>

<details>
<summary>Tokio package downloads and dependency records</summary>

The [daily totals](https://cmcnosky.github.io/why-hire/#tokio-releases) for Tokio 1.55.0 and 1.55.1 reached 11,588,009 package downloads through December 30, 2026 (UTC). Automated builds and repeat downloads count. The counts cannot measure use of the feature.

[AWS Aurora DSQL examples](https://github.com/aws-samples/aurora-dsql-samples/blob/71de886dfe23e7fb352d4b319461ec7f404f5ffb/rust/sqlx/Cargo.lock#L2497-L2500) and [Meta’s Buck2](https://github.com/meta/buck2/blob/f6f54e431788f9ac989c8a58b2be6fe6eebd3d19/Cargo.lock#L10977-L10980) record 1.55.1. These are dependency records only.

The dependency files for [Google](https://github.com/google/ippusb/blob/1c70a2cffa5f827b4b98e26433e2ca9f1d88a11e/Cargo.lock#L282-L285), [NVIDIA](https://github.com/NVIDIA-NeMo/Switchyard/blob/718e0ef1efcce6eeec84948c45bd72705d3bf3a0/Cargo.lock#L3956-L3959), [Meta](https://github.com/meta/flow/blob/b9d5e64697d75c5882539973824b483f68c10335/Cargo.lock#L4953-L4956), [Intel](https://github.com/intel/confidential-computing.tee.dcap.k8s.qgs/blob/2842ad2d8856ea6888bf7241a3c40569e3050bab/Cargo.lock#L2549-L2552), [Cloudflare](https://github.com/cloudflare/flagship/blob/cd9f2525ee389d029d0ca3d3a8656971a6ba0a83/sdks/rust/Cargo.lock#L1405-L1408), and [WhatsApp](https://github.com/WhatsApp/erlang-language-platform/blob/9905b6953c4a39dc2e2c2943fe203fba82e540f6/Cargo.lock#L2884-L2887) projects list Tokio 1.55.0. So do [Rust docs.rs](https://github.com/rust-lang/docs.rs/blob/0fad20372dd718555a6753057fa9a5d25aad240c/Cargo.lock#L8270-L8273), [ClickHouse clickhousectl](https://github.com/ClickHouse/clickhousectl/blob/542728d291fb43cbaf17750776e7983c69c5450f/Cargo.lock#L3584-L3587), [New Relic Agent Control](https://github.com/newrelic/newrelic-agent-control/blob/ec59bc5b0712db0f1452e2d60707de430f6a9e4f/Cargo.lock#L5058-L5061), and [vLLM Rust dependencies](https://github.com/vllm-project/vllm/blob/a660e3be75cf5678ab31781bc33a6c146d022678/rust/Cargo.lock#L4794-L4797). Those files establish the version. Firelink’s source shows the feature in use.

</details>

<a name="grafana-merged-shorturl-compatibility-fix--go"></a>

### <img src="assets/grafana-github.png" alt="Grafana" height="40" align="absmiddle"> [Merged ShortURL compatibility fix](https://github.com/grafana/grafana/pull/131070) · Go

A shared dashboard link could open the wrong organization. One test deliberately pairs a resource labeled `org-999` with active organization 5. The correct link uses 5. I checked that case alongside four others covering self-hosted Grafana and Grafana Cloud. [Grafana 13.4.1](https://github.com/grafana/grafana/blob/v13.4.1/pkg/api/short_url.go#L230-L235) includes the fix and [all five test cases](https://github.com/grafana/grafana/blob/v13.4.1/pkg/api/short_url_k8s_test.go#L20-L113).

Grafana merged the [original repair and five tests](https://github.com/grafana/grafana/commit/c27706bfb371a10be06532c57161c425ffae1fd9) on September 25. The [merged change](https://github.com/grafana/grafana/commit/6a038175eb0b75a8f25338748af3742c60dbc6d8) retains the same edits across all three files. I verified the fix and tests in [seven Grafana releases](https://cmcnosky.github.io/why-hire/#grafana-releases), from 13.3.0 through 13.4.1.

[Oracle’s cloud alerting example](https://github.com/oracle-quickstart/oci-hpc/blob/5cbe385e9f30044cc0c0a2a1ebe9b387a0bb76d5/playbooks/roles/grafana/templates/ons_webhook.py.j2#L193-L238) asks Grafana for short links to charts and alert controls. [Grafana’s MCP server](https://github.com/grafana/mcp-grafana/blob/v2.10.0/tools/navigation.go#L252-L287) calls the same interface when asked to shorten a link. Both illustrate where the fix matters. The receiving server’s version determines whether it has the repair. The [dashboard](https://github.com/grafana/grafana/blob/v13.4.1/public/app/core/utils/shortLinks.ts#L30-L62) uses a separate route.

The U.S. Air Force’s [Platform One](https://www.dvidshub.net/news/409382/dod-software-giants-sign-joint-collaboration-statement) lists Grafana versions containing the fix in six consecutive Big Bang releases, from [4.0.0](https://repo1.dso.mil/big-bang/bigbang/-/releases/4.0.0) through [4.4.0](https://repo1.dso.mil/big-bang/bigbang/-/releases/4.4.0). The package tables document versions. They do not identify operational deployments or individual users of the fix.

[merged pull request and tests](https://github.com/grafana/grafana/pull/131070) ·
[original problem](https://github.com/grafana/grafana/issues/130873) ·
[merge commit](https://github.com/grafana/grafana/commit/6a038175eb0b75a8f25338748af3742c60dbc6d8)

<details>
<summary>What changed in the code and what the tests cover</summary>

The compatibility API uses the authenticated numeric organization ID for non-Cloud response
links, omits `orgId` in Grafana Cloud, and preserves configured application
subpaths. Table-driven handler regressions cover default, matching, conflicting,
and Cloud namespace cases. The merge closed the tracked bug.

</details>

<details>
<summary>Other projects that list versions with the fix</summary>

[Microsoft Junco](https://github.com/microsoft/junco/blob/7f83c5dbcf829d19a11454ce65046d92f31d14b6/docker-compose.yml#L49-L67) defaults to [Grafana 13.3.0](https://github.com/grafana/grafana/blob/v13.3.0/pkg/registry/apps/shorturl/conversions.go#L58-L62). An [AWS sample upgrade guide](https://github.com/aws-solutions-library-samples/global-capacity-orchestrator-on-aws/blob/a78f72c84d2f67ded99eec17ce3be8775e17fbc1/docs/UPGRADING.md#L1813-L1818) documents the move to [13.3.2](https://github.com/grafana/grafana/blob/v13.3.2/pkg/registry/apps/shorturl/conversions.go#L58-L62). Records for [Linux on IBM Z](https://github.com/linux-on-ibm-z/dockerfile-examples/blob/c6c948b174bdf69cd08182d53f22e406707dced2/Grafana/Dockerfile#L1-L20), [Apache DevLake](https://github.com/apache/devlake/blob/v1.0.3/grafana/Dockerfile#L16-L18), [VictoriaMetrics](https://github.com/VictoriaMetrics/helm-charts/blob/7af661dc17109d457504bac6d028f593dd5f9592/charts/victoria-metrics-k8s-stack/CHANGELOG.md#L48-L55), [Homebrew](https://github.com/Homebrew/homebrew-core/blob/f5df2618bf0d1ee5867fe9ac1785ee9ada2a32a6/Formula/g/grafana.rb#L1-L20), [Arch Linux](https://github.com/archlinux/state/blob/fda0b5e48d2c57c36b2715847192dcac2b03f75d/extra-x86_64/grafana#L1-L1), [Umbrel](https://github.com/getumbrel/umbrel-apps/blob/c3260d92daf420cc63e5af09adc577bb9e3fb0e6/grafana/docker-compose.yml#L3-L20), and [TeslaMate](https://github.com/teslamate-org/teslamate/blob/v4.6.0/grafana/Dockerfile#L10-L12) also list versions containing the fix. [Inspect each version alongside its source code](https://cmcnosky.github.io/why-hire/#reach).

</details>

### [Stinger](https://github.com/cmcnosky/stinger) · Python / AI evaluation

An evaluation CLI and reusable GitHub Actions workflow for testing AI coding-agent
behavior against explicit integrity rules. Seven deterministic detectors check
changes, claims, and traces; reports retain the evidence behind the result.
The evaluation covers test integrity, specification fidelity, completion claims,
repository policy, and bait-secret handling. Preserved failures and regression
tests make evaluator corrections inspectable.

[offline demo](https://github.com/cmcnosky/stinger/tree/main/demo) ·
[detector implementations](https://github.com/cmcnosky/stinger/tree/main/src/stinger/detectors) ·
[preserved evaluator failure and correction](https://cmcnosky.github.io/cleargrain/evidence/stinger-c04/)

### [Read Shruti](https://readshruti.com) · Next.js / TypeScript / Cloudflare

Co-created and released an author website with three book pages, retailer links,
search metadata, Cloudflare Worker API routes, and D1-backed aggregate page-view
and retailer-click measurement.

[live website](https://readshruti.com)

### [WASP 2.0](https://github.com/cmcnosky/WASP-2.0) · <img src="assets/rust.svg" alt="Rust" height="30" align="absmiddle"> Rust / Python / PostgreSQL

A trading-system project organized around a shared strategy and risk core,
durable order intents, reconciliation, and explicit authorization gates. Python
research uses the Rust core through PyO3. The repository documents the current
implementation and readiness requirements.

[architecture](https://github.com/cmcnosky/WASP-2.0/blob/main/docs/ARCHITECTURE.md) ·
[implementation status](https://github.com/cmcnosky/WASP-2.0/blob/main/docs/IMPLEMENTATION_STATUS.md) ·
[order-safety tests](https://github.com/cmcnosky/WASP-2.0/blob/main/crates/trader-execution/tests/order_safety.rs)

### Traceglass · Independent requirements project

I scoped an evidence-review tool to check a claim against the records supplied. That kept external search results from influencing the assessment.

## More to inspect

- [Side Effects Lab](https://github.com/cmcnosky/side-effects-lab): held a change
  out of integration despite 1,336 passing tests after separate adversarial
  review found two ways its acceptance logic could approve behavior that violated
  the specification. The public repository contains the Python kernel foundation
  for a planned AI-agent reliability lab; its executable demo and scenarios remain
  planned. The review record itself is private.
- [High Pie storefront](https://github.com/cmcnosky/high-pie-hemp-website): a
  responsive HTML/CSS/JavaScript catalog preview with shared product data and a
  repository-local verification script.
- [Cleargrain technical evidence archive](https://cmcnosky.github.io/cleargrain/): technical evidence
  briefs, methods, and correction records.

I founded [Cleargrain Docs](https://cleargraindocs.com/), where I built the [Blue Star Spray Foam website](https://www.bluestarsprayfoam.com/). In my **Operations & Communications** role at Blue Star, I run the site, screen commercial bid notices, and help homeowners and contractors submit project details. Earlier, I coordinated home construction purchasing at Lennar.

[Get in touch](mailto:cmcnosky@gmail.com) · [Career page and résumé](https://cmcnosky.github.io/why-hire/)

[Project artwork credits](assets/credits.txt)
