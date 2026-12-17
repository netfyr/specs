<!-- specdoc-publication:eyJib2R5SGFzaCI6IjNmZjIyOTI3MTg1ZWRiNjgwYzNmYTNmNjQ3OGIyZDA3ODgxODMxYTZiMDAwNmU3NWMzZmFmMjQzMjc2OWY5Y2UiLCJjYW5kaWRhdGUiOiJmZTYyNzMwMzU1NDJkOTY2YWJjYmI5ZGY0ZWUzMjNhNjg2MzA5Mzc4ZTczZGFlYWEzZmUyYzExMmI2YWZmOTJjIiwiZm9ybWF0IjoxLCJuYW1lc3BhY2UiOiJuZXRmeXIvc3BlY3MiLCJub3RlSWQiOiIxQWtsSzdVZTYyIiwicmVsYXRpb25zIjp7ImRlcGVuZHNPbiI6W3sibiI6MzEsIm5zIjoibmV0ZnlyL3NwZWNzIn1dLCJzdXBlcnNlZGVzIjpudWxsfSwic3VibWlzc2lvbiI6IjcxOTk4YmQ3LTU0ZTEtNGRjMS1iYjE2LTkyZGM2OGQxYjc4ZSJ9 -->

# Pull request dependency graphs

Post `/dependency-graph <package> [modules|items|full]` in the pull request conversation. The bot analyzes the package’s library at the PR head and replies with the requested graph.

## Requirements

- **FR-001 (command)**. The bot MUST accept the standalone command only in a new conversation comment on an open PR, posted by the PR author or someone with repository write access. Ignore bot accounts. Reply with usage help if an authorized command has missing or invalid arguments.
- **FR-002 (package)**. The bot MUST analyze the named workspace package’s library at the PR head when it accepts the request. Use the package’s default features, the workspace lockfile from that head, and a documented Linux target.
- **FR-003 (views)**. The bot MUST offer the three views below. Dependency arrows point from the referencing node to the referenced node.

  | View | Content |
  | --- | --- |
  | `modules` (default) | Show dependencies across modules, including referenced modules in other crates. Combine repeated edges between the same modules. |
  | `items` | Show items connected by dependency edges, grouped by module. Combine repeated edges between the same items. |
  | `full` | Show every node and edge reported by the analyzer, preserving edge kinds. |

- **FR-004 (reply)**. The reply MUST name the package and view. Show `modules` and `items` as inline Mermaid when they fit the documented limits and pass the render check. Link to the rendered diagram and graph data for `full` and for graphs that exceed the inline limits or fail the render check. Signed-in readers with repository access MUST be able to download both. State when the download expires. If a view has no dependency edges, say so.
- **FR-005 (limits and failures)**. The bot MUST enforce documented time, output size, and concurrency limits. Post at most one reply per command comment, including retries. Drop pending results if the PR has closed. For an open PR, explain failures such as an unknown package, missing library, unavailable PR head, or exceeded limit. Graphs MUST remain optional for merge.
- **FR-006 (isolation)**. The bot MUST treat command arguments as data. Analyze PR code in a disposable environment isolated from repository write credentials, secrets, and caches shared with trusted jobs. The trusted publisher MUST validate the graph data and render labels as text. Use the PR from the authenticated request and the download URL from the artifact store. Apply the same rules to fork PRs.

## Success Criteria

- **SC-001**. In a fixture PR that adds a dependency, the three views show that dependency at the specified level of detail. The fixture includes a reference to another crate.
- **SC-002**. Opening or updating a PR, editing a comment, and commands from unauthorized accounts start zero graph runs. Delivering the same valid command comment twice on an open PR produces one reply.
- **SC-003**. An oversized graph within the generation limits is readable from its download. A request for an unknown package or a timed-out run produces a short error.
- **SC-004**. A fork PR author can request and download a graph. The analysis environment has no repository write credentials. A label that looks like a mention or URL appears as text.
