# 2027 update: AI workload risks for cloud migrations

This update extends the existing framework in `docs/THREAT_MODEL.md`, `docs/GATES.md`, `docs/ROLLBACK.md` and `templates/risk-register.csv`. It does not replace them. The classic risks already listed there (data loss during sync, extended downtime past RTO, security gaps in temporary paths, incomplete dependency discovery, skill and staffing shortfalls, and vendor lock surprises) still apply. What changes in 2027 is that many migration waves now also move an AI workload: a model, its training or inference data, and a GPU dependent serving path. Those waves need five additional risk classes, scored and gated the same way as the existing ones.

Scoring convention used below: keep the register format from `templates/risk-register.csv` (likelihood and impact as L, M or H, plus mitigation, owner and status). Add the new rows as R3 to R7 so they sit next to R1 (data loss on cutover) and R2 (DNS cache delays) instead of living in a separate AI only list.

## 1. GPU capacity risk (new register row R3)

Threat model extension: add "GPU quota or instance family unavailable in the target region at cutover" to the threat list in `docs/THREAT_MODEL.md`. Unlike a general purpose VM, a GPU instance family can be present in a region and still be unobtainable on the day, so the existing "incomplete dependency discovery" item does not cover it.

Actions:

- Reserve or confirm quota for the exact GPU instance family, region and zone set at least 30 days before cutover, in the same review window the gates already use for the restore test.
- Load test inference at expected peak plus 50 percent headroom on the target family, not on a smaller substitute, and record tokens per second, p95 latency and GPU memory use in the gate review.
- Name a fallback before go-live: a second region, a second instance family the model has actually been tested on, or a reduced precision build. An untested fallback counts as no fallback.
- Add a gate to `docs/GATES.md`: "GPU capacity confirmed in writing by the cloud provider or by a successful reservation, and fallback family load tested."

Scoring and owner: likelihood M, impact H. Impact is H because there is no partial fix during cutover; without capacity the wave stops or serves at a fraction of demand. Owner: platform lead, with the SRE on-call roster named in the existing gates confirming the fallback region.

SEV linkage: capacity loss that takes inference fully down after cutover is SEV1. Capacity that forces traffic onto the fallback family with p95 latency above the SLO is SEV2. Quota warnings before cutover are a gate failure, not an incident, and they block GO.

## 2. Model and data compliance risk (new register row R4)

Threat model extension: add "model or training data moved across a region, account or vendor boundary without a compliance check" next to the existing "security gap in temporary paths" item. Temporary migration paths are exactly where prompts, fine-tuning files and evaluation sets tend to get copied into scratch buckets with weaker controls.

Actions:

- Inventory every data set the wave moves: training data, fine-tuning files, prompts, cached embeddings, evaluation sets and inference logs. Record source, target region, data class and retention for each one in the gate review.
- Check three things per data set before cutover: licence and provenance for the model weights and the training data, region and residency limits for regulated data, and whether the target service may retain or train on submitted data under its current terms.
- Pin the exact model version, weights checksum and tokenizer or config version in the risk register notes. "Latest model" is not a migration artifact and cannot be rolled back.
- Extend the existing "Security review complete" gate: the review now also signs off model provenance, data residency and log retention for prompts and outputs, because those logs can contain personal data.

Scoring and owner: likelihood M, impact H. A residency or licence failure is usually discovered after the move and can force a delete and re-migration, which is worse than a delayed cutover. Owner: data-eng (the owner already used for R1), with security review as the approver in the gate review.

SEV linkage: regulated data found in a region or log store where it is not allowed is SEV1 and triggers the compliance notification path, not only a technical fix. A missing model licence record with no regulated data involved is SEV3, but it still blocks the next wave until the record is complete.

## 3. AI vendor lock-in (new register row R5)

Threat model extension: the existing list already names "vendor lock surprises". For AI workloads the lock is deeper than a VM contract: proprietary inference APIs, hosted fine-tunes that cannot be exported, vector stores with no bulk export, and provider specific prompt formats all make exit a re-engineering project rather than a re-deployment.

Actions:

- For each AI service in the wave, record an exit test result, not an opinion: can the model weights or fine-tune be exported, can embeddings and the vector index be dumped in an open format, and can prompts be replayed against a second provider without rewriting them.
- Keep an abstraction layer in front of inference calls (one internal API, provider specific code behind it) and store prompts and evaluation sets in the repo or model registry, never only in a vendor console.
- Run the existing evaluation set against one alternate provider or an open weights model once per quarter and file the score delta. If the delta is unknown, treat lock-in impact as H.
- Add a gate item: "Exit path tested for model, vector data and prompts, or a written business acceptance of the lock-in recorded by the business approver named in the gates."

Scoring and owner: likelihood H over a multi-year horizon, impact M for a single wave and H if the workload is customer facing and has no tested alternate. Owner: platform lead, with business approval recorded the same way the existing gates record business approval.

SEV linkage: lock-in is normally a planning risk, not an incident. It becomes SEV2 when a provider outage, price change or service deprecation forces an unplanned exit under time pressure and no tested alternate exists.

## 4. Cost volatility of inference (new register row R6)

Threat model extension: add "per token or per GPU hour cost in the target platform makes the migrated workload uneconomic at real traffic levels". The base framework tells readers to validate against their cost requirements, but a classic migration cost model based on steady VM hours misses inference cost, which scales with traffic, prompt length and retries.

Actions:

- Build the cost model from measured load test traffic, not estimates: cost per 1,000 requests at the observed average and p95 prompt and output lengths, plus retry and fallback traffic.
- Set three budget controls before cutover: an alert at 70 percent of the monthly inference budget, a hard review at 100 percent, and rate limits or a degraded mode (smaller model, shorter context, cached answers) that can be switched on without a deploy.
- Re-check provider pricing and quota terms at the gate review and again 30 days after cutover. Record the unit price used in the model so a later price change is visible as a variance, not a surprise.
- Add cost per request and cost per successful task to the same observability view used for latency and error rate, so the "observability parity" gate covers AI cost signals too.

Scoring and owner: likelihood M, impact M, rising to H if the workload is public facing with no rate limit. Owner: FinOps or the platform lead where there is no FinOps role, with the business approver owning the budget threshold.

SEV linkage: a runaway cost event (looping agent, retry storm or abusive traffic) that burns more than 25 percent of the monthly inference budget in 24 hours is SEV2 and is handled like an incident, with the degraded mode as the first mitigation. A slow drift in unit price is SEV4 and goes to the next gate review, not the on-call.

## 5. Rollback criteria for AI workloads (new register row R7)

`docs/ROLLBACK.md` already requires objective triggers such as error rate above X for Y minutes, checkpoint lag that never reaches 0 by T-0, and a critical dependency unavailable, plus pre-authorized rollback authority. AI workloads need their own objective triggers, written in the same style and decided before cutover:

- Output quality: the pre-cutover evaluation set, run against the target model on a fixed schedule, drops by more than the agreed margin (for example 5 points) against the source model baseline, or the human spot check failure rate doubles.
- Latency and errors: inference error rate above X for Y minutes, or p95 latency above the SLO for 15 minutes, using the same X and Y style as the existing rollback triggers.
- Data and sync: embedding or vector index lag never reaches 0 by T-0, treated exactly like the existing checkpoint lag trigger, or a checksum mismatch on model weights or index files.
- Safety and compliance: any confirmed case of regulated data in prompts or outputs reaching a store or region where it is not allowed, or a guardrail failure on the agreed test set. One confirmed case is enough; do not wait for a rate threshold.
- Cost: sustained cost per 1,000 requests above 150 percent of the load test baseline for 60 minutes with no traffic explanation.

Rollback mechanics specific to AI: keep the source model and its serving path warm until the evaluation and latency triggers have stayed green for the full post-cutover watch window, keep the previous model version and index snapshot restorable (and prove it in the existing "rollback rehearsal done" gate), and make sure a rollback also rolls back prompts, guardrail config and routing weights, not only the model binary. The pre-authorized rollback authority named in `docs/ROLLBACK.md` also covers switching traffic back to the source model; the on-call does not need a separate approval for that switch.

Scoring and owner: likelihood M, impact H. Owner: SRE on-call lead for the wave, with data-eng owning index and data rollback.

SEV linkage: a quality, safety or compliance trigger firing after cutover is SEV1 if users are receiving wrong or disallowed output, and SEV2 if the trigger fires in evaluation before user traffic is affected. Declare the SEV first, then roll back; do not debate the evaluation margin during an active SEV1.

## 6. Updated gates and register rows, ready to copy

Add these rows to `templates/risk-register.csv`:

```csv
R3,GPU capacity unavailable in target region,M,H,reserved quota plus load tested fallback family,platform,open
R4,model or data compliance breach on move,M,H,provenance and residency check plus pinned model version,data-eng,open
R5,AI vendor lock-in with no tested exit,H,M,export test plus abstraction layer and quarterly alternate run,platform,open
R6,inference cost volatility,M,M,measured cost model plus budget alerts and degraded mode,finops,open
R7,AI output quality regression after cutover,M,H,eval set triggers plus warm source model and rehearsed rollback,sre,open
```

Add these rows to the table in `templates/gate-review.md`: GPU capacity confirmed, Model and data compliance signed off, AI exit path tested, Inference budget controls set, AI rollback triggers written and rehearsed.

Review cadence: re-score R3 to R7 at every wave gate review, and retire a row only when its mitigation has been tested, not merely documented. That matches how the rest of this framework treats gates: a restore test counts when it was done in the last 30 days, and a rollback counts when it has been rehearsed.
