---
name: stepfunctions-bedrock
description: Best practices for AWS Step Functions state machines that orchestrate Amazon Bedrock (or any LLM/AI) calls through Lambda. Use when designing, building, reviewing, or hardening a Step Functions + Bedrock/LLM pipeline — retries with jitter, per-task and state-machine timeouts, Catch/failure paths, DLQ alarms, 256 KiB payload limits, Standard-vs-Express choice, and Bedrock throttling / token-quota tuning. Triggers on Step Functions, state machine, Bedrock, retry / backoff / jitter, ThrottlingException, DLQ, taskTimeout, Express vs Standard, or "make my AI pipeline resilient".
---

# Step Functions + Bedrock — Resilient AI Pipelines

Field-tested guidance for AWS Step Functions state machines that call **Amazon Bedrock** (or any LLM) through **Lambda** tasks. Compiled from official AWS documentation — each reference section cites its source URL. Verify cloud facts against the live AWS docs before you commit a design; this skill is the checklist, not a substitute for the docs.

## When this skill activates

Use it when the user is:
- Designing or building a Step Functions state machine that invokes Bedrock or an LLM through Lambda
- Reviewing or **hardening an existing AI pipeline** for reliability
- Debugging throttling (`ThrottlingException`), timeouts, stuck executions, or a DLQ piling up
- Choosing **Standard vs Express**, tuning **retries / backoff / jitter**, or bounding **cost / token quota**

Announce it: "Using stepfunctions-bedrock to <purpose>."

## The non-negotiables (apply to every SFN + Bedrock pipeline)

1. **A `TimeoutSeconds` on every Task.** The default is `99999999`s (~3 years). Set it to `Lambda timeout + 10–30s` buffer — an independent kill-switch if a Bedrock call stalls mid-stream.
2. **Layered retriers with `JitterStrategy: FULL`.** Separate retriers for Lambda-platform errors, Bedrock throttling/5xx, and Lambda concurrency. Jitter (default is `NONE`) is what stops concurrent executions from thundering-herd-ing the shared Bedrock endpoint. See the canonical config below.
3. **A state-machine-level `timeout`** ≥ the worst-case retry envelope (`Σ task timeouts × (1 + max retries) + buffer`). Runaway executions must not hang for a year.
4. **`Catch` → failure handler → `Fail`.** After retries are exhausted, route to a handler that records the failure **and notifies the consumer/user**. Use `resultPath: $.errorInfo` so the handler still sees the original input. No silent dead-ends.
5. **DLQ + a depth alarm** on the source queue (`maxReceiveCount` → DLQ; CloudWatch alarm `≥1` → SNS). Failed messages must never pile up silently.
6. **Idempotent execution names.** Derive the `StartExecution` name from a stable job key (e.g. `job-${jobId}`) so an at-least-once source (SQS) can't double-process. Handle `ExecutionAlreadyExists` gracefully in the starter.
7. **S3 for payloads > 256 KiB.** State I/O caps at 256 KiB → `States.DataLimitExceeded` (terminal, **not** caught by `States.ALL`). Pass an S3 ARN, or use Bedrock's `Input.S3Uri`/`Output.S3Uri`.
8. **Pick the right workflow type.** Standard by default; Express only if every step is idempotent, the whole run is ≤ 5 min, and no `.waitForTaskToken`/`.sync`. Nest Express inside Standard for the high-frequency idempotent sub-parts.

## Canonical retry configuration (CDK) — copy this

Four retriers, matched top-to-bottom, each with its own independent attempt counter. Set `retryOnServiceExceptions: false` on the task so only these apply.

```ts
import { Duration } from 'aws-cdk-lib';
import * as sfn from 'aws-cdk-lib/aws-stepfunctions';

const lambdaPlatformRetry: sfn.RetryProps = {
  errors: ['Lambda.ServiceException', 'Lambda.AWSLambdaException',
           'Lambda.SdkClientException', 'Lambda.ClientExecutionTimeoutException'],
  interval: Duration.seconds(2), maxAttempts: 6, backoffRate: 2,
  jitterStrategy: sfn.JitterType.FULL,
};
const bedrockThrottleRetry: sfn.RetryProps = {
  errors: ['ThrottlingException', 'ServiceUnavailableException', 'InternalServerException'],
  interval: Duration.seconds(5), maxAttempts: 3, backoffRate: 2,
  maxDelay: Duration.seconds(30), jitterStrategy: sfn.JitterType.FULL,
};
const lambdaConcurrencyRetry: sfn.RetryProps = {
  errors: ['Lambda.TooManyRequestsException'],
  interval: Duration.seconds(10), maxAttempts: 3, backoffRate: 2,
  jitterStrategy: sfn.JitterType.FULL,
};
const timeoutRetry: sfn.RetryProps = {
  errors: ['States.Timeout'], maxAttempts: 1, interval: Duration.seconds(15),
};

// Apply to every Bedrock-calling task:
bedrockTask
  .addRetry(lambdaPlatformRetry)
  .addRetry(bedrockThrottleRetry)
  .addRetry(lambdaConcurrencyRetry)
  .addRetry(timeoutRetry);
```

**How `FULL` jitter behaves:** for retry attempt *n*, Step Functions computes the nominal backoff `min(interval × backoffRate^(n-1), maxDelay)`, then waits a **uniformly random** time in `[0, nominal]`. So many executions that fail at the same instant retry at *different* instants — no re-collision.

## Task & state-machine timeout rules

| Setting | Rule of thumb |
|---|---|
| Task `TimeoutSeconds` | Lambda timeout **+ 10–30s** buffer (cold start + init) |
| State-machine `timeout` | `Σ task timeouts × (1 + max_retries_factor) + buffer` — often ~2.5× nominal run time |
| `HeartbeatSeconds` | Only for `.waitForTaskToken` / Activity workers; must be **<** `TimeoutSeconds` |

## Self-audit checklist — review any SFN + Bedrock pipeline against this

Score each item ✅ / ⚠️ / ❌. Items 1–8 are the ones that actually cause production incidents.

| # | Best practice | How to verify | Why it matters |
|---|---|---|---|
| 1 | Lambda transient-error retriers on every Bedrock task | Retry lists `Lambda.ServiceException` / `AWSLambdaException` / `SdkClientException` / `ClientExecutionTimeoutException` | Lambda throws transient 500s; without this they fail the whole run |
| 2 | `JitterStrategy: FULL` on retries | Not the default `NONE` | Prevents a thundering herd on the shared Bedrock endpoint |
| 3 | Explicit `TimeoutSeconds` on every Task | Not the ~3-year default | Independent kill-switch when a Bedrock call stalls |
| 4 | State-machine `timeout` ≥ worst-case retry envelope | Set on the `StateMachine` construct | Runaway executions can't hang for a year |
| 5 | DLQ + depth alarm on the source queue | `maxReceiveCount` → DLQ, CloudWatch alarm `≥1` → SNS | Failed messages don't accumulate silently |
| 6 | Failure path records + notifies | `Catch` → handler that writes FAILED **and** notifies the consumer | No silent dead-ends |
| 7 | Catch preserves context | `resultPath: $.errorInfo` (or per-stage Catch) | Handler knows *which* stage failed and on *what* input |
| 8 | Terminal-state writes are conditional | `ConditionExpression` guards the status write | A success can't be overwritten by a late-arriving failure |
| 9 | `reportBatchItemFailures` on SQS (batchSize > 1) | Enabled in the event source + returned from handler | One bad message doesn't retry the whole batch |
| 10 | Structured JSON logging | `JSON.stringify({level,...})` or Powertools | Searchable in CloudWatch Logs Insights |
| 11 | Custom metrics via EMF | EMF, not `PutMetricData` in a loop | Token/cost visibility with no extra API cost |
| 12 | `max_tokens` bounded per call | ≈ 1.25× observed p95 output | High `max_tokens` reserves quota up front, cutting concurrency |
| 13 | SDK clients at module scope | Created **outside** the handler | Reused across warm invocations |
| 14 | Idempotent execution names | `StartExecution` name from a stable job key | At-least-once source can't double-process |

> **The one non-obvious observability gap:** if a task catches an error *inside* the Lambda and rethrows to the SFN `Fail` state, that failure **never reaches the SQS DLQ** — so a DLQ-depth alarm stays silent. Add a **log-metric-filter alarm** on a marker string you log at the failure point. *Alarm on the path the failure actually takes, not the one you assume.*

## Deep reference (load on demand)

- **[Retries, error handling & timeouts](references/retries-and-timeouts.md)** — built-in error names, the Retry/Catch fields, multiple-retrier pattern, heartbeats, the 25k event-history quota.
- **[Bedrock integration, throttling & token quota](references/bedrock.md)** — optimized vs Lambda-mediated integration, IAM scoping, prompt-chaining patterns, on-demand tiers, Cross-Region Inference, Provisioned/Batch, `max_tokens` burndown.
- **[Payloads, cost, Lambda & SQS](references/payload-cost-lambda-sqs.md)** — 256 KiB limit + S3 offload, Standard vs Express economics, Lambda best practices, SQS partial-batch + DLQ + visibility-timeout alignment, CDK conventions.
