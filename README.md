# Step Functions + Bedrock — Claude Code Skill

A [Claude Code](https://claude.com/claude-code) skill with field-tested best practices for **AWS Step Functions** state machines that orchestrate **Amazon Bedrock** (or any LLM) calls through **Lambda**.

It activates automatically when you're designing, building, reviewing, or **hardening** a Step Functions + Bedrock/LLM pipeline — and it ships a copy-paste retry configuration plus a **14-item self-audit checklist** you can score any pipeline against.

Compiled from official AWS documentation — every reference section cites its source URL.

## What's inside

```
skills/stepfunctions-bedrock/
├── SKILL.md                              # router: the non-negotiables, canonical CDK retry config, self-audit checklist
└── references/
    ├── retries-and-timeouts.md           # built-in error names, Retry/Catch fields, heartbeats, 25k history quota
    ├── bedrock.md                        # optimized vs Lambda-mediated integration, IAM scoping, throttling tiers, token burndown
    └── payload-cost-lambda-sqs.md        # 256 KiB/S3 offload, Standard vs Express, Lambda/SQS/CDK conventions
```

`SKILL.md` is a lightweight router; the `references/*.md` files are loaded on demand, so the skill stays cheap until you need the depth.

## Topics covered

- **Resilience** — layered retriers (Lambda-platform, Bedrock throttling, concurrency, timeout) with **FULL jitter**; per-task and state-machine timeouts; `Catch → failure handler → Fail`; idempotent execution names.
- **Bedrock** — optimized (`bedrock:invokeModel`) vs Lambda-mediated integration; least-privilege IAM; prompt-chaining patterns; on-demand tiers; Cross-Region Inference; Provisioned/Batch; `max_tokens` burndown.
- **Payloads & cost** — the 256 KiB state limit + S3 offload; Standard-vs-Express economics.
- **Lambda / SQS / CDK** — module-scope clients, structured logging, EMF metrics; partial-batch failures, DLQ + depth alarms, visibility-timeout alignment; stateful/stateless stack separation.
- **Self-audit checklist** — 14 items to score any Step Functions + Bedrock pipeline, with *how to verify* and *why it matters*.

## Install

```text
/plugin marketplace add Arcturus91/claude-stepfunctions-bedrock-skill
/plugin install stepfunctions-bedrock@stepfunctions-bedrock-skill
```

The skill then activates on cues like: *Step Functions, state machine, Bedrock, retry / backoff / jitter, `ThrottlingException`, DLQ, `taskTimeout`, Express vs Standard,* or *"make my AI pipeline resilient."*

## Notes

- This is guidance, not a substitute for the AWS docs — verify capacity/quota numbers against your account and region before committing a design.
- Contributions welcome via PR.

## License

MIT © Arturo Barrantes Vasquez. See [LICENSE](LICENSE).
