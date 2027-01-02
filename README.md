# Chris McNosky

**Product operations · Business analysis · Project delivery**

I take responsibility for unfamiliar problems. I agree on what must keep working, find the expertise to test it, and follow the result through review and release. I traced my Tokio feature to [nine releases across five projects](https://cmcnosky.github.io/why-hire/#tokio-use). I verified my Grafana fix and its five regression cases in the source for [seven releases](https://cmcnosky.github.io/why-hire/#grafana-releases).

[One-page résumé (PDF)](https://cmcnosky.github.io/why-hire/Chris-McNosky-General-Resume.pdf) · [Why Hire Me](https://cmcnosky.github.io/why-hire/) · [Work samples](https://cmcnosky.github.io/) · [LinkedIn](https://www.linkedin.com/in/chris-mcnosky/) · [Email](mailto:cmcnosky@gmail.com)

<a name="tokio-conditional-select-branches--rust"></a>

## <img src="assets/tokio-github.png" alt="Tokio" height="38" align="absmiddle"> One routine for three operating systems

Developers asked for a way to skip one event on Windows without maintaining two copies of the same code. I took that [five-year-old request](https://github.com/tokio-rs/tokio/issues/3974) through testing and review. My change lets a program leave out one operation at build time while preserving how Tokio chooses among the others.

Before submitting, I brought in a second assessment. It identified a test failure in one configuration and missing coverage. I waited for both corrections before submitting. When a maintainer raised a separate concern about generated code, I [provided measurements from two Rust versions](https://github.com/tokio-rs/tokio/pull/8374#discussion_r3984177192).

**What other developers changed.** [Firelink](https://github.com/nimbold/Firelink/blob/v1.6.7/src-tauri/src/renderer.rs#L398-L407) combined two routines into one for Linux, macOS, and Windows. It shipped the change in five releases, from 1.6.3 through 1.6.7. Another maintainer [removed duplicate Windows code in four projects](https://cmcnosky.github.io/why-hire/#tokio-use).

[Tokio #8374](https://github.com/tokio-rs/tokio/pull/8374) · [Compiler measurements](https://github.com/tokio-rs/tokio/pull/8374#discussion_r3984177192) · [Tokio 1.55.0](https://github.com/tokio-rs/tokio/releases/tag/tokio-1.55.0) · [Firelink release timeline](https://cmcnosky.github.io/why-hire/#firelink)

<details>
<summary>How I tested the reviewer’s concern and checked adoption</summary>

A maintainer asked whether ten conditions could generate 1,024 copies of the selection code. The measurements cover 10 and 64 conditions on Rust 1.88.0 and 1.98.1. Each probe produced one final `select!` block. A separate control designed to double at every step produced the expected 1,024 final paths. This measured code expansion only.

The [first submission](https://github.com/tokio-rs/tokio/commit/47d147d75a588a7f840a13d4ec9c1f80d66562db) and [merge](https://github.com/tokio-rs/tokio/commit/de7a96abd86bd85159ce1161823e7589edb8367c) contain the same additions and deletions across all six files. The tests cover fairness, existing syntax, disabled branches, and the 64-branch limit. [Maintainer approval](https://github.com/tokio-rs/tokio/pull/8374#pullrequestreview-5598690059) · [Automated checks](https://github.com/tokio-rs/tokio/actions/runs/35606728369)

Firelink [replaced separate Linux and non-Linux waiting logic](https://github.com/nimbold/Firelink/commit/fb2d069df6c9a8e545c6fabfc25e43f3344d4ffb) and added a [regression test](https://github.com/nimbold/Firelink/blob/v1.6.7/src-tauri/src/renderer.rs#L806-L835). On Linux, restoring a window can end the wait early. The timer works on all three systems. A [December 31 edit](https://github.com/nimbold/Firelink/blob/7ac7669c1a57a47f8de5c3e34421d159b2614741/src-tauri/src/renderer.rs#L399-L407) retained the routine and its test. [Desktop checks passed](https://github.com/nimbold/Firelink/actions/runs/52944936133) on all three systems.

Kristof Mattei removed a separate Windows function in four projects on December 29, 2026. All four [January 1 releases](https://cmcnosky.github.io/why-hire/#tokio-builds) explicitly name the change. I verified the new code in each release and compared it with the previous version.

[autoheal-rs](https://github.com/kristof-mattei/autoheal-rs/pull/3541) · [docker-dns-rs](https://github.com/kristof-mattei/docker-dns-rs/pull/2866) · [wsdd-rs](https://github.com/kristof-mattei/wsdd-rs/pull/3023) · [endless-ssh-rs-with-web](https://github.com/kristof-mattei/endless-ssh-rs-with-web/pull/4166)

Separately, [cargo-cop](https://github.com/shaogme/cargo-cop/commit/fdb3f8d99e4c4c8f89bc6e9c83e644816f400978) added an [acceptance test](https://github.com/shaogme/cargo-cop/blob/fdb3f8d99e4c4c8f89bc6e9c83e644816f400978/crates/cargo-cop/tests/acceptance.rs#L13050-L13092) for the new syntax. The parser change and test shipped in [11 published versions](https://crates.io/api/v1/crates/cargo-cop/versions). [Verificable](https://github.com/gosuda/verificable/blob/c011cfca0fbda792647f572368a96d856e0bbf0b/src/testing/sim/select.rs#L75-L88) explains why developers should test these branches on Tokio itself.

</details>

<a name="grafana-merged-shorturl-compatibility-fix--go"></a>

## <img src="assets/grafana-github.png" alt="Grafana" height="38" align="absmiddle"> Shared links that open in the right organization

An integration using Grafana’s older short-link API could get a link that opened in the wrong organization. In one regression case, the stored label says `org-999`, but the active organization is 5. Removing the prefix would yield 999. The test requires the link to use 5, the active organization’s ID.

**[Seven Grafana releases](https://cmcnosky.github.io/why-hire/#grafana-releases) include my fix and [all five test cases](https://github.com/grafana/grafana/blob/v13.4.1/pkg/api/short_url_k8s_test.go#L20-L113).** They cover self-hosted installations and Grafana Cloud.

[Grafana #131070](https://github.com/grafana/grafana/pull/131070) · [Original issue](https://github.com/grafana/grafana/issues/130873) · [Released code](https://github.com/grafana/grafana/blob/v13.4.1/pkg/api/short_url.go#L230-L235) · [Release history and sources (PDF)](https://cmcnosky.github.io/why-hire/tokio-grafana-evidence-2027-01-02.pdf)

<details>
<summary>What changed, which tools call this interface, and where the fix shipped</summary>

The older short-link API now uses the authenticated organization’s numeric ID for self-hosted installations. It omits `orgId` in Grafana Cloud and preserves configured subpaths. The [original repair and five cases](https://github.com/grafana/grafana/commit/c27706bfb371a10be06532c57161c425ffae1fd9) and the [merged change](https://github.com/grafana/grafana/commit/6a038175eb0b75a8f25338748af3742c60dbc6d8) contain the same edits across three files.

[Oracle’s cloud alerting example](https://github.com/oracle-quickstart/oci-hpc/blob/5cbe385e9f30044cc0c0a2a1ebe9b387a0bb76d5/playbooks/roles/grafana/templates/ons_webhook.py.j2#L161-L238) requests short links for charts and alert controls. [Grafana’s MCP server](https://github.com/grafana/mcp-grafana/blob/v2.10.0/tools/navigation.go#L252-L287) calls the same interface. The server version determines whether the repair is present. The [current dashboard](https://github.com/grafana/grafana/blob/v13.4.1/public/app/core/utils/shortLinks.ts#L30-L62) uses a separate route.

</details>

## Operations and software quality

- **Supplier analysis** · I reconciled [three public spending files](https://cleargraindocs.com/work/procurement), standardized names across 82 supplier groups, and checked every monthly total while retaining all 7,787 rows.
- **Operations & Communications** · I built the [Blue Star Spray Foam website](https://www.bluestarsprayfoam.com/). I run the site, screen commercial bid notices, and help homeowners and contractors request estimates.
- **AI evaluation** · [Stinger’s correction record](https://cmcnosky.github.io/cleargrain/evidence/stinger-c04/) shows how a valid refusal was scored as a failure and how I tested the correction.
- **Process design** · [Cleargrain’s handover procedure](https://cleargraindocs.com/work/shared-drive-handover-sop) turns three public guides into an eight-step process with a checklist, a tracking register, and instructions for exceptions.

<details>
<summary>Additional project records and software distribution</summary>

**Tokio** · The [daily totals](https://cmcnosky.github.io/why-hire/#tokio-releases) for Tokio 1.55.0 and 1.55.1 reached 15,071,167 package downloads as of January 2, 2027, at 03:59 UTC. This includes automated and repeat downloads. The totals cannot measure use of this particular feature. [AWS Aurora DSQL examples](https://github.com/aws-samples/aurora-dsql-samples/blob/71de886dfe23e7fb352d4b319461ec7f404f5ffb/rust/sqlx/Cargo.lock#L2497-L2500) and [Meta’s Buck2](https://github.com/meta/buck2/blob/f6f54e431788f9ac989c8a58b2be6fe6eebd3d19/Cargo.lock#L10977-L10980) list 1.55.1. Projects at [Google](https://github.com/google/ippusb/blob/1c70a2cffa5f827b4b98e26433e2ca9f1d88a11e/Cargo.lock#L282-L285), [NVIDIA](https://github.com/NVIDIA-NeMo/Switchyard/blob/718e0ef1efcce6eeec84948c45bd72705d3bf3a0/Cargo.lock#L3956-L3959), and [Cloudflare](https://github.com/cloudflare/flagship/blob/cd9f2525ee389d029d0ca3d3a8656971a6ba0a83/sdks/rust/Cargo.lock#L1405-L1408) list 1.55.0. [Google Cloud Rust](https://github.com/googleapis/google-cloud-rust/blob/217acc4a321886e918ba2716284dc134a9bfde69/Cargo.lock#L9902-L9905) and an [Intel MigTD helper](https://github.com/intel/MigTD/blob/bbda396f90a2dcef4e0b02478de4b73fe290ee72/deps/td-shim-AzCVMEmu/azcvm-extract-report/Cargo.lock#L1389-L1392) list 1.55.1. [Canonical Thermite](https://github.com/canonical/thermite/blob/c29b014475ee9441a73c1cd1ffa9ee80c2a1fbd8/Cargo.lock#L3547-L3550) lists 1.55.0. [More dependency records](https://cmcnosky.github.io/why-hire/#reach)

**Firelink** · GitHub recorded 668 [application file downloads](https://api.github.com/repos/nimbold/Firelink/releases) across the five versions using the feature. These counts can include repeat requests and automatic updates.

**Grafana** · The U.S. Air Force’s [Platform One](https://www.dvidshub.net/news/409382/dod-software-giants-sign-joint-collaboration-statement) lists Grafana versions containing the fix in [six Big Bang releases](https://cmcnosky.github.io/why-hire/#platform-one). The [January 2 report](https://cmcnosky.github.io/why-hire/tokio-grafana-evidence-2027-01-02.pdf#page=5) also documents 18,971 downloads across 84 Linux package files on GitHub. These records identify package versions and downloads. They do not establish where the fix was used.

**Other work** · [Read Shruti](https://readshruti.com) · [WASP 2.0](https://github.com/cmcnosky/WASP-2.0) · [Side Effects Lab](https://github.com/cmcnosky/side-effects-lab) · [High Pie storefront](https://github.com/cmcnosky/high-pie-hemp-website) · [Cleargrain technical evidence archive](https://cmcnosky.github.io/cleargrain/)

</details>

**Tools** · SAP S/4HANA (4 years), Excel, Power Query, Power Pivot, Git, and GitHub

Based in Dallas–Fort Worth and open to relocation. [Cleargrain Docs](https://cleargraindocs.com/) · [Contact me](mailto:cmcnosky@gmail.com)

[Project artwork credits](assets/credits.txt)
