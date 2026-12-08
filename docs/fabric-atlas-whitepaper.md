---
title: "Fabric Atlas"
subtitle: "Workspace intelligence and governance for Microsoft Fabric"
date: "November 2026"
author: "Fabric Atlas project"
lang: en-GB
---

> This paper documents Fabric Atlas 3.0.14. FGI-MAIN is used as the real
> deployment example. Most figures were captured on 28 October 2026 with
> release 2.6.4; the Atlas Scout and external lineage figures were captured
> with release 2.7. The Atlas Insights figure was captured on 19 November 2026
> with release 3.0.12 over the four FGI workspaces. The 2.8, 2.9 and 3.0
> sections describe the behaviour verified on FGI-MAIN on 18 and 19 November
> 2026.
> Counts and findings describe that workspace at that point in time. They are
> not product defaults, limits or benchmarks.

## Executive summary

Microsoft Fabric brings data engineering, analytics, real-time processing and
business intelligence into one service. The workspace is where teams build and
operate that estate, but the metadata needed to understand it is spread across
item pages, REST APIs, the Power BI scanner, run history, permissions and
definition files.

Fabric Atlas collects that metadata into a Fabric App. It indexes selected
workspaces without copying business data. Users can browse Fabric items,
inspect internal objects, trace lineage, review effective access, compare
validated snapshots and keep operational notes beside the catalog.

Version 2.0 changed how the metadata is collected. Typed Rayfin Functions
own core inventory, definitions, Item Relations, SQL metadata, KQL structure,
source provenance and access-policy evidence. A smaller Python User Data
Function remains only for documented platform gaps: the Power BI admin
scanner, PBIR-Legacy report pages, Kusto live metadata and explicit rollback.

Version 2.6 aligns Atlas with the unified governance model of Fabric and the
OneLake catalog. It adds domain posture, catalog facets, explainable finding
priority, tenant-setting drift, OneLake data access roles, external-share
evidence, incremental synchronization, optional Teams notifications and
reviewed AI description suggestions. Each new signal follows the same rule:
evidence that cannot be collected stays Unknown.

Version 2.7 adds Atlas Scout, a plain-language governance chat over a
published Fabric Data Agent that reads the Atlas SQL database. It also adds
OpenLineage import and export for lineage outside Fabric, a Sync Brief that
summarizes the latest synchronization, and notebook object lineage built from
direct literal table references.

Versions 2.8 and 2.9 add a tenant connection inventory. Atlas reads every
Fabric connection of the tenant with its owners, authentication method and
credential recency, links it to the synchronized items that use it, and checks
a departing person against the owners of every connection.

Version 3.0 runs on the generally available Rayfin 2.0 and adds the
governance signals announced at Microsoft Ignite 2026: sensitivity downgrades
along lineage, dormant data producers, Dataflow Gen1 dataflows to upgrade,
Fabric app default identities, Eventstream topology, policy set rules, Data
Agent telemetry tenant switches, the Sync Brief sent to Teams, a Departure Pack
MCP tool and the Ignite item types. No new table is required: the new evidence
travels in the existing governance evidence and item metadata.

The 3.0 patch releases add two review screens. Atlas Insights is a
charts-only dashboard that adds up posture, findings, items, access, lineage
and jobs across every synchronized workspace, filtered by domain or workspace.
The Retirement radar lists items that deserve a retirement review and shows
the evidence behind each signal, without ever calling an item unused.

The browser coordinates those collectors, isolates item failures, validates
every response and publishes the workspace manifest last. Each selected
workspace has an independent snapshot. A failed refresh in one workspace
cannot replace another workspace's catalog.

Atlas distinguishes observed facts from derived context:

* Atlas snapshot lineage is the trusted source for stored impact analysis.
* Item Relations Preview is an optional Beta view of raw API relationships.
* DAX dependencies are resolved only when a measure or column reference matches
  one synchronized object.
* Access What-if removes recorded grant paths locally. It never changes Fabric
  permissions and never claims to model unavailable restriction layers.
* Missing metadata remains unknown, unsupported, excluded or not applicable.
  It is not silently treated as healthy or compliant.

### What Atlas provides

| Area | Practical outcome |
|---|---|
| Workspace scope | A shared, administrator-selected list of workspaces with independent snapshots and active-workspace switching |
| Atlas Insights | One charts-only dashboard over every synchronized workspace, filtered by domain or workspace, with Unknown evidence hatched rather than counted as zero |
| Catalog | One searchable inventory of Fabric items with type, ownership, health, labels, tags, domain facets, My items scope and Request access links |
| Asset inventory | Relational, semantic, KQL, ontology, graph and Data Agent objects grouped under their parent item |
| Search | One command palette for items, objects, people, jobs and notes, with optional OneLake Catalog Preview integration |
| Lineage | Stable source-to-consumer graphs, object expansion, evidence review and focused impact paths |
| DAX X-Ray | Direct and transitive measure-to-column and measure-to-measure dependencies |
| Governance | Findings with priority and Why panel, domain posture, tenant-setting drift, changes, history, coverage, posture targets, Retirement radar, policy set rules and Data Agent telemetry switches |
| Access review | Effective recorded access, principal and role filters, OneLake data access roles, external shares, local What-if scenarios and departure packs that include connections and Fabric apps |
| Connections | Tenant connection inventory with owners, authentication, credential recency, the items that use each connection and a draft data connection policy |
| Operations | Recent jobs, observed failures, inferred downstream reach, incremental sync, snapshot export, Sync Brief and optional Teams alerts |
| Collaboration | Shared append-only notes attached to a workspace or Fabric item |
| MCP | Optional local read-only tools (12 in 3.0) over validated Atlas snapshots |

## Why a workspace atlas is useful

Fabric already exposes extensive metadata. The difficulty is that a reviewer
must move between several experiences to answer one operational question.

Consider a semantic model change. A reviewer may need to identify:

* the Lakehouse or Warehouse that supplies the model;
* notebooks and pipelines that update the source;
* reports and Data Agents that consume the model;
* measures that reference a changed column;
* people who can edit the model;
* the latest refresh status;
* policy or sensitivity evidence that Fabric exposed;
* workspaces at the other end of a reported relationship.

Each fact may exist, but not in one place and not always at the same point in
time. Atlas treats the selected workspace scope as a versioned metadata graph.
Catalog, lineage, access, governance and operations are different views of the
same validated snapshots.

The snapshot model supports questions that a current-state list cannot answer:

* What changed between two accepted snapshots?
* Did a change introduce a new priority risk?
* Which consumers are reachable from this item?
* Which measures use this selected model column?
* Is an access path inherited, direct or mixed?
* Which evidence was unavailable rather than negative?
* Did another workspace retain its valid snapshot when this refresh failed?

Atlas does not replace Fabric administration, deployment or monitoring tools.
It is a metadata reading and review layer. Links return users to Fabric when a
portal-only control is required.

## Example workspace state

The FGI-MAIN manifest used by the screenshots reports:

| Observed value | Current evidence |
|---|---:|
| Fabric items | 90 |
| Internal objects | 3,069 |
| Atlas lineage links | 82 |
| Principals | 3 |
| Stored access grants | 252 |
| Evaluated principal-item pairs | 270 |
| Recent job runs | 14 |
| Failed recent job runs | 6 |
| Configuration entries | 1,889 |
| Shared team notes | 0 |

FGI, FGI-MAIN, FGI-ORACLE and MSFlix are selected in the shared Atlas scope.
FGI-MAIN is the active workspace in the screenshots. The other workspaces
remain separately addressable. Most pages load them only when a user switches
to them; Atlas Insights reads their latest validated snapshot to add them to
its charts.

## Workspace orientation

### Governance Radar Overview

The Overview is designed for orientation. The Governance Radar is the main
visual, with workspace health and priority signals beside it. The current
snapshot places four of six posture pillars at or above their 70 percent
targets.

![Governance Radar Overview for FGI-MAIN.](fabric-atlas-whitepaper/assets/01-overview.png){ width=100% }

The screenshot reports:

* 90 Fabric items and 3,069 tables, columns and measures;
* 82 lineage links;
* 40 percent health across the five items with assessed health evidence;
* three failing items;
* no detected external or confidential item signal in the current workspace;
* 252 indexed access grants.

The Overview also shows the Fabric domain of the workspace and the largest
posture gap, Sensitivity, 70 points below its target.

Unknown health does not count as failure. Eighty-five items have no assessed
health status and remain visibly separate from healthy, failing and stale
states.

### Item Catalog

The Catalog keeps every item returned by Fabric visible, including types that
do not yet have a dedicated deep collector. Users can switch between cards and
a sortable table, search by name or tag and filter by item family.

![Fabric item Catalog for the active workspace.](fabric-atlas-whitepaper/assets/02-catalog.png){ width=100% }

Groups remain collapsed by default unless the user searches. This keeps a
large workspace readable while preserving access to every item.

### Workspace-wide search

`Ctrl+K` opens a command palette over the active snapshot. The search index
covers workspaces, items, tables, columns, measures, principals, jobs,
configuration and notes.

![A real search for asmdb across items, jobs, tables and columns.](fabric-atlas-whitepaper/assets/03-search-asmdb.png){ width=100% }

The `asmdb` search returns the Workload Hub item, related notebooks,
`asmDBLake`, SQL endpoint metadata, completed and failed notebook runs and
synchronized schema objects. Search results navigate back into the matching Atlas view.

OneLake Catalog Preview can extend the same dialog when the deployment enables
the feature and the API is available. Results outside the selected Atlas scope
open in Fabric instead of being copied into the snapshot.

## Atlas Insights

The pages described so far look at one workspace at a time. Atlas Insights
looks at all of them. It is a charts-only dashboard under Explore, built from
the validated snapshots that Atlas already stores, so nothing extra is
collected and no Power BI report is deployed.

![Atlas Insights over the four FGI workspaces, with Domain and Workspace set to All.](screenshots/atlas-insights-v3.png){ width=100% }

The capture covers FGI-MAIN, FGI, FGI-ORACLE and MSFlix:

| Tile | Value in the capture |
|---|---|
| Governance posture | 62 |
| Open findings | 805, of which 11 critical and 23 high |
| Fabric items | 200 |
| Job success rate | 79% over 104 runs |
| Sensitivity coverage | 0%: none of the 181 items that can carry a label has one |

Health scores 87, Protect 26 and Trust 74 against a target of 70. MSFlix holds
675 of the 805 findings, mostly medium and low. The domain heatmap shows
Protect as the weakest pillar in every domain: 4 in Demo, 49 in FGI and 50 for
workspaces without a domain. Notebooks lead the item types with 51, ahead of
31 SQL endpoints and 20 lakehouses. Of 1,162 recorded grants, 1,141 are Edit
and 21 Owner. Every recorded lineage edge resolves, 89 percent of items have at
least one lineage link, and 37 items are retirement candidates.

### Filters and aggregation

The Domain and Workspace filters start on All, and every chart follows them.
Tiles, posture by pillar, findings and labels by workspace and the domain
heatmap read the compact governance summary stored with each workspace
manifest, so they cost no extra read. The detail charts (items by type,
access, lineage, retirement signals, job runs, owners and the snapshot trend)
need full snapshots. Atlas reads the latest validated snapshot of each
workspace in scope on demand and caches it by snapshot ID, so a new
synchronization replaces it and an unchanged workspace is not read twice. A
workspace without a snapshot is named in the card subtitle, for example
*2 of 3 workspaces with a snapshot*.

The snapshot trend is a sum. At each date, every workspace counts with its
latest snapshot at or before that date, so the total does not dip because two
workspaces synchronized on different days. A workspace joins the sum with its
first validated snapshot, which makes the line step up when a workspace is
synchronized for the first time. From three snapshots, a dashed Projection
extends each series. It is a least-squares straight line, and the legend
labels it as a projection, not a measure.

### Unknown stays visible

A card without data draws a grey ghost of its chart with the reason, such as
*Needs at least two validated snapshots in this period*. A workspace whose
governance summary is missing is hatched and counted as Unknown in the
posture tile; it is never drawn as zero or healthy. Each card links to the
Atlas page behind it, exports its chart as PNG and has a *View data* table,
which is also the text alternative for screen readers.

## Internal asset inventory

### Asset Catalog

The Asset Catalog moves below the item boundary. Items and objects are sorted
alphabetically. Filters separate tables, views, columns, measures and the
specialized object kinds collected from KQL, SQL, ontology, graph and Data
Agent definitions.

![Alphabetized Asset Catalog with all synchronized object kinds.](fabric-atlas-whitepaper/assets/04-asset-catalog.png){ width=100% }

The captured catalog contains 3,042 objects across 56 Fabric items. It includes
generic model tables and columns plus SQL-specific, KQL-specific and definition
objects. Items that support schema collection remain visible even when Fabric
returns no objects.

### Measure metadata and provenance

Measure expressions are retained when Fabric exposes them as semantic model
metadata. Atlas strips comments and string literals before resolving qualified
columns and measures against the synchronized schema.

![Available Beds with its DAX expression and dependency evidence.](fabric-atlas-whitepaper/assets/05-measure-impact.png){ width=100% }

`Available Beds` depends on the `Beds` measure and
`Bed[Current Status]`. Atlas also exposes the unique upstream Lakehouse object
when item lineage and schema identity support that hop. Same-model references
are labelled DAX. Cross-item source hops remain labelled inferred.

Ambiguous references are omitted. Atlas does not create object lineage from
name similarity alone.

## Lineage and impact analysis

### Trusted Atlas graph

The Atlas graph normalizes stored relationships from source to consumer. Its
initial layout is staged from orchestration through storage, endpoints, models
and consumers. The computed layout contains no backward edges in the initial
view.

![HealthcareOperationsModel in focused Atlas impact mode.](fabric-atlas-whitepaper/assets/06-item-lineage.png){ width=100% }

Impact mode removes unrelated components. The selected
`HealthcareOperationsModel` keeps its upstream Lakehouse, the notebooks that
load it two hops away, and its downstream report and Data Agent in view. The inspector reports the complete upstream and
downstream path, not only the lines visible in the current viewport.

Users can move Atlas nodes freely. Reset clears selection, focus, impact,
dragging and Preview expansion, then restores the computed layout.

### Item Relations Preview

Item Relations Preview is a separate graph source. Enabling it replaces Atlas
relationships rather than combining two sources into one graph.

![Item Relations Preview with raw relation labels.](fabric-atlas-whitepaper/assets/07-item-relations-preview.png){ width=100% }

Preview keeps the raw Fabric API `relationType` on each line. The captured
evidence contains 48 drawn relationships across 63 items, five relation types
and one cross-workspace relationship. Observed types include:

* `Association`;
* `CascadeDelete`;
* `Datasource`;
* `Shortcut`;
* `WeakAssociation`.

The status row also reports incomplete or throttled queries. In this capture,
100 item queries completed, 80 failed and the collection stopped early after
throttling. Atlas preserves that boundary instead of presenting the result as a
complete authoritative graph.

### Evidence desk

The Evidence tab lists the relationships behind the current Preview graph. It
shows source, target, raw relation type, workspace boundary and observation
time.

![Evidence desk for Item Relations Preview.](fabric-atlas-whitepaper/assets/08-lineage-evidence.png){ width=100% }

The summary separates drawn lines, item count, relation types and
cross-workspace evidence. A reviewer can search by item, workspace or relation
type without returning to the graph.

### Semantic model X-Ray

X-Ray reads the resolved DAX dependency index for one semantic model. It
supports measure and column search, Depends on or Used by direction, and direct
or transitive depth.

![HealthcareOperationsModel X-Ray for Bed Current Status.](fabric-atlas-whitepaper/assets/09-lineage-xray.png){ width=100% }

The selected model contains 21 tables, 47 measures, 134 columns and 55 resolved
DAX dependencies. No unresolved or cyclic dependency is reported in this
snapshot. Selecting `Bed[Current Status]` highlights three direct consumers:
`Occupied Beds`, `Available Beds` and `Beds In Cleaning`.

X-Ray does not infer report visual usage or runtime query behaviour. It shows
the dependency evidence that was collected from model metadata.

### Object lineage

Object mode expands synchronized tables, columns and measures while retaining
the surrounding item graph.

![Object lineage from Practitioner Care Team to model fields and consumers.](fabric-atlas-whitepaper/assets/10-object-lineage.png){ width=100% }

Connected items use collapsible summary nodes. Selecting an object in another
item switches the active context and rebuilds the graph. Users can pan the
canvas, move boxes and expand or collapse all item groups.

The boundary remains explicit. Atlas can prove that a report consumes a
semantic model without claiming that a particular visual uses a selected
field.

### Exportable impact reports

An item impact report combines upstream, downstream and relationship evidence
from the trusted snapshot.

![Semantic model impact report for HealthcareOperationsModel.](fabric-atlas-whitepaper/assets/11-semantic-model-impact-report.png){ width=100% }

At object level, the Asset Catalog exposes reverse DAX consumers for a selected
column.

![Bed Current Status with three verified DAX consumers.](fabric-atlas-whitepaper/assets/12-model-column-dax-consumer.png){ width=100% }

The object impact dialog can export the same evidence as Markdown. It keeps
verified DAX dependencies separate from inferred cross-item source hops and
Data Agent selected-element evidence.

![Exportable object impact report.](fabric-atlas-whitepaper/assets/13-column-impact-report.png){ width=100% }

This distinction prevents an overclaim. Atlas can identify reports that depend
on a semantic model and measures that depend on a model field. It cannot
currently identify the exact report visual that uses that field.

## Governance and policy evidence

### Findings

Governance findings are reproducible checks over the current validated
snapshot. They cover documentation, sensitivity, access, lineage, operations
and metadata coverage.

![Current governance findings.](fabric-atlas-whitepaper/assets/14-governance-findings.png){ width=100% }

The captured action queue holds 110 findings from six rules, grouped by rule
and ordered by priority: three failing items, six failed jobs, 16 inactive
items and 83 items without a sensitivity label, plus individual findings such
as an endorsed but inactive item and a domain without a workspace.

Findings remain visible until the underlying evidence changes. Personal
acknowledgements and mutes do not hide the finding from other users and do not
alter its raw score.

### Change Center

Change Center compares two validated snapshots across item metadata, schema,
access, sensitivity, lineage and jobs.

![Snapshot comparison in Change Center.](fabric-atlas-whitepaper/assets/15-governance-changes.png){ width=100% }

The captured comparison reports five changes: three updated items and two
tenant settings whose enabled state changed between the two snapshots.

Workspace manifests retain compact trend summaries. Older detailed catalogs
are loaded only when the reviewer selects a comparison, which avoids hydrating
every historical row at startup.

### Metadata coverage

Coverage reports what Atlas collected, excluded, deferred or could not obtain
through a verified public contract.

![Item-family coverage and evidence detail.](fabric-atlas-whitepaper/assets/16-governance-coverage.png){ width=100% }

The captured snapshot covers 20 item families and 37 collected dimensions.
One dimension is adapter-only or deferred, and seven are unsupported. Coverage
keeps catalog, object, lineage, access and operations depth separate for each
item family.

This prevents two different states from being confused:

* Fabric returned the metadata family and the item has no value.
* Fabric did not expose the metadata family through the collection path.

### Posture targets

Atlas scores six pillars independently: documentation, ownership, sensitivity,
access, lineage and operations.

![Four of six posture pillars at target.](fabric-atlas-whitepaper/assets/17-governance-posture.png){ width=100% }

The current scores are:

| Pillar | Score | Target |
|---|---:|---:|
| Documentation | 26% | 70% |
| Ownership | 100% | 70% |
| Sensitivity | 0% | 70% |
| Access | 100% | 70% |
| Lineage | 100% | 70% |
| Operations | 90% | 70% |

Non-applicable evidence is excluded rather than scored as zero. Every pillar
links back to the items and findings behind the score.

The Posture tab opens with the same pillars rolled up per Fabric domain and
mapped to the Microsoft Health, Protect and Trust groups. In this capture the
FGI domain scores 91 percent Health, 49 percent Protect and 74 percent Trust,
with two of three pillar groups at target. Fabric governance signals beside
the Governance Radar report 2 percent endorsed items and 128 of 182 governance-relevant
tenant settings enabled.

### Retirement radar

The Retirement radar tab of Governance Center lists items for a human
retirement review. It combines evidence already in the snapshot. It never
claims that an item is unused or safe to delete, because Atlas does not see
read usage, ad-hoc queries or external tools.

| Signal | Trigger |
|---|---|
| Dormant | `dormant-producer`, `item-inactive` or `endorsed-inactive` fires on the item |
| No downstream consumer | Lakehouse, warehouse, semantic model or database with no recorded downstream item; needs complete lineage |
| Failing runs | At least two collected recent runs, all failed |
| No owner | `missing-owner` fires on the item |
| No trust metadata | Not endorsed, no sensitivity label and no description |
| Duplicate name | Another item of the same type with the same name, ignoring markers such as "(copy)" or "(2)" |

An item is listed with at least two signals, one of which must be Dormant, No
downstream consumer, Failing runs or Duplicate name. Incomplete lineage or job
collection leaves a signal Unknown; it is counted apart and never raised. Each
candidate shows its owner, sensitivity, endorsement, lineage, access and recent
runs. The list filters by signal, item type, owner, signal count and review
state, and exports as CSV or Markdown.

Review state is personal: Follow-up, Reviewed or Muted, applied to one row or
to several checked rows at once. A reviewed candidate reopens when its signals
change. The state reuses the personal finding acknowledgement records, so the
feature needed no new table.

### Policies & AI

Policies & AI lists semantic models, Data Agents, source metadata and
protection evidence without inventing an exposure verdict.

![Policies and AI evidence for FGI-MAIN.](fabric-atlas-whitepaper/assets/18-policies-ai.png){ width=100% }

The captured inventory contains three semantic models and one Data Agent. The
Data Agent has three configured source references and no missing definition.
No sensitivity label is recorded for the displayed assets.

Fabric Policies evaluation is stored separately from recorded grants. If the
collector is off or the tenant contract is unavailable, Atlas labels that
evidence unavailable. Unknown exposure does not mean not exposed, and an
unknown control is not presented as compliant. Since 3.0, the same page shows
the authored rules of each policy set and the Data Agent observability tenant
switches (see [What's new in 3.0](#whats-new-in-3.0)).

## Governance extensions in 2.6

Version 2.6 closes the quick-win gaps identified against the unified
governance experience of Fabric and the OneLake catalog. All additional
evidence comes from one bounded collector, `workspaceCollectGovernance`. Each
section is optional and degrades to Unknown when an API, permission or tenant
contract is unavailable.

### Domains and catalog discovery

| Capability | Behaviour |
|---|---|
| Domain names and posture | Workspaces show their Fabric domain name. Governance aggregates posture and metadata coverage per domain and can filter every view by domain |
| Catalog facets | The Catalog filters by type, owner, endorsement, sensitivity label, domain and tag, with a tag scope selector |
| Search snippets | Workspace search shows a short description excerpt beside each matching item |
| Request access | Items the signed-in user cannot open link to the Fabric request-access flow instead of a dead end |
| Identity sheet | The Catalog item drawer exports a Markdown one-pager with identity, ownership, trust, lineage, access, findings and recent jobs |
| My items | A personal scope filters catalog and findings to items the signed-in user owns |
| Snapshot export | Governance › Export snapshot downloads the active validated snapshot with a fingerprinted manifest for offline review |

### Explainable findings

Every finding carries a deterministic priority score: severity weight ×
impact factor × endorsement factor. The impact factor grows with downstream
items, capped at ten, and certified or promoted items weigh more. The Why panel
shows every input, the evidence identifiers, the downstream items and the
recommendation. Priority orders work; it does not claim business risk.

New rules extend the catalogue:

| Rule | Severity | Trigger |
|---|---|---|
| `workspace-no-admin` | Medium | The complete workspace role collection contains no Admin |
| `domain-default-label-missing` | Medium | An item in a domain with a default sensitivity label has no label |
| `item-inactive` | Low | A non-endorsed item has no recorded activity for `VITE_ATLAS_INACTIVE_DAYS` days, 90 by default |
| `workspace-public-network` | Low | Inbound public access is allowed while the workspace holds Highly Confidential items; never raised when network state is Unknown |
| `external-share-sensitive` | Medium or High | A labelled item is shared with an external principal; High when the label is Highly Confidential |

### Tenant drift and Fabric policies

Atlas stores the tenant settings visible to the collector with each snapshot,
and Change Center reports settings that were added, removed or changed between
snapshots. A Fabric policies card
lists the Fabric governance policies that the preview APIs expose. Enforcement
is shown as Unknown because no public contract confirms evaluation results.
Open in Fabric cards link to the matching Govern and Admin portal pages rather
than reproducing their controls.

### Notifications and AI assistance

Incremental synchronization re-enriches only items whose Fabric modification
date changed and reuses the others; a missing date, a missing previous snapshot
or a schema generation change forces a full run. The run records its mode and
counters. When the `ATLAS_TEAMS_WEBHOOK_URL` secret is set, a Rayfin Function
posts a card to Teams for Critical findings absent from the previous snapshot. When `ATLAS_AI_*` secrets are set, Atlas can
suggest descriptions for undocumented items and tables. Only names, schema and
DAX expressions are sent, capped at 24,000 characters and 50 targets per
request, and every suggestion requires human review before use.

## What's new in 2.7

### Atlas Scout

Atlas Scout lets anyone ask governance questions in plain language. It is a
chat client for a published Fabric Data Agent that reads the Atlas SQL
database, so every answer comes from the same validated snapshots as the rest
of the app. The full page opens from Govern › Atlas Scout, and a floating
Scout bubble is available on every page. The Catalog item drawer has an
**Ask Scout** button that opens the bubble with a question about that item.

![Atlas Scout home with starter questions grouped by Health, Protect, Trust and Ownership.](screenshots/atlas-scout-home-v2.png){ width=100% }

The agent follows the OneLake catalog pillars (Health, Protect, Trust) plus
Ownership. It can build a workspace scorecard, find failures and their blast
radius, list external exposure, measure label and endorsement coverage and
find orphan items. Besides items, runs, findings and access, it reads the
object inventory captured by the sync: tables, columns, measures with their
DAX dependencies, relationships, ontology bindings and object-level lineage,
plus domains, OneLake roles and tenant settings.

Answers are rendered as headings, numbered findings, priority pills, health
gauges and sortable tables, and each answer links to the same response in the
Fabric portal. When an answer contains source and target columns, Scout
draws a lineage graph and highlights broken links and failing items.

![Atlas Scout drawing the downstream lineage of a lakehouse, followed by a prioritized finding.](screenshots/atlas-scout-lineage-v2.png){ width=100% }

Scout shows each step of the run: secure session, understanding, querying the
Atlas store and writing the answer. Stop cancels the agent run. Scout waits up
to five minutes for an answer: an item question runs four or five SQL steps in
sequence, about 30 seconds each.

Since 3.0.13, Scout calls the agent through its MCP endpoint and runs each
question as an MCP task, because Fabric retired the OpenAI Assistants-compatible
endpoint. The MCP endpoint keeps no conversation, so a follow-up question is
sent with the previous question and answer.

The agent reads the Atlas SQL database through its SQL analytics endpoint,
whose collation is case sensitive, unlike the database itself. Since 3.0.14
the agent compares names in lower case, tries each distinctive word and reads
a type word such as "data lake" or "report" as the item type, so "asmdb
datalake" finds the lakehouse `asmDBLake` rather than its SQL endpoint.

![Floating Scout window with suggested questions.](screenshots/atlas-scout-dock-v2.png){ width=80% }

![Floating Scout window showing live progress while the agent queries the store.](screenshots/atlas-scout-dock-progress-v2.png){ width=80% }

The agent definition, instructions, example queries and provisioning script
are versioned in `fabric/data-agent/atlas-scout`. Scout v1 is read-only and
sees every synchronized workspace in the Atlas store, regardless of the user's
workspace roles. First use asks for consent to `DataAgent.Execute.All` unless
an administrator granted it tenant-wide.

### External lineage (OpenLineage)

Atlas imports OpenLineage files (NDJSON or JSON) produced by sources outside
Fabric, such as databases, ETL tools and streams. Datasets whose namespace and
name exactly match a Fabric item are linked automatically; others can be
linked manually to any catalog item. Imports are stored outside the immutable
snapshot as `OpenLineageImport`, `ExternalDataset` and `ExternalLineageEdge`
rows and never keep the raw file.

On Map & lineage, an External lane shows the imported jobs and datasets with
link points on Fabric items. Impact follows the lineage across those link
points, and the impact report lists external upstream and downstream datasets
and the jobs between them. Atlas can also export a workspace's lineage as
static OpenLineage `JobEvent` and `DatasetEvent` records carrying the custom
`fabricAtlas_item` facet.

![Map & lineage with the External lineage lane.](screenshots/external-lineage-map-v2.png){ width=100% }

### Sync Brief

The Sync Brief compares the latest validated snapshot with the previous one.
It lists items added or removed, new external or elevated access, lineage
edges added or removed, jobs that failed or recovered, changed measures and
schema objects, new high-priority findings and the largest downstream impact.
A section without evidence is marked unavailable rather than empty. The brief
exports as Markdown for sharing outside Atlas.

### Notebook object lineage

Notebook Object Lineage shows direct literal table references found in the
notebook definition, with read and write direction. The collector parses the
definition in memory and publishes only bounded object names, operations and
source item IDs. It never stores notebook cells, source code, SQL text,
credentials or dynamically constructed references. When no direct object name
can be resolved, the view falls back to the notebook's verified item-level
dependencies.

## What's new in 2.8 and 2.9

### Tenant connection inventory

Version 2.8 adds a Connections page. Once per synchronization, the
`tenantCollectConnections` Function reads every Fabric connection of the tenant
from the admin connections API (Preview) with the synchronizer's token. Atlas
keeps the name, connector, endpoint without user info, query string or
fragment, authentication method, credential recency and role assignments.
Fabric never returns secrets.

Each connection is linked to the synchronized items that use it through
OneLake shortcuts and mirrored databases, across workspaces. The page has an
ownership view, a Policy readiness view that evaluates a personal draft of the
data connection policies before enforcement, the changes between the last two
inventories and a CSV export. Three entities hold the inventory outside the
workspace snapshots: `ConnectionInventory`, `ConnectionEntry` and
`ConnectionRoleAssignment`.

A Connections finding category flags connections used by synchronized items
that have no active owner (high), a single user as owner (medium) or a gateway
set to `NotEncrypted` (medium). The MCP tool `atlas_get_connection_evidence`
and Atlas Scout read the same tables.

The inventory is readable by every Atlas user, which assumes a dedicated
governance deployment. Restricting it to Atlas administrators is tracked in
issue #98.

### Connections in the departure pack

Version 2.9 checks the departing principal against the owners of every
connection, matched on the Entra object ID or, when Fabric returns it, the user
principal name; never on a display name. A connection that the departure would
leave without an owner while synchronized items use it is an urgent orphan
risk. Personal connections and connections whose roles could not be read are
counted, not guessed.

## What's new in 3.0

### Rayfin 2.0 generally available

Fabric Atlas 3.0 runs on Rayfin 2.0.1. The client is built with explicit data,
functions and browser-session services, and every Rayfin package and the
Functions worker share the same 2.0.x version. The upgrade needs no schema
change. The first synchronization after the upgrade re-reads every item, so
that the new definitions are collected.

### New governance findings

| Rule | Severity | Trigger |
|---|---|---|
| `sensitivity-downgrade` | High or Medium | An item carries a weaker standard label, or none, than its strictest labelled upstream item, up to six lineage hops away. One finding per consumer, with every hop as evidence. Custom labels and uncollected metadata stay Unknown |
| `dormant-producer` | High | An unendorsed or promoted lakehouse, warehouse, semantic model or database has no recorded downstream item and no modification, refresh or job run beyond the inactivity threshold. Needs complete lineage; replaces `item-inactive` on the same item |
| `legacy-dataflow-gen1` | Low or Medium | A dataflow listed by the Power BI scanner but not by the Fabric Items API is a Dataflow Gen1. The finding names the downstream models and reports and points to the generally available upgrade wizard and API |
| `app-default-identity` | High or Medium | A Fabric app runs as the entire tenant (High) or as one person (Medium); disabling that account breaks the app |
| `data-agent-telemetry` | High or Medium | The tenant allows user-level (High) or cross-geo (Medium) Data Agent telemetry while an agent reads Confidential or stricter sources |

None of these rules claims that an item is unused, exposed or exfiltrated.
They report evidence and leave the decision to the owner.

### New evidence

* **Eventstream topology.** The definitions collector reads
  `eventstream.json` and keeps source, stream, operator and destination names
  and types, plus explicit item, workspace and connection identifiers.
  Destinations become lineage edges; connection identifiers join the
  Connections page. Operator expressions, properties, endpoints and keys are
  dropped, and nothing is matched by name.
* **Fabric app identity.** The governance stage reads
  `GET /v1/workspaces/{id}/appBackends` and keeps each app's default identity.
  The Catalog drawer shows it, and the departure pack lists apps that run as
  the departing person.
* **Policy set rules (Preview).** Behind the Fabric policies flag, Atlas reads
  each policy set with `getDefinition?format=Beta`: scope, policy, conditions
  and effects, without descriptions. A definition shows authored rules, not
  enforcement, so activation stays Unknown. The Preview API needs the Atlas
  identity to hold the Contributor role on the workspace that holds the
  policy sets.
* **Data Agent observability.** Policies & AI shows the tenant switches that
  let Data Agents send operational metadata or user-level content to
  Application Insights or Microsoft Foundry, and whether AI data may be
  processed outside the capacity geography. Settings are matched on their exact
  `settingName`; a setting the API does not return stays Unknown.
* **Ignite 2026 item types.** The item family registry lists the 60 documented
  Fabric item types, including PostgreSQL database and Policy set, and marks
  Fabric apps as generally available.

### Sharing and automation

The Sync Brief can be sent to a Teams channel as an Adaptive Card through the
existing `teamsNotify` Function and the `ATLAS_TEAMS_WEBHOOK_URL` secret.
Sections without evidence say Unavailable instead of zero, and the card stays
under 28 KB. The read-only MCP server gains `atlas_get_departure_pack`, which
returns the departure pack for one principal identified by object ID or user
principal name.

### Production hardening

About lists the Fabric app settings to review and the origins Atlas calls:
Entra sign-in, the Fabric API, the Rayfin data and functions host and the
compatibility UDF host. Fabric's tenant setting *Enforce a strict content
security policy for static-hosted Fabric Apps* applies a fixed policy that
cannot be customized; on 18 November 2026 it blocked the Entra token requests
that synchronization needs, so it must stay off for Atlas users.

### Patch releases 3.0.1 to 3.0.14

None of the patch releases changes the schema or the synchronization
generation, so an incremental synchronization is enough after each upgrade.

* **Synchronization.** One MSFlix notebook had 1,001 runs. Reading every page
  of its history exceeded the collector page limit, failed the jobs section
  and left the Health pillar blank. The collector now stops after the three
  most recent runs of each item, which Fabric lists first (3.0.1). A failed
  section reports its real cause instead of an earlier harmless
  `endpoint-unsupported` item (3.0.1 and 3.0.3), and snapshot writes retry
  after a "Failed to fetch" network error. Incremental runs keep the KQL and
  report page coverage recorded when a reused item was collected (3.0.2). A
  full rescan is forced every 60 days instead of every 7 (3.0.4).
* **Retirement radar** (3.0.5 to 3.0.8), described under Governance.
* **Atlas Insights** (3.0.9 to 3.0.12), described in its own chapter. Release
  3.0.12 makes the detail charts add up every workspace in scope instead of
  the active one only.
* **Map minimap** (3.0.9). The viewport rectangle follows zoom and scrolling,
  and a click or drag in the minimap moves the map.
* **Atlas Scout** (3.0.13 and 3.0.14). Fabric retired the OpenAI
  Assistants-compatible endpoint of Data Agents, and every question failed
  with HTTP 410. Scout now calls the agent through its MCP endpoint, described
  under Atlas Scout. Release 3.0.14 makes name lookups case insensitive.

## Access review and departure planning

### Review matrix

Fabric permissions are additive. A workspace role can grant access to every
item while a direct item share adds another path. Atlas calculates the
strongest recorded permission for every reachable principal-item pair.

![Access Review matrix with evidence coverage.](fabric-atlas-whitepaper/assets/19-access-review.png){ width=100% }

The captured workspace contains three resolved principals and 270 recorded
principal-item pairs. Filters cover level, origin, risk flag and evidence
coverage. The matrix can be exported as CSV.

Recorded grants do not prove unrestricted data access. Group membership,
OneLake security, Purview DLP and Fabric Policies are shown as collected,
unavailable, unsupported or not evaluated. Since 2.6, filters also cover
principal type and role, and OneLake data access roles are collected for up
to 40 Lakehouses with direct members and the presence of row-level or
column-level security. Constraint text is never stored and groups are not
expanded.

### Principal-centred review

Principals mode groups the filtered pairs by identity and strongest recorded
permission.

![Access Review grouped by principal.](fabric-atlas-whitepaper/assets/20-access-principals.png){ width=100% }

Personal review decisions are stored per authenticated user. Reviewed,
Accepted and Needs action events do not become a team-wide approval.

### Read-only What-if

What-if removes selected recorded grant paths in memory. It does not call a
Fabric write API.

![A local What-if scenario for HealthcareOperationsModel.](fabric-atlas-whitepaper/assets/21-access-what-if.png){ width=100% }

The selected pair has Owner permission through the workspace Admin role and an
Edit-level direct item share. Excluding workspace-inherited grants lowers the
simulated result to Edit. The panel states that actual access is not evaluated
because restriction and group-membership layers remain outside this
grant-only model.

The scenario can be exported as Markdown or CSV with the evidence boundary
attached.

### Departure packs

A Departure pack combines ownership, effective owner access, sole ownership,
downstream blast radius and reassignment evidence for a person or guest.

![Departure pack for the System Administrator.](fabric-atlas-whitepaper/assets/22-departure-pack.png){ width=100% }

In this capture, six of 90 items have documented ownership evidence for the
System Administrator, all six solely owned. Two semantic models are flagged as
urgent orphan risks because each has two downstream consumers, and 84 items
with direct Owner access are listed for privileged review.

Ownership conclusions require type-specific Fabric metadata. A matching display
name alone is not accepted as proof. If no eligible successor can be supported
by the graph and access evidence, the report states that no candidate was
found.

Exports include reassignment CSV, effective-access CSV and a complete Markdown
pack.

## Operations and workspace context

### Jobs & health

Jobs & health separates observed execution evidence from downstream items
inferred through stored lineage.

![Jobs, operational evidence and monitoring boundaries.](fabric-atlas-whitepaper/assets/23-jobs-health.png){ width=100% }

The captured snapshot contains 14 recent runs: eight successful and six failed,
with an average duration of 3 minutes and 16 seconds. Atlas keeps the three
most recent runs of each item.

Monitoring sources are explicit:

* Fabric job history is collected.
* Workspace monitoring is not collected by Atlas.
* Monitor Hub alerts remain portal-only.
* Fabric App Metrics remain portal-only.

An optional monitoring gap does not invalidate a trusted catalog snapshot.

### Multi-workspace scope

The synchronizer chooses which workspaces belong to the shared Atlas scope.
Unselected discovery results are never stored.

![Multi-workspace discovery and shared scope selection.](fabric-atlas-whitepaper/assets/24-workspace-scope.png){ width=100% }

FGI, FGI-MAIN, FGI-ORACLE and MSFlix are selected. The dialog also shows
unselected workspaces returned by discovery. The active workspace cannot be removed until
the user switches away from it.

Every authenticated app user can read the selected catalog scope. Only the
configured synchronizer can change the shared scope or publish snapshots.

### Synchronization

Each workspace has an independent synchronization state and manifest.

![Synchronization state for the selected workspace scope.](fabric-atlas-whitepaper/assets/25-workspace-sync.png){ width=100% }

The panel shows selected workspaces, snapshot status, manual run history and
schedule state. In this capture a multi-workspace run is in progress: FGI-MAIN
is the first of three workspaces and is 44 percent complete. Each workspace
keeps its last valid snapshot until its own run publishes a new manifest.

Runs can be full or incremental. The last FGI-MAIN incremental run rescanned 13
of 90 items and reused 77 in 12 minutes 43 seconds, against 8 minutes 59
seconds for the preceding full run. A full rescan is forced every 60 days.

Scheduled refresh is disabled. Fabric Apps backend Functions do not expose a
documented timer or unattended trigger, and the collectors need a delegated
identity that Atlas never stores.

### Configuration

Workspace Hub groups synchronized configuration by item and section instead of
showing one unstructured JSON payload.

![Synchronized configuration in Workspace Hub.](fabric-atlas-whitepaper/assets/26-workspace-configuration.png){ width=100% }

Configuration includes bounded schema chunks, endpoint context, definitions
and source provenance. Target URLs, source rows, credentials and executable
source code remain outside the snapshot.

### Team notes

Team notes attach shared operational context to the workspace or a selected
Fabric item. The capture shows the workspace thread before any note is posted.

![Shared team notes in Workspace Hub.](fabric-atlas-whitepaper/assets/27-team-notes.png){ width=100% }

Notes are append-only. Update and delete actions remain unavailable until Atlas
has a reviewed policy and user experience for shared-note editing.

## Architecture and synchronization

Fabric Atlas is a React and Vite application deployed through Rayfin inside the
Fabric portal. Fabric brokered authentication supplies the signed-in Entra
identity.

```mermaid
flowchart LR
  U["Fabric user"] --> P["Fabric portal"]
  P --> A["Fabric Atlas\nReact application"]
  A <--> AUTH["Fabric brokered\nauthentication"]
  A --> C["Browser sync coordinator\nworkspace and item batches"]
  C --> RF["Typed Rayfin Functions\nbounded collectors"]
  C --> PY["Python compatibility UDF\ndocumented gaps only"]
  RF <--> FAPI["Fabric REST and\ndefinition APIs"]
  RF <--> DATA["Read-only SQL and\nKusto metadata endpoints"]
  PY <--> PBI["Power BI admin scanner\nand PBIR-Legacy pages"]
  PY <--> DATA
  RF --> V["Contract validation\nfailure isolation and merge"]
  PY --> V
  V --> R["Rayfin Data API"]
  R --> DB[("Fabric SQL database\nworkspace snapshots and notes")]
  V --> M["Workspace manifest\npublished last"]
  M --> DB

  classDef user fill:#742774,stroke:#742774,color:#ffffff;
  classDef portal fill:#0078d4,stroke:#005a9e,color:#ffffff;
  classDef app fill:#117865,stroke:#0c695a,color:#ffffff;
  classDef auth fill:#f7eff8,stroke:#742774,color:#242424;
  classDef function fill:#eef6fc,stroke:#0078d4,color:#242424;
  classDef api fill:#e3f7ef,stroke:#117865,color:#242424;
  classDef data fill:#fffef5,stroke:#817400,color:#242424;

  class U user;
  class P portal;
  class A,C,V app;
  class AUTH auth;
  class RF,PY function;
  class FAPI,PBI,DATA api;
  class R,DB,M data;
```

### Collector ownership

| Evidence | Primary collection path | Compatibility path |
|---|---|---|
| Workspaces, items, roles and jobs | `workspaceCollectCore` | Explicit Python rollback only |
| Definitions and structural metadata | Rayfin definition, Power BI, KQL and SQL collectors | Semantic-model scanner fallback when a definition is unavailable |
| Lakehouse, Warehouse, SQL Database and Mirrored Database objects | `workspaceCollectSqlMetadata` plus Lakehouse REST | None; missing application-identity coverage stays explicit |
| Shortcuts, mirroring and materialized lake view provenance | `workspaceCollectSourceProvenance` | None |
| Item Relations evidence | `workspaceCollectItemRelations` | None; the API remains Beta and non-authoritative |
| Eventstream and policy set definitions (3.0) | `workspaceCollectDefinitions` | None; policy sets only behind the Fabric policies flag |
| Domains, tags, tenant settings, network, external shares, OneLake roles and app identities | `workspaceCollectGovernance` | None; each section degrades to Unknown |
| Tenant connection inventory (2.8) | `tenantCollectConnections`, once per batch | None; the admin connections API is Preview |
| Access-policy context | `workspaceCollectAccessPolicyEvidence` | Portal-only layers remain unavailable |
| Power BI admin scanner, scanner lineage and Dataflow Gen1 list | Python UDF | Retained until Rayfin 2.0 custom audiences are validated against the Power BI admin scanner |
| PBIR-Legacy report pages | Python UDF | Retained until a supported application-identity path exists |
| Kusto live schema | Python UDF | Retained until Rayfin 2.0 custom audiences are validated against Kusto |

### Why one synchronization can take several minutes

The browser sends bounded collector calls instead of one unbounded function
request. Each call has deadlines, pagination, retries, cancellation and
response-size limits. Item failures are isolated so one optional collector
cannot erase valid metadata from another item.

The browser publishes nothing until every required collector has completed and
the merged snapshot passes validation. Snapshot rows are written with stable
identifiers, so a write that fails with a transient network error is retried
safely before the run is marked failed.

### Immutable snapshots

Child rows are written first. The Workspace manifest is written last. Only that
manifest makes the new snapshot visible.

```mermaid
flowchart LR
  S["Create running\nSyncRun"] --> D["Discover selected\nworkspace scope"]
  D --> B["Run bounded Rayfin\ncollector batches"]
  B --> P["Run exact Python\ncompatibility plan"]
  P --> V{"Required contracts complete\nand item results valid?"}
  V -->|No| F["Mark attempt failed\npreserve active snapshot"]
  V -->|Yes| W["Write snapshot rows\nin bounded batches"]
  W --> R["Read rows back through\nproduction pagination"]
  R --> C{"Counts and identities\nmatch the manifest?"}
  C -->|No| F
  C -->|Yes| T["Mark SyncRun completed"]
  T --> M["Publish workspace\nmanifest last"]
  M --> A["Activate snapshot\nand apply retention"]

  classDef start fill:#742774,stroke:#742774,color:#ffffff;
  classDef process fill:#eef6fc,stroke:#0078d4,color:#242424;
  classDef decision fill:#fffef5,stroke:#817400,color:#242424;
  classDef safe fill:#e3f7ef,stroke:#117865,color:#242424;
  classDef fallback fill:#f7eff8,stroke:#742774,color:#242424;

  class S start;
  class D,B,P,W,R,T,M process;
  class V,C decision;
  class A safe;
  class F fallback;
```

If collection, cancellation, persistence or reconstruction fails, child rows
without a complete manifest remain invisible. Hydration loads the newest
trusted snapshot for that workspace.

### Retention and writer trust

Retention defaults to 12 validated snapshots and can be configured from 2 to
50. Cleanup starts only after the new manifest is published.

Snapshot publication is bound to the configured immutable Entra subject.
Email remains the visible contact and historical writer label, but it is not
the authorization key. Former synchronizers can be retained for historical
reads and controlled cleanup without being allowed to publish.

### Persisted entities

| Entity | Stored purpose |
|---|---|
| Workspace | Workspace-scoped manifest and compact governance summary |
| FabricItem | One row per Fabric item |
| LineageEdge | Directed source-to-consumer dependency |
| Principal | User, group, service principal or guest identity |
| AccessGrant | Workspace or item access evidence |
| JobRun | Recent refresh, pipeline and notebook activity |
| ConfigEntry | Bounded configuration facts, schema chunks and provenance |
| Comment | Shared workspace or item note |
| SyncRun | Running, completed or failed synchronization attempt |
| SavedView | Personal navigation and filter preset |
| AccessReview | Personal decision for one effective access pair |
| AccessReviewEvent | Personal append-only review history |
| FindingAck | Personal Governance Radar acknowledgement or mute |
| GovernancePolicy | Shared posture targets |
| GovernanceException | Shared, time-bounded exception with reason and scope |
| OpenLineageImport | One imported OpenLineage file: name, counts and result |
| ExternalDataset | External dataset, optionally linked to a Fabric item |
| ExternalLineageEdge | External input-to-output edge through a job |
| ConnectionInventory | One tenant connection inventory run, outside workspace snapshots (2.8) |
| ConnectionEntry | One Fabric connection without secrets (2.8) |
| ConnectionRoleAssignment | One role of a principal on a connection (2.8) |

Version 3.0 and its patch releases add no entity. App identities and the
Dataflow Gen1 list travel in the governance evidence of the snapshot;
Eventstream and policy set projections travel in item metadata. Retirement
review state reuses `FindingAck`, and Atlas Insights only reads existing
snapshots.

## Security and data boundaries

### Data Atlas stores

Atlas stores workspace and item identity, documented ownership, descriptions,
labels, tags, object schema, measure expressions, lineage, principals, grants,
job metadata, configuration facts, snapshot summaries, team notes and the
tenant connection inventory (connection identity, endpoint without secrets,
authentication method, recency and roles).

### Data Atlas excludes

| Excluded content | Boundary |
|---|---|
| Table and event rows | Business data is outside the product purpose |
| Data source credentials and connection payloads | Cataloging does not require secrets |
| Power Query and source expressions | Source logic is not copied |
| Notebook source and cells | The item is indexed without copying code |
| Pipeline activities and expressions | The item and exposed lineage are stored, not orchestration source |
| User Data Function source | Functions remain visible as items without copying implementation code |
| KQL rows, query text and policy bodies | Atlas reads structural metadata only |
| Eventstream operator expressions, endpoints and keys | Only node names, types and explicit identifiers are kept |
| Policy set descriptions | Only scope, policy, conditions and effects are kept |
| Mirroring source rows, source database names and target URLs | Only bounded provider, selection and replication context is retained |
| Complete report visual field bindings | The current collection path does not expose them reliably |

Collector output passes through explicit contracts and allowlists before
persistence. Unexpected fields are not serialized by default.

### Authentication and authorization

Fabric brokered authentication runs the app under the signed-in Entra identity.
Collection tokens must match the current Fabric user and tenant.

| State | Read scope | Write scope |
|---|---|---|
| Selected workspace catalog and history | Every authenticated user admitted to the deployed app | Configured synchronizer only |
| Shared team notes | Every authenticated app user | Authenticated author with email and subject binding |
| Saved views | Current user only | Current user only |
| Access review decisions | Current user only | Current user only |
| Governance Radar acknowledgements and mutes | Current user only | Current user only |

The Fabric App audience is the catalog read boundary. Selected workspace
metadata and team notes are shared with that complete audience. Personal review
state remains user-scoped.

### Failure behaviour

Atlas favours explicit failure over success-shaped fallbacks:

* A required contract failure rejects the refresh.
* An incomplete snapshot never becomes active.
* Cancellation before manifest publication keeps the current snapshot.
* One workspace failure cannot invalidate another workspace manifest.
* Malformed workspace IDs, endpoint identities or authoritative lineage fail
  closed.
* Payloads above the configured bounds are rejected before persistence.
* Unknown sensitivity rankings do not create downgrade alerts.
* Ambiguous DAX references and ambiguous principals are omitted.
* Personalization failures do not hide the underlying governance evidence.

### Fabric app hardening

Atlas is itself a Fabric app. About lists the settings an administrator
reviews: a dedicated item identity rather than a personal account or the
entire tenant, Secure Embed limited to the Fabric portal and Teams, and the
synchronizer authority. The strict content security policy tenant setting must
stay off for Atlas users because its fixed policy blocks the Entra token
requests that synchronization needs. The equivalent Atlas policy, with every
origin the app calls, is available for a reverse proxy or a security review.

## Deployment and operating model

### Prerequisites

A live deployment requires:

1. A Microsoft Fabric workspace on supported capacity.
2. Fabric Apps enabled for the relevant tenant users.
3. A Rayfin deployment with Fabric authentication, data, storage, static
   hosting and Functions.
4. An Entra single-page application registration for delegated compatibility
   collection.
5. A Fabric Administrator for the Power BI scanner and its required tenant
   settings.
6. The minimal `atlas_sync_functions` UDF published for retained gaps.
7. One configured synchronization account.

### Deployment flow

The release deployment command is:

```powershell
npx rayfin login --tenant <tenant-id> --select
npx rayfin up --tenant <tenant-id> --workspace-id <workspace-id> --item-name fabric-atlas --yes
```

Rayfin applies the MSSQL schema, deploys typed Functions, publishes the static
app and writes runtime settings. Every Rayfin package and the Functions worker
must stay on the same 2.0.x version. The compatibility UDF must be updated by
round-tripping its complete Fabric definition and replacing only
`function_app.py`; version 3.0 needs that update so the scanner stage reports
Dataflow Gen1.

### First sync and upgrades

The first deployment blocks catalog access until the configured synchronizer
publishes a trusted snapshot. The same gate can reappear when a major or minor
snapshot contract changes.

If another user reaches the gate, Atlas keeps the configured synchronizer
contact visible.

### Routine operation

1. Restrict the Fabric App audience to people allowed to read the selected
   workspace scope.
2. Keep the synchronizer identity and compatibility permissions current.
3. Run synchronization after material workspace changes.
4. Review failed items and optional collector boundaries.
5. Review the Governance Radar and Change Center after a new validated snapshot.
6. Use Coverage before treating a missing value as a governance defect.
7. Rotate the trusted writer explicitly when responsibility changes.

Scheduled and durable unattended refresh remain blocked by platform contracts.
Atlas does not store a delegated user token to work around that limit.

## Fabric item coverage

Atlas always indexes top-level items and registers all 60 documented Fabric
item types (verified on 17 November 2026). Deeper inventory depends on item
type, tenant settings and the endpoints Fabric exposes.

| Fabric element | Current depth | Important boundary |
|---|---|---|
| Lakehouse | Item metadata, tables, columns, SQL endpoint context, shortcuts, materialized lake views and lineage | Schema-enabled variants use SQL endpoint metadata when the legacy tables route returns HTTP 400 |
| Warehouse | Item metadata, SQL tables, views, columns, access, lineage and jobs | SQL endpoint visibility is required for deep structure |
| SQL Database | Item metadata, schemas, tables, views, columns, access, lineage and jobs | Read-only fixed catalog queries only |
| Mirrored Database | Item metadata, provider, selected source context, replication state, SQL tables, views and columns | Source rows, source database names and replication contents are not read |
| SQL endpoint | Item identity, read-only catalog and storage-to-model bridge | The generated endpoint remains distinct from its parent store |
| Semantic Model | Tables, columns, measures, descriptions, hidden flags, DAX and object dependencies | Ambiguous references are discarded |
| Report | Item metadata, bound model, documented owner and pages | PBIR-Legacy pages use compatibility; visual field bindings are not claimed |
| Notebook | Item metadata, lineage, access and recent runs | Source code and cells are not read |
| Data Pipeline | Item metadata, lineage, access and recent runs | Activities and expressions are not copied |
| Dataflow and Datamart | Item metadata, owner and official upstream IDs; Dataflow Gen1 identified when the scanner lists it and the Items API does not | Query content is not copied |
| Eventstream | Source, stream, operator and destination names and types; lineage to destination items | Operator expressions, properties, endpoints and keys are not copied |
| Eventhouse and KQL Database | Tables, columns, functions, parameters, materialized views, lineage, access and jobs | Business rows, query text and policy bodies are not copied |
| Ontology | Entities, properties, relationships, bindings and contextualizations | Document and resource-link payloads are excluded |
| Graph Model | Node types, edge types, properties and source mappings | Graph instances and filter values are excluded |
| Data Agent | Draft and published sources plus selected elements | Instructions, few-shots and prompts are excluded |
| Fabric App, AppBackend and User Data Function | Top-level identity, exposed relationships and the app default identity | Internal service inventory, function source, block state, CSP and Secure Embed are not exposed by the API |
| Policy set | Authored rules behind the Fabric policies flag | Activation and evaluation results are not exposed |
| PostgreSQL database | Top-level identity | Schemas and tables stay Deferred until a read-only catalog stage is reviewed |
| OneLake shortcut | Name, path, target type and bounded target identity | Target URLs, buckets, subpaths and target columns are not stored |

## Read-only Atlas MCP

Atlas includes an optional local stdio MCP server for deterministic,
read-only access to validated Atlas evidence. It runs on the MCP client machine,
not as a Rayfin Function or permanent Fabric backend service.

The twelve tools in 3.0 cover:

* workspace scope and snapshot provenance;
* catalog search;
* item impact and lineage evidence;
* access evidence;
* connection evidence;
* operational incidents;
* snapshot comparison;
* governance findings with priority;
* validated snapshot export;
* the departure pack for one principal, matched on object ID or user
  principal name only.

The server is disabled by default. Activation requires a dedicated public
client, delegated `Item.Execute.All`, a reviewed external Entra exchange
configuration and live validation under the target Conditional Access policy.
No MCP tool changes Fabric permissions or Atlas data.

## Open source implementation

Fabric Atlas is MIT licensed. The About page exposes the product version,
build identifier, source repository, release history and clone command.

| Repository area | Responsibility |
|---|---|
| `src/App.tsx` | Application shell, active workspace and hash navigation |
| `src/atlas/model.ts` | Shared UI data model |
| `src/atlas/store.tsx` | Hydration, workspace switching, synchronization and notes |
| `src/atlas/browser-collector-sync.ts` | Browser-serialized Rayfin collection and compatibility planning |
| `src/atlas/live-sync.ts` | Snapshot contracts, compatibility UDF invocation and merge logic |
| `src/atlas/scout.ts` | Atlas Scout client for the published Fabric Data Agent |
| `src/atlas/openlineage.ts` | OpenLineage import, export and external-lineage linking |
| `src/atlas/sync-brief.ts` | Latest-sync summary and Markdown export |
| `src/atlas/item-passport.ts` | Item identity sheet export and the Ask Scout item question |
| `src/atlas/governance.ts` | Governance rules, including the 3.0 rules |
| `src/atlas/retirement-radar.ts` | Retirement candidates, signals and profile |
| `src/atlas/insights.ts` and `src/atlas/insight-snapshots.ts` | Atlas Insights aggregates and on-demand snapshot reads |
| `src/atlas/data-agent-telemetry.ts` | Data Agent observability tenant switches |
| `src/atlas/csp.ts` | Origin inventory and production hardening checklist |
| `src/atlas/connections.ts` | Tenant connection inventory and usage |
| `src/atlas/backend.ts` | Workspace-scoped persistence and trusted snapshot loading |
| `src/atlas/lineage.ts` | Lineage normalization, traversal and layout |
| `src/atlas/item-relations-evidence.ts` | Preview contracts and relation semantics |
| `src/atlas/source-provenance-snapshot.ts` | Shortcut, mirroring and materialized lake view projection |
| `src/mcp/` and `src/atlas/mcp/` | Local read-only MCP transport and tools |
| `rayfin/functions/` | Typed metadata collectors and durable-execution probes |
| `rayfin/data/` | Persisted entities and row policies |
| `fabric/udf/atlas_sync_functions/` | Minimal Python compatibility collector and rollback |
| `fabric/data-agent/atlas-scout/` | Atlas Scout agent definition and provisioning script |

The repository validates release changes with:

```powershell
npm run typecheck
npm test
npm run lint
npm run build
```

## Current limits

| Area | Current state | Required next contract |
|---|---|---|
| Scheduled synchronization | Disabled | Supported unattended trigger and identity for every required API |
| Durable server execution | Additive commands and checkpoints exist as a fail-closed probe | Distributed claim or transaction primitive plus browser-closure recovery |
| Python compatibility | Limited to Power BI scanner, PBIR-Legacy pages, Kusto live metadata and rollback | A deployed probe proving Rayfin 2.0 custom audiences for Power BI and Kusto |
| Atlas MCP | Implemented and disabled by default | Public client, delegated permission, reviewed exchange and live validation |
| OneLake security | Data access roles, direct members and RLS/CLS presence for up to 40 Lakehouses | Group expansion and constraint evaluation APIs |
| Purview DLP and Fabric policies | Purview shown as unavailable; policy set rules read with a Preview API behind a flag, activation Unknown | Public read APIs for policy activation and evaluation results |
| Connections | Inventory readable by every Atlas user; usage covers shortcuts and mirroring only | Administrator-only reading, pipeline and Dataflow connection parsing |
| Strict content security policy | Fabric's fixed policy blocks Atlas sign-in tokens | A customizable policy or an allowance for Entra token requests |
| Report visual usage | Not collected | Supported report definition path with sensitivity and permission handling |
| Shared actions and notifications | Optional Teams alert for new Critical findings and the Sync Brief; no shared assignments | Reviewed ownership model for shared actions |
| Atlas Scout scope | Read-only, but every agent user sees every synchronized workspace | Row-level filtering or per-workspace scope in the Atlas SQL database |
| Posture reporting outside Atlas | Atlas Insights covers the dashboard inside the app, with PNG and data-table export per chart; no Power BI (PBIP) template | Reviewed report template fed by the published snapshot, if teams need the charts outside Atlas |

## Conclusion

Fabric Atlas gives a Fabric team one consistent metadata system for selected
workspaces. The same validated evidence supports catalog search, lineage,
Preview review, DAX X-Ray, access analysis, governance, the cross-workspace
Insights dashboard, operations and team context.

Its boundaries are part of the product. Atlas does not copy business rows,
source code, prompts or credentials. It does not turn missing metadata into a
positive control, and it does not claim report field usage that the current
APIs do not expose.

Within those limits, Atlas answers four recurring questions:

1. What exists across the selected workspaces?
2. How are items and internal objects connected?
3. What changed, failed or lacks evidence?
4. Who can reach an item, and which recorded path grants that access?

## Appendix A: figure index

| Figure | Subject |
|---:|---|
| 1 | Governance Radar Overview |
| 2 | Item Catalog |
| 3 | Workspace-wide search for `asmdb` |
| 4 | Atlas Insights across four workspaces |
| 5 | Asset Catalog |
| 6 | Measure expression and dependency evidence |
| 7 | Atlas item lineage |
| 8 | Item Relations Preview |
| 9 | Lineage Evidence |
| 10 | Semantic model X-Ray |
| 11 | Object lineage |
| 12 | Semantic model impact report |
| 13 | Model column DAX consumers |
| 14 | Object impact report |
| 15 | Governance findings |
| 16 | Change Center |
| 17 | Metadata coverage |
| 18 | Governance posture |
| 19 | Policies & AI |
| 20 | Atlas Scout home |
| 21 | Atlas Scout lineage answer |
| 22 | Floating Scout with suggested questions |
| 23 | Floating Scout live progress |
| 24 | External lineage lane on the Map |
| 25 | Access Review matrix |
| 26 | Principal-centred review |
| 27 | Read-only access What-if |
| 28 | Departure pack |
| 29 | Jobs & health |
| 30 | Multi-workspace scope |
| 31 | Synchronization |
| 32 | Configuration |
| 33 | Team notes |
| 34 | Architecture and metadata flow |
| 35 | Immutable snapshot lifecycle |

## Appendix B: glossary

| Term | Meaning in Fabric Atlas |
|---|---|
| Active workspace | Workspace whose latest trusted snapshot drives the current page |
| Atlas snapshot | Stored, validated and manifest-backed workspace evidence |
| Capability | Evidence that a metadata family was collected, unavailable, unsupported or not applicable |
| Consumer | Item or object that depends on the selected source |
| DAX edge | Dependency resolved from one model expression to a synchronized object |
| Effective recorded access | Strongest permission produced by the recorded workspace and item grant paths |
| Finding | Reproducible governance check over synchronized evidence |
| Inferred object hop | Cross-item source connection supported by item lineage and one unique schema match |
| Item Relations Preview | Beta graph built from raw Fabric Item Relations responses |
| Governance Radar occurrence | New priority finding or risky change in the latest adjacent snapshot pair |
| Reachable pair | Principal and item combination with recorded effective access |
| Trusted writer | Configured immutable Entra subject allowed to publish and prune snapshots |
| What-if | Local simulation that excludes recorded grant paths without changing Fabric |
| Dataflow Gen1 | Dataflow listed by the Power BI scanner but not by the Fabric Items API |
| Dormant producer | Data store or model with no recorded consumer and no activity beyond the inactivity threshold |
| Policy set | Fabric item that holds authored policy rules for a tenant or capacity scope |
| Sensitivity downgrade | Consumer whose label is weaker than its strictest labelled upstream item |
| Atlas Insights | Charts-only dashboard that adds up the validated snapshots of every workspace in the selected scope |
| Projection | Dashed least-squares extension of a trend series, shown from three snapshots and never presented as a measure |
| Retirement candidate | Item with at least two retirement signals, listed for human review only |

## References

* Fabric Atlas source: <https://github.com/fredgis/FabricAtlas>
* Fabric Atlas releases: <https://github.com/fredgis/FabricAtlas/releases>
* Rayfin source: <https://github.com/microsoft/rayfin>
* Microsoft Fabric documentation: <https://learn.microsoft.com/fabric/>
* Eventstream definition: <https://learn.microsoft.com/rest/api/fabric/articles/item-management/definitions/eventstream-definition>
* List App Backends: <https://learn.microsoft.com/rest/api/fabric/appbackend/items/list-app-backends>
* Get Policy Set Definition: <https://learn.microsoft.com/rest/api/fabric/policyset/items/get-policy-set-definition>
* Content security policy for Fabric apps: <https://learn.microsoft.com/fabric/apps/content-security-policy>
