# Reporting contract

> **In short:** everything needed to install, call, extend, substitute and verify `@nuxt-layers/reporting`. Reporting lets authorised people and services define, run, view, export and distribute qualified reports from source-owned facts without taking ownership of those facts.

| Status | Value |
|---|---|
| Contract version | 1.0.0-target |
| Kind | Target contract: the interface to build |
| Implementation | Not implemented |
| Release | Not released |
| Verification | Not verified |

"Must" states a requirement on the implementation or on a host. Terms: a **source** publishes facts; a **definition** says how to report them; a **run** is one execution of a published definition; a **result** is its derived output; a **plan** schedules computation or delivery. Documents named by entry name are listed in [RESOURCES.md](RESOURCES.md).

**Contents:** [Install](#install) · [Settings](#settings) · [Host passes](#host-passes) · [Client and server functions](#client-and-server-functions) · [Permissions](#permissions) · [Screens](#screens) · [Headless surface](#headless-surface) · [You will hit this](#you-will-hit-this) · [Behaviour](#behaviour) · [Errors](#errors) · [Security and information ownership](#security-and-information-ownership) · [Relationships](#relationships-with-other-artefacts) · [Compatibility](#compatibility-and-versioning) · [Test substitutes](#test-substitutes) · [Acceptance](#acceptance)

## Purpose and boundary

**Reporting owns:** definitions and revisions, curated templates, measures as declared by sources, source bindings, runs, derived results, saved views, exports, plans, occurrences, deliveries, dispositions and committed Reporting events.

**Reporting never:** changes source records or establishes their success; approves or certifies outcomes; decides entitlement; assesses charges; produces accounting statements; accepts SQL, free formulas, user code or user-authored joins; combines facts from different sources; benchmarks across tenants; holds evidence, diagnostics, documents rendering, transport or procedure state that belong to Audit, Logging, Export, delivery providers or Workflow.

**Initial release:** on-demand, single-source reports and curated templates producing counts, totals, grouped measures, trends, tables and charts, usable headlessly. Deferred execution, scheduled distribution, retained exports, formatted documents, external BI, search, cache and screens are separately enabled features.

## Install

| Item | Value |
|---|---|
| Package | `@nuxt-layers/reporting` |
| Runtime | Node 26, server only for all authoritative code |
| Database | PostgreSQL 18, schema `reporting`, owned by Reporting |
| Nuxt | Optional; add `@nuxt-layers/reporting/nuxt` to `extends` for HTTP routes, composable and screens |
| Library dependencies | Error Normalisation (catalogue and projection); Clock (server clock instance) |

| Export | Contains |
|---|---|
| `@nuxt-layers/reporting` | `composeReporting`, `provideReporting`, `useReportingService`, `migrateReporting` |
| `@nuxt-layers/reporting/contracts` | All types, the source port, permission, event, error, diagnostic, audit and settings definitions. No runtime effects, safe to import anywhere |
| `@nuxt-layers/reporting/http` | `createReportingHandler` for hosts not using the Nuxt layer |
| `@nuxt-layers/reporting/testing` | [Test substitutes](#test-substitutes). Never imported by production code |
| `@nuxt-layers/reporting/nuxt` | Nuxt layer |

```ts
export function composeReporting(options: ReportingOptions): Reporting
export function migrateReporting(migrationPool: PgPool): Promise<{ applied: string[] }>
export function provideReporting(reporting: Reporting): void   // once per server
export function useReportingService(): Reporting               // throws if not provided
export function createReportingHandler(reporting: Reporting): (event: unknown) => Promise<unknown>
```

Order: run `migrateReporting` with a migration-only role; call `composeReporting` with a runtime role that has no DDL; call `provideReporting`. `composeReporting` validates options, ports, settings, feature prerequisites and source declarations and throws `ReportingConfigurationError { code, field }` rather than start unsafely. Database migration and resource reachability are reported by readiness; until ready every operation answers `reporting.store-unavailable`.

## Settings

Keys are `reporting.<suffix>`. A host either passes immutable deployment values or a Configuration-backed resolver (feature `managed-settings`). Precedence: locked deployment value, then authorised effective scoped value, then default. A tenant may narrow but never raise an installation ceiling or weaker a security floor. Groups may override only `locale`, `zone`, and stricter freshness or retention; a person may change only `locale`, `zone` and presentation defaults. An invalid or unobtainable mandatory snapshot refuses the affected operation. Admitted work keeps its settings revision; current stricter ceilings and security still apply before commitment or release. Reporting provides no settings editor.

| Suffix | Default | Bounds |
|---|---|---|
| `enabled-features` | none (headless manual) | set of `deferred`, `scheduled`, `retained-export`, `document-export`, `distribution`, `external-bi`, `search`, `cache`, `presentation`, `managed-settings` |
| `source-bindings` | none; required to run | registered `sourceId/projectionId@contractVersion` values |
| `formats` | `csv,json` | `pdf,docx,odt,xlsx,ods,pptx,odp,html` need `document-export` |
| `channels` | `in-app` when distributing | `email`, `approved-integration` need a provider and policy |
| `locale` | `en-GB` | BCP 47 |
| `zone` | `UTC` | IANA zone supported by Clock |
| `max-page-size` | 200 | 1–200; page size defaults to min(50, this) |
| `max-source-batch` | 1000 | 1–5000 facts |
| `max-measures`, `max-dimensions`, `max-filters`, `max-parameter-values` | 20, 5, 20, 100 | 1 to default; filter nesting at most 3 |
| `max-body-bytes`, `max-definition-bytes` | 262144, 65536 | 1024 to default |
| `max-interactive-facts`, `max-deferred-facts` | 10000, 1000000 | 1 to default; deferred ≥ interactive |
| `max-groups`, `max-result-rows` | 1000, 10000 | 1 to default |
| `max-result-bytes`, `max-export-bytes` | 10485760, 52428800 | 1024 to default |
| `interactive-seconds`, `deferred-seconds`, `queue-wait-seconds` | 10, 900, 1800 | 1 to default |
| `max-tenant-concurrency`, `max-installation-concurrency` | 5, 20 | 1 to default; installation ≥ tenant |
| `max-tenant-queued`, `max-installation-queued` | 100, 1000 | 1 to default |
| `max-runs-per-minute` | 60 | 1–60 per tenant, rolling 60 seconds |
| `max-subject-concurrency`, `max-subject-queued`, `max-subject-runs-per-minute` | 2, 10, 20 | 1 to default and no greater than tenant limits |
| `max-plans`, `max-recipients`, `max-saved-views` | 100, 100, 50 | per tenant, occurrence and person; 1 to default |
| `max-source-age-seconds` | 300 | 1–3600, never above the source limit |
| `cache-seconds` | 60 | 0–300; 0 disables |
| `result-retention-hours`, `export-retention-hours` | 24, 24 | 1–168 |
| `draft-retention-days`, `history-retention-days` | 30, 90 | 1–90; 1–365 |
| `minimum-cohort` | 10 | 10–100 |
| `link-minutes`, `approval-days`, `plan-days` | 15, 30, 90 | 1–60; 1–30; 1–90 |
| `max-retry-attempts` | 3 | 1–3 |
| `maintenance-interval-minutes`, `shutdown-seconds` | 15, 30 | 5–15; 1–60 |
| `rpo-minutes`, `rto-hours` | 15, 4 | 1–15; 1–4 |

Limits apply per scope unless installation-wide, and all ceilings apply together. A shorter source, policy or legal limit wins.

## Host passes

The host selects providers and passes them. Every port below is **Reporting's receiving boundary**: an adapter maps the chosen provider onto it. It does not assert that the provider already exports these signatures (see [Relationships](#relationships-with-other-artefacts)). Ports never return a positive answer from partial, stale or unauthorised information.

```ts
interface ReportingOptions {
  settings: StaticSettings | ManagedSettingsPort
  database: PgPool                         // runtime role
  resolveCaller(event: unknown): Promise<ReportingCaller | null>   // null = unauthenticated
  access: AccessPort
  directory: DirectoryPort
  clock: { now(): Instant }                // provider-required Clock server instance
  timeAssurance(): Promise<TimeAssurance>
  diagnostics: DiagnosticPort
  audit: AuditPort
  sources: readonly ReportSource[]         // at least one selected binding to run reports
  // required by the matching feature, refused at composition if the feature is enabled without them
  scheduler?: SchedulerPort                // deferred, scheduled, unattended maintenance
  workflow?: WorkflowPort                  // procedure-gated release
  policy?: PolicyPort                      // where governance applies
  constraints?: ConstraintPort             // privacy and legal, where applicable
  entitlement?: EntitlementPort            // where applicable
  exporter?: ExporterPort                  // document-export
  storage?: StoragePort                    // retained-export
  channels?: Partial<Record<'in-app' | 'email' | 'approved-integration', ChannelPort>>
  events?: EventTransportPort              // external event relay
  search?: SearchPort
  cache?: CachePort
  signals?: SignalPort                     // observability
}
```

```ts
type Id = string            // opaque, 1–128 of [A-Za-z0-9_.:-]; never parsed by consumers
type Instant = string       // canonical UTC instant (Clock)
type Decimal = string       // canonical decimal, ≤38 significant digits, scale 0–18
type Revision = number      // positive integer

type Scope =
  | { installationId: Id; kind: 'installation' }
  | { installationId: Id; kind: 'tenant'; tenantId: Id }
  | { installationId: Id; kind: 'group'; tenantId: Id; groupId: Id }
  | { installationId: Id; kind: 'personal'; tenantId?: Id; groupId: Id }
interface Ref { owner: string; type: string; id: Id; scope: Scope; revision?: string }

interface ReportingCaller {
  installationId: Id
  tenantId: Id | null                       // null only in installation context
  activeGroupId?: Id                        // verified group or personal context
  subjectId: Id | null                      // null is refused
  kind: 'person' | 'service'                // guests and anonymous are refused
  sessionId: Id
  expiresAt: Instant
  assurance: { level: 'aal1' | 'aal2' | null; phishingResistant: boolean
    phishingResistantAt: Instant | null; authenticatedAt: Instant }
  delegationRef?: Ref                       // required for background service work
}

interface AccessPort {
  decide(caller: ReportingCaller, action: ReportingAction, resource: ReportingResource):
    Promise<{ allowed: boolean; reason: string; outcome?: 'deny' | 'step-up' | 'unavailable'
      revision?: string; validUntil?: Instant; grantRefs?: Ref[] }>
}
interface ReportingResource {
  owner: 'reporting'; type: 'reporting.report' | 'reporting.workspace'
  id: Id; scope: Scope; revision: string; creatorSubjectId?: Id
  facts?: Record<string, string | number | boolean>
}
interface DirectoryPort {
  standing(subjectId: Id, scope: Scope): Promise<{ standing: 'allowed' | 'restricted' | 'closed'; revision: string } | null>
  verifyContext(caller: ReportingCaller, selector: ContextSelector): Promise<Scope | null>
  groupRecipients(scope: Scope, cursor?: string, limit?: number): Promise<{
    subjectIds: Id[]; nextCursor?: string; revision: string; coverage: 'complete' | 'partial' }>
}
interface TimeAssurance {
  status: 'qualified' | 'degraded' | 'unknown'; installationId: Id
  observedAt: Instant; validUntil: Instant; reference: string; maximumErrorMilliseconds: number
}
```

`standing` answers `null` for unknown; failure rejects. Unknown, rejected or non-`complete` directory answers refuse protected work. Time is qualified only when status is `qualified`, the installation matches, `observedAt` is within 60 seconds, `validUntil` is in the future and the stated error is at most 1000 ms.

### Source port

Source owners implement this and pass it in `sources`. Reporting depends on no source package and no source depends on Reporting at run time beyond these types.

```ts
interface ReportSource {
  declaration: SourceDeclaration
  readSnapshot(request: { purpose: string; parameters: Record<Id, TypedValue>; filter?: FilterNode
    period: ResolvedPeriod; groupBy: GroupBy[]; measureIds: Id[]; deadline: Instant; limit: number },
    context: SourceContext): Promise<SourcePage>
  readBatch(request: { snapshotId: Id; cursor: string; deadline: Instant }, context: SourceContext): Promise<SourcePage>
  verifyCurrent(request: { watermark: string; purpose: string }, context: SourceContext): Promise<
    { status: 'current' | 'changed' | 'restricted' | 'withdrawn' | 'unknown'; watermark?: string; checkedAt: Instant }>
  detail?(request: { watermark: string; groupKey: Record<Id, TypedValue>; fields: Id[]
    page: PageRequest; purpose: string }, context: SourceContext): Promise<Page<Record<Id, TypedValue>>>
}
interface SourceContext { caller: ReportingCaller; scope: Scope; purpose: string }
interface SourceDeclaration {
  sourceId: Id; projectionId: Id; contractVersion: string; schemaRevision: Revision
  title: string; purposes: string[]; eligibilityRuleRef: Ref
  retrieval: 'facts' | 'aggregates'
  fields: FieldDeclaration[]; measures: MeasureDeclaration[]; detailFields: Id[]
  maximumFreshnessSeconds: number; scopeKinds: Scope['kind'][]
  support: { corrections: boolean; withdrawals: boolean }
  templates?: TemplateDeclaration[]                 // platform templates using this projection
}
interface FieldDeclaration {
  id: Id; type: 'boolean' | 'integer' | 'decimal' | 'text' | 'token' | 'instant' | 'date' | 'unit' | 'currency' | 'ref'
  nullable: boolean; classification: Classification; operators: FilterOperator[]
  groupable: boolean; sortable: boolean; allowedValues?: TypedValue[]; range?: { min?: TypedValue; max?: TypedValue }
}
interface MeasureDeclaration {
  id: Id; version: Revision
  operator: 'count' | 'distinct' | 'sum' | 'min' | 'max' | 'average' | 'ratio' | 'weighted-average'
  grain: string; valueField?: Id; denominatorField?: Id; weightField?: Id; unit?: string; currencyField?: Id
  precision: number; scale: number; rounding: 'half-even' | { sourceRule: string }
  additive: boolean; emptySum: 'zero' | 'undefined'; personRelated: boolean; groupableBy: Id[]
}
type Classification = 'public' | 'internal' | 'personal' | 'confidential' | 'restricted' | 'unknown'
type TypedValue = boolean | number | string | null   // decimals and large integers are strings

interface SourcePage {
  snapshotId: Id; watermark: string; contractVersion: string; schemaRevision: Revision
  cutoff: Instant; observedAt: Instant; coverage: 'complete' | 'partial' | 'unknown'
  omissions: { reason: string; safe: true }[]
  facts?: SourceFact[]                    // retrieval 'facts'
  groups?: SourceGroup[]                  // retrieval 'aggregates'
  nextCursor?: string
}
interface SourceFact {
  ref: Ref; revision: string; grainId: Id; values: Record<Id, TypedValue>
  measureVersion: Revision; correctionOf?: Ref
  quality: 'confirmed' | 'provisional' | 'unknown' | 'withdrawn'
}
interface SourceGroup {
  key: Record<Id, TypedValue>; cohortSize?: number        // required for personRelated measures
  measures: Record<Id, { value: Decimal | null; eligible: number; known: number; missing: number
    denominator?: Decimal; unit?: string; currency?: string }>
}
```

Rules: a source enforces its own row, field and purpose eligibility before aggregating; it returns one consistent generation per snapshot; aggregates must equal what Reporting would compute from the eligible facts. `detail` is absent when drill-down is unsupported. Reporting rejects conflicting identity, revision or generation with `reporting.source-conflict`. Source change notices are delivered to `sourceChanged` (below); without them, correctness relies on `verifyCurrent` before every release.

### Feature ports

```ts
interface DiagnosticPort { submit(record: ReportingDiagnosticRecord): { status: 'pending' | 'filtered' | 'accepted' | 'rejected' | 'throttled' | 'unavailable' | 'uncertain' } }
interface AuditPort {
  submit(assertion: ReportingAuditAssertion, producer: { source: 'reporting'; scope: Scope; actor: Ref | null
    assurance?: ReportingCaller['assurance']; delegationRef?: Ref }):
    Promise<{ status: 'accepted' | 'pending' | 'rejected' | 'uncertain' | 'unavailable'; evidenceId?: Id; sequence?: string; receivedAt?: Instant }>
}
interface SchedulerPort {
  register(registration: ScheduleRegistration): Promise<{ status: 'registered' | 'refused' | 'unknown'; registrationRef?: Ref }>
  fence(registrationRef: Ref, planRevision: Revision): Promise<{ status: 'fenced' | 'unknown' }>
  preview(recurrence: Recurrence, after: Instant, count: number): Promise<{ instant: Instant; localTime: string; skipped?: string }[]>
  reconcile(registrationKey: Id): Promise<{ status: 'registered' | 'absent' | 'unknown'; registrationRef?: Ref }>
}
interface ScheduleRegistration { registrationKey: Id; planRef: Ref; planRevision: Revision; recurrence: Recurrence; expiresAt: Instant }
interface WorkflowPort {
  procedureFor(subject: PlanSubject): Promise<{ status: 'required' | 'not-required' | 'unknown'; procedureRef?: Ref }>
  verifyCompletion(subject: PlanSubject, evidenceRef: Ref): Promise<{ status: 'verified' | 'refused' | 'unknown'
    completionRef?: Ref; participantSubjectIds?: Id[]; validUntil?: Instant; reason?: string }>
}
interface PlanSubject { planRef: Ref; planRevision: Revision; recipientRuleDigest: string; purpose: string
  parametersDigest: string; definitionRevision: Revision; sourceContractVersion: string; channel: string; expiresAt: Instant }
interface PolicyPort { evaluate(facts: ReportingPolicyFacts): Promise<{
  outcome: 'allow' | 'deny' | 'require-procedure' | 'restrict' | 'not-applicable' | 'unknown'
  restrictions?: { fields?: Id[]; recipients?: Id[]; channels?: string[]; validUntil?: Instant; minimumCohort?: number }
  ruleRef: Ref; revision: string; validUntil: Instant; procedureRef?: Ref }> }
interface ConstraintPort { constraints(input: { subject: Ref; action: string; purpose: string; at: Instant }): Promise<{
  result: 'permitted' | 'restricted' | 'not-applicable' | 'unknown'; restrictions: Ref[]; holds: Ref[]; retention: Ref[]; validUntil: Instant }> }
interface EntitlementPort { check(input: { tenantId: Id; feature: string; quantity: number; purpose: string }): Promise<{
  status: 'entitled' | 'not-entitled' | 'unknown'; limit?: number; validUntil?: Instant }> }
interface ExporterPort {
  formats(): Promise<{ format: ExportFormat; mediaType: string }[]>
  render(input: { format: ExportFormat; report: ResultDocument; deadline: Instant; allowRepresentationLoss: boolean }):
    Promise<{ status: 'rendered'; bytes: AsyncIterable<Uint8Array>; size: number; sha256: string; mediaType: string }
      | { status: 'refused' | 'failed' | 'unknown'; code: string }>
}
interface StoragePort {                     // adapter over storageFor('reporting'); it supplies data region
  put(scope: StorageScope, object: { visibility: 'private'; contentType: string; sha256: string; size: number
    body: AsyncIterable<Uint8Array> }): Promise<{ id: Id }>
  get(scope: StorageScope, id: Id): Promise<{ body: AsyncIterable<Uint8Array>; size: number; sha256: string }>
  head(scope: StorageScope, id: Id): Promise<{ size: number; sha256: string } | null>
  remove(scope: StorageScope, id: Id): Promise<void>
}
interface StorageScope { caller: ReportingCaller; tenantId: Id; groupId: Id }
interface ChannelPort {
  dispatch(message: { deliveryId: Id; attempt: number; recipient: DeliveryRecipient; linkPath?: string
    attachment?: DeliveryContent; dataset?: DeliveryContent; expiresAt: Instant; deadline: Instant }):
    Promise<{ status: 'accepted' | 'sent' | 'delivered' | 'refused' | 'unknown'; providerRef?: string; transient?: boolean }>
  status(deliveryId: Id): Promise<{ status: 'accepted' | 'sent' | 'delivered' | 'refused' | 'unknown' }>
  duplicateSafe: boolean
  withdraw?(deliveryId: Id): Promise<{ status: 'withdrawn' | 'irretrievable' | 'unknown' }>
}
type DeliveryRecipient = { subjectId: Id } | { destinationRef: Ref }   // destination: approved-integration only
interface DeliveryContent { mediaType: string; size: number; sha256: string; schemaVersion?: string; body: AsyncIterable<Uint8Array> }
interface EventTransportPort { publish(event: ReportingEvent): Promise<{ status: 'accepted' | 'rejected' | 'unknown'; receipt?: string }> }
interface SearchPort { upsert(entry: { ref: Ref; title: string; description: string; state: string; scope: Scope }): Promise<void>; remove(ref: Ref): Promise<void> }
interface CachePort { get(key: string): Promise<Uint8Array | null>; set(key: string, value: Uint8Array, ttlSeconds: number): Promise<void>; invalidate(tag: string): Promise<void> }
interface SignalPort { record(name: string, value: number, attributes: Record<string, string>): void }
interface ManagedSettingsPort { resolve(scope: Scope): Promise<{ values: Record<string, unknown>; revision: string; observedAt: Instant }> }
type StaticSettings = { revision: string; values: Record<string, unknown> }
interface PgPool { query(text: string, values?: unknown[]): Promise<{ rows: unknown[]; rowCount: number | null }>
  connect(): Promise<{ query: PgPool['query']; release(): void }> }
```

### Composition example

```ts
import { composeReporting, migrateReporting, provideReporting } from '@nuxt-layers/reporting'

export default async function reportingPlugin() {
  await migrateReporting(migrationPool)
  provideReporting(composeReporting({
    settings: { revision: 'deploy-1', values: { 'reporting.source-bindings': ['shop/orders@1'] } },
    database: runtimePool,
    resolveCaller: resolveReportingCaller,   // host: Authentication plus selected context
    access: reportingAccess,                 // host: Authorisation adapter
    directory: reportingDirectory,           // host: Identity adapter
    clock: serverClock,
    timeAssurance: readUtcAssurance,         // host: Infrastructure utc-assurance
    diagnostics: loggingAdapter,
    audit: auditAdapter,
    sources: [ordersSource]                  // provided by the source owner
  }))
}
```

The example omits feature ports; adding a feature adds its port and setting only. A full host composition must stay within 50 lines.

## Client and server functions

```ts
interface Reporting {
  asCaller(event: unknown): Promise<ReportingOperations>     // resolves the trusted caller
  declareSource(source: ReportSource): Promise<Outcome<Ref>>  // trusted composition only
  sourceChanged(notice: SourceChangeNotice): Promise<Outcome<void>>   // trusted, committed notices only
  handleOccurrence(planRef: Ref, occurrenceId: Id, scheduledInstant: Instant): Promise<Outcome<Occurrence>>
  handleRun(runId: Id, claimRevision: Revision): Promise<Outcome<Run>>
  handleExport(exportId: Id): Promise<Outcome<Export>>
  handleMaintenance(taskId: Id, cutoff: Instant): Promise<Outcome<MaintenanceProgress>>
  relay(limit: number, deadline: Instant): Promise<{ published: number; pending: number; unknown: number }>
  tasks: readonly { name: string; every: string; run(): Promise<void> }[]
  readiness(): Promise<Record<Feature | 'core', ReadinessState>>
  shutdown(): Promise<void>
}
type ReadinessState = 'uninitialised' | 'ready' | 'degraded' | 'recovering' | 'unavailable' | 'draining'
type Feature = 'deferred' | 'scheduled' | 'retained-export' | 'document-export' | 'distribution'
  | 'external-bi' | 'search' | 'cache' | 'presentation' | 'managed-settings'
interface SourceChangeNotice { eventId: Id; sourceId: Id; projectionId: Id; sourceRevision: string
  kind: 'correction' | 'restriction' | 'withdrawal' | 'erasure' | 'change'; watermark: string; scope: Scope; occurredAt: Instant }
```

Handlers and `relay` recheck current authority and fence stale claims; a scheduler trigger or message never confers authority.

### Common shapes

```ts
interface ContextSelector { tenantId?: Id; groupId?: Id }      // a request, never authority
interface Command { requestId: Id; context?: ContextSelector }
interface Revised extends Command { expectedRevision: Revision }
interface PageRequest { pageSize?: number; cursor?: string; sort?: { field: string; direction: 'asc' | 'desc' }[] }
interface Query extends PageRequest { context?: ContextSelector; state?: string; type?: string; sourceId?: Id; from?: Instant; to?: Instant }
interface Page<T> { items: T[]; nextCursor?: string; coverage: 'complete' | 'partial' | 'unknown'; observedAt: Instant; total?: number }
interface Outcome<T> {
  operationId: Id
  state: 'accepted' | 'completed' | 'partial' | 'rejected' | 'failed' | 'cancelled' | 'unknown' | 'held'
  certainty: 'committed' | 'not_committed' | 'rejected' | 'failed' | 'cancelled' | 'timed_out' | 'uncertain' | 'unknown'
  revision?: Revision; value?: T; error?: SafeError; evidenceRefs?: Ref[]
  nextAction?: 'poll' | 'reconcile' | 'step-up' | 'provide-procedure' | 'reread' | 'none'
}
interface SafeError { code: `reporting.${string}`; category: ErrorCategory; messageKey: string
  retry: 'yes' | 'no' | 'conditional' | 'unknown'; field?: string; correlationId?: Id }
```

All operations resolve an `Outcome`; refusals are values, not exceptions. Only a programming error rejects the promise. `accepted` means durable admission only. `completed` for a query means the answer is established, not that the data is complete: read its coverage.

### Domain records

```ts
type DefinitionKind = 'platform-template' | 'tenant-template' | 'report'
type DefinitionState = 'draft' | 'validated' | 'published' | 'withdrawn' | 'retired'
interface Aggregate { id: Id; scope: Scope; revision: Revision; createdBy: Ref; createdAt: Instant; updatedAt: Instant }
interface Definition extends Aggregate {
  kind: DefinitionKind; state: DefinitionState; templateRef?: Ref; title: string      // 1–160
  description: string                                                                // 0–2000
  ownerGroupId?: Id; currentRevision?: Revision; draftRevision?: Revision
  content?: DefinitionContent; issues?: FieldIssue[]; actions: ReportingAction[]
}
interface DefinitionContent {
  source: { sourceId: Id; projectionId: Id; contractVersion: string }
  measureIds: Id[]; groupBy: GroupBy[]; parameters: ParameterDeclaration[]; filter?: FilterNode
  period: PeriodSpec; sort: { key: Id; direction: 'asc' | 'desc' }[]
  display: { kind: 'table' | 'bar' | 'line'; topN?: number }
  purpose: string; audience: Ref[]; policyRef?: Ref
}
interface GroupBy { fieldId: Id; bucket?: 'day' | 'week' | 'month' | 'quarter' | 'year' }
interface ParameterDeclaration { id: Id; type: FieldDeclaration['type']; required: boolean; default?: TypedValue
  range?: { min?: TypedValue; max?: TypedValue }; allowedValues?: TypedValue[]; maxValues?: number }   // omitted = single value
type FilterOperator = 'eq' | 'ne' | 'lt' | 'lte' | 'gt' | 'gte' | 'between' | 'in' | 'is-null' | 'not-null'
type FilterValue = TypedValue | TypedValue[] | { parameter: Id }
type FilterNode = { and: FilterNode[] } | { or: FilterNode[] } | { field: Id; op: FilterOperator; value?: FilterValue }
type PeriodSpec =
  | { kind: 'instants'; start: Instant; end: Instant; zone: string }          // [start, end)
  | { kind: 'dates'; startDate: string; endDate: string; zone: string }       // ISO dates, end exclusive
  | { kind: 'relative'; unit: 'day' | 'week' | 'month' | 'quarter' | 'year'; count: number; includeCurrent: boolean; zone: string }
interface ResolvedPeriod { start: Instant; end: Instant; zone: string; incomplete: boolean }
interface TemplateDeclaration { templateId: Id; title: string; description: string; content: DefinitionContent }
interface FieldIssue { path: string; code: string; messageKey: string }

type RunState = 'requested' | 'queued' | 'running' | 'completed' | 'partial' | 'cancelled' | 'failed' | 'uncertain'
interface Run extends Aggregate {
  state: RunState; certainty: Outcome<unknown>['certainty']; definitionRef: Ref; requestId: Id; priorRunId?: Id
  parameters: Record<Id, TypedValue | TypedValue[]>; purpose: string; settingsRevision: string
  requestedAt: Instant; startedAt?: Instant; endedAt?: Instant; deadline: Instant; attempt: number
  progress?: { factsRead: number; stage: 'queued' | 'reading' | 'computing' | 'committing' }
  error?: SafeError; resultId?: Id
}
type ResultEligibility = 'current' | 'stale' | 'invalidated' | 'restricted' | 'expired' | 'withdrawn'
interface Result {
  id: Id; runId: Id; definitionRef: Ref; source: DefinitionContent['source']; watermark: string
  cutoff: Instant; observedAt: Instant; validUntil: Instant; period: ResolvedPeriod
  eligibility: ResultEligibility; coverage: 'complete' | 'partial'
  quality: { eligible?: number; known?: number; missing?: number; omissions: string[]; suppressed: boolean }
  columns: { id: Id; role: 'dimension' | 'measure' | 'comparison'; type: FieldDeclaration['type']; unit?: string; currency?: string; scale?: number }[]
  rows: Page<{ key: Record<Id, TypedValue>; cells: Record<Id, Cell> }>
  chart?: { kind: 'bar' | 'line'; series: Id[] }           // same values as the table
  omittedGroups?: number; correctsResultId?: Id
}
type Cell = { value: Decimal | TypedValue; denominator?: Decimal }
  | { absent: 'empty' | 'undefined' | 'missing' | 'suppressed' | 'unavailable' | 'unknown' }

interface SavedView extends Aggregate { definitionId: Id; definitionRevision?: Revision; name: string
  parameters: Record<Id, TypedValue | TypedValue[]>; overrides?: { filter?: FilterNode; sort?: DefinitionContent['sort']; display?: DefinitionContent['display'] }
  pinned: boolean; position: number; isDefault: boolean; available: boolean }

type ExportFormat = 'csv' | 'json' | 'pdf' | 'docx' | 'odt' | 'xlsx' | 'ods' | 'pptx' | 'odp' | 'html'
type ExportState = 'requested' | 'rendering' | 'available' | 'failed' | 'unknown' | 'revoked' | 'expired' | 'erased'
interface Export extends Aggregate { resultId: Id; format: ExportFormat; mode: 'stream' | 'retained'; state: ExportState
  mediaType: string; size?: number; sha256?: string; expiresAt: Instant; receiptRef?: Ref }
interface ResultDocument { title: string; result: Result; columnsLabels: Record<Id, string>; limitations: string[] }

interface Recurrence { frequency: 'once' | 'daily' | 'weekly' | 'monthly'; interval: number   // 1–12
  zone: string; localTime: string                                                           // HH:MM
  weekdays?: (1 | 2 | 3 | 4 | 5 | 6 | 7)[]; monthDay?: number | 'last'                      // ISO days; 1–28 or last
  runAt?: Instant; startsAt: Instant; endsAt?: Instant }
type RecipientRule = { subjectIds: Id[] } | { groupRef: Ref } | { destinationRefs: Ref[] }
type PlanState = 'draft' | 'validated' | 'active' | 'paused' | 'expired' | 'revoked' | 'retired'
interface PlanInput { mode: 'compute' | 'distribute-once' | 'distribute-recurring'; definitionId: Id; definitionRevision: Revision
  parameters: Record<Id, TypedValue | TypedValue[]>; purpose: string; recurrence: Recurrence
  recipients?: RecipientRule; channel?: 'in-app' | 'email' | 'approved-integration'; format?: ExportFormat
  attachment?: boolean; allowPartial?: boolean; expiresAt: Instant }
interface Plan extends Aggregate { state: PlanState; input: PlanInput; registrationRef?: Ref; completionRef?: Ref
  completionValidUntil?: Instant; sensitive: boolean; external: boolean; actions: ReportingAction[] }
type OccurrenceState = 'due' | 'running' | 'completed' | 'partial' | 'failed' | 'skipped' | 'cancelled' | 'unknown'
interface Occurrence extends Aggregate { planId: Id; planRevision: Revision; scheduledInstant: Instant
  startedAt?: Instant; endedAt?: Instant; runId?: Id; state: OccurrenceState; reason?: string }
type DeliveryState = 'queued' | 'accepted' | 'sent' | 'delivered' | 'failed' | 'unknown' | 'revoked'
interface Delivery extends Aggregate { occurrenceId: Id; recipient: DeliveryRecipient; channel: string; state: DeliveryState
  grantExpiresAt?: Instant; attempts: { number: number; startedAt: Instant; providerRef?: string; nextEligibleAt?: Instant
    certainty: Outcome<unknown>['certainty'] }[] }          // never raw addresses

type DispositionAction = 'reconcile' | 'invalidate' | 'revoke' | 'expire' | 'hold' | 'release' | 'erase'
interface Disposition extends Aggregate { target: Ref; action: DispositionAction
  state: 'requested' | 'held' | 'completed' | 'partial' | 'failed' | 'unknown'; authorityRef?: Ref
  counts: { affected: number; blocked: number; irretrievable: number }; cause: string }
interface MaintenanceProgress { taskId: Id; kind: MaintenanceKind; cutoff: Instant; processed: number
  remaining: 'none' | 'some' | 'unknown'; state: 'completed' | 'partial' | 'failed' | 'unknown' }
type MaintenanceKind = 'expiry' | 'revocation' | 'checkpoints' | 'interrupted-runs' | 'outbox' | 'deliveries' | 'retention' | 'integrity' | 'drafts'
```

### Operations

```ts
interface ReportingOperations {
  listSources(q: Query): Promise<Outcome<Page<SourceSummary>>>
  listTemplates(q: Query): Promise<Outcome<Page<Definition>>>
  listDefinitions(q: Query): Promise<Outcome<Page<Definition>>>
  getDefinition(i: { id: Id; revision?: Revision; context?: ContextSelector }): Promise<Outcome<Definition>>
  createDefinition(i: Command & { kind: DefinitionKind; title: string; description?: string
    content?: DefinitionContent; from?: Ref }): Promise<Outcome<Definition>>
  reviseDefinition(i: Revised & { id: Id; title?: string; description?: string; content?: Partial<DefinitionContent> }): Promise<Outcome<Definition>>
  validateDefinition(i: Command & { id: Id; revision: Revision }): Promise<Outcome<{ valid: boolean; issues: FieldIssue[] }>>
  previewDefinition(i: Command & { id: Id; revision: Revision; parameters?: Record<Id, TypedValue | TypedValue[]> }): Promise<Outcome<Result>>
  publishDefinition(i: Revised & { id: Id; revision: Revision; evidence?: Ref[]; confirm: true }): Promise<Outcome<Definition>>
  withdrawDefinition(i: Revised & { id: Id; reason: string }): Promise<Outcome<Definition>>
  retireDefinition(i: Revised & { id: Id; confirm: true }): Promise<Outcome<Definition>>
  deleteDraft(i: Revised & { id: Id; revision: Revision }): Promise<Outcome<void>>

  listViews(q: Query): Promise<Outcome<Page<SavedView>>>
  saveView(i: Command & { id: Id; expectedRevision?: Revision; definitionId: Id; definitionRevision?: Revision
    name: string; parameters?: SavedView['parameters']; overrides?: SavedView['overrides']
    pinned?: boolean; position?: number; isDefault?: boolean }): Promise<Outcome<SavedView>>
  deleteView(i: Revised & { id: Id }): Promise<Outcome<void>>

  runReport(i: Command & { reportId: Id; revision?: Revision; parameters?: Record<Id, TypedValue | TypedValue[]>
    compareTo?: PeriodSpec; allowPartial?: boolean; allowDeferred?: boolean }): Promise<Outcome<{ run: Run; result?: Result }>>
  runReports(i: Command & { requests: (Parameters<ReportingOperations['runReport']>[0])[] }):   // ≤20
    Promise<Outcome<Outcome<{ run: Run; result?: Result }>[]>>
  refreshReport(i: Command & { runId: Id; parameters?: Record<Id, TypedValue | TypedValue[]> }): Promise<Outcome<{ run: Run; result?: Result }>>
  listRuns(q: Query): Promise<Outcome<Page<Run>>>
  getRun(i: { id: Id; context?: ContextSelector }): Promise<Outcome<Run>>
  getResult(i: { runId: Id } & PageRequest & { context?: ContextSelector }): Promise<Outcome<Result>>
  drillDown(i: Command & { runId: Id; groupKey: Record<Id, TypedValue>; fields: Id[] } & PageRequest): Promise<Outcome<Page<Record<Id, TypedValue>>>>
  cancelRun(i: Revised & { id: Id }): Promise<Outcome<Run>>

  createExport(i: Command & { runId: Id; format: ExportFormat; mode: 'stream' | 'retained'; expiresAt?: Instant
    fields?: Id[]; allowRepresentationLoss?: boolean }): Promise<Outcome<{ export: Export; content?: ExportContent }>>
  listExports(q: Query): Promise<Outcome<Page<Export>>>
  getExport(i: { id: Id; context?: ContextSelector }): Promise<Outcome<Export>>
  retrieveExport(i: { id: Id; context?: ContextSelector }): Promise<Outcome<ExportContent>>
  revokeExport(i: Revised & { id: Id; confirm: true }): Promise<Outcome<Export>>

  listPlans(q: Query): Promise<Outcome<Page<Plan>>>
  getPlan(i: { id: Id; context?: ContextSelector }): Promise<Outcome<Plan>>
  createPlan(i: Command & { plan: PlanInput }): Promise<Outcome<Plan>>
  revisePlan(i: Revised & { id: Id; plan: Partial<PlanInput> }): Promise<Outcome<Plan>>
  activatePlan(i: Revised & { id: Id; completionRef?: Ref; confirm: true }): Promise<Outcome<Plan>>
  pausePlan(i: Revised & { id: Id }): Promise<Outcome<Plan>>
  revokePlan(i: Revised & { id: Id; confirm: true }): Promise<Outcome<Plan>>
  retirePlan(i: Revised & { id: Id }): Promise<Outcome<Plan>>
  getReviewContext(i: { id: Id; context?: ContextSelector }): Promise<Outcome<{ plan: Plan; facts: ReportingPolicyFacts; procedureRef?: Ref }>>
  recordProcedureReference(i: Revised & { id: Id; evidenceRef: Ref }): Promise<Outcome<Plan>>
  listOccurrences(i: Query & { planId: Id }): Promise<Outcome<Page<Occurrence>>>
  listDeliveries(i: Query & { planId: Id }): Promise<Outcome<Page<Delivery>>>
  reconcileDelivery(i: Revised & { id: Id; reason: string }): Promise<Outcome<Delivery>>

  getStatus(i: { context?: ContextSelector }): Promise<Outcome<Status>>
  reconcileSource(i: Command & { sourceId: Id; projectionId: Id; fromCheckpoint?: string; reason: string }): Promise<Outcome<MaintenanceProgress>>
  listDispositions(q: Query): Promise<Outcome<Page<Disposition>>>
  applyDisposition(i: Revised & { target: Ref; action: DispositionAction; authorityRef: Ref; reason: string; confirm: true }): Promise<Outcome<Disposition>>
  getOperationalSummary(i: SummaryQuery): Promise<Outcome<OperationalSummary>>
  exportOperationalSummary(i: Command & SummaryQuery & { format: 'csv' | 'json' }): Promise<Outcome<ExportContent>>
  getSettings(i: { context?: ContextSelector }): Promise<Outcome<{ values: Record<string, unknown>; revision: string; provenance: Record<string, string> }>>
  runMaintenance(i: Command & { kind: MaintenanceKind; cutoff: Instant; confirm: true }): Promise<Outcome<MaintenanceProgress>>
}
interface SourceSummary { sourceId: Id; projectionId: Id; contractVersion: string; title: string
  availability: 'ready' | 'degraded' | 'unavailable' | 'incompatible'; fields: FieldDeclaration[]; measures: MeasureDeclaration[] }
interface ExportContent { mediaType: string; filename: string; size?: number; body: AsyncIterable<Uint8Array> }
interface Status { readiness: Record<string, ReadinessState>; queueDepth: number; oldestQueuedSeconds?: number
  sources: { sourceId: Id; availability: SourceSummary['availability']; lagSeconds?: number; gap: boolean }[]
  settingsRevision: string; maintenanceOverdue: boolean; evidenceBacklog: number }
interface SummaryQuery { context?: ContextSelector; from: Instant; to: Instant; groupBy?: ('tenant' | 'group' | 'definition' | 'source' | 'format' | 'channel' | 'state')[] }
interface OperationalSummary { measures: { id: string; unit: string; value?: Decimal; denominator?: number; unknownExcluded: number
  dimensions: Record<string, string>; suppressed?: boolean }[]; period: { from: Instant; to: Instant }; observedAt: Instant }
```

`revision` on an operation is the definition revision; `expectedRevision` is the current revision of the record being changed. `saveView` creates when the `id` is new. Summary measures: admitted, terminal and uncertain runs; queue depth and oldest age; admission and execution duration p50 and p95 (nearest rank over known non-negative durations); completion, partial, failure, cancellation and unknown rates; source readiness and invalidation lag; exports by format and state; due, missed and skipped occurrences; logical deliveries and attempts, accepted versus confirmed; reconciliation, retention and evidence backlog. Unknown is never zero.

### Composable

With the Nuxt layer, `useReporting(context?: ContextSelector): ReportingOperations` calls the HTTP API from the browser or during server rendering with the same shapes. It caches no protected data in browser storage and aborts in-flight reads when context changes.

### HTTP API

All paths are under `/api/reporting/v1`. JSON; `Idempotency-Key` header carries `requestId`; other command fields are the body (query string for `DELETE`); `tenantId` and `groupId` query parameters carry the context selector. Cookie-authenticated mutations require origin and CSRF protection. No credentials or private data in URLs. Protected responses are `Cache-Control: no-store`.

| Operation | Method and path | Permission |
|---|---|---|
| `listSources` | `GET /sources` | `report.view` |
| `listTemplates` | `GET /templates` | `report.view` |
| `listDefinitions` | `GET /reports` | `report.view` |
| `getDefinition` | `GET /reports/{id}?revision=` | `report.view` |
| `createDefinition` | `POST /reports` | `report.define`; platform templates also need installation publisher authority |
| `reviseDefinition` | `PATCH /reports/{id}` | `report.define` |
| `validateDefinition` | `POST /reports/{id}/validate` | `report.define` |
| `previewDefinition` | `POST /reports/{id}/preview` | `report.define` and `report.run` |
| `publishDefinition` | `POST /reports/{id}/publish` | `report.publish` |
| `withdrawDefinition` | `POST /reports/{id}/withdraw` | `report.publish` |
| `retireDefinition` | `POST /reports/{id}/retire` | `report.publish` |
| `deleteDraft` | `DELETE /reports/{id}/drafts/{revision}` | `report.define` |
| `listViews` / `saveView` / `deleteView` | `GET /views`, `PUT` and `DELETE /views/{id}` | `report.view` |
| `runReport` | `POST /reports/{id}/runs` | `report.run` |
| `runReports` | `POST /runs/batch` | `report.run` per item |
| `refreshReport` | `POST /runs/{id}/refresh` | `report.run` |
| `listRuns` / `getRun` | `GET /runs`, `GET /runs/{id}` | `report.view` |
| `getResult` | `GET /runs/{id}/result` | `report.view` |
| `drillDown` | `POST /runs/{id}/drill-down` | `report.drill-down` and `report.view` |
| `cancelRun` | `POST /runs/{id}/cancel` | `report.cancel` |
| `createExport` | `POST /runs/{id}/exports` | `report.export` |
| `listExports` / `getExport` | `GET /exports`, `GET /exports/{id}` | `report.export` |
| `retrieveExport` | `GET /exports/{id}/content` | `report.export`, or a recipient-bound `report.view` grant |
| `revokeExport` | `POST /exports/{id}/revoke` | `report.revoke` |
| `listPlans` / `getPlan` | `GET /plans`, `GET /plans/{id}` | `report.schedule` (compute) or `report.distribute` (delivery) |
| `createPlan` | `POST /plans` | as above by plan mode |
| `revisePlan` / `activatePlan` / `pausePlan` / `retirePlan` | `PATCH /plans/{id}`, `POST /plans/{id}/activate`, `/pause`, `/retire` | as `createPlan` |
| `revokePlan` | `POST /plans/{id}/revoke` | `report.revoke` and the plan authority |
| `getReviewContext` | `GET /plans/{id}/review` | `report.approve-distribution` |
| `recordProcedureReference` | `POST /plans/{id}/procedure-reference` | `report.approve-distribution` |
| `listOccurrences` | `GET /plans/{id}/occurrences` | plan authority |
| `listDeliveries` | `GET /plans/{id}/deliveries` | `report.distribute` |
| `reconcileDelivery` | `POST /deliveries/{id}/reconcile` | `report.reconcile` |
| `getStatus` | `GET /status` | `report.admin` |
| `reconcileSource` | `POST /sources/{id}/reconcile` | `report.reconcile` |
| `listDispositions` / `applyDisposition` | `GET` and `POST /dispositions` | `report.disposition` |
| `getOperationalSummary` | `GET /operations/summary` | `report.operations.view` |
| `exportOperationalSummary` | `POST /operations/summary/exports` | `report.operations.view` and `report.export` |
| `getSettings` | `GET /settings` | `report.settings.view` |
| `runMaintenance` | `POST /maintenance` | `report.reconcile` and applicable disposition authority |

Success: `200` known results; `201` established creation; `202` durable accepted or held work with a status reference; `204` deletion needing no qualified result. A success body is the `Outcome`, except where content streams (stream-mode `createExport`, `retrieveExport`, `exportOperationalSummary`): the body is the content, with `Reporting-Operation-Id` and, for exports, `Reporting-Export-Id` headers. A refusal is RFC 9457 `application/problem+json` with `type`, `title`, `status`, `code`, `messageKey`, `retry` and `operationId` when known, and no diagnostics. Status codes per error are under [Errors](#errors). Downloads use the approved media type and a safe filename. There is no HTTP route for source declaration, source notices, handlers or relay.

### Events

State and outbox commit atomically. `relay` publishes immutable events and checkpoints only established transport custody. Without `events`, events remain queryable state only and no external delivery is promised. Delivery is at least once; consumers deduplicate on `eventId` and apply in aggregate revision order.

```ts
interface ReportingEvent {
  schemaVersion: 1; eventId: Id; type: `reporting.${string}`; typeVersion: 1; scope: Scope
  aggregate: { type: string; id: Id; revision: Revision }; occurredAt: Instant; recordedAt: Instant
  correlationId?: Id; causationId?: Id; status?: string; reason?: string; refs?: Ref[]
}
```

| Type (prefix `reporting.`) | Emitted when |
|---|---|
| `definition.changed` | Create, revise, validate, publish, withdraw, retire or delete commits |
| `run.requested`, `run.started` | Admission; claim |
| `run.completed`, `run.partial`, `run.failed`, `run.cancelled`, `run.uncertain` | The transition commits |
| `run.invalidated` | A result stops being current after a verified change |
| `artifact.available`, `artifact.revoked`, `artifact.expired`, `artifact.erased` | Retained export lifecycle |
| `plan.changed` | Validated, activated, paused, revoked, expired or retired |
| `occurrence.changed` | Due, claimed, completed, skipped, cancelled or unknown |
| `distribution.status-changed` | Delivery or attempt disposition changes |
| `disposition.changed` | Restriction, hold, release, erasure or reconciliation |
| `source.reconciled` | Checkpoint, gap or incompatibility established |

Events carry no rows, parameter values, contact addresses or secrets.

## Permissions

Reporting declares definitions; IAM assigns roles. Permission names below are Reporting's names. The **registration name** is what `AccessPort` receives and what Authorisation registers, in `resource:action` form, where the resource is the descriptor `type`.

| Permission | Registration name | Allows |
|---|---|---|
| `report.view` | `reporting.report:view` | Catalogue, definitions, runs, results, own saved views |
| `report.run` | `reporting.report:run` | Preview, run, refresh, batch |
| `report.define` | `reporting.report:define` | Create, clone, edit, validate, delete draft |
| `report.publish` | `reporting.report:publish` | Publish, withdraw, retire |
| `report.drill-down` | `reporting.report:drill_down` | Source detail for an eligible group |
| `report.cancel` | `reporting.report:cancel` | Cancel a run |
| `report.export` | `reporting.report:export` | Create, list, retrieve exports |
| `report.schedule` | `reporting.report:schedule` | Computation plans and occurrences |
| `report.distribute` | `reporting.report:distribute` | Delivery plans, recipients, attempts |
| `report.approve-distribution` | `reporting.report:approve_distribution` | Review and bind verified completion; never one's own plan |
| `report.revoke` | `reporting.report:revoke` | Revoke releases and plans |
| `report.admin` | `reporting.workspace:admin` | Health and administration; no data access |
| `report.reconcile` | `reporting.workspace:reconcile` | Source and delivery reconciliation |
| `report.disposition` | `reporting.workspace:disposition` | Hold, release, erasure, restriction |
| `report.operations.view` | `reporting.workspace:view_operations` | Operational measures |
| `report.settings.view` | `reporting.workspace:view_settings` | Effective non-secret settings |
| `report.source.contribute` | `reporting.source:contribute` | Service only: declare sources, send notices |
| `report.task.execute` | `reporting.task:execute` | Service only: workers, handlers, maintenance |
| `report.event.relay` | `reporting.event:relay` | Service only: relay |

`ReportingAction` is the union of registration names. `./contracts` exports `reportingPermissions`, one definition per name with `owner: 'reporting'`, description, risk, `effect` (`view` or `change`), scopes, `publicEligible: false`, `guestEligible: false`, delegability and, where listed below, required assurance.

The resource for an item operation is the governing definition (runs, results, exports and plans use it), with type `reporting.report`. Collection operations use a scope collection id. Workspace permissions use type `reporting.workspace`.

**Step-up:** publication, sensitive export, sensitive or external plan activation, procedure binding, protected drill-down, external-effect reconciliation, revocation and disposition require a person with AAL2-equivalent phishing-resistant authentication within 10 minutes; a stricter requirement wins. Refusal is `reporting.insufficient-assurance` with `nextAction: 'step-up'`. Background work uses a current service delegation and plan authority, never a claimed person.

Every operation also enforces, independently of the permission: current standing and context; source access and disclosure; row, field and group eligibility; policy, constraints and entitlement where applicable; lifecycle state; evidence capture. No role, ownership, parentage, template, link or past approval gives blanket access.

## Screens

Present only with the layer and feature `presentation`. Routes are configurable by the host without changing access rules; the host owns shell, branding, navigation and locale. Visibility is convenience: the server decides.

| Route | Component | Content | Permission |
|---|---|---|---|
| `/reporting` | `ReportingDashboard` | Pinned views as independent cards: latest value or chart, period, coverage, freshness, status; run, refresh, pin, reorder, remove | `report.view`, `report.run` |
| `/reporting/reports` | `ReportingCatalogue` | Templates and definitions with filters, sorting, paging; clone or open | `report.view`, `report.define` |
| `/reporting/reports/new`, `/reports/{id}/edit` | `ReportingDefinitionEditor` | Source, measure and field selection, parameters, grouping, filters, period, display; validate, preview, save, publish, withdraw, retire, delete draft | `report.define`, `report.run`, `report.publish` |
| `/reporting/reports/{id}` | `ReportingReport` | Definition, provenance, parameter form, saved view, run, refresh, schedule | `report.view`, `report.run`, `report.schedule` |
| `/reporting/runs`, `/runs/{id}` | `ReportingRunHistory`, `ReportingResult` | History, progress, safe errors, cancel; columns, units, known and missing counts, cutoff, coverage, suppression, table and chart, drill-down, comparison, export | `report.view`, `.run`, `.cancel`, `.drill-down`, `.export` |
| `/reporting/exports` | `ReportingExports` | Format, custody, expiry, disclosure warning, retrieve, revoke | `report.export`, `report.revoke` |
| `/reporting/distribution` | `ReportingDistribution` | Plans, recurrence and occurrence preview, recipients, channel, approval state, occurrences, attempts, reconcile | `report.schedule`, `.distribute`, `.revoke`, `.reconcile` |
| `/reporting/approvals` | `ReportingApprovals` | Revision-bound review facts and Workflow reference; bind completion | `report.approve-distribution` |
| `/reporting/administration` | `ReportingAdministration` | Sources, readiness, queues, settings and Configuration link, reconciliation, disposition, maintenance, evidence references | `report.admin` and as applicable |
| `/reporting/operations` | `ReportingOperations` | Operational measures, filters, tables, charts, export | `report.operations.view`, `.export` |

Embeddable components:

```ts
// ReportingReport
props: { reportId: Id; revision?: Revision; parameters?: Record<Id, TypedValue | TypedValue[]>; context?: ContextSelector
  actions?: ('run' | 'refresh' | 'save-view' | 'export' | 'schedule')[] }
emits: { run: [{ runId: Id }]; export: [{ exportId: Id }]; schedule: [{ reportId: Id }]; error: [SafeError] }
slots: { header?: { definition: Definition }; empty?: {}; actions?: { definition: Definition } }
// ReportingResult
props: { runId: Id; context?: ContextSelector; actions?: ('drill-down' | 'export' | 'compare')[] }
emits: { 'drill-down': [{ groupKey: Record<Id, TypedValue> }]; export: [{ exportId: Id }]; error: [SafeError] }
slots: { header?: { result: Result }; empty?: {} }
```

The `actions` prop only narrows what the server permits. Components use the public operations, emit intents, derive no new facts and clear protected state when scope or identity changes. Loading, empty, denied, unavailable, stale, incomplete, suppressed, cancelled, unknown and failed are distinct states. Every chart has a table alternative; WCAG 2.2 AA applies with manual verification.

**Help** topics are contributed from `help/` with `en-GB` first: `reporting.overview`, `.catalogue`, `.definition`, `.dashboard`, `.result`, `.drill-down`, `.export`, `.schedule`, `.distribution`, `.approval`, `.administration`, `.operations`, `.recovery`, `.errors`, `.privacy`. Restricted topics are not in public bundles; screens work without Help. **Messages** are in `i18n/`, namespace `reporting` (`reporting.screen.*`, `navigation`, `action`, `field`, `measure`, `state`, `quality`, `policy`, `settings`, `help`, `accessibility` and one per error code), complete in `en-GB`, with typed parameters and no raw provider text. Source labels keep their own language; facts are never machine-translated.

## Headless surface

Everything except the screens is available without them: the `Reporting` service and `ReportingOperations`, the HTTP routes, the `useReporting` composable (layer only), `tasks`, the four handlers, `relay`, `sourceChanged`, `declareSource`, and the exported catalogues `reportingPermissions`, `reportingErrorCatalogue`, `reportingDiagnosticDefinitions`, `reportingAuditDefinitions`, `reportingSettingDefinitions` and `reportingEventDefinitions`.

| Feature enabled | Needs | Without it |
|---|---|---|
| `deferred` | `scheduler` | Requests exceeding interactive limits are refused with `limit-exceeded` |
| `scheduled` | `scheduler` | No plans; manual runs remain |
| `distribution` | `scheduler`, `scheduled`, `channels` | No delivery |
| `retained-export` | `storage`, maintenance | Stream CSV and JSON only |
| `document-export` | `exporter` | CSV and JSON only; unavailable formats never fall back |
| `external-bi` | `distribution`, `approved-integration` channel | No external transfer |
| `search` | `search` | Exact lookup and structured filters |
| `cache` | `cache` | Durable results or bounded recomputation |
| `managed-settings` | `ManagedSettingsPort` | Static deployment values |
| `presentation` | Layer, UI components, theme tokens | Headless only |

`tasks` are `reporting.runs` (claim queued runs, `every: '5s'`), `reporting.relay` (`'5s'`) and `reporting.maintenance` (`'<maintenance-interval-minutes>m'`). Unattended operation requires the host to schedule them; headless manual mode requires an operator to call `runMaintenance` at least every 15 minutes while operational. Overdue maintenance is reported and refuses new retained content.

## You will hit this

- **Nothing runs:** `source-bindings` is empty, or the binding does not match the source's `sourceId/projectionId@contractVersion`.
- **Protected action refused with `time-unverified`:** time assurance is missing, older than 60 seconds or degraded. Publishing, plan activation, release and expiry need it; validation and drafting do not.
- **`evidence-required`:** Audit could not take mandatory custody, so the effect did not happen. Retry after custody recovers with the same `requestId`.
- **Result says `stale`, `restricted` or `invalidated`:** the run succeeded historically but the data is no longer eligible. Refresh; a restricted result is not returned.
- **Cells are `suppressed`:** cohort below the floor, or complementary suppression. Raising filters or repeating with variants will not reveal them.
- **`idempotency-conflict`:** the same `requestId` was reused with different intent. Use a new one; reuse the old one only to learn the old outcome.
- **`outcome-unknown` or state `uncertain`:** reconcile by `operationId`, run or delivery; never resubmit blind.
- **Retained export unavailable in installation scope:** Storage needs a group, so installation-scoped results can only be streamed.

## Behaviour

### Lifecycle

| Object | Transitions |
|---|---|
| Definition | `draft` → `validated` → `published` → `withdrawn` → `retired`. Published revisions are immutable; a change makes a new draft. Only unpublished drafts are deleted. Withdrawal stops new runs and pauses bound plans; retirement is terminal |
| Run | `requested` → `queued` or `running` → `completed`, `partial`, `cancelled`, `failed` or `uncertain`; `uncertain` becomes known only by inspecting durable state, source or receipt |
| Result | `current` → `stale`, `invalidated`, `restricted`, `expired` or `withdrawn`, separately from run history |
| Plan | `draft` → `validated` → `active` → `paused`, `expired`, `revoked` or `retired`; a revision makes an inactive plan and fences old triggers. Uncertain registration is not active |

Publishing requires a validated revision and current source, schema and policy compatibility. New runs use the current revision unless an eligible older one is named. Refresh makes a new linked run; an explicit retry of a failed run makes a new request; automatic retries keep the run and fence obsolete workers. A claim lasts 30 seconds, renewed every 10 with its fencing revision; a committed result or external effect is reconciled before reclaim. At most one eligible result commits per run, atomically with state and event; cancellation or a stale claim prevents publication.

### Measures, periods and grouping

| Measure | Rule |
|---|---|
| Count, distinct | Eligible facts at the declared grain; distinct needs a stable identity and deduplicates identity and revision. A complete empty population is 0 |
| Sum, minimum, maximum | Exact compatible values, separated by currency and unit; missing values excluded and counted. Empty sum is 0 only with complete coverage and an additive zero; empty extrema are `undefined` |
| Average, ratio, weighted | Sum over known eligible values; qualified numerator and denominator at one grain, period and population; zero or unknown denominator gives `undefined`. Never average averages |
| Comparison | Like-for-like metric, grain, population and unit; percentage change is `undefined` at a zero baseline |

Exact decimal arithmetic, rounded half-even at the end unless the source declares a rule; overflow refuses. No currency or unit conversion without source-approved rates. Buckets are day, ISO Monday week, month, quarter and year in the selected zone, start inclusive and end exclusive unless the source says otherwise; incomplete buckets are labelled. Unknown and null groups are explicit. Non-additive totals come from eligible base facts. Top-N ranks after authorisation and suppression and discloses omissions. Sorts are stable with the dimension key as tie-break.

Invalid input is rejected, never coerced: unknown keys, incompatible operators, invalid ranges, unsafe combinations and unbounded requests. A partial result needs `allowPartial`, safe meaningful coverage and disclosed omissions. Empty, zero, undefined, missing, stale, incomplete, suppressed, unavailable and unknown are never conflated.

### Execution, consistency and concurrency

- Interactive deadline 10 seconds. With `deferred` and authority, a run that cannot finish is admitted durably and returns `accepted`; queue wait at most 30 minutes, execution 15 minutes, otherwise a qualified `timeout`.
- A run reads one consistent snapshot or bounded batches at one watermark, bound to definition revision, parameters, caller, purpose, policy, settings and disclosure scope.
- Read-only transient source failures retry at most twice (250 ms, then 1 s) within the deadline. No nested retries.
- Requests are unique per installation, context, resource scope, actor, operation and `requestId`. The same identity and intent returns the established outcome after reauthorisation; different intent conflicts. Work is coalesced only for identical inputs and disclosure partition.
- Commits of state, idempotency record and outbox are atomic; external effects are reconciled separately. Shared edits use `expectedRevision`. Locks, caches, cursors and limits are scoped by installation, tenant, group and actor; a throttle reveals nothing about others.
- Admission is fair by tenant and subject; excess is rejected within 1 second, not queued without bound.
- Cursors are bound to scope, filters, result generation and permission version and expire after 15 minutes.

### Time and schedules

Deadlines use monotonic elapsed time. Recency, expiry, activation and accountable capture use the Clock reading plus qualified time assurance. Schedules are once, daily, weekly or monthly, interval 1–12, explicit zone and local time, ISO weekdays or monthly day 1–28 or last day; additional schedules repeat no more often than hourly; no cron expressions. A non-existent local time is skipped and recorded; an ambiguous one fires once, earlier. An occurrence is plan revision plus resolved instant. One occurrence per plan may be in flight; overlap is skipped. At most the latest missed occurrence within 24 hours is caught up; older ones are `skipped`. A one-off past its deadline fails without dispatch. No historical backfill sends.

### Distribution and release

Computation plans resolve no recipient and send nothing. Distribution revalidates revision and authority, generates a fresh eligible result, requires complete coverage unless partial is governed and safe, and resolves current recipients intersecting the rule and each recipient's source and result access. A change of scope, contract, purpose, channel, sensitivity or an expired approval pauses affected delivery; broadening a rule needs new review.

**Sensitive** means personal, confidential, restricted, small-cohort or unknown classification (unknown cannot be released). **External** means outside the tenant-controlled in-app boundary. Sensitive or external release needs independent authorised review through a procedure established by governed policy; where policy confirms no procedure, other authorised actions proceed directly, but this safeguard cannot be switched off by a setting. Approval binds plan revision, recipient rule, purpose, parameters, source and definition revisions, channel and expiry, lasts at most 30 days, and self-approval and replay are refused. Plans last at most 90 days.

Immediately before each send, time, delegation, standing, source disclosure, privacy and holds, suppression, policy and evidence are rechecked. The default is a recipient-bound in-app link with a 15-minute grant (at most 60, never beyond result or plan validity); a link alone is not authority. An attachment needs explicit non-recallable release permission. External BI is a one-off or recurring plan on `approved-integration` with destinations the integration provider has approved, never an arbitrary endpoint; it sends only the minimised, schema-versioned dataset, and withdrawal is reconciled by the provider, with irretrievable copies identified. A delivery has a stable identity and numbered attempts; known transient non-acceptance retries after 1 and 5 minutes, at most 3 attempts in total; unknown custody is queried or repeated only if the channel is duplicate-safe, otherwise held. Acceptance is not delivery or reading. Revocation stops new dispatch and grants and requests withdrawal; released copies cannot be recalled.

### Exports and portability

CSV is UTF-8 with a stable header, RFC 4180 quoting, canonical decimals and explicit absence; cells beginning with formula characters or control whitespace are neutralised. JSON is a versioned envelope with result and definition references, column schema, typed values, units, lineage, cutoff, coverage and suppression. A retained CSV is a ZIP of `result.csv` and `manifest.json` with a container digest. Document formats carry coverage, cutoff, units, suppression, limitations and an accessible table. Spreadsheets receive values, never formulas. Format, version, size, digest and release scope are checked before download or dispatch; authority is rechecked before every retrieval and a detected revocation stops the stream.

### Retention, disposition and recovery

Definitions, plans, saved views, run and delivery state, metadata, dispositions and outbox are durable records; facts, results and caches are derived. Results and exports expire after their retention; content is restricted at the due time and deleted within 24 hours, or sooner where law requires; blocked or unknown disposal is reported. A lawful hold restricts access and prevents deletion only for its scope and period; erasure and restriction take precedence over reproducibility. Corrections, restrictions and withdrawals invalidate derived records, and current source access is verified before every release even if notices are late. Unresolved gaps rebuild from a consistent snapshot. Restore target is 4 hours with backup point at most 15 minutes old; restored data is reconciled against sources and outbox before release, and restore never resurrects a revoked grant. Membership or standing changes, group or tenant closure and ownership transfer restrict affected views, plans, work, caches and results at the next protected boundary.

Maintenance handlers use a stable task and cutoff identity, pages of at most 200, revision fencing and idempotent checkpoints; outbox retries are at most 3 per pass and pending records are kept.

On shutdown: stop admission, checkpoint within 30 seconds, release resources and recover without duplicate dispatch. Migrations preserve public compatibility, immutable history and active claims.

### Performance targets

With a conforming source and database: five concurrent authorised runs over 10,000 facts and at most 100 groups reach p95 ≤ 2 s over 100 requests; catalogue, status and result pages of up to 200 rows p95 ≤ 500 ms with 20 readers; a deferred 1,000,000-fact aggregate with at most 1,000 groups completes in 15 minutes; overload is refused within 1 s.

### Cache

Only eligible non-restricted results and public template metadata, namespace `reporting`, keyed by installation, domain, tenant, group, disclosure partition, purpose, definition and source revision, watermark, parameters, settings and policy (locale only for rendered values). TTL 60 s, at most 300 s. Never facts, decisions, secrets, sensitive rows or links. Source and access are revalidated before release. An outage bypasses the cache.

## Errors

Catalogue: Error Normalisation schema 1, source `reporting`, revision `1`; `inputCode` and `messageKey` are `reporting.<suffix>`. Exported as `reportingErrorCatalogue`. Unknown or unmapped errors use the generic fallback. Another owner's permitted cause is referenced, never redefined. No provider text, stack, payload or credential reaches a caller.

| Suffix | HTTP | Retry | Meaning |
|---|---|---|---|
| `invalid-input`, `invalid-parameter`, `invalid-measure`, `incompatible-quantity`, `invalid-period`, `invalid-format` | 400 | no | Malformed body, parameter, filter, measure, unit, period, recurrence or format |
| `invalid-cursor` | 400 | conditional | Restart the query |
| `unauthenticated` | 401 | conditional | Authenticate |
| `insufficient-assurance` | 403 | conditional | Step up |
| `not-authorised`, `source-denied`, `recipient-denied`, `result-restricted`, `disclosure-unsafe` | 403 | no | Scope, action, source, recipient, disclosure or eligibility refused |
| `policy-required`, `procedure-required` | 403 | conditional (`procedure-required`: no) | Missing, stale, contradictory or self-approved governance |
| `not-found` | 404 | no | Absent or concealed |
| `conflict`, `invalid-state`, `source-conflict` | 409 | conditional | Stale revision or claim, lifecycle, or conflicting source facts |
| `idempotency-conflict`, `cancelled` | 409 | no | Same request, different intent; cancellation won |
| `limit-exceeded` | 413 body, else 429 | conditional | Request, population, byte, queue, quota or concurrency limit |
| `authority-unavailable` | 503 | conditional | Authentication, Identity or Authorisation could not answer |
| `evidence-required`, `entitlement-unavailable`, `source-unavailable`, `source-incompatible`, `source-incomplete`, `time-unverified`, `settings-unavailable`, `store-unavailable`, `feature-unavailable`, `delivery-failed`, `outcome-unknown` | 503 | conditional | A required provider, contract, coverage, time, settings, store, feature or outcome is unavailable or unestablished |
| `timeout` | 504 | conditional | `timed_out` only when established, otherwise `uncertain` |
| `data-integrity`, `export-failed`, `internal` | 500 | conditional | Corruption (quarantined), known render or custody failure, unexpected failure |

`ErrorCategory` is `invalid`, `unauthenticated`, `forbidden`, `not_found`, `conflict`, `throttled`, `unavailable`, `internal` or `unclassified`. 400 codes are `invalid`; 401 `unauthenticated`; 403 `forbidden`; 404 `not_found`; 409 `conflict`; 413 and 429 `throttled`; 503 and 504 `unavailable`; 500 `internal`. Expected empty, partial and suppressed results are not errors. A retry advice of `conditional` never authorises blind repetition.

### Diagnostics

Records go to `diagnostics` with `version: 1`, `eventId`, `code` (`reporting.<suffix>`), severity by observed consequence, occurrence time, operation, trusted scope, classification, purpose, retention, disclosure and optional correlation. `ReportingDiagnosticRecord` follows Logging's diagnostic input; definitions are `reportingDiagnosticDefinitions`. Codes: `readiness.changed`, `source.read.failed`, `source.reconciliation.gap`, `run.accepted`, `run.completed`, `run.partial`, `run.cancelled`, `run.failed`, `run.unknown`, `capacity.throttled`, `export.failed`, `export.integrity.failed`, `delivery.failed`, `delivery.unknown`, `schedule.skipped`, `schedule.registration.failed`, `authority.denied`, `disclosure.blocked`, `evidence.unavailable`, `time.unverified`, `settings.invalid`, `cache.degraded`, `recovery.started`, `recovery.completed`, `recovery.failed`, `integrity.quarantined`. No values, parameters, query text, contacts or secrets; a Logging failure never rolls back a committed result or recurses.

### Accountable evidence

`ReportingAuditAssertion` follows Audit's assertion shape (`schemaVersion: 1`, `sourceEventId`, `type`, `version`, `action`, `target`, `outcome`, times, revisions, correlation, facts). Definitions are `reportingAuditDefinitions`.

| Type (`reporting.` prefix) | Capture |
|---|---|
| `definition.published`, `.withdrawn`, `.retired`; `template.published`; significant `access.denied` | standard |
| `result.accessed`, `result.drilled-down` (sensitive or privileged) | controlled |
| `export.requested`, `.released`, `.revoked` | controlled; critical for sensitive or external release |
| `plan.activated`, `.paused`, `.revoked`, `.retired` | controlled; critical for sensitive or external activation |
| `procedure.verified`, `.refused` | controlled |
| `distribution.authorised`, `.attempted`, `.outcome` | critical for sensitive or external send |
| `disposition.held`, `.released`, `.erased`, `.restricted` | controlled; critical where mandated |
| `reconciliation.performed` | controlled |
| `settings.applied` | standard or controlled |

Only an `accepted` receipt establishes custody. Critical release needs accepted authorised intent before the irreversible effect and the actual outcome after it. Missing mandatory capture refuses or holds the effect; pending capture stays durable and retries the same identity. Evidence of an attempt is never evidence of success.

## Security and information ownership

| Context | Behaviour |
|---|---|
| Public | No anonymous or guest access of any kind. A public derivative is released only through the publication owner, never as a live report |
| Personal | A person owns through their Identity-managed personal group in a permitted context; drafts, views and pins are private to it |
| Group | Owned by an Identity group in one tenant; remains with the group when the author leaves; parent, child, sibling or membership alone grants nothing |
| Tenant | Tenant-owned definitions published by an authorised tenant publisher; visibility granted explicitly |
| Installation | Curated templates and technical summaries only; no tenant facts or personal rows. Operators need verified tenant scope, purpose and delegation for support |

Ownership scope is immutable; copying creates a distinct resource, needs rights at both ends, strips grants, results, views and plans, and never crosses tenants. Sharing a definition shares no results, plans, recipients or source access. A personal result of a shared definition is not visible to others. Context switching never redirects work already admitted.

Security requirements: authorise every operation, row, group, drill-down, saved result, export and recipient on the server; verify current source and authority before computation and release; apply source eligibility before aggregation; suppress person-related groups below `minimum-cohort` distinct people together with complements and derived comparisons, and track released scope to block differencing across requests, saved views and exports, refusing output whose safety cannot be established; prevent injection, unsafe rich content, hostile source or provider data, exhaustion and insecure references; conceal existence in `not-found`; protect data in transit and storage; keep no secrets in settings, events, logs, errors or URLs. Privacy and legal constraints apply to purpose, retention, holds, erasure and transfer.

Policy facts submitted to `PolicyPort`:

```ts
interface ReportingPolicyFacts {
  purpose: string; classification: Classification; scope: Scope; sourceId: Id; recipientScope?: Scope[]
  sensitivity: 'ordinary' | 'sensitive'; channel?: string; format?: ExportFormat; cohortSize?: number
  assurance: ReportingCaller['assurance']; planRevision?: Revision; approvalAgeSeconds?: number; expiresAt?: Instant
  retentionRefs: Ref[]; estimatedFacts?: number
}
```

Unknown required policy or entitlement fails closed. Reporting holds no policy engine and grants no permission.

## Relationships with other artefacts

| Provider | Used for | Port or import | Required | Published contract |
|---|---|---|---|---|
| Authentication | Verified principal and assurance | `resolveCaller` | Yes | Target; an adapter maps `AuthenticatedPrincipal`, refusing guests and applying standing |
| Identity | Standing, context, group recipients | `directory` | Yes | Target; adapter over standing query, directory and memberships |
| Authorisation | Decisions | `access` | Yes | Target; adapter maps to its decision input and `step-up`, `unavailable` |
| Clock, Error Normalisation | Time and error catalogue | `clock`, library | Yes | Published |
| Logging, Audit | Diagnostics, evidence | `diagnostics`, `audit` | Yes | Target (Logging proposed) |
| Source owners | Facts | `ReportSource` | At least one | None publishes this port yet |
| Configuration | Managed settings | `settings` | Feature | Target |
| Scheduler | Deferred, plans, maintenance | `scheduler` | Feature | Conceptual design; published facet is elapsed intervals only |
| Workflow, Privacy, Subscription | Procedure, constraints, entitlement | `workflow`, `constraints`, `entitlement` | When applicable | Conceptual design |
| Legal Compliance, Policy | Constraints, governance | `constraints`, `policy` | When applicable | Narrow target facets; general interfaces unpublished |
| Export, Storage, Rich Text | Documents, retained bytes | `exporter`, `storage` | Feature | Export conceptual design; Storage and Rich Text published |
| Notifications, Mailer, Integrations | Channels | `channels` | Feature | Notifications conceptual design; Mailer development-only; Integrations narrow facet |
| Message Queue, Search, Caching, Observability | Transport, discovery, cache, signals | `events`, `search`, `cache`, `signals` | Optional | Message Queue and Caching published; Search, Observability conceptual design |
| UI, Theme Manager | Screens | Layer | Feature | Published |

**Provided to consumers:** server and HTTP operations, the source port, events, handlers, permission, error, diagnostic, audit, setting and event definitions, help, messages and components. Consumers supply intent, validated arguments and request identity, never their own authority decisions.

**Reconciliation outstanding before the matching feature is accepted** (none changes this contract's consumers until agreed):

1. Source owners, including Accounting, publish no `ReportSource`; Accounting's published reporting source returns measure aggregates with no current-release check or change notices and needs an adapter or agreement.
2. Scheduler has no published calendar registration; `SchedulerPort` states what Reporting needs, including monthly `last` day.
3. Notifications, Workflow, Privacy, Subscription, Export, Search and Observability have no published contract; Logging and Policy are partial; Mailer's candidate shape differs from the channel port.
4. Storage requires a group and has no expiry; Reporting enforces expiry and offers no installation-scoped retained export.
5. Group-recipient enumeration through Identity memberships needs a service authority to be agreed.
6. Declared ranges follow the reviewed target contracts (Authentication 2, Identity 2, Authorisation 5, Configuration 2); some providers' current manifests still declare their earlier implemented versions.

A provider that cannot meet a port's guarantee leaves the feature unavailable, never weakens it.

## Compatibility and versioning

- Semantic versioning of this contract; the HTTP prefix carries the major (`/v1`), events carry `typeVersion`, source declarations `contractVersion` and `schemaRevision`.
- Minor versions add only optional inputs, new fields, operations, error codes, events or optional ports. Consumers must tolerate unknown response fields, event types and error codes, using the category.
- A removal, rename, new required input or changed meaning is major. Deprecated items remain for at least one major version with a documented replacement.
- Composition refuses an incompatible source or writer version. Upgrades migrate atomically where possible and reconcile before resuming.

## Test substitutes

`@nuxt-layers/reporting/testing` gives independent development without the implementation, a database or other artefacts. Substitutes are test-only and must obey this contract, including refusals: they grant nothing without a caller and decision, keep tenant and group isolation, follow lifecycle and idempotency rules, and never stand in for persistence or a provider in an operational host.

```ts
function createReportingTestDouble(options: { now?: Instant; callers: ReportingCaller[]
  grants: { subjectId: Id; action: ReportingAction; scope: Scope }[]; sources?: ReportSource[]
  features?: Feature[]; settings?: Record<string, unknown> }): {
  asCaller(subjectId: Id, context?: ContextSelector): ReportingOperations
  setNow(now: Instant): void
  fail(operation: keyof ReportingOperations, code: SafeError['code'], certainty?: Outcome<unknown>['certainty']): void
  events(): readonly ReportingEvent[]
  audit(): readonly ReportingAuditAssertion[]
}
function createReportSourceTestDouble(declaration: SourceDeclaration, facts: SourceFact[]): ReportSource & {
  correct(facts: SourceFact[]): SourceChangeNotice; withdraw(): SourceChangeNotice
  fail(kind: 'unavailable' | 'partial' | 'conflict' | 'stale'): void }
```

Each port can be substituted by a plain object of its interface.

## Acceptance

Acceptance follows the four gates of the development protocol. G2 (this contract) is complete and independently consumable. G3 requires demonstration of, for every enabled feature:

- install and compose from this document alone within 50 lines, with a real scoped PostgreSQL and an actual authorised source; missing dependency refusal, source version conflict, migration and restart;
- every operation through typed and HTTP surfaces with equivalent permissions, validation, outcomes and errors, including cursor tampering, duplicate and conflicting requests, batch per-item results;
- every measure rule, rounding, non-additive total, missing versus zero, comparison, daylight-saving gaps and overlaps against known facts;
- isolation across installations, tenants, groups, personal contexts, parent and child tenants, removed memberships and concurrent sessions; suppression, differencing and drill-down protection; revocation during run, export and dispatch;
- cancellation races, replayed and reordered corrections, watermark gaps, interrupted commits, unknown outcomes, restore with revocations intact;
- schedules that never deliver when compute-only, review and self-approval refusal, mixed recipient outcomes, retry and expiry;
- exports including spreadsheet-injection protection, digests and revocation;
- declared diagnostics, evidence and events with correct scope and minimisation, and non-recursion on Logging loss;
- settings precedence and invalid snapshots, readiness, time-assurance loss, maintenance overdue, shutdown;
- the performance targets and limits above;
- screens through real operations, WCAG 2.2 AA manual and automated, complete `en-GB` messages and help.

G4 requires a representative host with real source operations and corrections, optional provider failure, real evidence and delivery where selected, acyclic dependencies, accepted provider versions and the applicable infrastructure gates, and compatible upgrade without private host changes.

## Files compatibility 2 — Reporting-owned migration facet

Reporting's published legacy StoragePort is retained for pinned legacy consumers, not a conforming v2 implementation. Select the versioned v2 facet for any target rebuild. No host domain logic; Reporting owns the binding, source record and finality, Storage owns bytes. Use the public Storage contracts (type-only); no runtime private import.

```ts
type ReportingFilesV2 = Pick<import('@nuxt-layers/storage/contracts').StorageService,
 'put'|'get'|'head'|'remove'|'release'|'operationStatus'|'disposalStatus'>
```

Inject storageFor('reporting') as ReportingFilesV2 in target composition in place of legacy StoragePort; the host binds the handle only. Reporting prepares exact verified Scope/Context under its own source authority (data region from deployment, group from record, installation from trusted caller); use private UploadFacts exact expected size/digest/type, all applicable current allowances, stable command sourceRef and idempotencyKey derived from durable export identity and revision. Persist command identity before effect. Only confirmed ObjectFacts.ref establishes custody; commit export record only after confirmed verified result. Accepted/pending/unknown retain operationId, do not mark export ready or create another intent. Lost reply is resolved by command identity lookup; after confirmed custody failed source commit use release with same original operation and current disposal instruction. get/head map only confirmed value and complete coverage to readable facts, confirmed absence only to absent; refused/unknown/partial remain qualified failure. Do not expose raw locators or grant URLs. For removal obtain current authority/disposal/hold outcome and expected revision; retain operation id and qualified stage evidence until actual required effects confirmed. Refused/unknown keep reference fenced and status explicit; no claim of complete erasure from live removal. A resumed command revalidates authority before result disclosure or effect. This is an additive versioned target alternative, not an incompatible replacement for legacy StoragePort. Existing Reporting scope/security/retention/acceptance remain.

## Scheduler schedule and source binding (target version 1)

The existing SchedulerPort and ReportSource interfaces remain unchanged. Reporting owns plan eligibility, parameters and distribution; Scheduler owns execution timing and receipt. register maps immutable registrationKey/planRef/planRevision to owner reporting, handler `reporting.plan-due` and a Scheduler Definition. The source revision is planRevision; start = startsAt, end = earliest non-null endsAt and expiresAt (exclusive), deadline = expiresAt; a once rule uses runAt, recurrence uses local date of startsAt in zone via Clock, localTime HH:MM → HH:MM:00, interval → step, explicit weekdays or monthDay. Use earlier fold, skip gap; a source rule requiring another policy must explicitly bind it; no UTC reinterpretation. Reporting's registered versioned handler resolves current plan/approval/recipient eligibility before effects. register accepts only committed matching registration/receipt; conflict/refusal returns refused, pending/ambiguous unknown. fence retires prior registration under exact revision and prevents new claims; only return fenced after all uncompleted valid claims/uncertain effects have been independently reconciled, plus Reporting's current plan revision fence. No false success from pause. preview uses Scheduler bounded preview (≤100 slots, ≤366 days), maps slots with actual instant; skipped civil slots have no real instant and must not be fabricated: omit them from this legacy projection, report skipped slots on the native Scheduler output. Out-of-range count or incomplete result safely refuses rather than returns deceptive empty. reconcile uses exact registrationKey and authorised stable operation identity, positively absent only after authoritative complete lookup. No direct SDK or host business adapter.

Scheduler's optional source contribution is a ReportSource supplied by Scheduler's owner: projection scheduler.execution.v1, retrieval facts, per-occurrence grain, fields scope (token), owner (token), handler (token), state (token), plannedAt (instant), actualAt (nullable instant), delayMs (nullable integer), attemptCount (integer); measures occurrence-count (count), delay-ms (average of delayMs), attempt-count (sum of attemptCount); no payload, actor, exception or raw diagnostics. Separate incident projection scheduler.incident.v1, per-incident grain fields scope, state, severity, openedAt, kind and incident-count. Version 1, restricted classification, authorised scope only, selected purpose and eligibility rule; token filters equality/in and groupable, instants ordered/range, integers ordered, nullable facts unknown rather than zero. Source owner opens bounded consistent snapshot of authorised native queries, supplies opaque watermark tied to scope/purpose/filter/period and source revisions, coverage, omissions and cursor. readBatch checks same snapshot and current access, never mixes revisions; verifyCurrent distinguishes source change, restriction, withdrawal and unknown. No detail unless explicitly authorised native fields. ReportSource adapter owned by Scheduler; Reporting consumes its declaration and honours missing coverage. Closing a schedule/incident does not erase retained source facts. Independent conformance verifies scope switching, plan revision change, missed fold/gap, ambiguous handoff, outdated cursor, withdrawal and no fabricated zero.

## Process aggregate source (target compatibility 1)

Process implements the existing ReportSource provider interface, not a private table reader or a second reporting engine. Register sourceId 'process', projectionId 'process-measures', contractVersion '1', schemaRevision 1, retrieval 'aggregates', exact source-owned purposes and eligibilityRuleRef, no detailFields and support corrections/withdrawals true. Source partitions use the actual qualified compatible provider scope and independently authorised association; no invented group or cross-scope aggregation. Supported groupable fields definition, version and outcome (tokens or positive integer version); measure IDs instances, open, blocked, overdue, cycle-time, stage-duration, due-date-attainment, returns, waivers, exceptions and contested-outcomes. Counts use count, durations use average seconds with eligible/known/missing and denominator, attainment uses ratio with explicit denominator. Process performs authorised source-side selection, grouping and minimum cohort suppression; not-known is null, never zero. Use existing ReportSource.readSnapshot/readBatch/verifyCurrent signatures and SourcePage with one generation/cutoff, safe omissions, stable cursor, watermark and current qualification before release. Withdrawn, restricted or changed watermark refuses an outdated release; no details, evidence values or personal labels. Process's native getMeasures remains independent of Reporting. Neither owner imports the other's private code; no reverse runtime dependency.
