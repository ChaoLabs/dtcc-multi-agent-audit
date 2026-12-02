# Multi-Agent AI for Smart Contract Audit and Cybersecurity Risk Assessment

**Duke FinTech capstone with DTCC**

When a smart contract holds assets, a reviewer needs to know who can move those assets and whether the contract’s records still match what it holds. For example, a treasury payment can succeed while leaving a depositor’s recorded balance unchanged. This workspace helps engineering and risk teams investigate questions like these: each finding pairs a potential business impact with the relevant Solidity source and a recommended action.

[Open the workspace](https://dtcc-multi-agent-audit.vercel.app/) · [Platform overview (PDF)](apps/web/public/docs/DTCC_Platform_Overview.pdf) · [Connection guide](https://dtcc-multi-agent-audit.vercel.app/guide)

## How a review works

Start with a single Solidity file or choose a reference case. **Static Analysis** runs 15 rules in the browser and requires no credentials. **Bedrock Review** uses a short-term AWS Bedrock API key with access to the three configured models in `us-east-1`. The web server forwards the source to Bedrock; the application does not persist the key.

1. **Findings.** GPT-6 Astra, Claude Opus 5.5 and Grok 4.7 independently review the same numbered source. They do not see the static results or one another’s answers. The application checks the cited lines and groups related findings.
2. **Second Review.** The user starts a second round when a model missed a peer’s finding or reviewers disagree on severity. Each assigned reviewer records its judgment and supporting evidence. The original findings remain available.
3. **Final Report.** Review potential impact, recommended actions and open disagreements in one place. Expand a finding to see who first reported it and what changed during review, or export the report as Markdown or JSON.

The workspace does not compile contracts or resolve imports. Model agreement helps reviewers prioritize investigation; it does not establish that a finding is correct.

## Code and evaluation

The orchestrator is TypeScript application code. It assigns reviews, enforces time and retry limits, and retains completed responses if another model fails. Missing responses never count as agreement.

| Location | Responsibility |
| --- | --- |
| [`apps/web/src/lib`](apps/web/src/lib) | Browser scanner, orchestration rules, second-round assignments and report assembly |
| [`apps/web/src/server`](apps/web/src/server) | Bedrock requests and response validation, exposed through the [Next.js API routes](apps/web/src/app/api/reviews) |
| [`contracts/fixtures`](contracts/fixtures) and [`evaluations`](evaluations) | Five fixed regression cases and a separate DAO Treasury example |
| [`packages/audit-core`](packages/audit-core) and [`services/audit-api`](services/audit-api) | Original Python scanner and optional FastAPI service; the web workspace runs independently |

See the [orchestration design](docs/ORCHESTRATION_DESIGN.md) for the assignment rules and the [evaluation protocol](docs/EVALUATION.md) for how the project measures review completion and evaluates findings against human judgments.

## Run locally

From the repository root, use Node.js 24 and npm:

```bash
cd apps/web
npm ci
npm run dev
```

Open [localhost:3000](http://127.0.0.1:3000). To check a change, run `npm run verify` from `apps/web` for linting, type and format checks, unit tests and a production build.

[Security policy](SECURITY.md) · [Known limitations](docs/LIMITATIONS.md) · [Code and fixture provenance](docs/PROVENANCE.md)
