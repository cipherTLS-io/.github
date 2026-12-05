<!-- markframe:start -->
<p align="center">
  <img src="./brand/readme/hero.svg" width="100%" alt="Header"/>
</p>

<p align="center">
  <a href="https://github.com/cipherTLS-io/core"><img src="./brand/readme/nav-core-engine.svg" alt="Core Engine"/></a>&nbsp;
  <a href="https://github.com/cipherTLS-io/core/blob/main/docs/PRD.md"><img src="./brand/readme/nav-program-prd.svg" alt="Program PRD"/></a>&nbsp;
  <a href="https://github.com/cipherTLS-io/core/blob/main/docs/findings-m6.md"><img src="./brand/readme/nav-m6-0-findings.svg" alt="M6.0 Findings"/></a>&nbsp;
  <a href="https://github.com/cipherTLS-io/core/blob/main/docs/user/limitations.md"><img src="./brand/readme/nav-limitations.svg" alt="Limitations"/></a>
</p>

<p align="center">
  <a href="https://github.com/cipherTLS-io/core"><img src="./brand/readme/card-ciphertls-io-core.svg" width="48.8%" alt="ciphertls-io/core"/></a>&nbsp;
  <a href="#repositories"><img src="./brand/readme/card-aitls.svg" width="48.8%" alt="aitls"/></a>
  <br/>
  <a href="https://github.com/cipherTLS-io/openssl-workshop"><img src="./brand/readme/card-openssl-workshop.svg" width="48.8%" alt="openssl-workshop"/></a>&nbsp;
  <a href="https://github.com/cipherTLS-io/core/blob/main/docs/PRD.md"><img src="./brand/readme/card-program-prd-m6-0-findings.svg" width="48.8%" alt="Program PRD &amp; M6.0 Findings"/></a>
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

| Repo | What it does | Status |
|---|---|---|
| [core](https://github.com/cipherTLS-io/core) | Ground-truth Rust engine (`crates/`) + stdlib zero-CGo Go SDK (`bindings/go/`) — version-pinned OpenSSL docs, host probe, bounded shell-free bridge (`companion-result/v1`), selective drift detection, optional `M7` NL router, and program PRD | Public · `M6` + `M7` verified (`OpenSSL 4.1.0` & `4.1.1`) |
| [aitls](https://github.com/cipherTLS-io/aitls) | Deterministic companion CLI (`aitls probe`, `doc`, `expiry`, opt-in review-first `ask`) and later operator inspection workbench (`M0`–`M3`) over unmodified OpenSSL | Public · `M6` + `M7` verified |
| [openssl-workshop](https://github.com/cipherTLS-io/openssl-workshop) | Hands-on OpenSSL lessons graded on real artifacts against pinned releases, with drift revalidation | Public · scaffold (later scope after `M0`) |

## Status

Pre-0.1. **No binary release is published yet.** Both `core` and `aitls` have passed their `M6`
(deterministic documentation companion & read-only expiry bridge) and optional `M7` (bounded
review-first NL router evaluation) acceptance gates against real Homebrew OpenSSL `4.1.0`/`4.1.1`
and Apple LibreSSL `3.3.6`; `M0` (multi-stack host probe, `3.5` vs `4.1` manpage diffing, and
pinned-container chain checks) is next. Independent, clean-room open source — no sponsorship or
endorsement by the OpenSSL Foundation is claimed. One maintainer (`veronaimars`).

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
