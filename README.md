# Smart Agent Detector: an evidence-first contract review

Smart Agent Detector is SmartFortress's AI-assisted smart-contract analysis platform within the SmartSimilar project. It helps teams triage contract risk and retain the evidence behind a decision. Each review describes the material examined at a particular time, a risk verdict, and the reasons for that verdict.

The platform is designed for auditors, listing teams, Web3 builders, and other reviewers deciding what needs closer inspection. Its output is decision support. It is not a signed audit, legal opinion, investment advice, or regulatory approval.

## Why evidence matters

A familiar interface does not guarantee familiar behavior. Transfer fees, trading restrictions, mint authority, and upgrade permissions can be implemented in ways that a checklist or keyword search misses. A proxy can also point to new code after an earlier review.

A useful result therefore answers four questions together: **What was examined? What behavior was observed? Where is the supporting evidence? What remains unknown?** The record can be revisited when the code or deployment target changes.

## How a review runs

The workflow has six connected parts. Coverage depends on the inputs, analysis path, and deployment in use.

| Part | Role | Output |
| --- | --- | --- |
| Target and inputs | Identify the chain, contract, available source or bytecode, ABI, and deployment relationship | The artifact and context actually examined |
| Structural evidence | Compile supported source and extract code structure and behavior | Facts with source locations and coverage information |
| Risk analysis | Apply specialist checks and, where available, historical retrieval | Candidate findings with supporting evidence |
| Verdict | Reconcile findings, coverage, and policy gates | A `Safe`, `Suspicious`, or `Risky` label and explanation |
| Human review | Inspect findings and decide how to handle the result | A decision under the reviewer's own policy |
| Delivery | Save and present the run | A record that can be reopened or attached to a workflow |

Observed code facts and risk interpretations remain distinct. Missing source, an unresolved proxy, a partial compile, or degraded retrieval can limit the conclusion and require manual review.

## Determinant IR: the evidence model

Determinant IR is the evidence layer behind a review. For supported Solidity source, it organizes compiler-derived structure and behavior into facts with source locations. Risk analysis uses those facts to propose findings; the report keeps the observations and their interpretation connected but distinct.

```mermaid
flowchart LR
    source["Supported contract source"] --> facts["Structure and behavior"]
    facts --> ir["Determinant IR: evidence and locations"]
    ir --> analysis["Risk analysis"]
    analysis --> report["Findings and verdict"]
    ir -. evidence link .-> report
    context["Deployment context"] --> scope["Target and coverage"]
    scope --> report
```

For example, the evidence may show that an administrator can change a token's transfer fee and identify the relevant code. A detector can flag the possible risk; a reviewer decides whether that power is acceptable in context. The evidence makes the claim inspectable, but does not itself prove malicious intent or safety. When source or proxy resolution is incomplete, the report should state that limit.

## Where AI helps

Specialist analysis examines behaviors such as trading restrictions, fees, minting, privileged actions, and upgrades. Historical retrieval can supply comparison cases when a relevant corpus is available. AI helps connect signals and draft readable explanations; it cannot turn an unsupported assertion into a code fact.

A pause, blacklist, or transfer control is not automatically malicious. Reviewers need to know what the control permits, who can use it, and how that behavior affects the intended use. Familiar names and templates are clues, not substitutes for inspecting behavior.

Human reviewers remain responsible for accepting, rejecting, or escalating a result under their own policies. The repository includes a separate report review and publication path. Report approval does not imply that every individual finding has been adjudicated or that reviewer feedback has entered a measured evaluation loop.

## Reading a result

| Field | Meaning |
| --- | --- |
| Target identity | Chain, address, source or runtime identity, proxy relationship, and run time when available |
| Verdict | `Safe`, `Suspicious`, or `Risky` as a triage label |
| Findings | Behaviors requiring attention, with evidence locations where available |
| Coverage | Inputs and analysis paths used, plus unresolved limitations |
| Recommendation | Guidance for review or release handling based on the verdict and policy gates |

`Safe` means the applied analysis did not establish a material risk; coverage or other release conditions may still require human review. It does not certify freedom from vulnerabilities. `Suspicious` calls for human inspection. `Risky` calls for the relevant action to be held until the findings are resolved. The recommendation is report text, not a fixed list of listing or investment decisions.

When attaching a result to an external file, record the target identity, run time, verdict, evidence relied on, unresolved limitations, and the decision your team made. An upgrade or material parameter change calls for a new review.

### Example: a listing review

A listing analyst submits a deployed token address. The run identifies the code it can inspect, resolves a supported proxy when possible, and reports a privileged fee control with its source location. The analyst checks whether that control is still reachable, what limits it has, and whether the project's disclosures explain it. The team then records its own decision. If the implementation changes, a new run examines the new target; the earlier report remains a historical record.

## Who uses the record

- **Audit and security teams** triage incoming contracts and prepare evidence for deeper manual work.
- **Listing teams** retain technical risk evidence beside their onboarding decisions.
- **Project teams** check code before deployment and after material changes, then share the result with an independent auditor.
- **Investment and compliance reviewers** use the technical record as one input to their own assessment.

Institutional policy, audit sign-off, and regulatory decisions remain with the responsible people and organizations.

## Scope and development

The underlying product implementation includes a source-based AST and IR pipeline, specialist analysis, risk verdicts, proxy-target resolution for common patterns, saved runs, and report review and publication code. Evaluation and historical-retrieval tooling are also in development. **A capability described here may not be enabled, measured, or available in every hosted deployment.** Retrieval depends on the corpus, proxy resolution on the pattern and chain data, and report detail on the evidence available.

The initial focus for reproducible detection claims is ERC-20 behavior. Broader measured coverage, enterprise controls, external integrations, monitoring, and additional protocol-specific analyses remain development goals. Public accuracy claims need a dated corpus and a published evaluation method.

## How to judge detection claims

An accuracy number without its test set says little about a contract-review product. A useful evaluation should identify the contract types and chain conditions tested, the definition of a true finding, the handling of unavailable source and unresolved proxies, and the version of the analysis used. Recall, false-positive rate, verdict classification, and evidence-location quality answer different questions and should be reported separately.

Historical comparisons can help explain a finding, but they also depend on what the corpus contains. A case retrieved because it looks similar should remain a lead that a reviewer can inspect, not a substitute for evidence from the target contract. Until a benchmark is published with its corpus and date, treat measured detection performance as unpublished.

## Limits

- Bytecode-only and incomplete-source runs provide less detail than a successful source-based analysis.
- Unresolved proxies or missing chain data can prevent identification of all executing logic.
- A permission or restriction does not by itself establish malicious intent; a familiar template can still contain custom behavior.
- Historical similarity is a lead to inspect, not proof of equivalence.
- Detectors can miss novel behavior or produce false positives. Performance figures need a defined corpus, version, and date.
- Smart Agent Detector does not custody assets, pause contracts, block transactions on-chain, or make an institution's decision.

## Contact

For a review or design-partner discussion, contact **SmartFortress Technology Co., Limited** at [smartfortresslab@gmail.com](mailto:smartfortresslab@gmail.com). Include the chain, contract address or source material, and the decision the review should support.

Project website: [smartfortress.tech](https://www.smartfortress.tech/). Ask which analysis modes, evidence fields, and delivery options are available in your deployment.
