<h1 align="center">Damilola Mustapha, MBBS</h1>

<p align="center"><b>Physician and AI Engineer</b><br>Clinical AI evaluation and agent safety</p>

<p align="center">
  <a href="https://dimez.ink"><img src="https://img.shields.io/badge/Website-dimez.ink-111111?style=flat-square" alt="Website"></a>
  <a href="https://linkedin.com/in/damilola-mustapha-md"><img src="https://img.shields.io/badge/LinkedIn-damilola--mustapha--md-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://x.com/capitanoo23"><img src="https://img.shields.io/badge/X-@capitanoo23-111111?style=flat-square&logo=x&logoColor=white" alt="X"></a>
  <a href="mailto:damilolamustaphaa@gmail.com"><img src="https://img.shields.io/badge/Email-get%20in%20touch-444444?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I'm a licensed physician who writes software. I build the evaluation, guardrail and audit layers that make LLM agents safe to rely on: clinical decision support where every recommendation cites its source, physician-written reference standards for scoring model answers, and spending controls enforced outside the model.

<br>

## Featured work

<table>
<tr>
<td width="50%" valign="top">

### [Triage-0](https://github.com/dmustapha/triage-0)
**Winner, Psy Models track, Tether QVAC "Unleash Edge AI"**

Offline clinical triage for community health workers. Speech-to-text, reasoning, retrieval and speech synthesis all run on the device.

- A frozen WHO decision table supplies severity, dose and citation, so no medical content is generated
- Every dose line is checked as a verbatim match to its cited WHO text, across 994 passages
- Benchmark with decoy cases a model passes only by answering "unsure": MedPsy-4B scored 15/15 at 4.35 s median on two ARM threads

<sub>`TypeScript` `on-device LLM` `WHO IMCI / mhGAP`</sub>

</td>
<td width="50%" valign="top">

### [ClinicalGuard](https://github.com/hemjay07/clinicalguard)
**Clinical Methods Contributor** · open source

A framework for evaluating clinical AI in low- and middle-income countries, piloted on Nigeria's Standard Treatment Guidelines (2022).

- Physicians write a vignette and a tiered rubric (required, expected, situational) that serves as the reference standard
- I authored an evaluation case and worked through method decisions with the project lead, including freezing a versioned decomposition rulebook and designing the inter-rater agreement study

<sub>`clinical evaluation` `rubric design` `NSTG 2022`</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [LEASH](https://leash.ink)
**Spend controls for AI agents**

Limits are enforced in the contract, so a hijacked agent still cannot exceed its caps. The operations key can deploy and revoke but never spend, and revocation fails closed at chain, runtime and gateway.

- 20 Solidity contracts on five testnets, 1,635 recorded passing tests
- Four adversarial review rounds: eight fixes, zero exploitable custody bugs

<sub>`Solidity` `Next.js` `Foundry`</sub>

</td>
<td width="50%" valign="top">

### [AgentAuditor](https://agent-auditor-two.vercel.app)
**2nd place, GoldRush Agentic Track, Trends.fun**

Behavioural trust scoring for on-chain AI agents, computed from transaction history on six EVM chains and Solana. The verdict is recomputed by fixed rules from score and flags, so the model explains a decision but cannot change it.

<sub>`TypeScript` `Next.js` `LLM scoring`</sub>

</td>
</tr>
</table>

<details>
<summary><b>A bug worth telling: the contract that was "0 days old"</b></summary>

<br>

While reviewing AgentAuditor's generated summaries, I found contracts with 9.68 million transactions described as "0 days old". The wallet age had been computed from a 93-transaction sample and had overwritten the model's correct answer. Claims that rest on under 50% sample coverage are now suppressed.

The lesson I took from it: a model output can be fluent and wrong at the same time, and the check has to live outside the model.

</details>

<br>

## Also built

| Project | What it is | Result |
|---|---|---|
| [GhostFund](https://github.com/dmustapha/ghostfund) | Private yield vault on Aave V3 with sender privacy and on-chain compliance policies | Winner, Chainlink Convergence 2026 (top 12 of 554 teams) |
| [AgentMesh](https://agentmesh-rho.vercel.app) | Four specialised security agents that discover each other, audit a smart contract and reach weighted consensus | Winner, 0G sponsor prize, ETHGlobal Open Agents 2026 |
| [Terra Firma](https://terrafirma-wif.vercel.app) | Your Robinhood Chain memes in real stock: see what a meme could have been in NVDA, convert the dead ones, and stake $WIF to earn stock from every fee | Top 10, World is Flat hackathon (Robinhood Chain) |
| [0G Sentinel / ProofLock](https://sentinel-prooflock.vercel.app) | A provable, revocable admission pass for AI agents, verifiable on-chain in one call | Round of 16, The Zero Cup (0G Labs) |
| [Holdline](https://holdline-protect.vercel.app) | Borrow against tokenized equities without overnight liquidation: a repay-only vault plus a keeper that can only repay | Built for Solana Colosseum |
| [Veil](https://veilzk.vercel.app) | Private cross-chain margin lending with a client-side zero-knowledge proof | Ethereum to Stellar |
| [Backstop](https://backstop-alpha.vercel.app) | Veto-only on-chain co-signer for autonomous agents that blocks draining patterns before funds leave | Mantle |

<br>

## How I work

| | |
|---|---|
| **Evaluate** | Reference standards written by physicians, decoy cases, held-out sets, and an answer of "unsure" when the model does not know |
| **Guard** | Rules that sit outside the model, so a limit holds even when the model is wrong or compromised |
| **Audit** | Every output cites its source, and the check against that source is automated |

<br>

## Stack

`TypeScript` `Python` `Solidity` `Rust` `SQL` · `Next.js` `React` `Node.js` `PostgreSQL` · `Foundry` `Playwright` `Docker` · `LLM applications` `RAG` `on-device inference`

<br>

<sub>MDCN-licensed physician · University of Ibadan, MBBS</sub>
