# Mergercast Workflow Intelligence V2.0

Baseline: [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows), commit `94007c1445d9258a7da116646b79473e7c7c3282`, preserved at `baseline/upstream-2026-12-15`. No upstream files modified. This catalog is a metadata-derived overlay; not a fork of the n8n engine.

## Inventory

The complete, non-truncated Git tree under `workflows/` contains 2,061 JSON file paths across 188 top-level folders, with 2,061 distinct Git blob IDs. The upstream README advertises 4,343; this snapshot does not substantiate that number. Distinct blobs do not establish semantically distinct automations or valid n8n imports.

| Group | JSON files |
|---|---:|
| Finance & Treasury | 14 |
| Sales & CRM | 41 |
| Marketing & Content | 92 |
| Commerce & Fulfillment | 19 |
| ERP & Supply Chain | 2 |
| People, Time & Projects | 82 |
| Customer Support & Service | 17 |
| Communications & Collaboration | 312 |
| Documents & Knowledge | 146 |
| Data Engineering & Analytics | 179 |
| AI, Agents & Intelligence | 31 |
| IT, DevOps & Security | 98 |
| General Automation & Utilities | 71 |
| API, Events & External Integration | 196 |
| Transformation & Processing Utilities | 358 |
| Scheduling & Workflow Control | 381 |
| Forms, Surveys & Data Capture | 18 |
| Unclassified / Needs Review | 4 |

## Browse

Download and open `index.html` in a local browser (embedded catalog, no server required). Or clone this branch and open `mergercast-v2/index.html`. Search, business group, integration folder, and filename-derived trigger filters are included. Source links pin the original baseline commit. `catalog.json` is machine-readable. All entries are unreviewed and link to original JSON, never automatically import or execute.

## Grouping logic

Single unambiguous filename keyword takes precedence. Generic technical folders may be reassigned when filename integration tokens or keyword hints identify exactly one business group. Ambiguous hints retain folder fallback, with secondary hints recorded. Generic workflows are subdivided into API/events, transformation, scheduling/control, forms, and general utilities. Unknown folders map to review. Every path has one primary group; secondary hints may overlap. Integration folders and trigger labels are metadata hints only. Exact blob identity is tracked; no semantic deduplication. No workflow content was inspected for this release.

## Rebuild

Run `node mergercast-v2/build.mjs` from a clone containing the pinned baseline (Node.js 18+, no dependencies). Generator reads Git tree only. Verify generated counts and original branch hashes. No network, workflow execution, or credentials required.

## Promotion gates (proposed, not implemented)

Unreviewed -> schema validated -> dependency and security reviewed -> sandbox tested -> approved for production. Record provenance/license, node versions, credential placeholders, external destinations, side effects, idempotency, rollback/compensation, human approvals, business owner, tests and audit evidence before activation. n8n engine licensing is separate from this catalog.
