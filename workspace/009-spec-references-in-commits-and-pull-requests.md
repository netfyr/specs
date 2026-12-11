<!-- specdoc-publication:eyJib2R5SGFzaCI6IjAzYWNjYmU3NTRjMzQ3MzNiY2VjMjNkMGQyMzNmNTg1Yzk3YjI4Y2IzNDRjYmJiYTMzZjAzZjYwYzkzOTMyYTMiLCJjYW5kaWRhdGUiOiIxMjc4OThmNDhmNjZiOWY1NDIyY2Q4M2I1NmNhZDViNzRiNDEyMWQxM2U3YWIzMmZlNzEyOWRkMjhhZTMwZDZiIiwiZm9ybWF0IjoxLCJuYW1lc3BhY2UiOiJuZXRmeXIvc3BlY3MiLCJub3RlSWQiOiI4Tnk4QjYzRGJmIiwicmVsYXRpb25zIjp7ImRlcGVuZHNPbiI6W3sibiI6MTAsIm5zIjoibmV0ZnlyL3NwZWNzIn1dLCJzdXBlcnNlZGVzIjpudWxsfSwic3VibWlzc2lvbiI6IjcxZmExOGE0LTc3MGMtNGEwNi04MTdjLThlYzI5MzFmMDUwOCJ9 -->

# Feature Specification: Spec References in Commits and Pull Requests

Behavior changes carry a `Spec:` reference to the requirement they implement. Maintenance that preserves existing behavior and implements no requirement instead carries `No-Spec: <reason>`. This keeps implementation history traceable without forcing unrelated references onto routine work. The checker validates the declaration and completion references; reviewers decide whether a maintenance claim is accurate.

## User Scenarios & Testing

### User Story 1 - Reference a Spec from a Commit (Priority: P0)

A developer implementing a requirement ends the commit message with a `Spec:` trailer naming its path in the specs repo. The commit-msg hook accepts it. An ordinary commit with neither a spec reference nor a maintenance declaration is rejected. A malformed spec path is rejected rather than treated as maintenance.

**Why this priority**: The declaration on each ordinary commit distinguishes implementation work from maintenance and gives later checks an explicit input.

**Independent Test**: Commit with a valid spec trailer, with neither declaration, and with a malformed spec trailer; verify the first is accepted and the other two are rejected with a non-zero exit and a message on stderr.

**Acceptance Scenarios**:

1. **Given** a commit message ending in `Spec: core/002-schema-validation`, **When** the developer commits, **Then** the commit is accepted.
2. **Given** an ordinary commit message with neither a `Spec:` nor a `No-Spec:` declaration, **When** the developer commits, **Then** the commit is rejected and the failure names the two accepted declaration forms.
3. **Given** a commit message with two `Spec:` trailers, **When** the developer commits, **Then** the commit is rejected: a commit implements exactly one spec.
4. **Given** a merge, revert, or `fixup!` commit containing no completion reference, **When** the developer commits, **Then** no trailer is required.

### User Story 2 - Reject a Dangling Reference (Priority: P1)

A developer references a spec that does not exist, because of a typo or because the spec was never merged. CI resolves every reference against the specs repository and fails the pull request, naming the reference that could not be found.

**Why this priority**: A well-formed reference to a spec that does not exist is worse than no reference. It reads as tracked work while pointing at nothing.

**Independent Test**: Open a pull request whose commits reference a nonexistent spec path; verify CI fails and names the path.

**Acceptance Scenarios**:

1. **Given** a commit referencing `core/404-ghost`, **When** CI runs the check, **Then** the job fails and reports that `core/404-ghost.md` does not exist in the specs repository.

### User Story 3 - One Spec per Pull Request (Priority: P1)

A reviewer reads a behavior-changing pull request against one governing spec. CI verifies that all spec-bearing commits and the pull request description name that same spec. Reasoned maintenance commits may accompany that work without inventing a second reference. A maintenance-only pull request declares why no spec applies.

**Why this priority**: A branch should not mix independent feature deliverables, but harmless maintenance should not require an unrelated spec reference.

**Independent Test**: Check matching and mixed feature references, a feature branch with declared maintenance, and a maintenance-only branch with matching and conflicting pull request declarations.

**Acceptance Scenarios**:

1. **Given** a branch whose commits all reference `core/003-policies`, **When** CI runs the check, **Then** it passes.
2. **Given** a branch with one commit referencing `core/003-policies` and one referencing `core/002-schema-validation`, **When** CI runs the check, **Then** the job fails and reports both references.
3. **Given** a branch whose commits reference `core/003-policies` and a pull request description referencing `core/002-schema-validation`, **When** CI runs the check, **Then** the job fails.
4. **Given** a branch with commits referencing one spec and commits carrying valid `No-Spec:` reasons, **When** the pull request description names that spec, **Then** the branch is accepted.
5. **Given** a branch with a spec-bearing commit and a pull request description carrying `No-Spec:`, **When** CI compares the declarations, **Then** the job fails.
6. **Given** a branch containing maintenance declarations and no real spec references, **When** the pull request description carries its own valid `No-Spec:` reason, **Then** the branch is accepted. A real `Spec:` in that description is rejected as a classification mismatch.

### User Story 4 - Close the Loop on the Board (Priority: P2)

A developer finishes the last piece of a spec and asks the tooling for completion trailers using its canonical path and spec repository. The tooling derives the original publication PR and emits `Spec: <path>` plus `Implements: netfyr/specs#N` for that commit. When it merges to the default branch, the spec board detects it, marks the spec implemented, and drops the card. Nobody moves the card by hand, and a spec whose work has landed never sits in review columns looking unfinished.

**Why this priority**: The `Spec:` trailer records which spec a commit came from; it does not say when a spec is done. Without the closing trailer the board keeps every approved spec open forever, and its status stops meaning anything.

**Independent Test**: Check a matching completion trailer, completion references in prose and comments, repeated references, and exempt commits with completion references. Merge an accepted completion commit to the default branch and verify the board marks only its referenced spec implemented.

**Acceptance Scenarios**:

1. **Given** an accepted commit carrying a completion trailer and matching `Spec:` declaration, **When** it merges to the default branch, **Then** the board marks only the referenced spec implemented.
2. **Given** a commit carrying `Implements: #N` in an implementation repository other than the spec repository, **When** CI runs the check, **Then** the job fails: a bare number resolves against the wrong repository.
3. **Given** a commit whose `Implements:` trailer names a different spec from its `Spec:` trailer, **When** CI runs the check, **Then** the job fails.
4. **Given** a feature commit or pull request description containing a board-recognizable completion reference in its subject, prose, quoted example, or comment-looking line outside the completion trailer, **When** it is checked, **Then** it is rejected even if its final `Spec:` declaration is valid.
5. **Given** a message containing two board-recognizable completion references, including two occurrences naming the same spec, **When** it is checked, **Then** it is rejected rather than accepting one occurrence as the trailer and ignoring the other.
6. **Given** a merge, revert, or autosquash commit containing a completion reference, **When** it is checked, **Then** its exemption does not bypass completion validation. It must carry exactly one valid `Spec:` declaration and a matching completion trailer; if accepted, it counts as a real spec-bearing commit for range consistency and closer ordering.
7. **Given** a message whose final paragraph contains a malformed completion line, including a missing colon or missing space after the colon, **When** it is checked, **Then** it is rejected even when the board would not recognize the line or the commit would otherwise be exempt.
8. **Given** a spec whose filename number differs from its original publication PR, **When** the developer requests completion trailers by path and repository, **Then** the tooling derives the original PR, and rejects a supplied reference to a later revision PR.

### User Story 5 - Declare Maintenance Without a Related Spec (Priority: P1)

A contributor fixes wording, formats files, or performs upkeep that preserves behavior and implements no requirement. They explain the maintenance with a `No-Spec:` trailer instead of linking an unrelated feature. A reviewer checks that the reason matches the diff and that the change still follows the applicable top-level rules.

**Why this priority**: Requiring an unrelated reference would make the recorded provenance misleading.

**Independent Test**: Check an ordinary maintenance commit, a maintenance-only pull request, missing or blank reasons, conflicting declarations, and maintenance messages containing completion references.

**Acceptance Scenarios**:

1. **Given** an ordinary commit ending with `No-Spec: Correct a README spelling error; behavior is unchanged`, **When** its declaration is checked, **Then** it is accepted without resolving a spec path.
2. **Given** an ordinary commit or pull request with neither declaration, **When** it is checked, **Then** it is rejected. A `docs:` or `chore:` subject does not supply the missing declaration.
3. **Given** `No-Spec:` followed only by whitespace, or a blank value followed by an indented explanation, **When** it is checked, **Then** it is rejected because the declaration line has no reason.
4. **Given** repeated declaration keys, including an empty key followed by a populated one, or both `Spec:` and `No-Spec:`, **When** the message is checked, **Then** it is rejected.
5. **Given** a maintenance message containing a completion reference recognized by the board anywhere in its original text, **When** it is checked, **Then** it is rejected using the original message, without a merge, revert or autosquash exemption bypassing the check.
6. **Given** an accepted feature-completion commit followed by declared maintenance, **When** the range is checked, **Then** the maintenance does not move the last spec-bearing commit or reopen completion.

### User Story 6 - Trace Contributions Back to a Spec (Priority: P1)

A developer investigating a change follows the commit's `Spec:` trailer to the requirement it contributes to. Starting from that spec's canonical path, they search the repository's history for matching `Spec:` trailers to find its contributing commits, including partial work and the completing commit. An `Implements:` trailer identifies completion; it is not required for a contribution to be discoverable.

**Why this priority**: Recording references is useful only if a developer can use them to connect a requirement with the changes made for it, including work that has not completed the spec.

**Independent Test**: Inspect a commit's `Spec:` trailer and follow its canonical path, then search history for that exact trailer across partial and completing commits, with unrelated feature and maintenance commits present.

**Acceptance Scenarios**:

1. **Given** a commit carrying `Spec: core/003-policies`, **When** a developer follows that path in the specs repository, **Then** they find the requirement the commit contributes to.
2. **Given** several commits carrying the same `Spec:` trailer, including partial work and a completing commit, **When** a developer searches the repository's history for that exact trailer, **Then** every matching commit is returned, whether or not it also carries `Implements:`.
3. **Given** commits for other specs and commits carrying only `No-Spec:`, **When** a developer searches for one spec's exact trailer, **Then** those unrelated commits are not attributed to that spec.

### Edge Cases

- A commit whose trailer sits above a later paragraph is rejected: only the final paragraph of a message is a trailer block, and a reference buried mid-message is not reliably machine-readable.
- A pull request with no commits, or a commit range that resolves to nothing, fails rather than passing vacuously. A check that examined nothing must not report success.
- Revert commits may omit a declaration when they contain no completion reference. The reverted commit was checked when it landed, and a revert that had to restate the original reference would attribute the removal to the spec that added it. A quoted completion reference is still checked under FR-020.
- `fixup!` and `squash!` commits may omit a declaration when they contain no completion reference: they are absorbed into a commit that carries its own reference before the branch merges. Completion references remain subject to FR-020.
- Documentation, formatting, CI and tooling upkeep, dependency refreshes and refactors may use `No-Spec:` when they preserve behavior and implement no requirement. The path or subject alone grants no exemption. A change that implements or alters a requirement still names its governing spec.
- A behavior change touching several areas still names one governing spec. Maintenance may accompany it with its own `No-Spec:` reason; directories do not determine whether a reference is required.
- Only the commit that completes a spec carries `Implements:`, and it is the last commit with a validated real spec reference. Earlier implementation commits carry only `Spec:`. Later maintenance declarations and existing merge/revert/autosquash exemptions do not move that position.
- A branch that merges somewhere other than the default branch does not close the loop, because that is where the board looks. Work parked on a long-lived branch keeps its card open, which is the correct reading.
- Squash merges keep the trailer as long as the squashed message retains it. A merge strategy that rewrites messages breaks both trailers, not just this one.
- A maintenance-only branch and its pull request description both declare `No-Spec:`. A feature branch, including one with maintenance commits, names its governing spec in the pull request description. A branch containing only existing merge/revert/autosquash exemptions still needs either declaration in its description.
- A `No-Spec:` reason must be nonblank on its own line in the final paragraph. Other provenance trailers may share that paragraph. `Spec: none`, an unreasoned marker, or a declaration stranded above a later paragraph is not a maintenance declaration.
- The board recognizes completion references throughout the original message, even in prose, quoted examples and comment-looking lines. Every occurrence must be the message's sole validated completion trailer. A quoted reference is not harmless documentation: it can close a spec. Feature declarations, exempt subjects and multiple parents do not bypass this check. A `No-Spec:` message cannot contain a completion reference.
- The checker validates the maintenance declaration, not the claim that behavior is unchanged. A reviewer must assess that claim, including dependency and tooling changes that could affect users.

## Requirements

### Functional Requirements

- **FR-001**: Every commit outside FR-004's existing exemptions MUST carry exactly one declaration in its final paragraph: either `Spec: <path>` for work implementing or changing a requirement, or `No-Spec: <reason>` for maintenance defined by FR-019. Missing declarations, repeated declaration keys and declarations of both kinds MUST be rejected. Repeated keys count even when one value is empty.
- **FR-002**: The trailer value MUST be the spec's path in [netfyr/specs](https://github.com/netfyr/specs) with the `.md` extension removed, matching `([a-z0-9][a-z0-9-]*/)?[0-9]{3}-[a-z0-9-]+` for a feature spec: an optional lowercase area directory, a three-digit number, and a lowercase slug. Example: `Spec: core/002-schema-validation`. A root-level top-level spec instead uses its published lowercase slug, such as `netfyr-philosophy`; CI MUST verify that it resolves to a published top-level spec.
- **FR-003**: URLs, bare spec numbers, unverified feature slugs, and paths carrying the `.md` extension MUST be rejected. Top-level slugs are allowed only as defined by FR-002. One canonical form keeps references greppable and comparable without normalization.
- **FR-004**: Merge commits, revert commits and `fixup!`/`squash!`/`amend!` commits MAY omit both declarations only when they contain no completion reference. FR-020 MUST run before any subject or parent-count exemption, including on an actual multi-parent merge. If a message carries a `No-Spec:` declaration, its maintenance rules MUST also be checked before that exemption. An otherwise exempt commit with an accepted completion trailer MUST be classified by its required real `Spec:` declaration and participate in FR-005 and FR-018 checks.
- **FR-005**: All validated real spec references in a pull request MUST name the same spec, and its description MUST end with that same `Spec:` trailer. Valid maintenance declarations MAY accompany those commits. A nonempty range with maintenance declarations but no real spec references MUST have a `No-Spec:` declaration in its pull request description; a real spec reference there is a classification mismatch. A range containing only FR-004 exemptions MUST still have either declaration in its description. Pull request titles do not supply declarations.
- **FR-006**: Referenced specs MUST exist. CI MUST resolve each real spec reference against the specs repository and fail on a reference that does not resolve. The local hook MAY check format only, so committing works offline. The `No-Spec` output marker MUST NOT be resolved as a spec path.
- **FR-007**: Enforcement MUST run locally as a `commit-msg` hook installed by the repository's hook setup script, so a bad reference is caught before the branch exists.
- **FR-008**: Enforcement MUST run in CI on every pull request, on open, reopen, synchronize, and edit. The description is editable after opening, so checking only at open time leaves it unenforced.
- **FR-009**: A check that examined no commits MUST fail rather than pass. Silent vacuous success is the same failure mode the no-skip test policy exists to prevent (see `meta/000-project-setup`).
- **FR-010**: The checker MUST print the accepted classification on stdout and diagnostics on stderr. A real spec declaration produces its canonical path. An accepted maintenance declaration produces the reserved marker `No-Spec`. A range containing real references produces its one shared path; a range containing maintenance declarations but no real references produces `No-Spec`. A valid message or nonempty range classified entirely under FR-004 exemptions produces empty stdout. CI MUST compare nonempty range output with the description's classification exactly.
- **FR-011**: `CHANGELOG.md` entries MUST describe user-facing behavior or compatibility requirements, including those affected by dependency changes. Routine dependency refreshes and contributor-only maintenance MUST be omitted. An entry governed by a spec MUST cite its canonical path in parentheses; an entry without one MUST NOT invent a spec reference. Commit and pull request declarations remain subject to FR-001 and FR-019.
- **FR-012**: Maintenance without a related spec MUST use the exact `No-Spec: <reason>` form, with a nonblank reason on that line in the final paragraph. A continuation line alone MUST NOT supply a missing reason. `Spec: none` and a bare `No-Spec` marker MUST NOT satisfy a required declaration. An explicit `No-Spec:` line with no reason MUST be rejected, including on FR-004 exemptions. The reason records why this change is maintenance rather than implementing a requirement.
- **FR-013**: The commit that completes a feature spec MUST additionally carry exactly one standalone `Implements: netfyr/specs#N` line in its final trailer paragraph, where N is the original merged publication PR number, derived from the canonical `Spec:` path using FR-021. It is not the filename number or a later revision PR. The message MUST carry exactly one valid `Spec:` declaration in that paragraph and no `No-Spec:` declaration. FR-020 rejects any other occurrence recognized by the board's whole-message scan. This is the only thing that moves a feature spec from approved to implemented. Top-level specs end at approved and MUST NOT carry an `Implements:` closer.
- **FR-014**: The `Implements:` trailer MUST name the spec repository explicitly. A bare `Implements: #N` resolves against the repository being scanned, which outside netfyr/specs is the wrong repository and silently references an unrelated issue or pull request.
- **FR-015**: A completion trailer and its required `Spec:` declaration MUST denote the same feature spec. CI MUST cross-check the completion reference against the board's original publication mapping for that canonical path, independently resolve the referenced pull request, and verify that it merged and added the path named by `Spec:`. A later revision PR, an unmerged PR, a PR that merely modified that file, or an incomplete or unverifiable response MUST fail. A completion reference without a valid `Spec:` declaration MUST fail, including on an otherwise exempt commit. Tooling derives the pair under FR-021; CI MUST still check it because commit messages and pull request descriptions can be edited after generation.
- **FR-016**: `Implements:` MUST NOT be required on every commit. It marks completion, not provenance; requiring it everywhere would make every commit claim to finish the spec and the board would close a spec on its first commit.
- **FR-017**: Each message MUST pass FR-020 before range-level completion checks. CI MUST fail a pull request in which more than one commit carries an accepted `Implements:` trailer. A pull request carrying none is valid: a branch that advances a spec without finishing it has nothing to close. An accepted trailer in the pull request description does not count as another commit.
- **FR-018**: The commit carrying `Implements:` MUST be the last commit whose validated declaration names a real spec. Later `No-Spec:` commits or FR-004 exemptions MUST NOT move that position. A further spec-bearing change after the closer MUST fail until the closer is moved to the new last spec-bearing commit.

- **FR-019**: A `No-Spec:` declaration MUST be limited to maintenance that preserves externally observable behavior and implements or alters no requirement. Applicable top-level rules still apply. A reviewer MUST assess the reason and diff; the checker validates declaration syntax and consistency, not the truth of the maintenance claim. Paths and ordinary subject prefixes MUST NOT automatically grant this classification.
- **FR-020**: Every commit message and pull request description MUST be scanned in full using the case-insensitive `Implements:` grammar defined below, before comment stripping or any subject or parent-count exemption. If that scan finds a reference, it MUST find exactly one occurrence, and that occurrence MUST be the complete reference on the sole standalone completion trailer required by FR-013. References in subjects, prose, quoted examples, comment-looking lines or earlier paragraphs MUST be rejected; a valid trailer elsewhere MUST NOT make them acceptable. Repeated occurrences MUST be rejected even when they name the same spec. The trailer and its required `Spec:` declaration MUST satisfy FR-013 through FR-015. A message carrying `No-Spec:` MUST NOT contain a completion reference. A line beginning with case-insensitive `implements` followed by whitespace or a colon in the final paragraph after comment stripping MUST be validated as a completion trailer or rejected, even when the board scan finds no reference. A pull request description carrying a completion trailer MUST name the same completion reference as the range's sole accepted completion commit; the description alone cannot declare completion.

  For this scan, a completion-reference occurrence MUST match the following ECMAScript regular expression, applied globally and case-insensitively to the original message:

  ```js
  /\bimplements:? ((?:[\w.-]+\/[\w.-]+)?#(\d+))/gi
  ```

  `\w` means ASCII letters, digits or underscore; `\d` means ASCII digits. The keyword must start at a word boundary, may be followed by a colon, and must then be followed by exactly one ASCII space. The reference is either `#N` or `owner/repo#N`, where each namespace component contains one or more letters, digits, underscores, dots or hyphens, and `N` contains one or more digits. The scan has no trailing-boundary requirement: `Implements: owner/repo#12suffix` contains a matching occurrence. These are detection rules; an accepted new completion trailer MUST separately satisfy FR-013 through FR-015, including the colon. The colonless form remains recognized when reading existing history and detecting forbidden occurrences; it MUST NOT be accepted as a new completion trailer. Adding colon support MUST preserve existing implemented status and MUST NOT automatically rescan old history under the expanded grammar.

- **FR-021**: Tooling MUST accept a canonical spec path and an explicitly selected spec repository, and derive `Spec: <path>` from the board's exact, unique namespace/path mapping. Only an explicit completion request MAY also emit `Implements: <repository>#N`, using that feature spec's original merged publication PR. A supplied completion reference MUST be checked against that same mapping. Missing, stale, incomplete or ambiguous metadata, a completion request for an unmerged publication, a top-level completion request, and a mismatched supplied reference MUST fail without emitting a partial trailer block. Tooling MUST NOT infer the PR number from filename digits, the implementation repository, a revision PR or an unverified caller-supplied mapping. The board lookup records current metadata; it does not replace FR-015's independent CI check.

### Key Entities

- **Spec reference**: The path of a spec in netfyr/specs without the extension, in the canonical form defined by FR-002.
- **Spec trailer**: A `Spec: <reference>` line in the final paragraph of a commit message or pull request description. It records provenance for implementation work.
- **Maintenance declaration**: A `No-Spec: <reason>` line explaining work that preserves behavior and implements no requirement. It records a reviewable claim and cannot close a spec.
- **Implements trailer**: An `Implements: netfyr/specs#N` line naming the spec's original merged publication PR number. Present on the single commit that completes a spec; records completion and is what the board consumes.
- **Reference checker**: A script that checks one commit message, a pull request description or a commit range. Its successful output distinguishes one real spec path, the `No-Spec` maintenance marker and existing exemptions with no declaration.

## Success Criteria

- **SC-001**: An ordinary commit with neither declaration, conflicting or repeated declarations, a blank maintenance reason, or a malformed spec reference is rejected locally with a non-zero exit and a message on stderr.
- **SC-002**: A pull request whose commits reference more than one spec fails CI.
- **SC-003**: A pull request referencing a spec that does not exist in netfyr/specs fails CI.
- **SC-004**: A pull request whose description names a different spec from its commits fails CI.
- **SC-005**: Given a canonical spec path, a `git log --grep` search for its `Spec:` trailer returns every commit carrying that trailer across the repository's history, including the completing commit. The `Implements:` trailer marks completion only and is not required on earlier commits.
- **SC-006**: Merging an accepted commit with a completion trailer and matching `Spec:` declaration to the default branch moves only the referenced spec to implemented on the board without anyone touching the card.
- **SC-007**: A message whose completion trailer lacks a valid matching `Spec:` declaration, names a top-level spec, or omits the repository fails CI, including on otherwise exempt commits.
- **SC-008**: A message with multiple board-recognizable completion references fails even when they name the same spec. A pull request whose commits carry two accepted `Implements:` trailers fails CI and names the commits; one or none passes the count check.
- **SC-009**: A pull request in which a spec-bearing commit follows the `Implements:` commit fails CI, naming both. The same branch with only valid maintenance declarations or FR-004 exemptions after the closer passes.

- **SC-010**: A maintenance-only commit or pull request with a nonblank `No-Spec:` reason is accepted without treating the marker as a spec path. Missing, blank, repeated or conflicting declarations fail.
- **SC-011**: A mixed branch with one real spec and declared maintenance passes when its description names that spec. A maintenance-only branch with a real spec in its description, or a feature branch with a `No-Spec:` description, fails.
- **SC-012**: Every message is checked for board-recognizable completion references throughout its original text. A reference outside its sole validated completion trailer fails, including mixed-case references in prose, quoted examples and comment-looking lines on feature, maintenance, exempt-looking and multi-parent commits. Maintenance messages reject all completion references. Malformed completion lines in the final paragraph also fail, even when the board scan finds no reference.
- **SC-013**: A nonempty range containing only FR-004 exemptions still requires either declaration in the pull request description. An empty commit range continues to fail.
- **SC-014**: An otherwise exempt commit with a valid matching completion trailer is counted as a real spec-bearing commit for range consistency and closer ordering. A completion trailer in the pull request description fails unless it matches the range's sole accepted completion commit.

- **SC-015**: Given a feature at `core/201-lease.md` originally published by PR 83, tooling emits `Spec: core/201-lease` alone for partial work and adds `Implements: netfyr/specs#83` only on an explicit completion request. Both lines remain parseable by `git interpret-trailers --parse` alongside other provenance trailers. Filename number 201 and a later revision PR are never substituted for 83.
- **SC-016**: A supplied wrong-repository, wrong-path or revision-PR completion reference fails. Missing, stale, incomplete or ambiguous lookup data, a completion request for an unmerged publication and a top-level completion request fail without partial output. CI independently rejects a PR that did not merge and add the named path.
- **SC-017**: New colonless completion trailers fail validation. Existing colonless history remains discoverable, new colon trailers are detected by the board and trace tools, and existing implementation state and scan progress survive the grammar upgrade.

## Assumptions

- Specs live in netfyr/specs at `NNN-slug.md` or `area/NNN-slug.md` and are readable without authentication, so CI can resolve a reference with an unauthenticated fetch. Resolving a pull request number to the spec file it added (FR-015) needs the GitHub API, and on a public repository an unauthenticated call is enough.
- A spec's reference number is the number of the pull request the board opened for it, and it does not change. It is unrelated to the `NNN` in the filename: `meta/000-project-setup` arrived as pull request 10.
- Specs are not renamed or renumbered after merge. A rename breaks existing references; if it becomes necessary, the old path stays as a stub.
- Pull requests are merged with their commits intact or squashed into a message that retains the trailer.
- Depends on `meta/000-project-setup` for the hook setup script and the shell integration test conventions.









