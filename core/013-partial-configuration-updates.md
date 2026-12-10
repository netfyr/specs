<!-- specdoc-publication:eyJib2R5SGFzaCI6IjRjMzhkODMyMGQzYTRkMWI1MTc3NzFlZTkwMWZhOTc0MDk3YmQwZDdlNmEyYWQ4NTUyZDg0MGFlMDRhNDUwMjYiLCJjYW5kaWRhdGUiOiI2ZWNiMmY3YjE2MTQ2M2FkMjA1Y2YzNGYyNjc3OWRmMzg5MmUzN2ViN2FmMjU0NmQ0ZDVlYTc1ZTBkMjlhNjVhIiwiZm9ybWF0IjoxLCJuYW1lc3BhY2UiOiJuZXRmeXIvc3BlY3MiLCJub3RlSWQiOiJuZHE5azQ0ZzdOIiwicmVsYXRpb25zIjp7ImRlcGVuZHNPbiI6W3sibiI6MTAsIm5zIjoibmV0ZnlyL3NwZWNzIn0seyJuIjoxMiwibnMiOiJuZXRmeXIvc3BlY3MifSx7Im4iOjE2LCJucyI6Im5ldGZ5ci9zcGVjcyJ9LHsibiI6MTcsIm5zIjoibmV0ZnlyL3NwZWNzIn0seyJuIjoxOCwibnMiOiJuZXRmeXIvc3BlY3MifSx7Im4iOjIyLCJucyI6Im5ldGZ5ci9zcGVjcyJ9LHsibiI6MjMsIm5zIjoibmV0ZnlyL3NwZWNzIn0seyJuIjozMiwibnMiOiJuZXRmeXIvc3BlY3MifSx7Im4iOjM0LCJucyI6Im5ldGZ5ci9zcGVjcyJ9XSwic3VwZXJzZWRlcyI6bnVsbH0sInN1Ym1pc3Npb24iOiI0NWRlYjVmMi1iYzY2LTQyMjMtYTNlMi1lZjlhYWVlYTM2MTIifQ -->

# Partial Configuration Updates

Let an automation author change part of the desired state without resetting unrelated configuration. Omission, an empty value and explicit removal have different meanings. Those meanings must be defined for each resource before that resource can accept partial updates.

The first increment covers one-shot MTU and IPv4 updates on an existing physical Ethernet or veth device.

## User Scenarios & Testing

Unless a scenario specifies drift or a concurrent change, the host already satisfies the other selected policies and no other actor changes it during the request.

### User Story 1 - Change One Setting (Priority: P0)

As an automation author, I want to change an interface's MTU without having to read back and resubmit its addresses, DNS or authentication configuration.

**Why this priority**: Preserving omitted settings is the basic guarantee of a partial update.

**Independent Test**: Compare a fixed input configuration and plan, then use independent observations in a disposable integration environment. Configuration that the kernel cannot report needs a separate configuration-store observation.

**Acceptance Scenarios**:

1. **Given** an interface at MTU 1500 with addresses, DNS, authentication settings and a credential reference, **When** the request sets MTU to 1400 and no dependent setting needs to change, **Then** independent observations show the new MTU and confirm that the addresses, DNS, authentication settings and credential reference are intact.
2. **Given** two leaves in a recursively merged field map, **When** the request changes one leaf, **Then** the other retains its configured meaning. Replacing a complete list element follows that element's own contract.
3. **Given** a field that observation cannot read, **When** that field is omitted, **Then** the operation does not replace it with an empty or default value. If execution needs its value to preserve it, planning fails until the required configuration can be read.
4. **Given** query output containing addresses and MTU, **When** the caller changes MTU but submits the whole document, **Then** the retained writable address fields remain explicit desired state. netfyr does not infer edit history from the submitted values.
5. **Given** an Ethernet parent with IPv6 addresses and a VLAN child with IPv6 disabled, both at MTU 9000, **When** the caller requests MTU 1200 on the parent, **Then** planning fails before mutation if it cannot account for IPv6 shutdown on the parent or the reduction in the child's MTU. The diagnostic identifies the affected interface and dependency.
6. **Given** a backend and topology contract that support both effects in scenario 5, **When** the caller previews the request, **Then** preview identifies the parent's affected IPv6 addresses and the child's MTU change from 9000 to 1200. With the same inputs and observations, apply uses the same plan.

### User Story 2 - Clear Addresses Deliberately (Priority: P0)

As an operator, I want to distinguish leaving addresses alone from removing configured addresses, including when several policies contribute to the field.

**Why this priority**: Address removal must be explicit and respect contributions from other sources.

**Independent Test**: Plan against fixed observed addresses and several static contributions, then compare kernel addresses after applying in a disposable VM.

**Acceptance Scenarios**:

1. **Given** observed IPv4 addresses and no contribution naming the address field, **When** a request changes only MTU, **Then** addresses receive no operations. `ipv4: {}` also contributes no address leaf.
2. **Given** observed addresses and only empty contributions to `ipv4.addresses`, **When** planning runs, **Then** it explicitly removes the observed addresses without removing the interface.
3. **Given** a high-priority empty address list and a lower-priority policy that supplies the only address already on the interface, **When** the caller previews the clear, **Then** preview names the retained CIDR and its winning policy. The plan contains no operations for the satisfied address field.
4. **Given** an effective desired address list containing A and observed addresses A and B, **When** the list is applied, **Then** B is removed. Observed entries are not unioned into an explicitly managed address field.
5. **Given** removal of a primary IPv4 address that requires rebuilding its prefix group, **When** preview runs, **Then** it shows the full sequence and temporary disruption while preserving other prefix groups.
6. **Given** a static address `192.0.2.10/24` and an observed address `198.51.100.5/24` installed by an external DHCP client, **When** the effective native list contains only `192.0.2.10/24`, **Then** preview lists removal of `198.51.100.5/24` and apply removes it. The request leaves the external client's configuration alone. If the client reinstalls the address, the next plan uses the new observation.

### User Story 3 - Remove Only the Selected Configuration (Priority: P1)

As an operator, I want a clear operation to name what it removes and leave other configuration in place.

**Why this priority**: Each additional resource needs defined removal semantics before it can support partial updates.

**Independent Test**: Exercise each resource row below with populated target and unrelated values. Compare the plan and the owning subsystem's state.

**Acceptance Scenarios**:

1. **Given** a Linux bridge with two ports, its own addresses and exact membership, **When** the effective port list is empty, **Then** both ports detach and the bridge retains its addresses. The plan shows any required change to port addressing.
2. **Given** two routes and two routing rules, **When** an absence selector in each change list matches one entry, **Then** only the matching route and rule are removed. Empty change lists request no removals.
3. **Given** static DNS servers, search domains and options, **When** only the server list is cleared, **Then** the other lists are preserved. Clearing the whole static DNS configuration clears all three.
4. **Given** a static hostname and an independently managed running name, **When** a caller clears the static setting in a mode that supports persistence and omits the running name, **Then** the static setting is cleared and the running name is preserved. If the running name follows the static setting, preview shows the resulting name or rejects the request when it cannot determine it.
5. **Given** OVS metadata keys A and B and an OVN mapping, **When** A is removed, **Then** B and the OVN mapping remain. Clearing global OVS metadata also preserves separately managed OVN mappings.
6. **Given** two OVN mappings, **When** one mapping is explicitly removed, **Then** the other remains. An empty mapping change list is a no-op.
7. **Given** a PF whose VF reset values cannot be established or independently read back, **When** a request contains `vfs: []` and a valid MTU change, **Then** planning identifies the unsupported VF reset and neither change executes.
8. **Given** a controller with two ports, **When** only one port is explicitly detached, **Then** the other remains a member and omission does not detach it.
9. **Given** both global OVS metadata maps contain entries, **When** one map is cleared, **Then** the other map and separately managed OVN mappings remain.
10. **Given** a request with an informational top-level description, **When** it is applied and queried, **Then** that description does not become persisted interface configuration. Declared policy metadata remains governed by the policy contract.
11. **Given** existing routes R1 and R2, **When** the request adds a distinct route R3, **Then** preview shows only the addition and all three routes are present after apply. The same case applies to a new routing rule and a new OVN mapping with a distinct localnet.
12. **Given** a Linux bridge with exact membership and ports `eth1` and `eth2`, **When** its effective port list contains only `eth1`, **Then** preview shows `eth2` detaching and apply leaves `eth1` attached.
13. **Given** an active policy supplies global OVS key A and the OVS contract defines no precedence for an explicit removal of that key, **When** a request removes A and changes MTU, **Then** planning reports the key and policy and returns no executable plan. Neither change executes.
14. **Given** a bridge with an unlisted port, **When** an apply request explicitly allows extra ports, **Then** the port stays attached.
15. **Given** two eligible rules for table 500 and one for table 600, **When** an absence selector names table 500, **Then** preview lists both matches and apply removes only those two. A repeat with complete observations finds zero matches and performs no writes. If the same change list also names one of the table 500 rules as desired, that rule stays and only the other is removed.
16. **Given** two eligible routes differing only in metric, **When** an nmstate absence selector supplies a metric to select one of them, **Then** the adapter rejects the selector before either route is removed.
17. **Given** a request that sets and removes the same OVS key, **When** the OVS contract defines no combined result, **Then** planning identifies both instructions and rejects the whole request.
18. **Given** an OVS bridge with a local internal port and a system port, **When** the caller clears exact membership, **Then** preview shows the system port detaching and the local internal port staying attached.

### User Story 4 - Preserve Contribution Boundaries (Priority: P0)

As an operator, I want partial updates to retain the existing distinction between selecting policy definitions and merging their produced contributions.

**Why this priority**: Partial updates must preserve the existing policy selection and reconciliation rules.

**Independent Test**: Use fixed policy tiers and contributions without a live backend; inspect selected definitions, effective fields and provenance.

**Acceptance Scenarios**:

1. **Given** differently named policies supplying MTU and addresses to one device, **When** they are applied, **Then** both reach reconciliation.
2. **Given** same-name policies in two tiers, **When** the loader selects them, **Then** the higher-tier definition replaces the whole lower-tier definition. Omitted fields are not copied from the shadowed policy.
3. **Given** conflicting scalar contributions, **When** resolve mode is selected, **Then** existing precedence selects the winner and reports the conflict. Reject mode returns the conflicts without an executable plan.
4. **Given** a field no longer appears in any active contribution, **When** reconciliation runs, **Then** omission alone does not deconfigure that field.
5. **Given** two contributions supply the same address with different lifetime attributes, **When** resolve mode merges them, **Then** the conflict diagnostic identifies the address, both sources and the winner. The effective list contains the winner's complete address object. In reject mode the planner returns the conflict and no executable plan.
6. **Given** a selected stored policy named `office`, **When** a one-shot MTU request also uses `office`, **Then** planning reports the name collision before any host or policy-store write.
7. **Given** a request to change MTU on `eth0` and an unrelated selected policy whose addresses have drifted on `eth1`, **When** reconciliation would repair both, **Then** preview and apply report the unrelated `eth1` change and return no executable plan.
8. **Given** a one-shot request that wins an MTU conflict, **When** a later invocation runs with only the stored policies, **Then** those policies determine MTU. The first request did not change them.

### User Story 5 - Inspect the Result and Repeat the Request (Priority: P0)

As an automation author, I want preview to show removals before apply and a second satisfied request to perform no further changes.

**Why this priority**: Callers need to see destructive changes before apply and repeat a satisfied request without further changes.

**Independent Test**: Compare preview and apply against the same observation; inject invalid input, stale observations and execution failures.

**Acceptance Scenarios**:

1. **Given** unchanged input and observations, **When** preview and apply plan a partial update, **Then** their operations agree and preview performs no writes.
2. **Given** a completed update and unchanged surroundings, **When** the same request is repeated, **Then** no further operations execute.
3. **Given** a misspelled field, unsupported clear operation or invalid removal selector, **When** planning runs, **Then** it reports the offending resource and input path before any mutation.
4. **Given** a target is replaced or an external actor changes a required observation after planning, **When** execution revalidates it, **Then** it rejects the stale operation and requires a fresh plan. Successful earlier operations in the same plan update its expected preconditions.
5. **Given** an execution failure after some operations succeed, **When** apply returns, **Then** it retains succeeded, failed and skipped outcomes without claiming rollback or complete success.
6. **Given** an otherwise supported compatibility request that changes MTU and clears a DNS list, **When** the caller enables `override_iface`, **Then** validation identifies the option and rejects the entire request before either write. Omitting the option or setting it to `false` uses ordinary merge rules.
7. **Given** an adapter with only runtime apply available, **When** the caller requests persistence explicitly or leaves the save-to-disk default in effect, **Then** it reports unsupported persistence before mutation.

### Edge Cases

- In native state YAML, top-level `[]` supplies no states. Empty input is rejected; it does not request removal.
- In native state, an empty ordinary field map contributes no leaves. An empty provider parameter map remains a declaration under its provider contract.
- An empty address contribution does not remove addresses supplied by another active contribution.
- If preserving omitted configuration requires a value that cannot be read, planning fails rather than substituting an empty or default value.
- A removal selector with no matches is distinct from incomplete discovery; empty change lists do not mean wildcard removal.
- Expected changes from earlier operations update the plan's preconditions. Unexpected changes to required observations require replanning.
- A failure after execution starts can leave partial completion. The result retains operation outcomes without implying rollback.

## Requirements

### Functional Requirements

- **FR-001**: Partial updates MUST preserve the distinction between an omitted field, an explicitly supplied value and a supported removal or reset request through decoding, validation, planning and execution. An omitted leaf in a recursively merged field map MUST NOT become a default, an empty value or a removal request. Complete list elements and provider parameter objects MUST retain their owning replacement and default rules; an empty provider parameter map is still a declaration.
- **FR-002**: A partial request MUST limit writes to the requested fields or entries and the side effects their resource contracts require. Preview MUST show each side effect, its cause, the affected resources and their resulting state, including changes the kernel makes implicitly. If the planner cannot determine or support an effect, it MUST identify the dependency and reject the request. If ordinary reconciliation would also repair unrelated drift, preview and apply MUST identify that change and return no executable plan.
- **FR-003**: The native request MUST have a stable, explicit name. After normal policy tier selection, the engine MUST reject a request name that matches any selected policy. When the request supplies desired fields, the engine MUST submit them as an in-memory `Source::Static` contribution. The request name identifies both the policy and the contribution key. Static policy priority rules apply, including the normal default and explicit override. Typed operations carry the same request origin. If applying an update requires configured values that the engine cannot read, it MUST reject the update. Observations MUST NOT supply omitted persistent settings or secrets.
- **FR-004**: Policy selection and contribution merging MUST retain the merged reconciliation contract: whole-definition same-name tier shadowing, recursive map merging, scalar precedence, ordered list union and winning-source provenance. Overlaps alone MUST NOT be rejected. A partial-update entry point MUST NOT silently change those rules or use priority as authorization.
- **FR-005**: If every active contribution omits `ipv4.addresses`, reconciliation MUST leave observed IPv4 addresses untouched. If any contribution supplies the field, reconciliation MUST use the ordered union defined in reconciliation FR-004. The effective list controls all observed IPv4 addresses on the target, including addresses installed by an external client. Preview MUST identify each planned removal. For an explicitly empty contribution, preview MUST report each CIDR retained from another contribution and its winning source, even when there are no operations. This explanation records the merge outcome and does not count as a conflict. Disabling an address-producing provider requires a separate request.
- **FR-006**: The native request MUST use ordinary desired fields for assignments and typed, resource-specific operations for clears, resets and selected removals that those fields cannot express. Each operation MUST identify its resource and target, including any key or selector it needs. The engine MUST plan these operations alongside desired fields and keep them outside `State.fields`. Each resource contract MUST define what its lists select and what an empty list means. The adapter MUST preserve those rules. Native `ipv4.addresses: []` keeps its ordered-union semantics under FR-005.
- **FR-007**: Each resource MUST define which selector fields it supports and which entries are eligible in the target namespace. Only the supplied predicates restrict the eligible set. A selector may deliberately match several entries. Preview MUST list every match and identify which entries it will remove or retain. A complete observation with no matches is a no-op. Incomplete discovery, an unknown or ambiguous selector, or an unsupported qualifier MUST prevent execution. An empty change list requests no changes.
- **FR-008**: Native YAML MUST retain its rejection of null, unknown fields and unsupported values. Empty maps MUST NOT acquire a generic clear meaning. A compatibility adapter that accepts a source-specific clear or null value MUST translate it into an explicit supported operation before native state validation. Unsupported translations MUST fail, including when another part of the request is valid.
- **FR-009**: Changes to controller membership, address ordering or other resource dependencies MUST use an explicit plan. IPv4 address rebuilds MUST retain reconciliation FR-009's prefix-group boundaries, completeness checks and visible transient disruption. Membership clearing MUST NOT imply device deletion; creation and deletion remain separate lifecycle operations.
- **FR-010**: Preview and apply MUST use the same partial-update interpretation and planning rules. Plans MUST retain requested changes, resulting dependency changes, removals and provenance. Preview MUST perform no writes and MUST distinguish planning success from a guarantee of later execution success.
- **FR-011**: Validation MUST reject invalid or unsupported requested semantics before mutation where they can be determined from input, capabilities and required observations. Omitted unsupported domains MUST NOT require their providers merely to perform an unrelated supported update. If preserving a domain requires its provider, absence of that provider MUST be an error.
- **FR-012**: Execution MUST revalidate target identity and the observations required for destructive operations. Stale targets or unexpected changes to those observations MUST require replanning. Preconditions MUST account for successful earlier operations in the same plan under backend FR-011. Failures after execution starts MUST preserve the available per-operation results under the backend and engine contracts.
- **FR-013**: Repeated satisfied input MUST produce no further operations, including after the resource's documented normalization. IPv4 order comparison MUST retain reconciliation's distinction between order within a prefix group and kernel ordering between independent groups.
- **FR-014**: A one-shot request MUST change runtime state only. The engine MUST leave policy storage untouched and discard the request after the call. A subsequent invocation uses its own inputs and may reassert stored intent. The adapter MUST resolve the requested lifetime from the caller's option or its default, then reject an unsupported lifetime before mutation. A durable policy edit requires a separate store operation that names the policy and its expected revision. The persistence owner MUST reject a stale revision. Withdrawing a contribution or transferring ownership requires the ownership contract.
- **FR-015**: The nmstate adapter MUST reject enabled interface override (`override_iface=True` or `--override-iface`) before executing any part of the request. The error MUST identify the option and direct the caller to specify the intended interface settings. An omitted or false option uses ordinary merge rules. The option is outside native state YAML.
- **FR-016**: Mutation MUST use the authorized core apply path. Plans, observations and diagnostics MUST contain credential references only, never secret material. An MTU update MUST NOT require exporting or resubmitting an omitted authentication secret.
- **FR-017**: Each supported mode MUST name its lifetime and recovery contract. This draft adds no checkpoint or rollback guarantee to the current engine. A path presented as safe remote configuration MUST first satisfy philosophy P6 through the checkpoint contract. Failure reporting alone is not recovery.
- **FR-018**: When an explicit resource operation would clear, reset or remove an entry required by another active contribution, the planner MUST follow the resource contract's rule for that operation. If that contract defines no precedence, both conflict modes MUST reject the request before mutation, identify the target, entry and contributing source, and return no executable plan. This rule applies to explicit resource operations. Contribution merges, including empty address lists, still follow FR-004 and FR-005.
- **FR-019**: If instructions in one request both set and remove the same entry, or set a field covered by a clear or reset, the planner MUST use the owning resource's rule for that combination. Without such a rule it MUST identify the conflicting inputs and reject the request before mutation, regardless of input order.

### Resource Rules

The middle column names each operation and gives its nmstate spelling where relevant. FR-001 and FR-002 apply to every row.

| Resource | Explicit input or operation | Required behavior |
| --- | --- | --- |
| Interface fields | A supplied scalar or nested leaf | Set that field; preserve omitted leaves in recursively merged field maps. An empty ordinary field map supplies no leaves; provider parameter maps retain their declared meaning. |
| Configured addresses | Managed address list, including `[]` | The nmstate case covers configured addresses. Under FR-005, an empty native contribution supplies no addresses of its own. An explicit native IPv4 list removes observed addresses outside the effective list, including addresses installed by external DHCP clients. IPv6 requires its own state and provider contract. |
| Controller membership | Port list, `allow-extra-ports` or `controller: ""` | Omitting the list preserves membership. By default, a supplied list selects exact membership after contributions merge. Preview lists each detach. Explicitly allowing extra ports keeps unlisted ports attached for this apply. An empty controller value detaches the named port. Clearing OVS membership preserves the existing local internal port. |
| Routes | Change list in `routes.config` | Add present entries. A removal matches eligible configured routes in the target namespace by the supplied destination prefix, table and next-hop interface or address. Reject an nmstate route deletion that uses metric as a filter because its matcher ignores metric. An empty change list requests no changes. |
| Routing rules | Change list in `route-rules.config` | Match eligible configured rules by the supplied family, table, priority, source prefix and destination prefix. Additional qualifiers require support from the routing contract. A table-only selector can remove several rules. In one nmstate change list, an explicitly desired rule survives a matching absence selector in either input order. An empty list requests no changes. External-rule deletion requires checkpointed recovery. |
| Static DNS | `config: {}` or a managed server, search or option list | An empty configuration clears all static DNS. A supplied list sets the effective contents of that list, including an empty list. Omitted lists and automatic DNS policy are preserved. |
| Hostname | Static or running hostname | In a persistent mode, `config: ""` clears the static hostname. An explicit nonempty running name takes effect. Reject `running: ""`. If the running name is omitted, preserve an independently managed transient name. If it follows the static name, preview the resulting change. Reject the request if that effect cannot be determined. |
| Global OVS metadata | A key with `null`; a metadata map `{}`; `ovs-db: {}` | Remove that key; clear that map; clear global metadata, respectively. Preserve separately managed OVN mappings. Native YAML still rejects null. |
| OVN mappings | Change list keyed by localnet | Set or remove the selected mapping and preserve other localnets. An empty list requests no changes. The OVN contract owns the native representation. |
| SR-IOV VF settings | `vfs: []` | Reject the reset until the driver contract identifies each affected VF setting, its reset value and an independent way to read it back on hardware. A supported reset must list each affected VF and value in preview, preserve VF count and driver bindings, and leave other PFs alone. |
| Request description | Informational top-level description | Do not turn it into network configuration or persist it as interface intent. Interface descriptions and policy metadata retain their separate contracts. |
| Interface lifecycle | `state: absent` on an interface | Excluded. Removing the device or its configuration requires a lifecycle contract specifying the effect on dependent resources. |
| Per-interface OVS metadata | Interface metadata maps | Excluded. The OVS interface contract owns map replacement on interface records. The global OVS rules above cover the global database record. |

### Key Entities

- **Partial request**: A named, one-shot input to preview or apply. It carries explicit desired fields, typed resource operations or both.
- **Configured intent**: The selected configuration supplied by its owning source, distinct from what the host currently reports.
- **Contribution**: One source's desired fields, retaining existing policy identity, priority and provenance.
- **Removal selector**: An explicit resource-scoped description of entries to remove, resolved against complete relevant observations before execution.
- **Managed list**: The effective desired membership of a field after active contributions merge. On a field with exact membership, entries outside that list are removed.
- **Change list**: A sequence of operations on selected entries. Entries outside that selection keep their current configuration unless a defined dependency requires a change under FR-002.

## Success Criteria

- **SC-001**: Every resource row has omission, explicit-value, clear/removal, invalid-input and repeat-application cases, or a visible exclusion with its reason. Unavailable resources remain unverified, not completed.
- **SC-002**: An MTU change with no dependent effects preserves independently observed addresses, unrelated interfaces, DNS, authentication settings and credential references. When an MTU change affects IPv6 or a child VLAN, preview identifies every supported effect. For an undefined or unsupported effect, planning fails before the host changes. These checks use no secret material.
- **SC-003**: Native tests distinguish top-level `[]`, omitted `ipv4`, `ipv4: {}` and `ipv4.addresses: []`; empty input and null remain rejected. Overlapping contributions and whole-policy shadowing retain their existing behavior.
- **SC-004**: For each supported removal, preview identifies the entries that will change. For an address clear, it also identifies the addresses retained by active contributions and their winning sources. Under unchanged observations, repeating a satisfied request executes no further operations.
- **SC-005**: Invalid requests, unsupported operations, incomplete destructive observations and stale targets cannot become successful no-ops or unreported writes. Execution failures retain all available outcomes.
- **SC-006**: Each claimed resource has independent integration evidence from its owning subsystem. Kernel cases use the merged testing harness in a disposable environment; configuration-store and service cases inspect those stores or services separately. A stub-only result does not establish host behavior.
- **SC-007**: For each supported mode, record the input, environment and observed result. Verify preservation of unrelated state, repeat application, rejection of unsupported input, preview, failure reporting and behavior during concurrent changes. Check recovery, configuration lifetime and authorization against the mode's contract. For a deferred mode, identify the missing capability and explain why it is required.

## Assumptions

The table maps each `depends-on` publication number to its contract at the [governing netfyr/specs revision](https://github.com/netfyr/specs/tree/73560a078ea9a168121acd40fe2262dd428af5c2). Record the governing requirements revision and the implementation revision used for each acceptance run.

| Publication | Merged contract | Requirements retained here |
| --- | --- | --- |
| #10 | [Project setup](https://github.com/netfyr/specs/blob/73560a078ea9a168121acd40fe2262dd428af5c2/meta/000-project-setup.md) | FR-005 covers pure library tests. |
| #12 | [Policies](https://github.com/netfyr/specs/blob/73560a078ea9a168121acd40fe2262dd428af5c2/core/003-policies.md) | FR-002, FR-003 and FR-008 cover contribution production, overlapping targets and provider declarations. |
| #16 | [Testing infrastructure](https://github.com/netfyr/specs/blob/73560a078ea9a168121acd40fe2262dd428af5c2/testing/008-testing-infrastructure.md) | FR-002 through FR-004, FR-008, FR-011 and FR-014 cover disposable fixtures, prerequisites, requirement coverage, independent observations and retained evidence. |
| #17 | [Network backend](https://github.com/netfyr/specs/blob/73560a078ea9a168121acd40fe2262dd428af5c2/core/004-network-backend.md) | FR-007 and FR-009 define supported apply targets and IPv4 address observations. FR-011, FR-014 and FR-018 cover revalidation, partial execution and dry run. |
| #18 | [Reconciliation](https://github.com/netfyr/specs/blob/73560a078ea9a168121acd40fe2262dd428af5c2/core/005-reconciliation.md) | FR-003 through FR-013 cover precedence, merging, omission, writable fields, supported operations, address safety, plan output, tier selection, conflicts and stale targets. |
| #22 | [State model](https://github.com/netfyr/specs/blob/73560a078ea9a168121acd40fe2262dd428af5c2/core/006-state-model.md) | FR-004, FR-005 and FR-012 define the supported values, their ordering and the representation of independent contributions. |
| #23 | [Philosophy](https://github.com/netfyr/specs/blob/73560a078ea9a168121acd40fe2262dd428af5c2/netfyr-philosophy.md) | P2, P4, P6, P8, P9, P10 and P12 govern resource responsibilities, the core API, recovery, ownership, translation, secrets and compatibility. |
| #32 | [Schema-directed YAML](https://github.com/netfyr/specs/blob/73560a078ea9a168121acd40fe2262dd428af5c2/core/007-schema-directed-yaml-and-validation.md) | FR-010, FR-012, FR-014 and FR-024 through FR-028 cover validation, null rejection, document forms and query-to-apply preparation. |
| #34 | [Engine](https://github.com/netfyr/specs/blob/73560a078ea9a168121acd40fe2262dd428af5c2/core/008-engine.md) | FR-002 through FR-004, FR-006 through FR-011 and SC-007 cover the static apply pipeline, reports, preview, failure handling and stateless invocations. |

The backend supplies interface observations and executes the plan. Under this spec's FR-002, reconciliation determines which resources and operations a change affects. Observation alone does not grant write capability. Each resource needs a management provider or backend that supports the planned operation.

### Implementation Scope

The first increment covers a native runtime request to change MTU, manage IPv4 addresses, or do both on one existing physical Ethernet or veth device. The request selector must match exactly one such device. Zero or multiple matches fail before mutation. This limit applies to the one-shot device request. Stored policies keep their existing matching rules. Preview and authorized apply use the same planner. Acceptance covers omission, explicit clearing, addresses retained by another contribution, removal of an externally installed address, a stale target and repeat application. Check kernel results independently in the disposable backend harness. Check DNS, authentication settings and credential references in their owning stores for the MTU preservation scenario. Until the engine can establish the IPv6 and VLAN effects of an MTU change, it must reject changes that depend on those effects.

Additional resources use the same request and planning rules. Each resource contract must define which entries the backend may change and how to observe the result independently. Controller membership depends on Linux bridge or OVS port semantics. VF reset requires driver-defined values and hardware readback.

Stored policy edits require a persistence owner and a revision check (FR-014). Authorized writes and credential references follow FR-016. Safe remote apply and external-rule deletion require host-local checkpoints. Assess each resource and mode separately under SC-006 and SC-007.
