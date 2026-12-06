<!-- specdoc-publication:eyJib2R5SGFzaCI6ImQxNWQ2ODZmMzc5YTU4ODdjZDQxODVlNDhlZTZhMzI3YjY2NGY5NDcxNGQ0MDgxYjYwYWJhZDcyNGEyNzUwYmUiLCJjYW5kaWRhdGUiOiIyOTVjOGUxNzhjNDYzNjlmZGMxY2RlYTdmYzE5YzIwYzAyMDI2YTdhMTM0YzRlNGY4MWYwMTA3ZTI2ZGQwNTIzIiwiZm9ybWF0IjoxLCJuYW1lc3BhY2UiOiJuZXRmeXIvc3BlY3MiLCJub3RlSWQiOiJJcUJhS2l0ejIzIiwicmVsYXRpb25zIjp7ImRlcGVuZHNPbiI6W3sibiI6MTAsIm5zIjoibmV0ZnlyL3NwZWNzIn0seyJuIjoxNSwibnMiOiJuZXRmeXIvc3BlY3MifV0sInN1cGVyc2VkZXMiOnsibiI6MTEsIm5zIjoibmV0ZnlyL3NwZWNzIn19LCJzdWJtaXNzaW9uIjoiODBhNTFmNzAtNzc1NS00MTA1LTlhMGQtMGZhZGI5ZjRkZTkwIn0 -->

# Feature Specification: Schema-Directed YAML and Validation

Implement the schema-based YAML representation of the state model from SPEC-001. Embedded schema fragments are the authoritative definition of field names, field types, semantic string formats, ranges, writability, and technology type implications. The same schema information drives both YAML decoding and validation.

YAML strings MUST NOT be retyped from their contents by a global heuristic. A value is interpreted according to the schema node at its field path. For example, `name: 1.2.3.4` is a string because `name` is declared as a string, while `ipv4.addresses[0].ip: 10.0.1.50/24` becomes an IP-network value because that path declares the `ipv4-cidr` format. An unknown path also remains a string during raw decoding so validation can report the unknown field instead of silently assigning an unrelated semantic type.

This specification also defines schema validation, query and policy YAML forms, mode-aware decoding, and preparation of query output for apply. These responsibilities belong together because none can interpret a field correctly without its schema context.

This revises the YAML behavior described in SPEC-001: schema-directed decoding replaces its global string heuristic, and the indexed validation and apply-preparation rules here govern format handling. SPEC-001 remains the authority for the format-independent state model. SPEC-011 defines generation of these embedded fragments; its introduction must preserve the contract below.

## User Scenarios & Testing

### User Story 1 - Decode Values from Their Schema Paths (Priority: P0)

A user supplies YAML containing ordinary strings and semantically formatted strings. The decoder follows the schema while traversing maps and lists, assigning semantic model variants only where the governing schema node requests them.

**Why this priority**: Content-based guessing can silently corrupt valid strings. Field context is the only reliable way to distinguish an interface name from an IP address or network.

**Independent Test**: Decode IP-looking text at ordinary, unknown, and CIDR-formatted paths and verify that only the formatted path becomes `Value::IpNetwork`.

**Acceptance Scenarios**:

1. **Given** `name: eth0`, **When** it is decoded, **Then** `name` is `Value::String("eth0")`.
2. **Given** `name: 1.2.3.4`, **When** it is decoded, **Then** `name` is `Value::String("1.2.3.4")`, not `Value::IpAddr`.
3. **Given** an unknown field with value `10.0.1.0/24`, **When** it is decoded before validation, **Then** its value remains `Value::String` and validation reports the unknown field.
4. **Given** `ipv4.addresses[0].ip: 10.0.1.50/24`, **When** it is decoded, **Then** the value becomes `Value::IpNetwork` and retains `10.0.1.50` rather than masking host bits.
5. **Given** malformed text at an `ipv4-cidr` path, **When** it is decoded and validated, **Then** validation reports an invalid format at that exact path.

### User Story 2 - Validate State Against Embedded Schemas (Priority: P0)

A user validates query or policy state before any system change. Unknown fields, wrong types, missing required fields, invalid formats, invalid enum values, and out-of-range integers are reported with precise paths. Policy validation also rejects read-only fields. All discoverable schema violations are collected so the user can fix them in one pass.

**Why this priority**: Early, complete validation prevents backend errors, silent no-ops, and repeated edit-run cycles.

**Independent Test**: Validate states containing errors in multiple fragments and verify the full, deterministically ordered error set and state indices.

**Acceptance Scenarios**:

1. **Given** `mtt: 1500`, **When** the state is validated, **Then** an unknown-field error is returned.
2. **Given** `mtu: 99999`, **When** the state is validated, **Then** an out-of-range error with the legal range is returned.
3. **Given** `carrier: true` in policy input, **When** writable validation runs, **Then** a read-only-field error is returned; normal validation accepts the field.
4. **Given** several invalid fields in several input states, **When** validation runs, **Then** all discoverable violations are returned with their state index and field path.
5. **Given** an `ipv4` object without an `ethernet` object, **When** it is validated, **Then** only the always-active base fragment and the `ipv4` fragment apply.

### User Story 3 - Exchange Query and Policy YAML (Priority: P0)

A user exchanges state through two schema-compatible YAML forms. Query output places device properties at the top level and has no populated `match:` section. Policy input adds a `match:` mapping identifying the target. A document may contain one state mapping or an ordered top-level list of state mappings.

**Why this priority**: Query and apply need a deterministic user-facing representation without moving format knowledge into the pure state model.

**Independent Test**: Decode and encode both forms, including multiple states and ordered address lists, and verify mode rules, field types, stable output, and runtime defaults.

**Acceptance Scenarios**:

1. **Given** policy YAML with a non-empty `match:` mapping, **When** it is decoded in policy mode, **Then** the match is extracted and the remaining schema-defined writable properties become state fields.
2. **Given** query YAML without a match, **When** it is decoded in query mode, **Then** schema-defined read-only properties are accepted, available identity properties are copied into the match, and the state is marked as kernel state. Query mode does not require an identity property, so the derived match may remain empty.
3. **Given** a top-level list of two mappings, **When** it is decoded, **Then** two states are produced in list order.
4. **Given** addresses in a deliberate order, **When** they are encoded and decoded, **Then** their order is preserved.
5. **Given** a second YAML document introduced by `---`, **When** it is decoded, **Then** it is rejected; multiple states must use the top-level list form.

### User Story 4 - Prepare Edited Query Output for Apply (Priority: P1)

A user takes query-form YAML, edits writable properties, and applies it. For a state without an explicit match, apply preparation validates the query form, generates a match from the identity strategy selected through `ApplyOptions` (FR-025), removes schema-defined read-only fields with warnings, and validates the resulting policy state. A state that already has a match is policy input and is validated without sanitizing it.

**Why this priority**: Query-edit-apply is useful only if read-only query properties can be removed safely without hiding typos or malformed values.

**Independent Test**: Prepare query-form and policy-form states with both matching strategies and verify validation, transformed fields, warning paths, ordering, and failure behavior.

**Acceptance Scenarios**:

1. **Given** query output containing `name: eth0`, `type: ethernet`, read-only properties, and writable properties, **When** default apply preparation runs, **Then** it creates a name-and-type match, removes read-only properties, retains writable properties, and succeeds with one warning per removed read-only leaf.
2. **Given** query output containing a MAC address, **When** MAC matching is selected, **Then** the MAC becomes the selector and is removed without a warning.
3. **Given** query-form state without the selected identity field, **When** apply preparation runs, **Then** it fails with the state index and missing field name.
4. **Given** matched policy input containing a read-only field, **When** apply preparation runs, **Then** validation fails instead of dropping the field.
5. **Given** an unknown field in query-form input, **When** apply preparation runs, **Then** validation reports it instead of silently dropping it.

### Edge Cases

- YAML scalar kind still matters: booleans and integers map to their corresponding model variants. A numeric scalar at a schema string path is a wrong type unless quoted.
- Floats, nulls, and tagged YAML values have no representation in the state model and are rejected.
- Malformed semantic strings are retained long enough for schema validation to produce a path-specific format error.
- A non-empty explicit top-level `type` takes precedence over a technology fragment's implied type. An empty `type` is treated as absent and may be replaced by an implied type.
- Fragment compatibility, such as a future state containing both `ethernet` and `bond`, is deferred until conflicting fragments exist.
- Raw decoding and serialization are structural operations; callers use validation or a mode-aware decode entry point when validity is required.

## Requirements

### Functional Requirements

- **FR-001**: SPEC-002 MUST add schema and YAML modules to `crates/netfyr-state` without adding document-format concerns to the model types defined by SPEC-001. YAML-library use MUST be isolated behind the YAML codec.

- **FR-002**: Schema fragments MUST be JSON files embedded at compile time. The binary MUST NOT require schema files at runtime. Once SPEC-011 is implemented, Rust declarations produce both the fragments and their field-reference documentation. The reviewed requirements and acceptance cases in this specification remain the behavioral contract; generated documentation cannot authorize a behavior change by itself.

- **FR-003**: The schema registry MUST implement a documented custom dialect using these JSON Schema draft 2020-12 keywords: `type`, `format`, `enum`, `minimum`, `maximum`, `properties`, `required`, `items`, and `additionalProperties`. This is not a promise of general JSON Schema compliance. An absent `additionalProperties` is treated as closed by this dialect. It MUST also support:
  - `x-netfyr-writable`: whether a property can be set by policy; absent means read-only.
  - `x-netfyr-device-type`: the device type implied by a technology fragment.

Schema annotations (`$schema`, `$comment`, `title`, and `description`) MAY describe a fragment without changing validation. The registry MUST identify its custom dialect and reject unsupported assertion keywords when loading embedded fragments rather than silently weakening their constraints. SPEC-011 generation targets this same dialect.

- **FR-004**: The schema registry MUST be the authoritative source for field routing, field types, semantic formats, writability, and implied device types. The YAML codec MUST traverse the schema alongside the YAML value and MUST NOT use a global content-based heuristic or a duplicate hardcoded table to infer IP address or network values.

- **FR-005**: Schema fragments MUST be independent and registered in deterministic order:
  - `base` always applies.
  - `ipv4` applies when the state contains an `ipv4` field.
  - `ethernet` applies when the state contains an `ethernet` field.

  The base fragment MUST delegate registered trigger keys to their fragments rather than report them as unknown base fields. Unregistered top-level fields remain unknown.

- **FR-006**: The embedded `base` fragment MUST define:

  | Property | Model type | Policy access | Constraint |
  |----------|------------|---------------|------------|
  | `type` | string | read-only | Stored in `State.device_type` |
  | `name` | string | read-only | Interface name |
  | `mac` | string | read-only | Hardware MAC address |
  | `carrier` | boolean | read-only | Link carrier state |
  | `driver` | string | read-only | Kernel driver |
  | `enabled` | boolean | writable | Administrative state |
  | `mtu` | integer | writable | Inclusive range 68 through 65535 |

- **FR-007**: The embedded `ipv4` fragment MUST define a closed `ipv4` object with writable `addresses`, an ordered array of closed address objects. Each address object MUST require:
  - `ip`: writable string with semantic format `ipv4-cidr`.

  Each address object MAY also contain:
  - `valid_lft`: writable integer seconds.
  - `preferred_lft`: writable integer seconds.

  No lifetime range is defined by this specification. The CIDR MUST contain an IPv4 address and a prefix no greater than 32.

- **FR-008**: The embedded `ethernet` fragment MUST imply device type `ethernet` and define this closed object:

  | Property | Model type | Policy access | Constraint |
  |----------|------------|---------------|------------|
  | `ethernet.speed` | integer | read-only | Mbps |
  | `ethernet.duplex` | string | read-only | `full`, `half`, or `unknown` |
  | `ethernet.autoneg` | boolean | read-only | Auto-negotiation state |

- **FR-009**: `SchemaRegistry` MUST provide:
  - `validate(state)`, which accepts schema-defined read-only properties but rejects all other violations.
  - `validate_writable(state)`, which additionally rejects every read-only property.
  - `field_info(fragment, field)` and fragment field enumeration, exposing each field's semantic model type and writability.
  - schema-aware YAML decode and encode operations using that registry instance.

- **FR-010**: Validation MUST report unknown fields, read-only fields in writable mode, wrong types, missing required fields, enum violations, invalid formats, and integer range violations. It MUST collect every discoverable violation. Paths MUST be rooted, dot-separated paths with zero-based list indices, such as `ipv4.addresses[0].ip`. Errors spanning a list of states MUST include each input state's zero-based index.

- **FR-011**: Validation order MUST be deterministic: fragments in registry order and encountered fields in insertion order. Within each validated object, missing-required-field errors MUST follow errors for properties present in that object.

- **FR-012**: Schema-directed YAML scalar decoding MUST follow these rules:
  - A YAML boolean becomes `Value::Bool`.
  - A non-negative YAML integer becomes `Value::U64`.
  - A negative YAML integer becomes `Value::I64`.
  - A YAML string remains `Value::String` unless the schema node at that exact path declares a supported semantic format.
  - A syntactically valid address-and-prefix string at an IP-network schema path becomes `Value::IpNetwork` without masking host bits.
  - A string at an unknown path remains `Value::String`.
  - Floats, nulls, and tagged values are rejected.

  In particular, the codec MUST NOT try `IpNetwork`, then `IpAddr`, then `String` based only on string contents.

- **FR-013**: Raw YAML decoding MUST use the schema to construct candidate model values but MUST leave schema validation available as a separate step. Invalid formatted text MUST remain representable as a string so validation can return `InvalidFormat` at the correct path.

- **FR-014**: A YAML document MUST contain either one top-level state mapping or one top-level sequence of state mappings. A mapping produces one state; a sequence produces one state per element in order; `[]` produces no states. Empty input, a scalar top level, or a non-mapping sequence element MUST be rejected. A leading single-document `---` marker MAY be accepted, but a second document MUST be rejected.

- **FR-015**: At the top level of each state mapping, `match`, `type`, and `kind` MUST be reserved format keys and MUST NOT also appear in `State.fields`. The same names MAY appear in nested value maps.

- **FR-016**: YAML mapping keys used as model field names MUST have a scalar string form. String keys are used directly; scalar numeric or boolean keys MAY be canonicalized to text. Null, sequence, mapping, and tagged keys MUST be rejected.

- **FR-017**: Top-level routing MUST behave as follows:
  - `match` is decoded into `State.match_spec`, not `State.fields`. It MUST be a mapping containing only `name`, `type`, `driver`, `pci_path`, and `mac`, with string values.
  - `type` is decoded into `State.device_type`, not `State.fields`, and MUST be a string.
  - `kind` may be absent or equal to `state`; it is consumed and not retained. Unknown kinds are errors. `kind: policy` wrappers are reserved for a later policy specification and MUST be rejected by this codec.
  - All other keys become ordered state fields.
  - If `type` is absent or empty, a registered technology fragment MAY imply `device_type`; a non-empty explicit `type` always wins.

- **FR-018**: Mode-aware decoding MUST support:
  - **Query mode**: reject a populated explicit match, run normal validation, copy any available schema-validated `name`, `type`, `driver`, and `mac` identity properties into the match, and set source to `Kernel` with its default priority. Identity properties are not required, so the resulting match MAY be empty.
  - **Policy mode**: require a non-empty explicit match and run writable validation.

  Structural and mode errors MAY fail immediately. Schema violations MUST be collected and returned together.

- **FR-019**: The query YAML encoder MUST put device type and fields at the state mapping's top level and omit `match`. The policy YAML encoder MUST emit a `match` mapping before the state fields. Match subkeys MUST use fixed order `name`, `type`, `driver`, `pci_path`, `mac`, omitting unset subkeys. A structurally encoded empty match MAY be emitted as `{}`, but policy-mode decoding MUST reject it as incomplete policy input.

- **FR-020**: Encoding zero states MUST produce an empty top-level sequence, encoding one state MUST produce a top-level mapping, and encoding two or more states MUST produce a top-level sequence in state order. Encoders MUST preserve field insertion order, nested map order, and list element order. Repeated encoding of supported schema-shaped content MUST be deterministic.

- **FR-021**: A non-empty `device_type` MUST be emitted as top-level `type` in query output. Policy output MAY omit `type` when a registered technology fragment implies the same value; otherwise it MUST emit the non-empty type. Decoding MUST restore an omitted implied type.

- **FR-022**: `Source`, `priority`, and `StateMetadata` MUST NOT be represented in YAML. Raw decoding MUST create each state with `Source::Static { policy: "" }`, static default priority, and fresh metadata. Encoders MUST NOT emit `kind` automatically.

- **FR-023**: IP model values MUST encode as YAML strings. Decoding restores a semantic IP variant only when the schema path declares the corresponding format. Therefore round-trip guarantees for semantic IP variants apply only at compatible schema paths.

- **FR-024**: `prepare_for_apply(states, options)` MUST consume states produced by raw YAML decoding and an `ApplyOptions` value, before query-mode metadata derivation, and distinguish those inputs by match presence. Passing query-mode decoded states directly to apply preparation is not supported because query-mode decoding has already populated their runtime match metadata.
  - A state with a non-empty match is policy input and MUST be writable-validated without modification.
  - A state with an empty match is query-form input and MUST be normally validated before conversion.

- **FR-025**: `ApplyOptions` MUST contain `match_by: MatchBy`. `MatchBy` MUST be a closed enum with `Name` and `Mac` variants, and `ApplyOptions::default()` MUST select `MatchBy::Name`. For query-form apply input, `Name` selects the top-level `name` property and `Mac` selects the top-level `mac` property. The selected property MUST become the corresponding match field and be removed from `State.fields` without a warning. If it is absent, preparation MUST fail with its name and the input state index.

- **FR-026**: After selecting a match, apply preparation MUST recursively remove all other schema-defined read-only leaf properties. It MUST return one warning per removed leaf path in field order. Unknown fields MUST NOT be removed as if they were read-only; pre-conversion validation MUST report them. An empty fragment container left after removals MUST also be removed without an additional warning.

- **FR-027**: Apply preparation MUST move a non-empty `device_type` to `match.type`, clear `device_type`, and do so without a warning. It MUST preserve the relative order of all retained fields and run writable validation on every final state.

- **FR-028**: Apply preparation warnings MUST accompany a successful outcome and MUST NOT turn success into failure. Each warning for a schema-defined read-only property MUST name its full path and identify it as not settable by policy.

### YAML Forms

Query output has no populated match:

```yaml
name: 1.2.3.4
type: ethernet
mac: aa:bb:cc:dd:ee:ff
carrier: true
enabled: true
mtu: 9000
ipv4:
  addresses:
    - ip: 10.0.1.50/24
ethernet:
  speed: 1000
```

Here `name` and `mac` are strings. Only `ipv4.addresses[0].ip` has the semantic IP-network type.

Policy input includes a selector and writable fields:

```yaml
match:
  name: 1.2.3.4
enabled: true
mtu: 9000
ipv4:
  addresses:
    - ip: 10.0.1.50/24
```

Multiple states use one top-level sequence:

```yaml
- match:
    name: eth0
  mtu: 9000
- match:
    name: eth1
  mtu: 1500
```

### Key Entities

- **SchemaRegistry**: Owns embedded fragments and supplies validation, field metadata, semantic decoding context, type implication, and YAML operations.
- **Schema Fragment**: A closed field definition applied either always or when its trigger key is present.
- **DecodeMode**: Selects query or policy structural and validation rules.
- **ValidationError**: A typed schema violation carrying fragment and rooted field path.
- **IndexedValidationError**: A validation error paired with its input state index.
- **MatchBy**: Closed enum selecting the `name` or `mac` identity property used to generate a query-form state's match.
- **ApplyOptions**: Options accepted by `prepare_for_apply`; contains `match_by: MatchBy` and defaults to name matching.
- **ApplyOutcome**: Prepared policy states plus non-fatal read-only-field warnings.

## Success Criteria

- **SC-001**: `name: 1.2.3.4` and IP-looking values at unknown paths decode as strings; no content-based IP heuristic exists.
- **SC-002**: A valid value at `ipv4.addresses[].ip` decodes as `Value::IpNetwork`, preserves host bits, and rejects IPv6 or prefixes above 32 during validation.
- **SC-003**: Pinned schema inventory tests verify every field's path, type, and writable/read-only status for `base`, `ipv4`, and `ethernet`.
- **SC-004**: Both validation modes reject unknown fields and malformed values; writable validation additionally rejects read-only fields.
- **SC-005**: Validation collects errors across fields, fragments, and states with deterministic order and precise indexed paths.
- **SC-006**: MTU boundaries 68 and 65535 pass, while values below or above them fail.
- **SC-007**: Required IPv4 address fields, closed nested objects, enum constraints, wrong types, and semantic format errors are covered by tests.
- **SC-008**: Query and policy mode tests enforce match rules, validation mode, derived query metadata, and source priorities.
- **SC-009**: Mapping, sequence, empty-list, empty-input, invalid-top-level, leading-marker, and multiple-document behaviors are covered by tests.
- **SC-010**: Encoding preserves state, field, nested map, and list order and is deterministic for supported schema-shaped values.
- **SC-011**: Query-to-apply tests use raw-decoded input and cover name and MAC matching, missing selectors, pre- and post-conversion validation, read-only warning paths, unchanged explicit policies, type movement, and retained field order.
- **SC-012**: Schema and YAML functionality remains in SPEC-002 modules; SPEC-001 model code contains no YAML codec or value-typing heuristic.

## Assumptions

- Depends on SPEC-000 (project setup) and SPEC-001 (state model).
- Schema validation and YAML support are added to `crates/netfyr-state`, not a separate crate, because decoding requires the same schema context used for validation.
- IPv4 and ethernet are the only non-base fragments in this specification. IPv6 and additional technology fragments are future work.
- Policy wrapper documents (`kind: policy`) and conflicting-fragment rules are defined by later specifications.
- CLI presentation of returned warnings is outside this library specification; warnings are represented so the future CLI can print them without changing success status.




