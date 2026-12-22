<!-- specdoc-publication:eyJib2R5SGFzaCI6ImMxMGI3YmJiMDBjZWEzNDE1YzlmNzNjNTQ4OWQwYTQxNjJhNjlkMmNkNWFjMDFjMzJhNzc1ZDkwMGIxNDk0OTkiLCJjYW5kaWRhdGUiOiI4MTFhYWYwMjBkZTFhMTE1OWIzYTZmNjA0ODMzYWIwZThiNDIzYTQ2MWIyNzFjOTQ2ZTZkM2RmODEzNTRmZDU2IiwiZm9ybWF0IjoxLCJuYW1lc3BhY2UiOiJuZXRmeXIvc3BlY3MiLCJub3RlSWQiOiIxbHo1MWg0TE9GIiwicmVsYXRpb25zIjp7ImRlcGVuZHNPbiI6W3sibiI6MTIsIm5zIjoibmV0ZnlyL3NwZWNzIn0seyJuIjoxNiwibnMiOiJuZXRmeXIvc3BlY3MifSx7Im4iOjE3LCJucyI6Im5ldGZ5ci9zcGVjcyJ9LHsibiI6MTgsIm5zIjoibmV0ZnlyL3NwZWNzIn0seyJuIjoyMiwibnMiOiJuZXRmeXIvc3BlY3MifV0sInN1cGVyc2VkZXMiOm51bGx9LCJzdWJtaXNzaW9uIjoiNTA4YmFkMWQtZTcyYi00NDc2LWI1NDYtNjY5NzRmMjdjY2ZlIn0 -->

# Feature Specification: Engine

Orchestrate the existing crates through one Rust library API. The engine owns sequencing, conversion between crate types, error mapping, and report rendering. Matching, precedence, merging, planning, and execution remain defined by SPEC-001, SPEC-003, SPEC-005, and SPEC-004. Frontends are thin callers of this API (philosophy P4).

This specification covers one-shot static configuration through three logical operations: apply, query, and preview. `diff` and `plan` are aliases for preview. It requires no daemon or event socket (philosophy P5). Dynamic providers, checkpoints, rollback, lease expiry, drift monitoring, persisted ownership, and frontend behavior are separate deliverables.

## User Scenarios & Testing

### User Story 1 - Apply Static Configuration (Priority: P0)

An administrator applies static policy. The engine loads policy tiers, selects whole definitions by name, produces contributions, queries observed state, reconciles, executes, and returns a structured report. Re-applying satisfied policy executes no operations.

**Why this priority**: Applying policy is the engine's main configuration operation.

**Independent Test**: Check orchestration through the public API with a stub backend. Check kernel changes through the SPEC-008 harness in a disposable veth environment, using independent `ip -j` observations.

**Acceptance Scenarios**:

1. **Given** a policy configuring MTU and an IPv4 address on a veth, **When** apply runs, **Then** both changes are independently observable in the kernel and the report lists them as succeeded.
2. **Given** the same policy already applied, **When** apply runs again, **Then** no operations execute and the report shows a fully satisfied plan.
3. **Given** differently named policies targeting the same device with conflicting field values in resolve mode, **When** apply runs, **Then** both contributions reach reconciliation, the winner is applied, and the conflict diagnostic is retained.
4. **Given** reject mode with conflicts, **When** apply runs, **Then** no operations execute and all conflicts are reported.
5. **Given** an operation fails mid-plan, **When** apply runs, **Then** independent operations still execute and the report preserves every succeeded, failed, and skipped outcome under SPEC-004's partial-completion contract.
6. **Given** a policy selector matching no device, **When** apply runs, **Then** no operation targets an invented device and the unmatched policy is reported.
7. **Given** a selected policy declaring a dynamic provider, **When** apply or preview runs, **Then** it fails before backend query or execution, with a structured error identifying the policy and provider.
8. **Given** valid same-name policies in two tiers, **When** apply runs, **Then** only the whole higher-tier definition produces contributions. A dynamic declaration in the shadowed definition does not reject the selected static policy.
9. **Given** invalid policy input or duplicate policy names within one tier, even if a higher tier contains a valid replacement, **When** apply or preview runs, **Then** loading fails before backend query or execution.
10. **Given** query-form YAML requiring apply preparation, **When** apply or preview runs, **Then** the caller's SPEC-002 `ApplyOptions` reaches the loader and preparation warnings remain available in the result.

### User Story 2 - Query Current State (Priority: P0)

A caller obtains current state as structured data and query-form YAML from the same observation.

**Why this priority**: Frontends need one observation contract for inspection and editable configuration.

**Independent Test**: Supply known observations and diagnostics through a stub backend, then compare structured and YAML results with the SPEC-001 model and SPEC-002 encoding rules.

**Acceptance Scenarios**:

1. **Given** observed devices, **When** query runs, **Then** structured state and YAML describe the same observation, with query diagnostics retained separately from state fields.
2. **Given** a name selector for a missing interface, **When** query runs, **Then** it returns `NotFound`; a broader selector with no matches returns an empty result.
3. **Given** incomplete observations or optional enrichment failures, **When** query returns available state, **Then** its result preserves the backend's diagnostics and completeness information without fabricating fields.

### User Story 3 - Preview Changes (Priority: P1)

A caller inspects the plan and backend validation without changing the system.

**Why this priority**: Preview exposes conflicts, destructive address sequences, and unsupported operations before apply.

**Independent Test**: Compare preview and apply plans against identical stub observations. Assert that preview queries state and calls `dry_run` without calling backend `apply` or issuing writes.

**Acceptance Scenarios**:

1. **Given** unchanged policy, options, and observed state, **When** preview and apply plan changes, **Then** they produce the same operation sequence; preview invokes `dry_run` and performs no writes.
2. **Given** target or capability validation failures, **When** preview runs, **Then** the preview result retains the `DryRunReport` failures and reconciliation diagnostics, and no planned operation is counted as a successful write.
3. **Given** identical inputs, **When** callers use `diff` or `plan`, **Then** both return the same preview output.

### User Story 4 - Apply and Preview In-Memory Policies (Priority: P0)

A caller supplies a named YAML document directly to the engine. For example, a Kubernetes controller can preview a configuration it already holds in memory without staging a policy file.

**Why this priority**: Automation needs the same validation and planning rules as file-based callers without managing temporary directories.

**Independent Test**: Use a stub backend with fixed observations. Compare a document named `uplink` with the same YAML loaded from a tier containing only `uplink.yaml`.

**Acceptance Scenarios**:

1. **Given** the same content, logical name, options and observations, **When** callers use either source, **Then** policy names, warnings, contributions and plans agree. Preview calls only query and dry-run; apply executes the same plan.
2. **Given** a configured tier containing an invalid file, **When** the caller supplies a valid in-memory document, **Then** the operation uses only that document and creates no temporary file.
3. **Given** a sequence of policies, **When** an entry is invalid or a policy name repeats, **Then** the whole document fails before any backend call. Malformed YAML and a second YAML document also fail without falling back to files.
4. **Given** a policy containing static fields and a dynamic provider, **When** applied or previewed from memory, **Then** FR-004 rejects it before any backend call.

### Edge Cases

- No policy directories exist, or every configured tier is empty: apply succeeds with an empty plan; absent tiers are not errors.
- A policy file cannot be read or fails validation: apply and preview fail before backend query, retaining tier, path, and the originating failure.
- Duplicate policy names within one tier fail loading; valid same-name definitions across tiers follow SPEC-005's whole-definition shadowing.
- A planned target disappears or changes identity: the backend reports `NotFound` or `StaleState`; the engine does not silently configure a replacement device.
- The engine lacks write privileges: the report preserves `PermissionDenied` and the affected operation context.
- Backend query fails: apply and preview stop before reconciliation. An incomplete address observation must retain the information needed to reject unsafe destructive planning.

## Requirements

### Functional Requirements


- **FR-001 (operations)**: The engine MUST expose apply, query, and preview through its public Rust API. `diff` and `plan` MUST alias preview. Frontends MUST be able to perform these operations through the engine alone. Re-applying satisfied policy MUST execute no operations.
- **FR-002 (pipeline)**: By default, apply and preview MUST load every configured tier atomically through SPEC-003 and select whole policies by name under SPEC-005 FR-011. The default ordered roots and same-name shadowing MUST follow SPEC-005; callers MAY override the roots. Callers MAY instead supply one document under FR-012. For either source, the engine MUST produce contributions, convert them under FR-003, reject dynamic sources under FR-004, query observed state, reconcile, and finally invoke SPEC-004 `apply` or `dry_run`. Callers MUST be able to supply SPEC-002 `ApplyOptions` and SPEC-005 `MergeOptions`, retaining their specified defaults. Loader warnings, query diagnostics, and observation completeness MUST survive orchestration. Differently named overlapping contributions MUST reach reconciliation; only reconciliation's selected conflict policy decides whether conflicts prevent a plan.
- **FR-003 (contribution conversion)**: Each produced static contribution MUST become a SPEC-005 `Contribution` keyed by its selected policy's unique name. Conversion MUST preserve its match, device type, fields, priority, and source. Keys MUST remain stable under input reordering; the engine MUST NOT merge contributions or invent keys to bypass SPEC-005's duplicate-key rejection. Future providers must include their registered location in their origin key under SPEC-005 FR-003.
- **FR-004 (static-only semantics)**: A selected policy declaring a dynamic provider, or a produced dynamic contribution, MUST fail apply and preview before backend query or execution. The structured error MUST identify the policy and provider. Shadowed definitions do not produce contributions. Query MUST NOT load or produce policy contributions.
- **FR-005 (namespace)**: The engine MUST use an injected backend bound to the current network namespace, supporting stub injection under SPEC-008. Accepting a different namespace or coordinating multiple namespaces is out of scope.
- **FR-006 (apply report)**: The result MUST retain the complete SPEC-004 `ApplyReport`, loader warnings, query diagnostics, and SPEC-005 diagnostics, including conflicts and unmatched policies. Deterministic JSON MUST include `schema_version`, overall success, every per-operation outcome and skip reason, and the originating context, errno, and extack where available. Text MUST present the same information grouped by device, with diagnostics lacking a device shown separately. Partial completion MUST NOT become success or lose outcomes through error mapping. Frontends present rendered output; the engine MUST NOT write output streams.
- **FR-007 (query)**: Query MUST return structured SPEC-001 state and SPEC-002 query-form YAML from the same observation. Its result MUST retain backend diagnostics and observation completeness. Selection MUST follow SPEC-001 and SPEC-004 FR-008: a name-selected missing interface returns `NotFound`, while a broader selector with no matches returns an empty result. YAML encoding MUST follow SPEC-002 FR-019 through FR-023.
- **FR-008 (preview)**: Preview MUST use the same planning pipeline as apply, then call SPEC-004 `dry_run` without writes. Its result MUST retain the plan, `DryRunReport`, loader warnings, query diagnostics, and reconciliation diagnostics. The operation sequence MUST match apply's plan for identical inputs, options, and observed state. Rendering MUST preserve SPEC-005 FR-010's plan representation. A successful preview MUST NOT claim completed writes or guarantee later kernel acceptance; apply still revalidates its targets.
- **FR-009 (errors)**: A structured engine error type MUST distinguish loading and production failures, reconciliation validation and conflict failures, address-safety failures, backend query/apply/dry-run failures, dynamic-source rejection, and internal failures. Errors MUST retain their originating error and context. Failures after execution starts MUST preserve the complete available backend report. Cancellation and transport failure MUST NOT be reported as success.
- **FR-010 (library boundary)**: The engine MUST live in `crates/netfyr-engine`. It MUST NOT call process exit, write stdout or stderr, use global mutable state, or require a specific async runtime. Any threads or processes it starts MUST remain owned by the engine. Cancellation MUST preserve SPEC-004's failure-reporting contract without implying rollback. CLI, daemon, and wire-adapter behavior belongs to later specifications.
- **FR-011 (checkpoints deferred)**: This spec MUST NOT arm, bypass, or claim checkpoints or rollback. A checkpointed apply path must be specified before apply is presented as safe remote configuration (philosophy P6). The operation surface MUST permit a future checkpointed path with a confirmation window.
- **FR-012 (in-memory policy input)**: The public Rust API MUST accept YAML text and a non-empty logical document name for apply and preview. For that invocation the document replaces all policy tiers. The engine MUST NOT inspect policy roots, stage files, or read process stdin. Frontends acquire the input. The loader MUST apply SPEC-003 single-file rules atomically, using the logical name as the filename stem for generated names and as the source in load diagnostics. Explicit policy names retain their meaning. Load errors MUST identify the document and preserve the cause without inventing a filesystem path. Existing filesystem callers MUST retain their current behavior.

### Key Entities

- **Engine operation**: One orchestration: apply, query, or preview (diff/plan).
- **Contribution origin key**: The selected policy's unique name; future providers also include their registered location.
- **Engine result**: Structured observations, plan, or execution outcomes with the warnings and diagnostics produced along that operation's pipeline.
- **Engine error**: A structured cause with originating context and any available partial-completion report.

## Success Criteria

- **SC-001**: Apply changes kernel state as requested in a disposable veth environment, checked independently with `ip -j` under SPEC-008.
- **SC-002**: Re-applying satisfied policy executes no operations.
- **SC-003**: Preview and apply produce the same planned operation sequence under unchanged inputs, options, and observations. Preview performs no writes and retains dry-run validation failures.
- **SC-004**: Query matches independent kernel observation and SPEC-002's YAML encoding contract; diagnostics and completeness remain available to callers.
- **SC-005**: A dynamic declaration in a selected policy fails apply and preview before backend query or execution, identifying the policy and provider.
- **SC-006**: Errors retain structured origin and context; execution failures retain all available outcomes. No frontend-visible panic or output-stream write replaces the result.
- **SC-007**: Reusing an engine instance is equivalent to a fresh invocation with the same inputs and observations; previous calls do not accumulate policy or plan state.
- **SC-008**: Text and JSON renderings are deterministic for fixed results, and diff and plan produce identical output.
- **SC-009**: Tier selection precedes production. Different names retain independent overlapping contributions; duplicate names within a tier fail before backend query.
- **SC-010**: With fixed options, observations and backend responses, equivalent file and in-memory inputs produce identical contributions, plans, warnings and execution outcomes except for source locations. Tests cover a bare mapping, a sequence mixing bare and named policies, and `[]` with no fallback to configured tiers.

## Assumptions

- Depends on SPEC-000 (workspace), SPEC-001 ([State Model](https://md.netfyr.io/QFmZOCMSqs)), SPEC-002 ([Schema-Directed YAML and Validation](https://md.netfyr.io/IqBaKitz23)), SPEC-003 ([Policies](https://md.netfyr.io/7OuPLIocNU)), SPEC-004 (network backend), and SPEC-005 (reconciliation).
- The policy contract is the revision published by [Policies PR 33](https://github.com/netfyr/specs/pull/33), merged at `acf6944a3f08fb2ad767cf3d5879c90b199b5038`: its FR-003 retains overlapping contributions for reconciliation. Production-time rejection of overlapping targets is not the engine's contract.
- Implementation of YAML query rendering and query-form apply preparation requires the replacement SPEC-002 in [PR 32](https://github.com/netfyr/specs/pull/32) to be merged. Approval of this engine does not substitute for that merged dependency; implementation must pin a governing requirements revision containing it.
- Dynamic providers, drift handling, persisted ownership, checkpoints, and frontends remain later deliverables under philosophy P3 through P6. This static engine neither arms nor bypasses checkpoints.
- Testing follows SPEC-008: orchestration uses in-process stub backends; kernel behavior uses the pytest and probe harness in disposable veth environments. CLI end-to-end tests belong to the frontend spec.
