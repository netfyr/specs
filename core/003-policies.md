<!-- specdoc-publication:eyJib2R5SGFzaCI6IjMyMDI0MGM5Y2IyZTgzMThkMmE4YWIxNWQwNTQ1Zjg1NmRiOWUzMmFjOWE1NzcwM2Y2MjEwMjJlZTg2N2MwMDQiLCJjYW5kaWRhdGUiOiI0Y2Q0MDNlNGQ1YWNiMWVmZmZlZDU4OTQ5ODlkMDY5YmViMDEzYjJhY2FiNjY4MmUwYzJiNTVlOWMyNjNmM2U0IiwiZm9ybWF0IjoxLCJuYW1lc3BhY2UiOiJuZXRmeXIvc3BlY3MiLCJub3RlSWQiOiI3T3VQTElvY05VIiwicmVsYXRpb25zIjp7ImRlcGVuZHNPbiI6W3sibiI6MTAsIm5zIjoibmV0ZnlyL3NwZWNzIn0seyJuIjoxNSwibnMiOiJuZXRmeXIvc3BlY3MifSx7Im5vdGVJZCI6IklxQmFLaXR6MjMifV0sInN1cGVyc2VkZXMiOm51bGx9LCJzdWJtaXNzaW9uIjoiZTQ1MDY5YzItNmYwMS00ZTZiLWI4YTQtNGJiNzM4N2JiNWJjIn0 -->

# Feature Specification: Policies

Implement the policy data model and state production. Policies are the user-facing unit of configuration: they wrap desired state with structural identity (name and match) so the system can identify what device to target, and may carry optional uninterpreted metadata. A policy carries a static contribution (inline fields) and any number of dynamic providers (DHCP, IPv6 router advertisements, etc.), expressed as recognized trigger keys sitting alongside the static fields: a user can add static addresses in `ipv4.addresses`, while a provider such as `ipv4.dhcp4` can add addresses dynamically. This initial implementation uses compiled declarations; loading external plugin manifests and running state factories under philosophy P3 and P5 are later deliverables. The fixed, compile-time provider registry defined by this specification (FR-008) is the single source of truth for trigger locations, provider kinds, parameter schemas, source families, and default priorities. Several policies (and several providers) may target the same device; each is an independent contribution, and the reconciliation engine merges all of a device's contributions by priority against current system state. The bare-state shorthand makes the common case trivial: a user drops a YAML file describing an interface and it just works.


## User Scenarios & Testing

### User Story 1 - Define and Load Explicit Policies (Priority: P0)

A user writes a YAML policy with `kind: policy` to declare desired configuration for a network device. The policy contains a name, a non-empty match identifying the target, and a set of fields describing what should be configured. Most fields become the policy's static contribution; any field that matches a registered nested provider trigger (e.g. `ipv4.dhcp4`) is instead a dynamic provider declaration. Processing a policy produces its static contribution as a `State` (tagged with the policy's source) and one provider declaration for each recognized trigger.

**Why this priority**: Policies are the primary input to the reconciliation engine. Without them, the system has no desired state to apply.

**Independent Test**: Create a policy with inline state fields and a provider trigger key, produce state, and verify the static `State` has the correct fields and source and that a provider declaration is produced for the trigger.

**Acceptance Scenarios**:

1. **Given** a policy with inline state setting mtu=1500, **When** state is produced, **Then** it yields one `State` with mtu=1500 and `Source::Static { policy }` carrying the policy name.
2. **Given** a policy with no device type, state fields, or dynamic providers, **When** state production is called, **Then** an error is returned.
3. **Given** policy A targets eth0 with mtu=9000 and policy B targets eth1 with enabled=true, **When** `produce_all()` is called, **Then** the resulting list of States has one contribution for eth0 and one for eth1.
4. **Given** policy A targets eth0 with mtu=1500 and policy B also targets eth0 with mtu=9000, **When** `produce_all()` is called, **Then** the list stores both as contributions (no error); the effective mtu is decided later by merge during reconciliation.
5. **Given** a policy with a static address under `ipv4.addresses` and an `ipv4.dhcp4` trigger, **When** state is produced, **Then** it yields one static `State` (source `Source::Static { policy }`, containing the address) and one DHCP provider declaration carrying the DHCP parameters and the declaring policy's name.

### User Story 2 - Auto-Wrap Bare State YAML as Policies (Priority: P1)

A user drops a YAML file describing an interface without using the full `kind: policy` syntax. When a YAML document has no `kind:` field (or `kind: state`), it is auto-wrapped into a policy. The policy name is derived from the filename. A file whose top level is a sequence of mappings (the multi-state form, SPEC-002 FR-014) produces one policy per entry; auto-wrapped entries are named by list position, while explicit policies keep their declared names. This makes the common case trivial: a user drops a YAML file and it just works without needing to learn the full policy syntax.

**Why this priority**: The bare-state shorthand is the primary onboarding experience. Most users will start with simple YAML files before learning the policy syntax.

**Independent Test**: Load a bare-state YAML file and verify it produces a correctly named policy with the expected match and fields.

**Acceptance Scenarios**:

1. **Given** a file "eth0.yaml" containing YAML with match and fields but no kind, **When** loaded via `load_policy_file`, **Then** a policy named "eth0" is produced.
2. **Given** a file "switches.yaml" whose top level is a sequence of two device mappings, **When** loaded via `load_policy_file`, **Then** policies named "switches-1" and "switches-2" are produced, in list order.

### User Story 3 - Load Policies from Directories (Priority: P1)

An administrator organizes policies in a directory tree. The system loads all `.yaml`/`.yml` files recursively in lexical relative-path order, skipping paths with hidden components (dot-prefix). Duplicate policy names are rejected regardless of whether they occur within one file or across files, preventing ambiguity about which policy is active.

**Why this priority**: Directory-based loading is a building block for a later three-tier configuration system (`/usr/lib`, `/etc`, `/run`); precedence and masking between configuration directories are outside this specification.

**Independent Test**: Create a directory with multiple YAML files (including hidden files and subdirectories), load via `load_policy_dir`, and verify correct files are loaded and duplicates are rejected.

**Acceptance Scenarios**:

1. **Given** a directory with "eth0.yaml" and "subdir/eth0.yaml", **When** loaded via `load_policy_dir`, **Then** an error is returned about duplicate policy name "eth0".
2. **Given** a directory with ".backup.yaml" and "eth0.yaml", **When** loaded via `load_policy_dir`, **Then** only "eth0.yaml" is loaded.

### Edge Cases

- What happens with mixed entries (bare + explicit policy entries in one top-level sequence)? Each entry is handled per its `kind`; both are valid in the same file.
- What happens with unknown `kind` values? They produce errors.
- What happens with a misspelled or unregistered trigger key (e.g. `ipv4.dhcp5`)? It remains in the candidate static fields, where writable schema validation rejects it as an unknown field (SPEC-002 FR-010).
- How are policy names derived from files whose top level is a sequence? Each entry is named independently: an auto-wrapped entry gets a numeric suffix by list position (`"filename-1"`, `"filename-2"`), and an explicit `kind: policy` entry uses its `name` field. A single mapping document gets no suffix. One optional leading `---` marker is accepted, but a second YAML document is rejected; a top-level sequence is the only multi-entry form (SPEC-002 FR-014).



## Requirements

### Functional Requirements

- **FR-001**: A policy MUST have:
  - `name`: a non-empty identifier (e.g., `"eth0-config"`), unique within a loader result and within a `PolicySet`.
  - `match_spec`: a non-empty `Match` (from SPEC-001) identifying the target device.
  - `device_type`: the state technology type, stored separately from `fields` as required by SPEC-002 FR-017. It is empty when neither explicit nor implied by a registered state fragment.
  - `fields`: an insertion-ordered map of inline configuration fields. Most entries are the policy's static contribution; an entry matching the provider registry is a dynamic provider declaration instead (see FR-008). The in-memory map MAY be empty so `produce()` can report a normal error for an empty programmatically constructed policy.
  - an optional `priority: i32` for the static contribution, overriding `Source::Static { policy }.default_priority()` (SPEC-001 FR-003).
  - optional `metadata`: an insertion-ordered map of strings to `Value`s. Values use SPEC-002's structural YAML restrictions but are not schema-interpreted. Metadata is retained unchanged in the loaded `Policy`, but is not copied into a produced `State` or `ProviderDecl`.

- **FR-002**: State production from a policy MUST:
  1. Walk the policy's `fields` in insertion order, extracting one `ProviderDecl` (see FR-008) for each registered nested trigger and removing that trigger key from its enclosing object.
  2. Remove any enclosing map left empty solely because its provider triggers were extracted. This prevents an otherwise valid provider-only policy such as `ipv4: { dhcp4: {} }` from producing a meaningless static `ipv4: {}` contribution.
  3. If fields remain after extraction or `device_type` is non-empty, copy that static content into a `State`, set its `source` to `Source::Static { policy }` with the policy name, set its `priority` to the policy override or that source's default priority, set its `Match` from the policy's `match_spec`, and copy `device_type`.
  4. Return the static `State` (if any) and the extracted provider declarations.

  An error MUST be returned if the policy has no static content and no extracted provider declarations. A `ProviderDecl` is a parsed declaration only; the running provider that turns it into `State` values over time is defined by a later provider-framework specification, so nothing in this crate executes providers. Trigger recognition MUST use only the registry from FR-008; extraction MUST NOT maintain a second list of provider kinds.

- **FR-003**: `PolicySet` MUST be an insertion-ordered keyed collection of policies. Inserting a duplicate non-empty policy name MUST return an error and MUST NOT replace the existing policy. `produce_all()` processes policies in insertion order, collects every static `State` into one ordered list (per SPEC-001 FR-007, including several contributions that target one device), and gathers `ProviderDecl`s in policy and field order. Because each declaration carries its policy name and trigger location (FR-008), the gathered list need not be keyed by policy. It MUST NOT error when multiple policies target the same device; overlapping contributions are resolved later by reconciliation. Production is atomic: if any policy fails, `produce_all()` returns an error and no aggregate output.

- **FR-004**: A YAML document with `kind: policy` MUST be parsed as a policy. Static configuration and dynamic providers coexist as ordinary fields in one document, distinguished only by whether a key matches a provider trigger registered under FR-008, not by which section they are written under:
  ```yaml
  kind: policy
  name: my-eth0
  match:
    name: eth0
  mtu: 9000                   # static field (Source::Static default priority)
  ipv4:
    addresses:                 # static field
      - ip: 10.0.1.50/24
    dhcp4:                     # recognized trigger -> ProviderDecl, not a static ipv4 field
      send-hostname: true
      route-metric: 100
  ```
  The `kind`, `name`, `match`, `type`, `metadata`, and `priority` keys are policy structure, not fields. The non-empty `match` section builds `Match`, and `type` is decoded into `Policy.device_type`; every remaining top-level key is a field laid out exactly as in the bare form (FR-005) and in state YAML (SPEC-002 FR-017 and FR-019). `ipv4.dhcp4` sits next to `ipv4.addresses` because both describe the interface's IPv4 configuration, one static and one dynamic, without the user needing to say which is which beyond using the recognized key. This lets a user run DHCP and set a static address on the same interface from a single file.
  The optional `metadata` map defined by FR-001 allows third-party tools to attach labels, timestamps, or `managed-by` tags without turning those annotations into state fields or requiring the engine to interpret them. This specification defines loading and in-memory retention of metadata, not a policy serializer.
- **FR-005**: When a YAML document has no `kind:` field (or `kind: state`), it MUST be auto-wrapped into a policy:
  ```yaml
  # eth0.yaml: auto-wrapped into a policy named "eth0"
  match:
    name: eth0
  mtu: 9000
  ipv4:
    addresses:
      - ip: 10.0.1.50/24
    dhcp4:
      send-hostname: true
  ```
  - Policy name derived from the filename stem (e.g., `eth0.yaml` -> `"eth0"`).
  - In bare form, `kind`, `match`, `type`, `metadata`, and `priority` are reserved structural keys. `type` follows SPEC-002 routing; FR-010 defines its query-form normalization. Every other top-level key is treated as a state field, exactly as in the explicit `kind: policy` form (FR-004), including nested triggers recognized by FR-008. Unlike explicit-policy `name`, a bare top-level `name` is a state/query field: FR-010 uses it for automatic matching and then drops it as read-only. A bare document may therefore declare dynamic providers the same way an explicit policy does.
  - A file whose top level is a sequence of mappings produces one policy per entry, in list order. Each entry is handled independently: bare entries are auto-wrapped and named by list position (`"filename-1"`, `"filename-2"`), while explicit `kind: policy` entries use their declared names. A single mapping document gets no suffix.
  - A sequence may mix bare entries and explicit `kind: policy` entries; each is handled per its `kind`.
  - One optional leading `---` marker is accepted. A second document MUST be rejected; per SPEC-002 FR-014, a top-level sequence is the only multi-entry YAML form.
  - Unknown `kind` values produce errors.

- **FR-006**: `load_policy_file(path, options: ApplyOptions)` MUST return `Result<LoadOutcome, PolicyError>`, where `LoadOutcome` contains `policies: Vec<Policy>` in input order and all apply-preparation `warnings` in encounter order. `ApplyOptions` is defined by SPEC-002 FR-025. The loader MUST read at most one YAML document whose top level is a mapping or sequence, accept one optional leading marker, auto-wrap bare entries, and reject duplicate policy names within the file. An empty sequence returns an empty successful outcome. Any error returns no policies or warnings.

- **FR-007**: `load_policy_dir(path, options: ApplyOptions)` MUST return the same `LoadOutcome` shape as FR-006. It MUST recursively load `.yaml` and `.yml` files in lexical order by relative path, preserve each file's document order, reject duplicate policy names across the complete result, and aggregate warnings in that same order. It MUST skip every path containing a dot-prefixed component and MUST NOT follow directory symlinks. Any error is atomic and returns no outcome.

- **FR-008**: `netfyr-policy` MUST define one fixed, compile-time `ProviderRegistry`. Registrations MUST be stored and iterated in the order in which they appear in the registry declaration; this specification calls that deterministic order "registry order." Each registration MUST contain a unique provider `kind`, one nested trigger (`Nested { domain, key }`), a provider source family supported by `Source`, that source's default priority (SPEC-001 FR-003), and an embedded parameter schema using the SPEC-002 custom dialect. The same registration MUST drive schema composition, trigger recognition, parameter validation, extraction, and declaration construction; no duplicate trigger or provider-kind table is permitted. List triggers and other multi-instance provider syntax are outside this specification.

  The initial registry MUST contain these nested registrations:

  | Trigger | Kind | Source family |
  |---------|------|---------------|
  | `ipv4.dhcp4` | `dhcp4` | `Dhcp` |
  | `ipv6.dhcp6` | `dhcp6` | `Dhcp` |
  | `ipv6.ra` | `ra` | `Ra` |

  Their trigger values MUST be parameter mappings. The `dhcp4` parameter mapping MUST be closed and MAY contain only `send-hostname` (boolean) and `route-metric` (integer with minimum 0); both are optional. The initial `dhcp6` and `ra` parameter schemas MUST be closed empty objects; non-empty mappings are rejected until an approved provider specification adds named parameters. Recognizing those declarations does not enable IPv6 state application or run a provider. Additional singleton providers may be added only by changing the compile-time registry.

  `netfyr-state` MUST expose a generic API for adding schema nodes to a `SchemaRegistry`. `netfyr-policy` MUST use this API to add writable provider-trigger schemas, in registry order, to a registry containing SPEC-002's built-in state schemas. Provider schemas remain owned by `netfyr-policy`; they do not become built-in state schemas, and `netfyr-policy` MUST NOT implement a separate validation engine.

  A recognized trigger MUST parse into a `ProviderDecl` with:
  - `kind`: the registration's provider identifier.
  - `source`: the registration's provider source family, allowing a later specification to construct `Source::Dhcp { policy }` or `Source::Ra { policy }` for the initial registrations (SPEC-001 FR-003).
  - `policy`: the declaring policy's name.
  - `location`: the trigger's dotted path (e.g. `ipv4.dhcp4`).
  - `priority`: the registered source default. Provider declarations have no generic inline priority override; the static override in FR-001 is separate.
  - `params`: the trigger object's complete contents as an insertion-ordered, schema-decoded parameter map.
  - `match_spec`: copied from the policy.
  - `device_type`: copied from the policy so later provider states do not lose its technology context.

  `(policy, location)` uniquely identifies a declaration. Updating a provider means replacing the policy and regenerating its declarations. Running a provider and turning a declaration into `State` contributions remains the responsibility of a later provider-framework specification.

- **FR-009**: After parsing and any bare-state normalization required by FR-010, policy processing MUST validate the complete policy before extracting declarations or producing static state. The policy's `device_type`, `match_spec`, ordinary fields, and provider trigger keys are combined into a candidate desired `State` and passed to `validate_writable()` on the composed registry from FR-008 (SPEC-002 FR-009). Ordinary fields follow SPEC-002's state schemas; each provider trigger and parameter map follows its registration. Validation MUST collect errors deterministically under SPEC-002 FR-010 and FR-011. A failure rejects the complete policy and produces neither a `State` nor a `ProviderDecl`; extraction begins only after validation succeeds.

- **FR-010**: Before state normalization, the bare wrapper MUST consume and retain its `kind`, `metadata`, and `priority` structural keys so they are not presented to state validation. A bare mapping whose decoded `Match` is empty, whether `match:` is absent or `{}`, MUST then follow SPEC-002's query-edit-apply behavior (FR-024 through FR-028). It MUST use the caller's `ApplyOptions` and the composed registry from FR-008 so registered providers remain valid during normalization. The configured strategy generates the match (using top-level `name` by default), read-only fields are dropped, and all warnings are returned through `LoadOutcome`. As required by SPEC-002 FR-027, a query-form top-level `type` becomes `match.type` and `Policy.device_type` is empty; it is selector identity, not static desired content. A bare mapping with a non-empty match is policy input and MUST be writable-validated without sanitization, retaining an explicit or implied `device_type`. An explicit `kind: policy` entry MUST provide a non-empty `match:` because its target cannot be inferred from policy metadata.

- **FR-011**: This specification MUST add `crates/netfyr-policy` as a library workspace member depending on `netfyr-state`. Schema-composition support added to `netfyr-state` MUST remain generic and MUST NOT depend on `netfyr-policy`.

### Key Entities

- **Policy**: A named unit of desired configuration containing a non-empty target match, device type, ordered inline fields, an optional static priority override, and optional uninterpreted metadata. Some fields may be provider triggers rather than static state.
- **PolicySet**: An insertion-ordered keyed collection with unique policy names. It produces ordered static contributions and provider declarations via atomic `produce_all()`. Overlapping targets are allowed and resolved downstream.
- **ProviderRegistry**: The authoritative compile-time inventory of provider kinds, triggers, source families, priorities, and parameter schemas used to compose the policy schema registry.
- **ProviderDecl**: A validated dynamic-provider declaration containing kind, source family, policy name, trigger location, registered priority, ordered parameters, target match, and device type.
- **LoadOutcome**: Policies plus ordered query-to-apply warnings returned by file and directory loading.

## Success Criteria

- **SC-001**: A policy with static content produces a `State` with the correct device type, fields, match, priority override or source default, and `Source::Static { policy }`.
- **SC-002**: A policy with no static content or provider declarations produces an error. An otherwise valid provider-only policy produces no empty static contribution.
- **SC-003**: `PolicySet.produce_all()` preserves policy and field order, retains multiple contributions targeting one device, rejects duplicate names, and returns no partial aggregate on error.
- **SC-004**: Bare-state YAML files are auto-wrapped into correctly named policies. A top-level sequence produces one policy per entry in list order, one optional leading document marker is accepted, and a second document is rejected.
- **SC-005**: Directory loading uses lexical relative-path order, skips hidden path components, does not follow directory symlinks, and rejects duplicate names within or across files.
- **SC-006**: Invalid static fields, provider trigger shapes, or provider parameters are rejected before any `State` or `ProviderDecl` is produced.
- **SC-007**: A bare mapping with an empty match uses SPEC-002's configured apply strategy, returns required read-only-field warnings, and preserves registered provider triggers through normalization.
- **SC-008**: Explicit policies reject empty names and matches. Explicit and already-matched bare policies retain `device_type`; query-form bare input moves type identity into `match.type` as required by SPEC-002. Metadata remains only on `Policy`.
- **SC-009**: Provider-registry inventory tests pin every registration's kind, trigger, source family, default priority, and parameter schema; declaration tests cover complete contents and deterministic order.

## Prior Art

- **NetworkManager profiles** (keyfiles in `/etc/NetworkManager/system-connections/`): One file per connection profile, keyed by a UUID. Profiles bind to interfaces via `interface-name`, `mac` or `match.*` properties. Multiple profiles can target the same interface; activation is manual or auto-connect priority based. netfyr differs by using a declarative match instead of UUID identity and by merging all matching contributions by priority rather than activating a single profile.
- **systemd-networkd** (`.network` / `.link` files): Match-based like netfyr, with a `[Match]` section that selects interfaces by name, MAC, driver, etc. Multiple files can match the same interface; the first match wins (by filename sort order). netfyr instead merges overlapping matches by priority, so a broad policy and a specific one both contribute rather than one silently shadowing the other.
- **Netplan** (YAML under `/etc/netplan/`): Declarative YAML keyed by interface name, rendered to a backend (NetworkManager or networkd). Closest in spirit to netfyr's bare-state shorthand. Netplan merges across files by key; netfyr also merges, but by explicit per-contribution priority and with per-field provenance. Netplan is backend-agnostic glue; netfyr owns the full stack from YAML to netlink.

The key netfyr distinctions are: match-based targeting (not UUID or fixed name keys); multi-source merge by priority (static, DHCP, and RA contributions combine into one effective state); static and dynamic sources coexisting in a single policy file; and the bare-state shorthand that makes the common single-interface case as simple as dropping a YAML file. Each policy is an independently replaceable contribution, and each provider declaration is identifiable by its policy and trigger location. The effective state, with per-field provenance, explains exactly how contributions combined.


## Assumptions



- Depends on SPEC-000 (workspace setup), SPEC-001 (`State`, `Match`, `Source`, and priority), and SPEC-002 (schema-directed YAML, validation, and query-to-apply preparation).
- Crate: `crates/netfyr-policy` (library), depending on `netfyr-state`; this specification adds both the crate and generic schema-composition support required from `netfyr-state`.
- Dynamic providers are declared via recognized singleton trigger keys nested under their domain (`ipv4.dhcp4`, `ipv6.ra`, `ipv6.dhcp6`), rather than a generic `dynamic:` block or magic boolean flags. FR-008 owns the fixed registry used for trigger parsing and validation. Multi-instance providers, including VPN list syntax, are deferred to a later specification, as is the runtime that turns a `ProviderDecl` into `State` contributions over time.




















