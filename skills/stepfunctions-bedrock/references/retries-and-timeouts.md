# Retries, Error Handling & Timeouts

> Source: https://docs.aws.amazon.com/step-functions/latest/dg/sfn-best-practices.html
> Source: https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html

## 1. General best practices

### 1.1 Use timeouts on every Task state

Without `TimeoutSeconds`, a Task defaults to `99999999`s (~3 years). If a downstream service hangs, the execution is stuck indefinitely.

```json
{ "Type": "Task", "Resource": "arn:aws:lambda:...", "TimeoutSeconds": 300, "Next": "NextState" }
```

**Rule:** every `Task` MUST have an explicit `TimeoutSeconds` = expected execution time + buffer.

### 1.2 Handle transient Lambda service exceptions

Lambda can throw transient 500s. Always add a dedicated retrier for Lambda platform errors:

```json
"Retry": [{
  "ErrorEquals": ["Lambda.ClientExecutionTimeoutException", "Lambda.ServiceException",
                  "Lambda.AWSLambdaException", "Lambda.SdkClientException"],
  "IntervalSeconds": 2, "MaxAttempts": 6, "BackoffRate": 2
}]
```

Other error types worth handling: `Lambda.Unknown` (unhandled runtime errors), `Lambda.TooManyRequestsException` (concurrency exceeded), `Sandbox.Timedout` (newer-runtime timeout), `States.TaskFailed` (wildcard for any task failure except `States.Timeout`).

### 1.3 Use `States.ALL` as a final catch-all

`States.ALL` matches any known error **except** `States.DataLimitExceeded` and `States.Runtime`. It must appear **alone and last** in the Retry/Catch array.

```json
"Retry": [ { "ErrorEquals": ["States.Timeout"], "MaxAttempts": 0 }, { "ErrorEquals": ["States.ALL"] } ]
```

### 1.4 Avoid the 25,000 event-history quota

Standard Workflows cap at 25,000 execution-history events. For long/large workflows:
- Use a **Distributed Map** (each iteration gets its own history).
- Chain new executions via `StartExecution` from a Task.
- Use a continuation Lambda to start the next execution.

### 1.5 Tag state machines and activities

Tags drive cost allocation, access control, and operational visibility.

## 2. Error handling & retries

### 2.1 Built-in error names

| Error | Meaning |
|---|---|
| `States.ALL` | Wildcard — any error (alone, last). Excludes DataLimitExceeded + Runtime |
| `States.TaskFailed` | Wildcard for task failures (excludes `States.Timeout`) |
| `States.Timeout` | Task exceeded `TimeoutSeconds` or missed a heartbeat |
| `States.HeartbeatTimeout` | Missed heartbeat |
| `States.Permissions` | Insufficient privileges to run the task |
| `States.DataLimitExceeded` | Payload > 256 KiB — **terminal**, not caught by `States.ALL` |
| `States.Runtime` | Runtime error (e.g. bad JSONPath) — not retriable, not caught by `States.ALL` |

### 2.2 Retry field configuration

```json
"Retry": [{ "ErrorEquals": ["ThrottlingException"], "IntervalSeconds": 5,
  "MaxAttempts": 3, "BackoffRate": 2.0, "MaxDelaySeconds": 60, "JitterStrategy": "FULL" }]
```

| Field | Default | Description |
|---|---|---|
| `ErrorEquals` | required | Error names to match |
| `IntervalSeconds` | 1 | Wait before first retry |
| `MaxAttempts` | 3 | Max retries (0 = never); this is *retries*, not total attempts |
| `BackoffRate` | 2.0 | Multiplier per retry |
| `MaxDelaySeconds` | none | Cap on interval growth |
| `JitterStrategy` | `NONE` | `FULL` randomizes the wait to `[0, computed_delay]` — **prevents thundering herd** |

`FULL` jitter is critical for multi-model/LLM pipelines where many executions may retry the same endpoint simultaneously.

### 2.3 Catch field (fallback states)

```json
"Catch": [{ "ErrorEquals": ["States.ALL"], "ResultPath": "$.errorInfo", "Next": "HandleFailure" }]
```

- `ResultPath: "$.errorInfo"` **preserves the original input** and appends the error — the failure handler receives both the error AND the original job identifiers.
- Without `ResultPath`, the error output **replaces** the entire state input (you lose the job context).

### 2.4 Retry + Catch ordering

Step Functions tries **all applicable retriers first**; only after retries are exhausted does it evaluate `Catch`. Use Retry for transient errors, Catch for permanent failures.

### 2.5 Multiple-retrier pattern (recommended)

Separate retriers per error category, each with its own strategy and **independent attempt counter**:

```json
"Retry": [
  { "ErrorEquals": ["Lambda.ServiceException","Lambda.AWSLambdaException","Lambda.SdkClientException"],
    "IntervalSeconds": 2, "MaxAttempts": 6, "BackoffRate": 2, "JitterStrategy": "FULL" },
  { "ErrorEquals": ["ThrottlingException","ServiceUnavailableException"],
    "IntervalSeconds": 5, "MaxAttempts": 4, "BackoffRate": 2, "MaxDelaySeconds": 30, "JitterStrategy": "FULL" },
  { "ErrorEquals": ["States.Timeout"], "MaxAttempts": 1, "IntervalSeconds": 10 }
]
```

Retriers are matched **top-to-bottom**; the first `ErrorEquals` that matches owns the error and counts independently.

## 3. Timeouts & stuck executions

### 3.1 State-machine-level timeout

```ts
new sfn.StateMachine(this, 'Pipeline', { timeout: cdk.Duration.minutes(20), /* ... */ });
```

**Formula:** `Σ(task timeouts) × (1 + max retries per task) + buffer`. For a 3-stage pipeline with 2 retries each, allow ≥ 3× nominal run time.

### 3.2 Task-level timeout (defense in depth)

Every Task should carry `TimeoutSeconds` **independent** of the Lambda function timeout — if the Lambda hangs on a network call (e.g. a Bedrock streaming stall), Step Functions can kill the task on its own.

**Guideline:** Task `TimeoutSeconds` = Lambda timeout **+ 10–30s** (cold start + init).

### 3.3 Heartbeats for long-running tasks

For `.waitForTaskToken` or Activity workers, use `HeartbeatSeconds`:

```json
{ "Type": "Task", "Resource": "arn:aws:states:::sqs:sendMessage.waitForTaskToken",
  "HeartbeatSeconds": 600, "TimeoutSeconds": 3600 }
```

`HeartbeatSeconds` must be **<** `TimeoutSeconds`. A missed heartbeat fails with `States.HeartbeatTimeout`, which you can catch/retry separately from a full timeout.
