# VoxCommerce

**VoxCommerce** is an independent, multi-tenant B2B SaaS **AI Voice Commerce Verification & Action Engine** being built for the **Twilio Voice AI Hackathon — Track 1: *The Voice AI Agent***.

It verifies and manages Cash-on-Delivery (COD) orders through natural, real-time AI phone conversations powered by **Twilio ConversationRelay** and **Google Gemini**, with every business mutation validated and atomically audited by a deterministic backend Policy & Action Executor.

> **Current Phase:** Architecture (`Proposed` — awaiting human review and approval before development planning and implementation).

## Repository Contents

This repository is the **complete, independently usable VoxCommerce project** (application source code will live here alongside canonical project documentation):

- [`VOXCOMMERCE_ARCHITECTURE.md`](VOXCOMMERCE_ARCHITECTURE.md) — Canonical system architecture (v1.2.0, `Proposed`)
- [`docs/architecture/decisions/`](docs/architecture/decisions/) — Architecture Decision Records (ADRs 001–006, all `Proposed`):
  - [ADR-001: Twilio ConversationRelay as Primary Voice Layer](docs/architecture/decisions/ADR-001-twilio-conversationrelay.md)
  - [ADR-002: Gemini Orchestration, Concurrency Cancellation & Action Boundary](docs/architecture/decisions/ADR-002-gemini-orchestration-and-action-boundary.md)
  - [ADR-003: TypeScript Modular Monolith Backend Architecture](docs/architecture/decisions/ADR-003-backend-and-modular-monolith.md)
  - [ADR-004: MongoDB Atlas Multi-Tenant Data Model, Transactions & Audit](docs/architecture/decisions/ADR-004-mongodb-atlas-tenant-scoped-data-model.md)
  - [ADR-005: Background Processing — Upstash QStash vs BullMQ on Redis](docs/architecture/decisions/ADR-005-background-processing-qstash-vs-bullmq.md)
  - [ADR-006: Render Always-On Deployment & WebSocket Reliability](docs/architecture/decisions/ADR-006-render-deployment-topology.md)
- [`LICENSE`](LICENSE) — MIT License

*Planned (not yet created):* `VOXCOMMERCE_DEVELOPMENT_PLAN.md`, `VOXCOMMERCE_AGENT_GUIDELINES.md`, `VOXCOMMERCE_FEATURE_LIST.md`, and `security-checklist.md`.

## Companion Documentation Repository

A documentation-only mirror exists separately at:

- **https://github.com/abdulbasithibnhanifa/voxcommerce-docs**

### Documentation Authority

- **Authoritative (Canonical) Source:** This repository (`abdulbasithibnhanifa/voxcommerce`). Architecture, ADRs, planning docs, and application code evolve together in one review lifecycle.
- **Mirror (Documentation-Only):** `abdulbasithibnhanifa/voxcommerce-docs`. Contains **only** sanitized project documentation — never application source code, `node_modules`, build artifacts, `.env` files, credentials, or private/unrelated repository content.

### Synchronization & Drift Check Procedure

Both repositories use **identical relative paths** (`VOXCOMMERCE_ARCHITECTURE.md` and `docs/architecture/decisions/ADR-*.md`) so internal links stay valid in both repos and drift can be checked directly by hash comparison.

Assume both repositories are cloned as siblings:

- `..\VoxCommerce` (this repository)
- `..\voxcommerce-docs` (documentation-only mirror)

**1. Check for drift (read-only SHA-256 comparison — run from `VoxCommerce/`):**

```powershell
$files = @(
  "VOXCOMMERCE_ARCHITECTURE.md",
  "docs\architecture\decisions\ADR-001-twilio-conversationrelay.md",
  "docs\architecture\decisions\ADR-002-gemini-orchestration-and-action-boundary.md",
  "docs\architecture\decisions\ADR-003-backend-and-modular-monolith.md",
  "docs\architecture\decisions\ADR-004-mongodb-atlas-tenant-scoped-data-model.md",
  "docs\architecture\decisions\ADR-005-background-processing-qstash-vs-bullmq.md",
  "docs\architecture\decisions\ADR-006-render-deployment-topology.md",
  "LICENSE"
)
foreach ($f in $files) {
  $hA = (Get-FileHash ".\$f" -Algorithm SHA256).Hash
  $hB = (Get-FileHash "..\voxcommerce-docs\$f" -Algorithm SHA256).Hash
  if ($hA -eq $hB) { Write-Host "OK     $f" } else { Write-Host "DRIFT  $f" }
}
```

**2. Sync canonical docs from main repo → docs mirror (never overwrite uncommitted work silently):**

1. Run `git status` in both repositories and confirm there are no unreviewed edits in `voxcommerce-docs`.
2. Review diffs (`git diff --no-index ..\voxcommerce-docs\<file> .\$file`) before copying.
3. Copy only approved documentation files (never copy `.env*`, secrets, build outputs, source code, or unrelated/internal reports).
4. Re-run the SHA-256 check above — all files must report `OK`.
5. Commit and push changes explicitly after human review (keeping main and docs repos synchronized on the same documentation change).

## License

MIT — see [`LICENSE`](LICENSE).
