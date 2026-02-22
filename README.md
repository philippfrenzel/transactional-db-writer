# Transactional DB Writer — Atomarer Schreibvorgang

An [OpenClaw](https://openclaw.com) skill and [ayaiay.org](https://ayaiay.org) pack for the post-consultation persistence pipeline.

## What it does

Executes atomic database writes based on a validated WritePlan. Guarantees transaction safety (all-or-nothing), creates audit logs, and supports rollback on failure.

1. **Pre-Write** — Creates snapshot for rollback, validates plan, checks optimistic locking
2. **Atomarer Schreibvorgang** — Executes all operations as single transaction
3. **Deferred-Verarbeitung** — Stores low-confidence items for future resolution
4. **Audit-Log** — Documents complete write result with retention policy

## Part of the Persistence Pipeline

This skill is part of the 6-skill post-consultation persistence pipeline:

1. **post-consultation-auto-persist** — Orchestrator
2. **financial-state-extractor** — Extract structured data from conversation
3. **db-diff-planner** — Compare extract vs DB, create write plan
4. **consistency-validator** — Cross-dimension validation
5. **transactional-db-writer** — Atomic DB write with audit
6. **user-persistence-confirmation** — User-facing summary

## Installation

### As OpenClaw skill

Copy the `skills/SKILL.md` and `references/` directory into your OpenClaw workspace skills folder, or install via the `.skill` package.

### As ayaiay pack

```bash
ayaiay install philippfrenzel/transactional-db-writer@1.0.0
```

## Files

```
transactional-db-writer/
├── ayaiay.yaml              # Pack manifest
├── README.md
├── skills/
│   └── SKILL.md             # Main skill definition
└── references/
    └── db-security-reference.md
```

## License

MIT
