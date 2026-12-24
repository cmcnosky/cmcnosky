# Chris McNosky

**Business Analysis and Project Delivery | Requirements, Testing, and AI Evaluation**

I turn unclear requests into requirements people can test. I define what should happen, document the exceptions, and follow the work through review.

I’m the founder of [Cleargrain](https://cleargraindocs.com/), a practice focused on **Websites & Business Tools**.

[Career profile and résumé](https://cmcnosky.github.io/why-hire/) · [Work samples](https://cmcnosky.github.io/) · [LinkedIn](https://www.linkedin.com/in/chris-mcnosky/) · [Email](mailto:cmcnosky@gmail.com)

## Start with three examples

- **AI evaluation:** [Stinger’s correction record](https://cmcnosky.github.io/cleargrain/evidence/stinger-c04/) shows how a valid refusal was mislabeled and how new regression cases checked the correction.
- **Technical delivery:** Within 19 hours of [Tokio 1.55.0](https://github.com/tokio-rs/tokio/releases/tag/tokio-1.55.0) going live, Firelink [used my feature in its desktop app](https://github.com/nimbold/Firelink/commit/fb2d069df6c9a8e545c6fabfc25e43f3344d4ffb). I also helped take a [Grafana fix for short links](https://github.com/grafana/grafana/pull/131070) from requirements and tests through maintainer review and merge.
- **Business workflows:** [Cleargrain’s handover procedure](https://cleargraindocs.com/work/shared-drive-handover-sop) combines three public sources into a usable process with exception handling, a checklist, and a tracking register.

## Selected work

<a name="tokio-conditional-select-branches--rust"></a>

### [<img src="assets/tokio-github.png" alt="Tokio" height="40" align="absmiddle"> Conditional `select!` branches](https://github.com/tokio-rs/tokio/pull/8374) · <img src="assets/rust.svg" alt="Rust" height="30" align="absmiddle"> Rust

I led delivery of this feature for Tokio, the open-source asynchronous runtime for Rust.
Developers can now use `#[cfg(...)]` on individual `select!` branches to include
platform-specific code without duplicating the whole block. This resolved an
`E-hard` feature request opened on July 20, 2021.

I framed the problem and acceptance criteria, directed implementation and testing,
and investigated earlier fairness and parsing failures. Before publication, a
separate review caused me to reopen a favorable readiness decision and require
correction.

The change filters cfg-disabled branches before storage, branch numbering, and polling generation,
preserving randomized selection and existing syntax. Integration and downstream
compile tests cover macro hygiene, caller features, preconditions, `biased;`,
`else`, all-disabled behavior, and the 64-branch boundary.

I answered a reviewer concern about exponential macro expansion with measured
10- and 64-branch probes on Rust 1.88 and 1.98 and an exponential control. Each
cfg probe produced one final select body; the measurements do not establish
zero compile-time overhead. Upstream CI passed, and maintainer Darksonn approved
the PR before merge.

**Status:** I submitted [PR #8374](https://github.com/tokio-rs/tokio/pull/8374) on August 20, 2026.
Maintainers merged it as `de7a96a` on October 21. It shipped in
[Tokio 1.55.0](https://github.com/tokio-rs/tokio/releases/tag/tokio-1.55.0) on December 20, 2026.

**Independent adoption.** Within 19 hours of publication, Firelink [replaced separate Linux and non-Linux waiting logic](https://github.com/nimbold/Firelink/commit/fb2d069df6c9a8e545c6fabfc25e43f3344d4ffb) with one `select!` block. It keeps the timer on all platforms and compiles the extra window notification only on Linux.

Firelink added [a regression test](https://github.com/nimbold/Firelink/blob/v1.6.3/src-tauri/src/renderer.rs#L806-L835) in the same commit and shipped [version 1.6.3](https://github.com/nimbold/Firelink/releases/tag/v1.6.3) within 47 hours of Tokio’s release. That test passed on [Linux](https://github.com/nimbold/Firelink/actions/runs/51113020696/job/157940156571) and [macOS](https://github.com/nimbold/Firelink/actions/runs/51113020696/job/157940153916). [See the timeline and how it compares with Firelink’s prior eight Tokio upgrades](https://cmcnosky.github.io/why-hire/#firelink).

The dependency files for [Google’s IPP-USB](https://github.com/google/ippusb/blob/1c70a2cffa5f827b4b98e26433e2ca9f1d88a11e/Cargo.lock#L282-L285), [NVIDIA NeMo’s Switchyard](https://github.com/NVIDIA-NeMo/Switchyard/blob/718e0ef1efcce6eeec84948c45bd72705d3bf3a0/Cargo.lock#L3956-L3959), [Meta’s Flow](https://github.com/meta/flow/blob/b9d5e64697d75c5882539973824b483f68c10335/Cargo.lock#L4953-L4956), and [Cloudflare’s Flagship Rust SDK](https://github.com/cloudflare/flagship/blob/cd9f2525ee389d029d0ca3d3a8656971a6ba0a83/sdks/rust/Cargo.lock#L1405-L1408) list Tokio 1.55.0. Firelink’s code shows direct use of my feature. The dependency files establish only the version.

**Start here:** [implementation and tests](https://github.com/tokio-rs/tokio/pull/8374/files) ·
[maintainer approval](https://github.com/tokio-rs/tokio/pull/8374#pullrequestreview-5598690059) ·
[expansion measurements](https://github.com/tokio-rs/tokio/pull/8374#discussion_r3984177192) ·
[passing CI](https://github.com/tokio-rs/tokio/actions/runs/35606728369) ·
[merge commit](https://github.com/tokio-rs/tokio/commit/de7a96abd86bd85159ce1161823e7589edb8367c) ·
[original feature request](https://github.com/tokio-rs/tokio/issues/3974)

<a name="grafana-merged-shorturl-compatibility-fix--go"></a>

### <img src="assets/grafana-github.png" alt="Grafana" height="40" align="absmiddle"> [Merged ShortURL compatibility fix](https://github.com/grafana/grafana/pull/131070) · Go

Delivered a backend compatibility fix that was approved and merged upstream.
The fix uses the authenticated numeric organization ID for non-Cloud response
links, omits `orgId` in Grafana Cloud, and preserves configured application
subpaths. Table-driven handler regressions cover default, matching, conflicting,
and Cloud namespace cases. The merge closed the tracked bug.

[Platform One](https://p1.dso.mil/about), part of the U.S. Department of the Air Force, lists [Grafana 13.3.1](https://github.com/grafana/grafana/blob/v13.3.1/pkg/api/short_url.go#L230-L235) in its [Big Bang 4.2.0 release notes](https://docs-bigbang.dso.mil/4.2.0/release-notes/). That version contains the [short-link fix](https://github.com/grafana/grafana/blob/v13.3.1/pkg/registry/apps/shorturl/conversions.go#L58-L62). [Compare both published package lists and the corresponding Grafana code.](https://cmcnosky.github.io/why-hire/#grafana-evidence)

[Microsoft’s Junco development configuration](https://github.com/microsoft/junco/blob/7f83c5dbcf829d19a11454ce65046d92f31d14b6/docker-compose.yml#L49-L67) defaults to [Grafana 13.3.0](https://github.com/grafana/grafana/blob/v13.3.0/pkg/registry/apps/shorturl/conversions.go#L58-L62). The [AWS Global Capacity Orchestrator sample guide](https://github.com/aws-solutions-library-samples/global-capacity-orchestrator-on-aws/blob/a78f72c84d2f67ded99eec17ce3be8775e17fbc1/docs/UPGRADING.md#L1813-L1818) documents an upgrade to [13.3.2](https://github.com/grafana/grafana/blob/v13.3.2/pkg/registry/apps/shorturl/conversions.go#L58-L62). Both versions contain the fix. [Compare project records and released code](https://cmcnosky.github.io/why-hire/#reach).

**Start here:** [merged pull request and tests](https://github.com/grafana/grafana/pull/131070) ·
[original problem](https://github.com/grafana/grafana/issues/130873) ·
[merge commit](https://github.com/grafana/grafana/commit/6a038175eb0b75a8f25338748af3742c60dbc6d8)

### [Stinger](https://github.com/cmcnosky/stinger) · Python / AI evaluation

An evaluation CLI and reusable GitHub Actions workflow for testing AI coding-agent
behavior against explicit integrity rules. Seven deterministic detectors check
changes, claims, and traces; reports retain the evidence behind the result.
The evaluation covers test integrity, specification fidelity, completion claims,
repository policy, and bait-secret handling. Preserved failures and regression
tests make evaluator corrections inspectable.

**Start here:** [offline demo](https://github.com/cmcnosky/stinger/tree/main/demo) ·
[detector implementations](https://github.com/cmcnosky/stinger/tree/main/src/stinger/detectors) ·
[preserved evaluator failure and correction](https://cmcnosky.github.io/cleargrain/evidence/stinger-c04/)

### [Read Shruti](https://readshruti.com) · Next.js / TypeScript / Cloudflare

Co-created and released an author website with three book pages, retailer links,
search metadata, Cloudflare Worker API routes, and D1-backed aggregate page-view
and retailer-click measurement.

**Start here:** [live website](https://readshruti.com)

### [WASP 2.0](https://github.com/cmcnosky/WASP-2.0) · <img src="assets/rust.svg" alt="Rust" height="30" align="absmiddle"> Rust / Python / PostgreSQL

A trading-system project organized around a shared strategy and risk core,
durable order intents, reconciliation, and explicit authorization gates. Python
research uses the Rust core through PyO3. The repository documents the current
implementation and readiness requirements.

**Start here:** [architecture](https://github.com/cmcnosky/WASP-2.0/blob/main/docs/ARCHITECTURE.md) ·
[implementation status](https://github.com/cmcnosky/WASP-2.0/blob/main/docs/IMPLEMENTATION_STATUS.md) ·
[order-safety tests](https://github.com/cmcnosky/WASP-2.0/blob/main/crates/trader-execution/tests/order_safety.rs)

### Traceglass · Independent requirements project

I set a boundary for an evidence-review tool: decide whether the records provided support a claim, without looking up the claim externally. That decision removed external retrieval and focused the workflow on matching claims to the evidence supplied.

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

I’m interested in full-time business analysis, implementation, business systems, and project delivery work. I also consider bounded evaluation and workflow assignments. [Get in touch](mailto:cmcnosky@gmail.com).

[Project artwork credits](assets/credits.txt)
