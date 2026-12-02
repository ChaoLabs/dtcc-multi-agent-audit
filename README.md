# Multi-Agent AI for Smart Contract Audit and Cybersecurity Risk Assessment

**Duke FinTech capstone with DTCC**

A smart contract sets the rules for who can move assets, when a payment is final, and how much the system owes each participant. A reviewer needs to understand those rules in business terms. Consider a vault that lets its owner transfer funds while leaving customer balances unchanged: the transfer may be authorized, yet the vault may no longer hold enough to honor withdrawals. Whether that behavior is acceptable depends on the custody arrangement as well as the code.

This project gives engineers and risk reviewers a shared record for investigating questions like that. Starting from one Solidity file, they can trace a potential exposure to specific lines, compare independent assessments, and see what still needs a decision before recommending a change.

[Open the workspace](https://dtcc-multi-agent-audit.vercel.app/) · [Platform overview (PDF)](apps/web/public/docs/DTCC_Platform_Overview.pdf) · [Connection and analysis guide](https://dtcc-multi-agent-audit.vercel.app/guide)

## Reviewing a contract

Paste or upload a Solidity file, or choose a contract from **Reference cases**. The workspace offers two ways to examine the same source:

- **Static Analysis** runs 15 rules in the browser. It provides a repeatable first look at patterns such as unchecked calls and inconsistent state updates. No AWS credentials are required. A rule match points to code worth reading; the scanner does not compile the contract or resolve its imports.
- **Bedrock Review** sends the numbered source to GPT-6 Astra, Claude Opus 5.5 and Grok 4.7 through Amazon Bedrock. All three receive the same review instructions and work in parallel. The first round excludes the static results and the other models’ answers, so the report can distinguish independent discovery from agreement reached later.

### Findings and Second Review

In **Findings**, the application retrieves the cited excerpts from the submitted file and groups compatible claims by weakness and source location. A model counts once per finding, even if it describes the same issue more than once. Reviewers can inspect the underlying reports when two descriptions appear similar but have different implications.

After inspecting the findings, the user can select **Run Second Review**. This round requires at least two successful first-round reviews. The orchestrator selects up to 12 eligible claims: a model can assess an issue another reviewer raised but it omitted, or reconsider a severity rating that reviewers disputed. It receives the source and the assigned claims, without the other reviewers’ names or vote counts. A model with no assignment receives no call.

Each reassessment records support, rejection or uncertainty with a reason and source evidence. The first-round record is preserved. For example, if one model initially reports a balance discrepancy and two others support it after reading the evidence, the report still shows **one independent discovery**. The two later judgments explain why the assessment changed.

### Reading the Final Report

The **Final Report** brings the risk explanation, proposed severity and recommended action together. A reviewer can expand a finding to inspect the evidence and each model’s review history, then export Markdown for discussion or JSON for further analysis. A finding stays in the report even if it was never assigned for reassessment.

Severity, agreement and coverage answer different questions. Reviewers may agree that a payment can fail silently while disagreeing about its business impact. A model that times out has given no opinion at all. If a reassessment fails, an earlier valid finding remains attributed to the first round, with the reassessment marked incomplete. These distinctions help the person signing off on the review decide what to confirm against the code, deployment settings or operating procedures.

## Architecture and repository

The Next.js application handles both the browser workspace and the server routes that call Bedrock. The orchestrator is deterministic TypeScript: it schedules requests, validates responses and assembles the final report. The models supply judgments; the application controls how those judgments are counted and retained.

| Component | Responsibility |
| --- | --- |
| [Browser scanner](apps/web/src/lib/static-analysis.ts) | Applies the local rules independently of the model workflow. |
| [Review API routes](apps/web/src/app/api/reviews) and [server implementation](apps/web/src/server) | Submit each round to Bedrock, enforce request limits and record per-model outcomes. |
| [First-round orchestration](apps/web/src/lib/orchestration.ts) and [Second Review](apps/web/src/lib/second-review.ts) | Group findings, build assignments and bind each reassessment to the exact first-round report using a SHA-256 fingerprint. |
| [Final report assembly](apps/web/src/lib/final-report.ts) | Selects each model’s last valid position and retains the evidence and round it came from. |
| [Contract fixtures](contracts/fixtures), [evaluation cases](evaluations) and [web tests](apps/web/tests) | Supply example contracts and check scanner behavior, review handling and report output. |
| [Python audit core](packages/audit-core) and [FastAPI service](services/audit-api) | Preserve the earlier scanner and service for comparison. Neither is required to run the web application. |

Each model has a maximum of three attempts per round, including retries. If one request encounters a temporary service error, completed peer reviews are kept. An explicit output-limit stop can trigger one new generation with a larger allowance; a truncated response is never counted as a completed review. Local and hosted runs use different deadlines. See the [orchestration design brief (PDF)](apps/web/public/docs/DTCC_Orchestration_Design.pdf) and [deployment settings](docs/DEPLOYMENT.md) for details.

## Evaluation and limits

Five fixed Solidity contracts cover vault withdrawals, callbacks, delegated execution and two payout games. Under **Review settings → Validate 5 cases**, the same contracts can be run with or without Second Review. Pairing a second-round result with its original first round makes it possible to see which judgments changed without introducing a new first-round sample.

The suite tracks execution measures such as model completion, retries and elapsed time. Assessing detection quality requires human review of findings and a reference inventory of issues; a completed run or three agreeing models cannot establish accuracy. The supplemental [DAO Treasury](contracts/fixtures/supplemental/muxiang_dao_treasury.sol) is kept outside the five-case benchmark. It has no prescribed finding count, and its imported contracts are outside the scope of the submitted file. See the [evaluation protocol](docs/EVALUATION.md) and [known limitations](docs/LIMITATIONS.md).

## Run locally

With Node.js 24 and npm installed, run the following from the repository root:

```bash
cd apps/web
npm ci
npm run dev
```

Open [the local workspace](http://127.0.0.1:3000). To use Bedrock Review, enter a short-term Bedrock API key for `us-east-1` with access to the three configured models. The key stays in the current tab and active server request; the application does not save it in browser storage, logs or report exports. The submitted source passes through the web server to AWS, and usage is billed to the AWS account associated with the key. See [Bedrock setup and troubleshooting](docs/BEDROCK.md).

Run `npm run verify` from `apps/web` for linting, type and format checks, unit tests and a production build. These checks use mocked model responses and do not require a live Bedrock key.

[Security policy](SECURITY.md) · [Architecture reference](docs/ARCHITECTURE.md) · [Code and fixture provenance](docs/PROVENANCE.md)
