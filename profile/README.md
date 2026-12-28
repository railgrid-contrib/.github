# Railgrid Contrib

Reference add-ons, blueprints, and community extensions for [Railgrid](https://github.com/railgrid/railgrid).

Railgrid lets every organization shape its own agent-first platform—bringing internal tools, third-party SaaS connectors, and governed AI workflows into isolated workspaces under one control plane, one RBAC model, and one MCP endpoint.

Every repository here is a standalone, runnable Railgrid add-on started from [`railgrid/scaffold-addon`](https://github.com/railgrid/scaffold-addon)—complete with CRDs, watch-driven reconcilers, scoped verbs, federated MCP tools, and native Console pages.

> [!IMPORTANT]
> **Reference & community software — no commercial SLA.**
> Repositories in `railgrid-contrib` are Apache 2.0 reference implementations and community extensions, not commercially supported Railgrid add-ons. Fork them, import them into your Railgrid workspace, and make them your own. For core platform issues or commercial support, see [railgrid/railgrid](https://github.com/railgrid/railgrid) and [railgrid.ai](https://railgrid.ai).

---

## Built with Railgrid

Most add-ons in this organization are **built inside Railgrid itself** using Railgrid's Add-on Projects (`addon`, `addon-database`, and `addon-backend` templates) and the built-in `build-addon` workflow.

Look for the badge on each repository:

![Built with Railgrid](https://img.shields.io/badge/Built%20with-Railgrid-111827?style=flat-square) ![Reference Add-on](https://img.shields.io/badge/Status-Reference%20Blueprint-4B5563?style=flat-square) ![No Commercial SLA](https://img.shields.io/badge/Support-Community%20%2F%20Fork%20%26%20Own-6B7280?style=flat-square)

Each add-on repository includes:
- **`SPEC.md`** — the exact prompt / specification used to generate and iterate on the add-on inside Railgrid.
- **Working Console UI + MCP tools + CRDs** — ready to run live in a workspace.
- **`--mock` / demo mode** (where an external SaaS is involved) — so you can try the full experience in `railgrid local up` without third-party credentials.

---

## Add-on Gallery

### Internal Company Apps
*Zero external SaaS required—examples of replacing spreadsheets, Slack bots, and internal portals with workspace-native add-ons.*

| Add-on | What it does | Template | Key Patterns | Status |
|---|---|---|---|---|
| `addon-rfcs` | Architecture Decision Records & RFCs with review lifecycle and MCP retrieval for coding agents | `addon` | Workflow CRDs, status verbs, MCP search | Planned |
| `addon-access-broker` | Time-bounded JIT access requests with human approval and automatic expiry | `addon` | TTL reconciler, RBAC approval verb | Planned |
| `addon-service-catalog` | Lightweight service catalog, ownership, and scorecards | `addon-backend` | Cross-addon `Uses`, derived Postgres views | Planned |

### Enterprise SaaS & Operations
*Familiar external tools wrapped behind workspace `Secret`s (no API keys on laptops) and human-in-the-loop Console UIs.*

| Add-on | What it does | Template | Key Patterns | Status |
|---|---|---|---|---|
| `addon-stripe-ops` | Subscription/invoice inspector with human-approved refund requests | `addon-database` | Workspace `Secret`, approval-gated verb, mock mode | Planned |
| `addon-oncall` | Incident timeline, escalation verbs, and agent-assisted triage | `addon-backend` | Webhook intake, `Uses` (`edges`, `code`), mock mode | Planned |

### Research, GTM & Creative
*Agent-first workflows beyond infrastructure and engineering.*

| Add-on | What it does | Template | Key Patterns | Status |
|---|---|---|---|---|
| `addon-market-radar` | Tracks competitor changelogs, docs, and RSS feeds with scheduled diff digests | `addon-backend` | Periodic reconciler, Postgres history, scheduled agent | Planned |
| `addon-media-studio` | Team-governed generative image/audio/video studio with prompt lineage and gallery UI | `addon-database` | Blob storage, async job reconciler, gallery UI | Planned |

---

## How to Use an Add-on

Every add-on repository is configured as a standalone Railgrid Add-on Project (1 repo = 1 add-on):

1. **Fork & customize inside Railgrid (recommended):** Click **Use this template** on any `addon-*` repo, import it into your Railgrid workspace as an Add-on Project, and iterate with the live development add-on and Console preview.
2. **Run as a `PlatformAddon`:** Point a `PlatformAddon` (`spec.custom`) at the repository's published image (`ghcr.io/railgrid-contrib/addon-<name>/addon:sha-<commit>`) to try it in your own cluster or `railgrid local up`.
3. **Start from scratch:** Use [`railgrid/scaffold-addon`](https://github.com/railgrid/scaffold-addon) or create a new Add-on Project directly in the Railgrid Console.

---

## Templates & SDK Patterns

| Template | When to start from it |
|---|---|
| **`addon`** | State fits Kubernetes-style workspace objects (KRM), reconcilers, verbs, MCP tools, and Console pages |
| **`addon-database`** | Adds a workspace-scoped Postgres database for history, logs, blobs, or queryable collections |
| **`addon-backend`** | Adds backend HTTP endpoints and background reconcilers that derive queryable state into Postgres |

---

## Links & Community

- **Platform & Docs:** [railgrid.ai](https://railgrid.ai) · [Documentation](https://railgrid.ai/docs/) · [Railgrid Cloud](https://console.railgrid.ai)
- **Core Repo & Scaffold:** [railgrid/railgrid](https://github.com/railgrid/railgrid) · [railgrid/scaffold-addon](https://github.com/railgrid/scaffold-addon)
- **Show what you're building:** [Join the Railgrid Discord](https://discord.gg/aAtDWEAbwD)
