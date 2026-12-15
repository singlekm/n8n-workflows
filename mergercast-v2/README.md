# Mergercast Workflow Intelligence V2.0

Baseline: [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows), commit `94007c1445d9258a7da116646b79473e7c7c3282`, preserved at `baseline/upstream-2026-12-15`. No upstream files modified. This catalog is a metadata-derived overlay; not a fork of the n8n engine.

## Inventory

The complete, non-truncated Git tree under `workflows/` contains 2,061 JSON file paths across 188 top-level folders, with 2,061 distinct Git blob IDs. The upstream README advertises 4,343; this snapshot does not substantiate that number. Distinct blobs do not establish semantically distinct automations or valid n8n imports.

| Group | JSON files |
|---|---:|
| Finance & Treasury | 10 |
| Sales & CRM | 24 |
| Marketing & Content | 59 |
| Commerce & Fulfillment | 17 |
| ERP & Supply Chain | 2 |
| People, Time & Projects | 47 |
| Customer Support & Service | 9 |
| Communications & Collaboration | 202 |
| Documents & Knowledge | 58 |
| Data Engineering & Analytics | 94 |
| AI, Agents & Intelligence | 21 |
| IT, DevOps & Security | 71 |
| Integration & Workflow Utilities | 1442 |
| Unclassified / Needs Review | 5 |

## Browse

Download and open `index.html` in a local browser (embedded catalog, no server required). Or clone this branch and open `mergercast-v2/index.html`. Search, business group, integration folder, and filename-derived trigger filters are included. Source links pin the original baseline commit. `catalog.json` is machine-readable. All entries are unreviewed and link to original JSON, never automatically import or execute.

## Grouping logic

Single unambiguous keyword rule in a filename overrides folder default; multiple hints use folder fallback with all hints retained; unknown folder maps to review. Group labels are provisional discovery aids, not validated business functionality. Every path has one primary group; secondary hints may overlap. Integration folders reflect storage locations, not complete integration inventories. Trigger labels are filename hints only. Exact blob identity is tracked; no semantic deduplication. No workflow content was inspected for this release.

## Rebuild

Run `node mergercast-v2/build.mjs` from a clone containing the pinned baseline (Node.js 18+, no dependencies). Generator reads Git tree only. Verify generated counts and original branch hashes. No network, workflow execution, or credentials required.

## Promotion gates (proposed, not implemented)

Unreviewed -> schema validated -> dependency and security reviewed -> sandbox tested -> approved for production. Record provenance/license, node versions, credential placeholders, external destinations, side effects, idempotency, rollback/compensation, human approvals, business owner, tests and audit evidence before activation. n8n engine licensing is separate from this catalog.
