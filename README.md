<div align="center">
  <img src="https://raw.githubusercontent.com/VolodymyrStetsenko/SECURITY-REVIEW/main/.github/media/logo.png" width="92" alt="">
  <h1>Volodymyr Stetsenko</h1>
  <p><strong>Security Researcher &amp; Engineer</strong> &nbsp;·&nbsp; Web3 &amp; AI Agents</p>
  <p><a href="https://volodymyrstetsenko.github.io/VolodymyrStetsenko/">Portfolio</a> &nbsp; / &nbsp; <a href="https://github.com/VolodymyrStetsenko/SECURITY-REVIEW">Security reviews</a> &nbsp; / &nbsp; <a href="https://www.linkedin.com/in/volodymyrstetsenko/">LinkedIn</a></p>
</div>

I review smart contracts and build tools to test how systems enforce permissions. In Web3, I trace asset movements and examine how applications use zero-knowledge proofs. In AI systems, I study what happens between a user's approval and an agent's proposed action.

### Current research

**[GrantReplay](https://github.com/VolodymyrStetsenko/GrantReplay)** &nbsp;·&nbsp; Would a test suite notice if an authorization check disappeared?

In a set of 17 synthetic cases, removing the recipient check changed no decisions. One more case exposed the gap. The payment stayed the same, but the recipient had been removed from the allowed list after approval.

[Open the demo](https://volodymyrstetsenko.github.io/VolodymyrStetsenko/grantreplay/) &nbsp;·&nbsp; [Read the experiment](https://github.com/VolodymyrStetsenko/GrantReplay/blob/main/docs/experiment.md) &nbsp;·&nbsp; [Offline HTML](https://github.com/VolodymyrStetsenko/GrantReplay/raw/main/replay/index.html)

### Selected work

| Project | What you can verify |
| --- | --- |
| [Smart contract reviews](https://github.com/VolodymyrStetsenko/SECURITY-REVIEW) | Review scope, findings and limits, including [RISC Zero verifiers](https://github.com/VolodymyrStetsenko/SECURITY-REVIEW/blob/main/reports/markdown/2026-10-14_RISC-Zero.md) and [Ethena cross-chain controls](https://github.com/VolodymyrStetsenko/SECURITY-REVIEW/blob/main/reports/markdown/2026-10-08_Ethena.md). |
| [Chainflip incident](https://github.com/VolodymyrStetsenko/chainflip-2026-11-21-onchain-verification) | Follow the evidence from signing decisions to asset movements across three chains. |
| [Solidity compiler study](https://github.com/VolodymyrStetsenko/solidity-0.8.39-recursive-copy-repro) | Compare storage values before and after the fix in Solidity 0.8.39 across four build configurations. |
| [WhiteRadar](https://github.com/VolodymyrStetsenko/White-Radar) | Reconstruct an EVM incident from one transaction and inspect the sources behind each connection. |
| [ZKBind](https://github.com/VolodymyrStetsenko/ZkBind) | Locate likely verifier calls in Solidity and inspect the surrounding code with a Rust CLI. |

### Engineering

[SecureLedger](https://github.com/VolodymyrStetsenko/SecureLedger) &nbsp;·&nbsp; Double-entry accounting, idempotent transfers and reconciliation in Go and PostgreSQL.

[Web3 Audit Dataset](https://github.com/VolodymyrStetsenko/web3-audit-dataset) &nbsp;·&nbsp; Local collection, deduplication and search for security reports.

[Review workflows](https://github.com/VolodymyrStetsenko/skills) &nbsp;·&nbsp; Structured reviews of EVM contracts, verifiers and zero-knowledge circuits.

---

[Working with me](https://github.com/VolodymyrStetsenko/VolodymyrStetsenko/blob/main/WORK_WITH_ME.md) &nbsp; / &nbsp; [LinkedIn](https://www.linkedin.com/in/volodymyrstetsenko/) &nbsp; / &nbsp; [X](https://x.com/volodymyr_sec) &nbsp; / &nbsp; [YouTube](https://www.youtube.com/@Zero2Audit)
