# Bedrock — Integration, Throttling & Token Quota

> Source: https://docs.aws.amazon.com/step-functions/latest/dg/connect-bedrock.html
> Source: https://docs.aws.amazon.com/bedrock/latest/userguide/troubleshooting-api-error-codes.html
> Source: https://docs.aws.amazon.com/bedrock/latest/userguide/capacity-limits-cost-optimization.html
> Source: https://docs.aws.amazon.com/bedrock/latest/userguide/quotas-token-burndown.html

## 6. Step Functions + Bedrock integration patterns

### 6.1 Two integration approaches

**A. Optimized Bedrock integration (direct).**

```json
{ "Type": "Task", "Resource": "arn:aws:states:::bedrock:invokeModel",
  "Parameters": { "ModelId": "<model-id>", "Body": { "prompt": "..." }, "ContentType": "application/json" } }
```

- **Pros:** no Lambda cold start; built-in S3 Input/Output for large payloads; SFN calls Bedrock directly.
- **Cons:** limited to `InvokeModel` (no `Converse`); no custom pre/post-processing; no multi-model orchestration inside one step.

**B. Lambda-mediated (most common for real pipelines).**

```json
{ "Type": "Task", "Resource": "arn:aws:lambda:...:function:my-inference-fn", "TimeoutSeconds": 200 }
```

- **Pros:** full control over the Bedrock API (`Converse`, `InvokeModel`, multi-turn); custom pre-processing (image fetch, prompt build); custom post-processing (parse, validate, score); **multi-model orchestration** in one Lambda (e.g. a validation model → a classification model → an arbitration model, plus an external LLM for review).
- **Cons:** Lambda cold start + timeout management; Bedrock errors handled in code; payload flows through Lambda memory.

**Choose B** when any step needs custom orchestration or multi-model logic. Choose A for a single, side-effect-free `InvokeModel` call where you want to skip Lambda entirely.

### 6.2 IAM least-privilege for Bedrock

Scope `bedrock:InvokeModel` to specific model ARNs, never wildcards:

```json
{ "Effect": "Allow", "Action": ["bedrock:InvokeModel"],
  "Resource": ["arn:aws:bedrock:us-east-1::foundation-model/<model-id>"] }
```

If you pin a model to an immutable snapshot for reproducibility, IAM-lock the task to only that model ARN so a rolling alias can't be substituted silently.

### 6.3 Prompt-chaining patterns

- **Sequential chain** — output of one model feeds the next (e.g. classify → arbitrate).
- **Parallel chain** — multiple prompts at once via a `Parallel` state.
- **Iterative processing** — a `Map` state for batch/per-item work.
- **Human-in-the-loop** — `.waitForTaskToken` for review/approval.

Reference architectures: https://github.com/aws-samples/amazon-bedrock-serverless-prompt-chaining

## 7. Bedrock retry strategy

### 7.1 Error types & retry recommendations

| HTTP | Error | Retryable? | AWS recommendation |
|---|---|---|---|
| 429 | `ThrottlingException` | Yes | Exponential backoff + jitter; check quotas; consider Provisioned Throughput |
| 500 | `InternalFailure` / `InternalServerException` | Yes | Backoff + jitter; contact Support if persistent |
| 503 | `ServiceUnavailableException` | Yes | Backoff + jitter; consider Cross-Region Inference / another region |
| 408 | Connection timeout | Yes | TCP keep-alive; check VPC/NAT idle timeout (350s) |

For all retryable Bedrock errors AWS explicitly recommends: exponential backoff, **random jitter (`FULL`)**, and Cross-Region Inference as a fallback for persistent 503s.

### 7.2 Two layers of retries

**Layer 1 — Step Functions retriers** (handle Lambda platform + bubbled-up Bedrock errors): see `SKILL.md` canonical config.

**Layer 2 — In-Lambda SDK retries** (handle transient 429/503 within a single invocation):

```ts
const client = new BedrockRuntimeClient({ maxAttempts: 3 /* SDK adaptive/standard retry with backoff */ });
```

### 7.3 Error propagation

Design the Lambda to **throw named errors** that map to Step Functions retriers:

```ts
try {
  await bedrockClient.send(invokeCommand);
} catch (error) {
  if (error.name === 'ThrottlingException') throw error;   // let the SFN retrier handle it
  throw new Error(`BedrockError: ${error.message}`);        // non-retryable → different handling
}
```

Application errors surface to SFN as the thrown error name; Lambda-platform failures surface as `Lambda.*` names.

## 8. Bedrock throttling & capacity management

### 8.1 On-demand tiers (indicative)

| Tier | RPM | TPM | Throttling risk | Use |
|---|---|---|---|---|
| Flex | 10–100 | 5K–50K | High | Dev/test |
| Standard | 100–500 | 50K–150K | Medium | Production |
| Priority | 500–1000+ | 150K–300K+ | Low | Critical apps |

> Verify current numbers against the AWS console/quotas for your account and region — tiers change.

### 8.2 Capacity strategies

| Strategy | When |
|---|---|
| Standard On-Demand | Default |
| **Cross-Region Inference** | Auto-failover for 503s; inference profiles route to less-busy regions |
| Provisioned Throughput | Consistent high volume (> ~40% of on-demand cost baseline) |
| Batch Inference | Non-time-sensitive bulk (~50% savings, 24h window) |

### 8.3 Multi-model pipeline throttling

When a pipeline calls several Bedrock models sequentially, **each model has independent quotas** — a throttle on one doesn't affect others. But:

- Concurrent executions multiply load: 10 concurrent runs × 3 models = 30 Bedrock calls.
- Use `JitterStrategy: FULL` to spread retries across time.
- Monitor the `ThrottledCount` CloudWatch metric per model.
- Consider staggering execution starts (SQS batching window) during peak load.
- If a per-item loop inside a Lambda calls Bedrock, that loop is serial by RPM — the state-machine's `Map` `maxConcurrency` governs *items*, not the inner per-call rate.

## 9. Token-quota optimization

### 9.1 How token quotas work

At request start, Bedrock deducts `Input tokens + max_tokens (from your request)`. At the end it adjusts to `Input tokens + CacheWriteInputTokens + (Output tokens × burndown rate)`.

**Key insight:** setting `max_tokens` too high reserves quota you won't use, reducing concurrent-request capacity.

### 9.2 Optimizing `max_tokens`

| Bad | Good |
|---|---|
| `max_tokens: 32000` (blanket high) | `max_tokens: 2048` (based on observed output) |
| Initial deduction ~35K | Initial deduction ~5K |
| Fewer concurrent requests | More concurrent requests |

**Action:** monitor `OutputTokenCount`; set `max_tokens ≈ 1.25 × observed p95` output size.

### 9.3 Burndown rates

Output tokens consume quota at a model-specific multiplier (e.g. several ×). 1,000 output tokens may consume several thousand from the TPM quota — factor this into capacity planning for multi-step pipelines.
