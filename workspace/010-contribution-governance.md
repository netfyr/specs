<!-- specdoc-publication:eyJib2R5SGFzaCI6ImY2ODM4NTFmY2FmN2MyZGVmOTM1ZDVmZjc3ZGYxYWEyMTE3ZjVkYzg4NjNiMjYzMmIxNWI0MWQ1MzkwYjYxZDQiLCJjYW5kaWRhdGUiOiJiNDQ2YTRhZTEzNGJlOTIwZjgyNjZlZDkwYmM4ZTk0MTNlOTI5NWRmYTVkOTU4MzYzY2MyMzYwZWE1OTg2ZDUyIiwiZm9ybWF0IjoxLCJuYW1lc3BhY2UiOiJuZXRmeXIvc3BlY3MiLCJub3RlSWQiOiJWRkRKeVBYVzVZIiwicmVsYXRpb25zIjp7ImRlcGVuZHNPbiI6W3sibiI6MTAsIm5zIjoibmV0ZnlyL3NwZWNzIn0seyJub3RlSWQiOiI4Tnk4QjYzRGJmIn1dLCJzdXBlcnNlZGVzIjpudWxsfSwic3VibWlzc2lvbiI6IjUzOWQ4ODJlLTA0ZjItNGRkNi1hMWE3LWYzYzJiZTcxYzEzMCJ9 -->

# Feature Specification: Contribution Governance

Decide who may land a change in a netfyr implementation repository, what each contributor attests to, and what the recorded history is worth afterwards. These rules currently exist as habits: commits happen to be signed, sign-offs happen to be absent, and the branch protection that blocked the first push is written down nowhere. Each is cheap to settle now, while the history is a handful of commits, and expensive to retrofit once contributors and packaged releases depend on it. This spec covers governance only; code style stays in `CONTRIBUTING.md`, and how a change names its spec is SPEC-009.

## User Scenarios & Testing

### User Story 1 - Contribute Without a Legal Question Mark (Priority: P1)

An outside contributor opens a pull request. Every commit in it carries a `Signed-off-by` line matching its author, attesting under the Developer Certificate of Origin 1.1 that they wrote the change or have the right to submit it. CI checks this and fails the pull request when a commit is missing the line, naming the commit. A packager or a downstream legal review can answer "where did this code come from" from `git log` alone.

**Why this priority**: Sign-offs cannot be added to somebody else's past commits. Every commit merged before this rule exists is a permanent gap, so the cost of deciding late is measured in commits that can never be fixed.

**Independent Test**: Open a pull request with one signed-off commit and one without; verify the job fails and names the second.

**Acceptance Scenarios**:

1. **Given** a commit with `Signed-off-by: A Name <a@example.org>` matching its author, **When** CI runs the check, **Then** it passes.
2. **Given** a commit with no `Signed-off-by` line, **When** CI runs the check, **Then** the job fails and names that commit.
4. **Given** an automatically generated merge commit that only combines reviewed commits, **When** CI runs the check, **Then** its generated merge record is exempt; the authored commits it contains remain checked.

### User Story 2 - Land a Change Through Review (Priority: P1)

A contributor cannot merge their own work unreviewed, and nobody can push to the default branch directly. The default branch requires a pull request, one approval from an approver who is not the author covering the final changes being merged, and passing checks for the final merge candidate. Changing the reviewed content requires a fresh independent approval; changing the candidate requires fresh checks. The rules live in the repository's configuration, not in a maintainer's memory, so the same answer applies whether the author is an outside contributor or the person who owns the project.

**Why this priority**: An unenforced review rule is a preference. It survives exactly until the day it is inconvenient, which is the day it mattered.

**Independent Test**: Push to the default branch directly and observe the refusal; open a pull request and confirm it cannot merge without an approval.

**Acceptance Scenarios**:

1. **Given** a direct push to the default branch, **When** it reaches the forge, **Then** it is refused.
2. **Given** a pull request with no approval, **When** a maintainer attempts to merge, **Then** the forge refuses.
3. **Given** a pull request approved by its own author, **When** a merge is attempted, **Then** the forge refuses.
4. **Given** an independently approved pull request, **When** a later push changes its reviewed content, **Then** the previous approval no longer satisfies the merge gate, even if checks pass; a fresh independent approval or the recorded FR-013 bypass is required.
5. **Given** an approved and checked pull request, **When** the target branch advances or conflict resolution changes the merge candidate, **Then** required checks run against that candidate and the current target revision; any change to the reviewed diff also requires a fresh independent approval or the recorded FR-013 bypass.

### User Story 3 - Trust What the History Says (Priority: P2)

A packager builds a release from a tag. The tag is signed, the commits on the default branch have not been rewritten since they were published, and a maintainer's direct commits carry a verifiable signature. What was reviewed is what shipped.

**Why this priority**: Distribution builds and crates.io publishing consume tags. A rewritten or unsigned tag means a build nobody can attribute, and the failure surfaces downstream rather than here.

**Independent Test**: Verify a release tag with `git tag -v`, and confirm the commit it points at is reachable from the default branch's published history.

**Acceptance Scenarios**:

1. **Given** a release tag, **When** a packager runs `git tag -v`, **Then** the signature verifies against a maintainer key.
2. **Given** a published commit on the default branch, **When** anyone attempts a force push that would drop it, **Then** the forge refuses.

### User Story 4 - Read the Changelog as a Downstream (Priority: P2)

A packager deciding whether to carry a new version reads `CHANGELOG.md` and finds only what changes for them: behaviour, interfaces, packaging, and dependencies. Build scaffolding, test infrastructure, and contributor tooling are absent, so the file stays short enough to read and every entry is worth reading.

**Why this priority**: A changelog padded with internal work is skipped, and a skipped changelog is the same as no changelog while still costing an entry per pull request.

**Independent Test**: Take a pull request that changes only test infrastructure and confirm review rejects a changelog entry for it.

**Acceptance Scenarios**:

1. **Given** a change a user or packager would notice, **When** it is submitted, **Then** it carries a `CHANGELOG.md` entry under `## [Unreleased]` naming its spec.
2. **Given** a change to scaffolding, tests, or contributor tooling, **When** it is submitted, **Then** it carries no changelog entry.

### Edge Cases

- Only automatically generated merge records without an authored patch are exempt from the sign-off rule. Authored changes, including reverts submitted through a forge UI, still require the author's sign-off. This is separate from SPEC-009's reference-trailer exemptions.
- A contributor may use a consistent pseudonym and contact email. netfyr checks that the author and sign-off identities match; it does not claim that this mechanical check verifies the contributor's rights or legal identity.
- The bootstrap. The rules in User Story 2 cannot apply to the commit that creates the default branch, because a pull request needs a base that does not yet exist. That push happens once, before protection is enabled or through an explicit bypass, and the recorded bootstrap exception does not suspend review for subsequent work.
- A single active maintainer cannot satisfy "approved by someone other than the author", so the rule has a recorded bypass rather than an exception: the merge cites an issue stating why it could not wait, and the next approver to return reviews it after the fact. A bypass that leaves no trace is indistinguishable from the rule not existing.
- Signing is required of maintainers, who control their keys, and not of contributors, whose pull requests would otherwise be gated on a GPG setup most people do not have. A contributor's attestation is the sign-off; the signature is the maintainer's.

## Requirements

### Functional Requirements

- **FR-001**: Every authored commit merged after the adoption cutoff into an implementation repository MUST carry a `Signed-off-by: Name <email>` trailer, attesting to the [Developer Certificate of Origin 1.1](https://developercertificate.org/).
- **FR-002**: The sign-off MUST match the commit author's name and email. Additional sign-offs are allowed. Requiring the author's sign-off is netfyr's contribution rule; DCO 1.1 also describes permitted submission of work received from another person, so the checker MUST NOT claim that only original authors can make a valid DCO attestation.
- **FR-003**: The sign-off rule MUST be enforced in CI on pull requests, and MUST NOT be enforced by a local hook. A `commit-msg` hook cannot see a rebase or a forge merge, and the repository already installs three hooks; the check belongs where the merge decision is made.
- **FR-004**: The default branch MUST require a pull request, at least one approval from an approver who is not the author, and passing required checks. Approvers are listed in `CODEOWNERS`. The approval MUST cover the final diff being merged against the current target branch, including integration and conflict-resolution changes. Any subsequent change to that reviewed diff MUST invalidate the approval and require a fresh independent approval. Required checks MUST evaluate the final merge candidate against the current target revision; results for an earlier candidate or target revision MUST NOT satisfy the gate. Only the recorded urgent-review bypass in FR-013 may waive the independent pre-merge approval; it does not waive checks or permit direct pushes.
- **FR-005**: Direct pushes to the default branch MUST be refused for everyone, including repository owners, except for the single bootstrap push that creates the branch.
- **FR-006**: Force pushes and branch deletion MUST be refused on the default branch. Once a commit is published there, its identity is what downstream tooling, spec references, and `implements` trailers point at.
- **FR-007**: Release tags MUST be annotated and signed. CI MUST build the distributable source archive from the verified tag and record the tag object, source commit, build recipe, and artifact digest. Publish the archive and a signed checksum/provenance manifest binding that digest to the tag and commit, with verification instructions and the trusted signing identity. A checksum posted next to an archive alone does not prove that it came from the signed tag. Generated release files and their generation steps MUST be declared by the recipe. Forge-generated source archives are acceptable only when this verification contract is satisfied.
- **FR-008**: Maintainer-authored commits, including the bootstrap and urgent-review-bypass changes, MUST be signed. A contributor's authored commit need not have a cryptographic signature; its required attestation is the sign-off. Automated merge records are governed by their documented forge identity.
- **FR-009**: `CHANGELOG.md` entries MUST describe what a user or packager notices: behaviour, interfaces, packaging, dependencies. Scaffolding, test infrastructure, and contributor tooling MUST NOT appear there; the commit log and the specs they name already record that work.
- **FR-010**: Each entry MUST name the spec it came from, in the path form SPEC-009 defines.
- **FR-011**: These rules MUST apply identically to every implementation repository listed in the specs repository's `roles.yml`, so that a contributor learns them once.
- **FR-012**: The rules that a forge enforces (FR-004 through FR-006 and FR-013) MUST be recorded in the repository as configuration or documentation, not held only in the forge's settings UI. The recorded configuration MUST name any authorized bypass role and permit review against the live settings. Managing it as code is allowed but no particular tool is required.
- **FR-013**: An urgent change that cannot wait for an independent approver MAY use a recorded review bypass. Before merging, the maintainer MUST open an issue explaining the urgency, unavailable reviewer, affected pull request, and verification performed. The pull request MUST link the issue and the merge record MUST identify the bypass. All required checks MUST pass for the final merge candidate as required by FR-004; direct pushes, force pushes, and default-branch deletion remain prohibited. The next available independent approver MUST review the resulting change and record approval or corrective work in that issue. Routine solo maintenance is not a standing suspension of review.
- **FR-014**: Existing published commits MUST be grandfathered without rewriting history or inventing another person's sign-off. The implementation change MUST record the default-branch cutoff commit and apply the sign-off check to newly introduced commits after that cutoff.

### Key Entities

- **Sign-off**: A `Signed-off-by: Name <email>` trailer matching the commit author, attesting under DCO 1.1.
- **Approver**: A person listed in `CODEOWNERS`, mirroring the specs repository's `roles.yml` approvers.
- **Bootstrap push**: The one push that creates a repository's default branch, before protection can apply to it.
- **Release tag**: An annotated, signed tag naming the commit a distribution build or a crates.io publish is cut from.

## Success Criteria

- **SC-001**: A pull request introducing a non-exempt authored commit after the cutoff without its author's sign-off fails CI, naming that commit.
- **SC-002**: A pull request whose sign-off names someone other than the author fails CI.
- **SC-003**: A direct push to the default branch is refused, for the repository owner as well as for a contributor.
- **SC-004**: An ordinary pull request cannot merge without an independent approval covering its final reviewed diff and passing required checks for the final merge candidate against the current target revision. Later changes cannot reuse stale approval or check results. An urgent review bypass is possible only through FR-013 and leaves the issue, passing checks, and follow-up review record.
- **SC-005**: `git tag -v` verifies every release tag against a maintainer key.
- **SC-006**: Every commit on the default branch that a published tag or spec reference points at is still reachable by the same hash a month later.
- **SC-007**: A reader can find the review, bypass, and signing rules in the repository itself, without access to the forge's settings.
- **SC-008**: A downstream verifier can bind the published archive digest to the signed tag and source commit; altering the artifact causes verification to fail.
- **SC-009**: A missing sign-off on a new authored commit fails, while pre-cutoff history remains unchanged.

## Assumptions

- Approvers come from the specs repository's `roles.yml` (`bengal`, `pfeifferj`, one approval required) and `CODEOWNERS` mirrors that list, as it already does in netfyr/specs.
- The forge is GitHub, so FR-004 through FR-006 are expressed as a ruleset and `CODEOWNERS`. Another forge would need the same rules expressed differently, which is why FR-012 asks for them in the repository rather than only in settings.
- Contributors can run `git commit -s`; no tooling beyond git is required to comply with FR-001.
- The sign-off rule cannot match both neighbouring projects, because they require the opposite of each other. NetworkManager forbids the trailer ("Do not use "Signed-off-by:" lines in commits for NetworkManager. It has no meaning.", CONTRIBUTING.md, enforced by check-commit-message.sh); nmstate requires a signed-off commit. netfyr keeps the trailer on its own merits, and says so where a NetworkManager contributor will read it, because their own project trained them out of it.
- The commits already on the default branch predate this spec and carry no sign-off. They are grandfathered, and the requirement applies from the first commit merged after this spec lands. FR-006 makes published commit identity load-bearing for spec references and `implements` trailers, so rewriting the history to satisfy a rule about provenance would break the provenance already recorded against it.
- Depends on `meta/000-project-setup` for the repository layout and on SPEC-009 for the reference format entries and commits use.
















