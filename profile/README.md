<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="CipherTLS -- Real OpenSSL. Zero hallucinated flags."/></picture>
</p>

<p align="center">
  <a href="https://github.com/cipherTLS-io/core"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-core-engine.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-core-engine-light.svg"/><img src="./brand/readme/nav-core-engine.svg" alt="Core Engine"/></picture></a>&nbsp;
  <a href="https://github.com/cipherTLS-io/core/blob/main/docs/PRD.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-program-prd.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-program-prd-light.svg"/><img src="./brand/readme/nav-program-prd.svg" alt="Program PRD"/></picture></a>&nbsp;
  <a href="https://github.com/cipherTLS-io/core/blob/main/docs/findings-m6.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-m6-0-findings.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-m6-0-findings-light.svg"/><img src="./brand/readme/nav-m6-0-findings.svg" alt="M6.0 Findings"/></picture></a>&nbsp;
  <a href="https://github.com/cipherTLS-io/core/blob/main/docs/user/limitations.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-limitations.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-limitations-light.svg"/><img src="./brand/readme/nav-limitations.svg" alt="Limitations"/></picture></a>
</p>

<p align="center">
  <a href="https://github.com/cipherTLS-io/core"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-ciphertls-io-core.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-ciphertls-io-core-light.svg"/><img src="./brand/readme/card-ciphertls-io-core.svg" width="48.8%" alt="ciphertls-io/core"/></picture></a>&nbsp;
  <a href="https://github.com/cipherTLS-io/aitls"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-aitls.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-aitls-light.svg"/><img src="./brand/readme/card-aitls.svg" width="48.8%" alt="aitls"/></picture></a>
  <br/>
  <a href="https://github.com/cipherTLS-io/openssl-workshop"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-openssl-workshop.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-openssl-workshop-light.svg"/><img src="./brand/readme/card-openssl-workshop.svg" width="48.8%" alt="openssl-workshop"/></picture></a>&nbsp;
  <a href="https://github.com/cipherTLS-io/core/blob/main/docs/PRD.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-program-prd-m6-0-findings.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-program-prd-m6-0-findings-light.svg"/><img src="./brand/readme/card-program-prd-m6-0-findings.svg" width="48.8%" alt="Program PRD &amp; M6.0 Findings"/></picture></a>
</p>

---
<!-- markframe:end -->

# CipherTLS

**CipherTLS** makes real OpenSSL verifiable, version-accurate, and safe for both humans and AI
agents — without hiding the binary, hallucinating flags, or handing secrets to a model.

Upstream OpenSSL moves fast, host machines routinely carry multiple conflicting TLS stacks (such as
macOS LibreSSL beside Homebrew OpenSSL, Python, Node, and `curl`), and unbounded AI agents in a
shell hallucinate flags, confuse inspection with trust validation, and leak private keys into
transcripts. CipherTLS separates **deterministic grounding** (immutable upstream manual snapshots,
exact binary probes, shell-free typed execution, and selective drift detection) from **optional
natural-language routing** (`aitls`) and **graded human labs** (`openssl-workshop`).

## Repositories

<!-- markframe:block:org-layers:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/diagram-org-layers.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/diagram-org-layers-light.svg"/><img src="./brand/readme/diagram-org-layers.svg" width="100%" alt="CIPHERTLS ARCHITECTURE BOUNDARIES -- CONSUMERS / GROUND-TRUTH CORE / UPSTREAM OPENSSL"/></picture>
</p>
<!-- markframe:block:org-layers:end -->

| Repo | What it does | Status |
|---|---|---|
| [core](https://github.com/cipherTLS-io/core) | Ground-truth Rust engine (`crates/`, 0 external crates) + stdlib zero-CGo Go SDK (`bindings/go/`) — expanded `3.0`/`3.5`/`4.1` POD corpus, host stack probe, bounded shell-free bridge (`companion-result/v1`, `check-result/v1`), pinned `3.5.9`/`4.1.1` release containers, selective drift detection, optional `M7` lexical scoping adapter, and program PRD | Public · `M6` + `M7` + `M0` verified (`v0.1.1`) |
| [aitls](https://github.com/cipherTLS-io/aitls) | Deterministic companion and execution guardrail CLI (`aitls probe`, `diff`, `doc`, `expiry`, `inspect`, `explain`, optional review-first `ask`) over unmodified OpenSSL for humans and external AI agents | Public · `M6` + `M7` + `M0` verified (`v0.1.1`; `M1`–`M3` pending) |
| [openssl-workshop](https://github.com/cipherTLS-io/openssl-workshop) | Hands-on OpenSSL lessons graded on real artifacts against pinned releases, with drift revalidation | Public · scaffold (later scope after `M0`) |

## Status

<!-- markframe:block:org-status-kpis:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/stats-org-status-kpis.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/stats-org-status-kpis-light.svg"/><img src="./brand/readme/stats-org-status-kpis.svg" width="100%" alt="VERIFIED ACCEPTANCE STATE · V0.1.1 -- GATES PASSED: M6 · M7 · M0, SHELL CALLS: 0, PINNED PODS: 3.0 · 3.5 · 4.1, CORE DEPS: 0"/></picture>
</p>
<!-- markframe:block:org-status-kpis:end -->

Tagged `v0.1.1` (source and Go module only; **no prebuilt binary release is published yet**).
Both `core` and `aitls` pass their `M6` (deterministic documentation companion & read-only expiry
bridge), optional `M7` (compile-time optional lexical scoping experiment showing why `v0.1` does
not bundle an LLM), and `M0` (`host probe --all`, expanded `3.0.22`/`3.5.9`/`4.1.1` POD corpus &
option diff, real `openssl verify` chain checks across host OpenSSL and digest-pinned `3.5.9`/`4.1.1`
containers, and release-bound `explain`) acceptance gates. Independent, clean-room open source — no
sponsorship or endorsement by the OpenSSL Foundation is claimed. One maintainer (`veronaimars`).

<!-- markframe:block:org-scope-notice:start -->
<p align="center">
  <a href="https://github.com/cipherTLS-io/core/blob/main/docs/user/limitations.md">
    <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/callout-org-scope-notice.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/callout-org-scope-notice-light.svg"/><img src="./brand/readme/callout-org-scope-notice.svg" width="100%" alt="INDEPENDENT · V0.1.1 SOURCE: Clean-room open source — no prebuilt binaries published yet"/></picture>
  </a>
</p>
<!-- markframe:block:org-scope-notice:end -->

## Where to start

- [Program map](https://github.com/cipherTLS-io/core/blob/main/docs/program.md) and
  [PRD](https://github.com/cipherTLS-io/core/blob/main/docs/PRD.md) — unified mission, requirements,
  and repository boundaries.
- [M6.0 spike findings](https://github.com/cipherTLS-io/core/blob/main/docs/findings-m6.md) — real
  measurements, frozen resource limits, and `companion-result/v1` schema.
- [Limitations](https://github.com/cipherTLS-io/core/blob/main/docs/user/limitations.md) — what
  CipherTLS deliberately does not do and has not built yet.
- [Contributing](https://github.com/cipherTLS-io/core/blob/main/CONTRIBUTING.md),
  [governance](https://github.com/cipherTLS-io/core/blob/main/GOVERNANCE.md), and
  [security reporting](https://github.com/cipherTLS-io/core/blob/main/SECURITY.md).

## License

Apache-2.0. Copyright The CipherTLS Authors. See [LICENSE](../LICENSE).
