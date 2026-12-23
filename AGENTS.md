# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundary

Build Reporting, `@nuxt-layers/reporting`, to [CONTRACT.md](CONTRACT.md) and the approved design (entry *Reporting conceptual design*). Reporting turns source-owned facts into qualified reports. It never changes source records, decides entitlement or access, approves procedures, produces accounting statements, runs arbitrary queries or combines sources.

### Implementation responsibilities

- A framework-independent TypeScript core with no Nuxt, Vue or Nitro imports; HTTP and Nuxt adapters around it (ADR-0009, ADR-0019).
- The `reporting` PostgreSQL schema, migrations, outbox and idempotency records; separate migration and runtime roles; no in-memory fallback in production code.
- Every entry point, export, type, operation, event, error, permission, setting and component the contract lists, with `./testing` substitutes that obey the same refusals.
- Help in `help/`, messages in `i18n/` and the declaration files, kept consistent with the contract.
- A `STORAGE-REGISTER.md` and the required developer documentation under `docs/` once code exists.

### Contract obligations

- The contract is the public interface. Change it, the design and the declarations together; keep changes compatible as *Compatibility and versioning* requires.
- A port is Reporting's receiving boundary. Never import another artefact's private code or assume an unpublished export; refuse a feature whose provider cannot meet its port.
- Keep the composition example within 50 lines, and composition free of host-owned Reporting logic.
- Update the *Relationships* list when a provider publishes a contract.

### Conventions

- British English in prose; lower camel case fields; lower snake case database identifiers; codes, events and settings prefixed `reporting.`.
- Exact decimal arithmetic for measures; never floating point for values.
- Dependencies: permissive licences only (MIT, Apache-2.0, BSD-3-Clause), no open-core, SSPL or BSL, no Redis, Elasticsearch or Neo4j.
- Keep `toolchain.json` as recorded; run toolchain sync only when authorised and when a package manifest first exists.

### Verification

Prepare tests for every item under *Acceptance* in the contract. Tests and builds run in CI or by the owner; report what was not executed. Never present test-substitute results as operational evidence.
