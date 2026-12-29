# Railgrid Contrib

Reference add-ons, blueprints, and community extensions for [Railgrid](https://github.com/railgrid/railgrid).

Railgrid lets every organization shape its own agent-first platform—bringing internal tools, third-party SaaS connectors, wholesale standalone engines, and governed AI workflows into isolated workspaces under one control plane, one RBAC model, and one MCP endpoint.

Every repository here is a standalone, runnable Railgrid add-on started from [`railgrid/scaffold-addon`](https://github.com/railgrid/scaffold-addon)—complete with CRDs, watch-driven reconcilers, workspace-isolated Postgres (`FORCE ROW LEVEL SECURITY`), scoped verbs, federated MCP tools, and native Violet Circuit Console pages.

> [!IMPORTANT]
> **Reference & community software — no commercial SLA.**
> Repositories in `railgrid-contrib` are Apache 2.0 reference implementations and community extensions, not commercially supported Railgrid add-ons. Most repositories are currently in **Private preview** while the catalog is finalized. For core platform issues or commercial support, see [railgrid/railgrid](https://github.com/railgrid/railgrid) and [railgrid.ai](https://railgrid.ai).

---

## Taxonomy: SaaS Killer vs SaaS Bridge

| Category | Definition | External Credentials Required? |
|---|---|---|
| **SaaS Killer** | Wholesale standalone engines built natively on Railgrid CRDs, workspace Postgres RLS, reconcilers, Console UI, and MCP tools—replacing third-party SaaS tools outright. | **No** (zero external SaaS keys) |
| **SaaS Bridge** | Connectors & operational wrappers around existing external SaaS APIs, keeping credentials safely inside workspace `Secret`s with human-in-the-loop approvals and mock/demo modes. | Optional (demo/mock mode included) |

---

## Built with Railgrid

Every add-on in this organization includes:
- **Cluster-scoped CRDs & watch-driven reconcilers** with finalizer cleanup and exact integer-math status rollups.
- **Forced workspace-level Postgres RLS** (`workspace text NOT NULL` + `railgrid_workspace` policy) verified against a real non-superuser Postgres role with `-race`.
- **RBAC-gated verbs, read endpoints, and MCP tools** (`call.Allowed` on every handler).
- **Native Violet Circuit Console UI** (Light & Dark themes, verified via Playwright across `1440x900` and `1280x800`).

![Built with Railgrid](https://img.shields.io/badge/Built%20with-Railgrid-111827?style=flat-square) ![Reference Add-on](https://img.shields.io/badge/Status-Reference%20Blueprint-4B5563?style=flat-square) ![No Commercial SLA](https://img.shields.io/badge/Support-Community%20%2F%20Fork%20%26%20Own-6B7280?style=flat-square)

---

## Add-on Catalog (35 Reference Add-ons)

### SaaS Killers — Wholesale Standalone Engines (28 repos)
*Zero external SaaS dependencies or API keys required. Drop into a workspace and replace the underlying SaaS tool wholesale.*

#### Wave 4 — Revenue, Support & Reliability
| Add-on | Replaces | What it does | Status |
|---|---|---|---|
| `addon-crm` | HubSpot / Attio | Accounts, contacts, deals, Kanban pipeline, weighted forecast & activity timeline *(live in `railgrid-dev`)* | Private preview |
| `addon-helpdesk` | Zendesk / Intercom | Ticket queue, SLA timers, macros, internal notes, canned replies & CSAT tracking *(live in `railgrid-dev`)* | Private preview |
| `addon-statuspage` | Statuspage.io / Instatus | Service components, incident updates, maintenance windows & subscriber notifications | Private preview |
| `addon-feedback-board` | Canny / Linear Asks | Feature requests, upvotes, duplicate merging, roadmap states & release linking | Private preview |
| `addon-uptime` | BetterStack / Pingdom | Probe definitions, uptime history, response-time percentiles & alert windows | Private preview |

#### Wave 5 — Operations, Finance & Growth
| Add-on | Replaces | What it does | Status |
|---|---|---|---|
| `addon-forms` | Typeform / Tally | Drag-free form builder, conditional fields, submission ledger & summary analytics | Private preview |
| `addon-expenses` | Expensify / Ramp | Expense reports, policy violation rules, approval workflows & integer-cents reimbursement ledger | Private preview |
| `addon-contracts` | DocuSign / Ironclad | Contract lifecycle, signature audit trail with SHA-256 tamper chain & renewal alerts | Private preview |
| `addon-experiments` | Statsig / Optimizely | Feature experiments, SHA-256 deterministic bucketing, z-test/Wald CI & SRM detection | Private preview |
| `addon-go-links` | Golinks.io / Trotto | Internal shortlinks, collections, click analytics & safe redirect validation | Private preview |

#### Wave 6 — Alignment, Knowledge & Workflow
| Add-on | Replaces | What it does | Status |
|---|---|---|---|
| `addon-changelog` | Beamer / Headway | Release notes, categorized feed, draft/publish lifecycle & reader reactions | Private preview |
| `addon-okrs` | Lattice / Ally | Cycles, nested objectives & key results, weighted `big.Int` rollups & expected-pace tracking | Private preview |
| `addon-wiki` | Notion / Confluence | Spaces, versioned docs, `tsvector` + GIN full-text search, backlinks & LCS line diffs | Private preview |
| `addon-surveys` | Delighted / Typeform NPS | NPS/CSAT/CES campaigns, histogram, segment breakdowns, theme tags & RFC-4180 CSV export | Private preview |
| `addon-approvals` | Internal Slack Approvals | Multi-stage quorum approval engine, duplicate-vote rejection, SLA breach watch & audit log | Private preview |
| `addon-scheduler` | Calendly / Cal.com | Availability schedules, IANA timezone slot generation, buffers & advisory-lock double-booking prevention | Private preview |

#### Wave 7 — Back-Office, IT, People & Operations
| Add-on | Replaces | What it does | Status |
|---|---|---|---|
| `addon-invoicing` | Stripe Invoicing / QuickBooks | Customer accounts, integer-cents invoices, half-up tax, partial payments & A/R aging buckets | Private preview |
| `addon-assets` | Snipe-IT / Kandji / Torii | Hardware & SaaS license inventory, `big.Int` straight-line depreciation, seat capacity locks & warranty watch | Private preview |
| `addon-runbooks` | FireHydrant / PagerDuty Process | Interactive step-by-step runbook execution console, approval gates, rollback notes & SLA variance | Private preview |
| `addon-standups` | Geekbot / Range | Async team check-ins, IANA TZ streaks, mood trends, blocker radar & Markdown/CSV digests | Private preview |
| `addon-vendors` | Vanta Vendor Risk / Tropic | SaaS vendor spend rollups, deterministic 0–100 risk score, SOC2/DPA watchlist & security assessments | Private preview |
| `addon-onboarding` | Rippling / Enboarder | Employee & customer onboarding playbooks, phased checklists, overdue radar & cross-journey task queue | Private preview |
| `addon-recruiting` | Greenhouse / Ashby | Job openings, candidate pipeline funnel, stage stepper & duplicate-guarded structured scorecards | Private preview |
| `addon-timeoff` | Gusto / BambooHR / Calamari | Leave policies, integer-hour balances, immutable ledger, overlap/overdraft guards & team OOO calendar | Private preview |

#### Earlier Platform-Agnostic Standalone Add-ons (Waves 2–3)
| Add-on | What it does | Status |
|---|---|---|
| `addon-analytics` | Platform-agnostic event ingestion, funnels, retention cohorts & queryable rollups | Private preview |
| `addon-observability` | Structured logs, metrics & alert triage without tying to a single APM vendor | Private preview |
| `addon-webhook-router` | Inbound webhook verification, routing rules, retry queue & delivery inspection | Private preview |
| `addon-error-triage` | Exception grouping, fingerprint deduplication, regression watch & assignment workflows | Private preview |

---

### SaaS Bridges & Reference Operational Add-ons (7 repos)
*Platform wrappers, governance primitives, and external system bridges (with mock/demo modes where external systems apply).*

| Add-on | Category | What it does | Status |
|---|---|---|---|
| `addon-k8s-access` | Governance Bridge | Time-bounded JIT Kubernetes access requests with human approval & automatic expiry *(live in `railgrid-dev`)* | Private preview |
| `addon-stripe-ops` | SaaS Bridge | Subscription/invoice inspector with human-approved refund workflows *(live in `railgrid-dev`)* | Private preview |
| `addon-market-radar` | Research Agent | Competitor changelog, docs & RSS tracker with diff history *(live in `railgrid-dev`)* | Private preview |
| `addon-flags` | DevOps Engine | Feature flag registry, targeting rules & staged rollout tracking | Private preview |
| `addon-cert-watch` | Security Bridge | TLS certificate expiry monitoring, chain inspection & renewal alerts | Private preview |
| `addon-release-gates` | Delivery Governance | Change-freeze windows, pre-release checklists & promotion gates | Private preview |
| `addon-oncall` | Incident Bridge | On-call schedules, escalation policies, shifts & incident handoffs | Private preview |

---

## How to Use an Add-on

Every add-on repository is configured as a standalone Railgrid Add-on Project (1 repo = 1 add-on):

1. **Fork & customize inside Railgrid (recommended):** Import any `addon-*` repo into your Railgrid workspace as an Add-on Project and iterate with the live development add-on and Console preview.
2. **Run as a `PlatformAddon`:** Point a `PlatformAddon` (`spec.custom`) at the repository's published image (`ghcr.io/railgrid-contrib/addon-<name>/addon:sha-<commit>`) in your own cluster or `railgrid local up`.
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
