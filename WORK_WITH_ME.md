# Working with Volodymyr Stetsenko

**Web3 & AI agent security** · [Selected work](https://github.com/VolodymyrStetsenko) · [Contact on LinkedIn](https://www.linkedin.com/in/volodymyrstetsenko/)

I work independently with engineering and security teams. The most useful starting point is a decision you need to make. Can you ship a change to a contract? Which actions may an agent take without a second approval? Which parts of an incident account can someone else verify?

## Smart contract security

I review Solidity code, contract interactions and zero-knowledge proof integrations against a specified revision. I trace who can change state, how balances are accounted for, and which assumptions the application makes about proofs, callbacks and upgrades.

A review can include a threat model, invariants, tests, findings with supporting evidence, and a second pass on fixes. [Published reviews](https://github.com/VolodymyrStetsenko/SECURITY-REVIEW) document the scope and limitations of each assessment.

## AI agent authorization

I map the permissions of the agent, its tools and the person approving an action. I compare what the user approved with what the system would allow, including changes to recipients, roles, budgets and time limits. The output can include an authorization map, a set of reproducible cases and a regression test plan.

[VS Security Lab](https://github.com/VolodymyrStetsenko/GrantReplay/tree/vs-security-lab/lab) separates the agent’s choice, the policy decision and the recorded effect. In a [document access experiment](https://volodymyrstetsenko.github.io/VolodymyrStetsenko/lab/), a model proposed edit access under a read-only approval. The policy blocked the change.

[GrantReplay](https://github.com/VolodymyrStetsenko/GrantReplay) illustrates this method with synthetic snapshots. It tests six controls across payments, email and deployments. It runs offline and never executes the proposed action.

## On-chain incident reconstruction

I trace execution and asset movements from an agreed transaction or block range. A report distinguishes direct observations, claims from external sources and unresolved hypotheses. Each conclusion includes the evidence needed to check it. Transaction proximity alone cannot establish ownership or intent.

[Chainflip case study](https://github.com/VolodymyrStetsenko/chainflip-2026-11-21-onchain-verification) · [WhiteRadar](https://github.com/VolodymyrStetsenko/White-Radar)

## Scope and contact

For a review, ongoing research or an incident investigation, [send a short note on LinkedIn](https://www.linkedin.com/in/volodymyrstetsenko/). Include the system, the decision or question, a public reference if available, and your timeline. For engineering roles or research collaborations, a team description and the problem you are working on are enough.

We agree on authorization, revision, exclusions, deliverables, timing, confidentiality and commercial terms in writing before work begins. Findings apply to the reviewed scope. A review cannot guarantee that every defect has been found.

Keep credentials, private code and sensitive evidence out of public issues and introductory messages. For a security issue in a repository, follow its security policy.
