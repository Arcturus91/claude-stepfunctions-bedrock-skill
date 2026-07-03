# Payloads, Cost, Lambda & SQS

> Sources: sfn-best-practices.html · choosing-workflow-type.html · lambda best-practices.html ·
> services-sqs-errorhandling.html · dead-letter-queues-alarms-cloudwatch.html (docs.aws.amazon.com)

## 4. Payload & data management

### 4.1 Maximum payload size: 256 KiB

Step Functions enforces a **256 KiB** limit on state input/output. Exceeding it triggers `States.DataLimitExceeded` — a **terminal** error that **cannot** be caught by `States.ALL`.

### 4.2 Use S3 for large payloads

Store the data in S3 and pass the reference between states:

```json
{ "Input": { "bucket": "arn:aws:s3:::my-bucket", "key": "data.json" } }
```

The Lambda reads from S3 instead of receiving the full payload.

### 4.3 Bedrock optimized integration — S3 in/out

With `arn:aws:states:::bedrock:invokeModel` you can use `Input.S3Uri` / `Output.S3Uri` to bypass the 256 KiB limit entirely:

```json
{ "Type": "Task", "Resource": "arn:aws:states:::bedrock:invokeModel",
  "Parameters": { "ModelId": "<model-id>",
    "Input":  { "S3Uri": "s3://bucket/input.json" },
    "Output": { "S3Uri": "s3://bucket/output.json" } } }
```

Relevant when model output can be large (many findings/items per call) — offload to S3 rather than threading it through state I/O.

## 5. Cost optimization

### 5.1 Standard vs Express

| Feature | Standard | Express |
|---|---|---|
| Max duration | 1 year | 5 minutes |
| Semantics | Exactly-once | At-least-once (async) / at-most-once (sync) |
| Pricing | Per state transition | Per execution (duration + memory) |
| History | Built-in (90 days) | CloudWatch Logs only |
| Idempotency | Automatic (same name = same execution) | Not managed — concurrent duplicates possible |

### 5.2 When to use Express

Migrate to Express only if **all** are true:
- Completes within **5 minutes**
- **At-least-once** semantics are acceptable (code is idempotent)
- No `.waitForTaskToken` / `.sync` patterns
- Built-in execution history isn't needed (CloudWatch Logs suffices)

### 5.3 Nest Express within Standard

Keep long-running / human-approval steps in Standard; nest high-frequency idempotent steps as Express child workflows for cost.

### 5.4 Retries cost money

Each retry is a state transition billed at Standard rates. Balance reliability vs cost — don't blindly set `MaxAttempts: 10`.

## 10. Lambda best practices (Step Functions context)

### 10.1 SDK clients outside the handler

```ts
const dynamodb = new DynamoDBClient({});      // reused across warm invocations
const bedrock  = new BedrockRuntimeClient({});
export const handler = async (event) => { /* use clients */ };
```

### 10.2 Write idempotent code

Standard Workflows are exactly-once, but retries mean a Lambda may run multiple times for the same step. Use conditional DynamoDB writes; guard side effects (notifications, S3 writes).

### 10.3 Memory = CPU

Lambda allocates CPU proportional to memory. For Bedrock-calling Lambdas, more memory speeds JSON parsing and image processing. Tune with AWS Lambda Power Tuning (github.com/alexcasalboni/aws-lambda-power-tuning).

### 10.4 Structured JSON logging

```ts
import { Logger } from '@aws-lambda-powertools/logger';
const logger = new Logger({ serviceName: 'inference' });
```

Searchable in CloudWatch Logs Insights; correlation IDs; context enrichment. (Plain `console.log(JSON.stringify({level,...}))` also works if you don't want the dependency.)

### 10.5 CloudWatch metrics & alarms

Don't build metrics from Lambda code — use built-in metrics + alarms: error rate, duration (approaching timeout), concurrent executions (approaching reserved).

### 10.6 Emit custom metrics via EMF

```ts
import { Metrics, MetricUnit } from '@aws-lambda-powertools/metrics';
const metrics = new Metrics({ namespace: 'MyApp', serviceName: 'inference' });
metrics.addMetric('AnalysisTokensUsed', MetricUnit.Count, totalTokens);
metrics.publishStoredMetrics();
```

Use EMF instead of `PutMetricData` API calls in a loop.

## 11. SQS + Lambda queue processing

### 11.1 Partial-batch failure reporting

Enable `ReportBatchItemFailures` so only failed messages return to the queue:

```ts
new SqsEventSource(queue, { batchSize: 5, reportBatchItemFailures: true });
```

```ts
export const handler = async (event: SQSEvent): Promise<SQSBatchResponse> => {
  const batchItemFailures: SQSBatchItemFailure[] = [];
  for (const record of event.Records) {
    try { await processRecord(record); }
    catch { batchItemFailures.push({ itemIdentifier: record.messageId }); }
  }
  return { batchItemFailures };
};
```

### 11.2 DLQ alarm (mandatory)

```ts
new cloudwatch.Alarm(this, 'DLQAlarm', {
  metric: dlq.metricApproximateNumberOfMessagesVisible(),
  threshold: 1, evaluationPeriods: 1,
  comparisonOperator: cloudwatch.ComparisonOperator.GREATER_THAN_OR_EQUAL_TO_THRESHOLD,
  alarmDescription: 'Messages in DLQ — failed jobs need attention',
}).addAlarmAction(new cloudwatch_actions.SnsAction(opsTopic));
```

> If a failure is caught inside the Lambda and rethrown to the SFN `Fail` state, it **never reaches the DLQ**. Add a **log-metric-filter alarm** on a marker you log at that failure point — alarm on the path the failure actually takes.

### 11.3 Visibility-timeout alignment

> "Make sure the function's expected invocation time does not exceed the queue's Visibility Timeout."

Set SQS visibility timeout ≥ (Lambda timeout × 6) to absorb retries. Idempotent execution names (derived from the message's job key) prevent double-processing when a message is redelivered.

## 12. CDK best practices (relevant subset)

### 12.1 Separate stateful and stateless stacks

DynamoDB tables, S3 buckets → a stateful stack with `terminationProtection: true`. Lambdas, API Gateway, Step Functions → a stateless stack that can be destroyed/recreated.

### 12.2 Use L2 constructs and grant methods

```ts
table.grantReadWriteData(lambdaFn);   // least-privilege, CDK-managed
```

Avoid hand-rolled `dynamodb:*` on `*`.

### 12.3 Measure everything

```ts
lambdaFn.metricErrors().createAlarm(this, 'ErrorAlarm', { threshold: 5, evaluationPeriods: 1 });
```

### 12.4 Define removal + retention explicitly

Set `removalPolicy` and Lambda log `retention` on every resource — don't rely on CDK defaults. Capping log retention also avoids over-retaining sensitive request payloads.
