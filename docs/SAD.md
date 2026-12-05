# Software Architecture Document: Visual Studio Code (Code - OSS)

**Fork and baseline:** `bolanosmanny/vscode`, branch `feature/directional-editor-resize`, inspected at `ca783e5aecf` on 2026-12-04. **Feature thread:** resize the active editor group toward a chosen grid boundary. **Scope:** selected use cases and the components they exercise, with detail on the new resize path. This is a model of this fork, not a complete model of every VS Code subsystem.

## Contents

1. [Introduction](#1-introduction)
2. [Use Case View](#2-use-case-view)
3. [Logical View](#3-logical-view)
4. [Architectural View](#4-architectural-view)
5. [GRASP Analysis](#5-grasp-analysis)
6. [Design Patterns](#6-design-patterns)
7. [Security Analysis](#7-security-analysis)
8. [Global and Cultural Impact](#8-global-and-cultural-impact)
9. [Testing](#9-testing)
10. [Activity and State Diagrams](#10-activity-and-state-diagrams)
11. [Architecture Decision Records](#11-architecture-decision-records)
12. [Conclusion](#12-conclusion)
13. [Evidence index](#13-evidence-index)

## 1. Introduction

Code - OSS is the open-source basis of Visual Studio Code, a code editor for editing, navigation, debugging, extensions, and source control. Microsoft and community contributors develop it in this repository; developers use the product on Windows, macOS, Linux, and the web. The source is MIT licensed, while Microsoft's Visual Studio Code distribution has a separate product license ([README](../README.md)). This document follows the semester's Search Workspace, Start Debug Session, and Commit Source Changes cases, and traces the new directional editor resize feature from request to code and tests. It does not imply the local feature is merged upstream.

**Conventions.** Class and method names match current TypeScript; domain concepts are conceptual unless named as a code class. Solid arrows in architecture diagrams mean direct call or dependency, dashed arrows mean a contract or contextual relationship. A direction means a *physical* side of the on-screen grid. “Group” means an editor group within one `EditorPart`; “view” means its `Grid` view. File links point to evidence in this fork; external links identify public issues or standards. Mermaid sources are separate `.mmd` files in `/docs` and copied into the relevant sections below so the Markdown and PDF can be read independently.

## 2. Use Case View

The original three use cases and their full scenarios remain in [Requirements and Use Cases](requirements-and-use-cases.md): Search Workspace, Start Debug Session, and Commit Source Changes. The added case comes from [microsoft/vscode#145890](https://github.com/microsoft/vscode/issues/145890), requested by `micimize`: keyboard commands should grow an editor pane toward a selected side. The issue also requests a configurable increment; this fork implements the directional boundary choice with the existing fixed 60 CSS px increment ([design record](DESIGN.md)).

**Use case diagram** ([source](final-use-cases.mmd)):

```mermaid
flowchart LR
  Developer[Developer] --> Search([Search Workspace])
  Developer --> Debug([Start Debug Session])
  Developer --> Commit([Commit Source Changes])
  Developer --> Resize([Resize Active Editor Group Toward Side])
  Git[Git executable] --- Commit
  Reviewer[Repository reviewer] -. benefits from .-> Commit
  Resize -. requires .-> Active[Active editor group and adjacent grid boundary]
```

### UC1: Search Workspace

**Actor:** Developer. **Precondition:** a workspace is open. **Trigger:** submit a nonempty text pattern in Search. **Main path:** VS Code builds and validates a query, searches open editors and workspace files, streams matches, displays counts and locations, then opens a selected result. **Alternatives:** invalid input is shown as an error; a missing search folder is reported; starting a newer search cancels the previous one. **Guarantee:** results shown are subject to the configured maximum. The Search view provides a localized ARIA result count ([refined source](requirements-and-use-cases.md), [implementation](../src/vs/workbench/contrib/search/browser/searchView.ts)).

### UC2: Start Debug Session

**Actor:** Developer. **Preconditions:** an open workspace and compatible debugger configuration. **Trigger:** Start Debugging. **Main path:** VS Code requests workspace trust, activates the debugger contribution, saves editors as configured, resolves launch settings, and creates a launch or attach session. **Alternatives:** denied trust, missing configuration, or a failed prelaunch task stops session creation. **Guarantee:** a created session is reflected in Run and Debug ([refined source](requirements-and-use-cases.md), [implementation](../src/vs/workbench/contrib/debug/browser/debugService.ts)).

### UC3: Commit Source Changes

**Actor:** Developer; supporting actor: Git executable. **Preconditions:** a discovered repository with changes and a usable Git installation. **Trigger:** Commit from Source Control after staging intended resources and entering a message. **Main path:** `CommandCenter` obtains the message and options, the extension `Repository` invokes the Git wrapper, Git records the commit, and the repository model refreshes. **Alternatives:** canceled input, protected-branch rules, or Git failure prevent a successful commit; an error still triggers model refresh. **Guarantee:** on success the local commit exists, with no implied push or PR ([refined source](requirements-and-use-cases.md), [implementation](../extensions/git/src/commands.ts)).

### UC4: Resize Active Editor Group Toward Side

**Actor and stakeholder:** A developer using split editors, especially someone who wants keyboard control over which adjacent group gives up space; the requester is `micimize`. **Trigger:** invoke one of the four Command Palette actions `Resize Editor Left/Right/Up/Down`, or a user-assigned keybinding. **Preconditions:** an editor group is active in an `EditorPart`; the command has been registered. **Success:** the nearest sash on the named side moves up to 60 CSS px, changing only the two adjacent grid children while preserving other siblings and focus. **Main path:** (1) developer invokes the action; (2) action reads the active group and fixed increment; (3) `EditorParts` routes to the group's owning `EditorPart`; (4) `GridView` searches from the leaf toward the root for the nearest split with an adjacent child on that side; (5) `SplitView` clamps the sash delta to both children's limits, lays out the result, and saves proportions. **Extensions:** no matching boundary is a no-op; a size limit may reduce the movement to less than 60 or zero; a maximized group is restored before a real boundary move; non-finite or rounded-zero amounts are ignored by the grid API. **Postcondition:** group membership, editor contents, and active focus remain the same. The command provides no default keybinding and no configurable step ([command registration](../src/vs/workbench/browser/actions/layoutActions.ts), [grid logic](../src/vs/base/browser/ui/grid/gridview.ts)).

The earlier use cases remain separate workflows, with fuller scenarios and their original interaction diagrams in the [use-case record](requirements-and-use-cases.md) and [logical architecture record](Logical-Architecture.md).

## 3. Logical View

### 3.1 Domain model

The domain model describes a developer's workspace, its editor groups and split boundaries, plus the original semester concepts. A `Sash` separates adjacent `View` children of a `BranchNode`; a group can be represented by a view. `SearchQuery`, `SearchResult`, `DebugSession`, and `Repository` are independent concepts, not fields of `EditorGroup` ([source](final-domain-model.mmd)).

```mermaid
classDiagram
  class Developer
  class Workspace
  class EditorPart
  class EditorGroup
  class Grid
  class BranchNode
  class Sash
  class View
  class SearchQuery
  class SearchResult
  class DebugSession
  class Repository
  Developer --> Workspace : opens
  Workspace --> EditorPart : displays
  EditorPart "1" o-- "1..*" EditorGroup : contains
  EditorPart --> Grid : arranges groups in
  Grid "1" *-- "1..*" BranchNode : contains
  BranchNode "1" o-- "1..*" View : positions
  BranchNode "1" o-- "0..*" Sash : separates adjacent views
  EditorGroup --> View : appears as
  Workspace --> SearchQuery : searched by
  SearchQuery --> SearchResult : produces
  Workspace --> DebugSession : debugs
  Workspace --> Repository : may contain
```

### 3.2 Design classes and responsibilities

`IEditorGroupsContainer` declares `resizeGroup`. `EditorParts` selects the owning part; `EditorPart` translates `GroupDirection` to grid `Direction` and resolves its group view. `Grid` translates direction to axis and side. `GridView` owns ancestor traversal. `BranchNode` wraps a `SplitView`, which owns size constraints and sash movement. The registration loop constructs four `Action2` classes but has no persistent domain object. The two class diagrams separate workbench routing from the foundation widget implementation ([workbench source](final-resize-workbench-classes.mmd), [grid source](final-resize-grid-classes.mmd); [interface](../src/vs/workbench/services/editor/common/editorGroupsService.ts), [part](../src/vs/workbench/browser/parts/editor/editorPart.ts), [split](../src/vs/base/browser/ui/splitview/splitview.ts)).

```mermaid
classDiagram
  class IEditorGroupsContainer {
    <<interface>>
    +activeGroup
    +resizeGroup(group, direction, amount) void
  }
  class EditorParts {
    +resizeGroup(group, direction, amount) void
    -getPart(group) EditorPart
  }
  class EditorPart {
    +resizeGroup(group, direction, amount) void
    -gridWidget Grid
  }
  IEditorGroupsContainer <|.. EditorParts
  IEditorGroupsContainer <|.. EditorPart
  EditorParts --> EditorPart : routes by group
```

```mermaid
classDiagram
  class Grid {
    +resizeViewInDirection(view, direction, amount) void
  }
  class GridView {
    +resizeViewInDirection(location, orientation, before, amount) void
  }
  class BranchNode {
    +resizeSash(index, delta) void
  }
  class SplitView {
    +resizeSash(index, delta) void
  }
  Grid --> GridView : delegates
  GridView --> BranchNode : finds nearest ancestor
  BranchNode --> SplitView : delegates
```

### 3.3 Interaction

This is the final leftward command path. For rightward/downward directions the `before` flag is false and the selected sash is at the current child index. A nested grid can find a boundary higher than the group's immediate parent ([source](final-resize-interaction.mmd); [tests](../src/vs/base/test/browser/ui/grid/grid.test.ts)).

```mermaid
sequenceDiagram
  actor Developer
  participant Action as Registered resize Action2
  participant Parts as EditorParts
  participant Part as EditorPart
  participant Grid
  participant Tree as GridView
  participant Branch as BranchNode
  participant Split as SplitView
  Developer->>Action: invoke Resize Editor Left
  Action->>Parts: resizeGroup(activeGroup, LEFT, 60)
  Parts->>Part: resizeGroup(group, LEFT, 60)
  Part->>Grid: resizeViewInDirection(groupView, Left, 60)
  Grid->>Tree: resizeViewInDirection(location, HORIZONTAL, before, 60)
  loop closest ancestor first
    Tree->>Tree: find split with left neighbor
  end
  alt boundary exists
    opt maximized
      Tree->>Tree: exitMaximizedView()
    end
    Tree->>Branch: resizeSash(index - 1, -60)
    Branch->>Split: resizeSash(index - 1, -60)
    Split->>Split: clamp delta to adjacent min/max
    Split->>Split: layoutViews and saveProportions
  else no boundary
    Tree-->>Action: no change
  end
```

The earlier Search Workspace and Commit Source Changes interactions remain documented with source files in [Logical Architecture](Logical-Architecture.md). The final resize sequence above is newly generated from the current code, including the maximized branch and pairwise clamp added in later tests.

## 4. Architectural View

VS Code combines a layered codebase with extension contributions. `src/vs/base` supplies reusable grid UI; `src/vs/platform` supplies commands and services; `src/vs/editor` supplies text editing; `src/vs/workbench` assembles the product; the Git extension uses the extension API. Server code supports remote web use. The new path crosses the workbench-to-base boundary through explicit methods, not by exposing split internals to command handlers ([source](final-architecture.mmd); [repository architecture guide](../.github/copilot-instructions.md)).

```mermaid
flowchart TB
  subgraph Client[Workbench UI - src/vs/workbench]
    Action[layoutActions.ts - four Action2 commands]
    Contract[IEditorGroupsService / IEditorGroupsContainer]
    Parts[EditorParts and EditorPart]
    Search[Search, Debug, SCM contributions]
  end
  subgraph Foundation[Foundation UI - src/vs/base/browser/ui]
    Grid[Grid and GridView]
    Split[BranchNode and SplitView]
  end
  Platform[src/vs/platform services: DI, commands, files]
  Editor[src/vs/editor text editor]
  Ext[Built-in Git extension via vscode API]
  Remote[src/vs/server: WebClientServer and remote HTTP]
  Action --> Contract --> Parts --> Grid --> Split
  Action --> Platform
  Parts --> Editor
  Search --> Platform
  Ext -. API .-> Client
  Remote --> Platform
```

The resize feature touches existing command registration, the editor-group service contract and implementations, and the base grid/split widgets. It adds no network request, disk format, or extension API. The older Search-to-SCM coupling documented in [Logical Architecture](Logical-Architecture.md) was later reduced by `SCMService.getChangedFileUris()` and `hasChangedFiles()` ([SCM service](../src/vs/workbench/contrib/scm/common/scmService.ts)); the old diagram's criticism is therefore historical, not a current uncorrected defect.

## 5. GRASP Analysis

| Principle | Current finding and evidence | Feature assessment |
| --- | --- | --- |
| Information Expert | `GridView` knows ancestor locations; `SplitView` knows adjacent view sizes and limits ([grid view](../src/vs/base/browser/ui/grid/gridview.ts), [split view](../src/vs/base/browser/ui/splitview/splitview.ts)). | Followed: each computes the part it owns. |
| Controller | The registered action selects the active group and passes direction/amount to `IEditorGroupsService` ([actions](../src/vs/workbench/browser/actions/layoutActions.ts)). | Followed: command does not inspect topology. |
| Low Coupling | `EditorPart` calls the public `Grid` operation rather than reaching into split children; `EditorParts` routes auxiliary parts ([editor parts](../src/vs/workbench/browser/parts/editor/editorParts.ts)). | Followed locally, though adding generic base APIs increases the reusable surface maintainers must support. |
| High Cohesion | One `SplitView.resizeSash` owns clamping and relayout; the action remains small. | Followed, with a cost: grid, workbench interface, and test stub all changed for one feature. |
| Protected Variations | The four command registrations share one direction-parametric implementation. | Followed for direction variation; the step is fixed rather than a user setting. |

The semester's separate [GRASP refactor](Design-Patterns.md) moved changed-file traversal from `SearchView` into `SCMService`, applying Information Expert. The final feature does not claim to have invented that earlier refactor. A potential weakness in the new code is implicit visual semantics: `Left` means physical left regardless of language direction. That is a requirement choice, not a proven accessibility failure; it needs localization review.

## 6. Design Patterns

The [pattern study](Design-Patterns.md) identifies **Strategy** in search provider selection by resource scheme, **Adapter** in old-to-new text-search provider conversion, and **Observer** in workbench event subscriptions. The applied GoF pattern is **Template Method**: `AbstractGitQuickDiffProvider.provideOriginalResource` fixes the common validation/conversion sequence, while `GitQuickDiffProvider` and `StagedResourceQuickDiffProvider` provide candidate, eligibility, and original-ref hooks ([implementation](../extensions/git/src/quickDiffProvider.ts), [diagram source](design-patterns-template-method.mmd), [commit](https://github.com/bolanosmanny/vscode/commit/2a4907512c5)).

The directional resize code applies a service-and-delegation design; I do not label it a GoF pattern merely because it has interfaces. This keeps the pattern claim tied to the code where the pattern was actually applied. The Template Method change centralizes checks but makes subclass hook order consequential; a new provider must understand those hooks and their order.

## 7. Security Analysis

### 7.1 Misuse cases and trust boundaries

The earlier [security analysis](Security-Analysis.md) and editable [misuse](a5-misuse-cases.mmd) and [trust-boundary](a5-trust-boundaries.mmd) diagrams cover remote token theft, webview resource-root bypass, untrusted workspace execution, credential-host confusion, and proxy-prefix routing confusion. The concise final diagrams add the resize path ([misuse source](final-misuse-cases.mmd), [trust-boundary source](final-trust-boundaries.mmd)). The token and resource-root cases are modeled misuse, not claims of current exploitable bugs.

```mermaid
flowchart LR
  Dev[Developer] --> Resize([Resize Active Editor Group])
  Dev --> Search([Search Workspace])
  Dev --> Debug([Start Debug Session])
  Dev --> Commit([Commit Source Changes])
  Attacker[Attacker or malformed caller] --> Token([Steal remote token])
  Attacker --> Root([Read outside webview roots])
  Attacker --> Prefix([Confuse proxy routing])
  Attacker --> Layout([Corrupt editor layout])
  Token -. threatens .-> Search
  Root -. threatens .-> Search
  Prefix -. threatens .-> Search
  Layout -. threatens .-> Resize
  Check[Decoded prefix validation] -->|mitigates| Prefix
  Clamp[Finite amount and sash clamping] -->|mitigates| Layout
```

```mermaid
flowchart LR
  subgraph Untrusted[Browser and workspace inputs]
    Browser[Browser URL and headers]
    Webview[Webview resource URI]
    Workspace[Workspace settings and files]
  end
  subgraph Server[Remote HTTP and authenticated server]
    Router[HTTP router]
    Gate[Token gate]
    Web[WebClientServer]
    Resource[Resource authorization]
  end
  subgraph Host[Host data and execution]
    Files[(Remote files)]
    Debug[Debug and Git processes]
  end
  subgraph Local[Local workbench trust zone]
    Command[Registered resize command]
    Grid[EditorParts, Grid, SplitView]
  end
  Browser -->|URL, headers, token| Router --> Gate
  Gate -->|prefix and locale| Web
  Webview -->|requested URI| Resource -->|authorized path| Files
  Workspace -->|config and content| Debug
  Command -->|fixed direction and 60 px| Grid
```

The key crossings are browser-to-remote HTTP router, token gate-to-`WebClientServer`, webview URI-to-resource handler, and workspace settings-to-debug/extension execution. The feature's Command Palette action is an existing local command entry point; its new IDs do not accept workspace bytes, credentials, or URLs, and its only output is in-memory layout change. It adds an entry point within an existing trust zone, **not a new trust boundary or external asset** ([actions](../src/vs/workbench/browser/actions/layoutActions.ts)).

The feature does have an availability/integrity concern: a malformed amount passed through the new public grid API or repeated commands might destabilize layout. `GridView.resizeViewInDirection` rejects non-finite and rounded-zero amounts; `SplitView.resizeSash` checks index and idle state, clamps to both adjacent minimum/maximum sizes, and restores idle state in `finally`. The registered actions pass a fixed 60 px amount. This control protects layout state, but it is not an authorization control ([grid](../src/vs/base/browser/ui/grid/gridview.ts), [split](../src/vs/base/browser/ui/splitview/splitview.ts)).

### 7.2 Threat model and control

| Threat / STRIDE category | Crossing and asset | Evidence, status, and mitigation |
| --- | --- | --- |
| Spoofing / disclosure: same-origin script steals remote connection token | Browser to authenticated remote session; token and remote files | Conditional on a separate script foothold. The web client reads the cookie, so `HttpOnly` requires a protocol redesign; CSP and template encoding reduce injection risk ([security analysis](Security-Analysis.md)). |
| Disclosure: webview reads outside resource roots | Webview to remote resource loader; workspace files | Historical normalization mismatch documented in [CVE-2026-102229](https://github.com/microsoft/vscode/security/advisories/GHSA-89cr-6h4p-hpx9); this checkout includes the fix. Keep authorization and I/O on the same canonical path. |
| Tampering/spoofing: ambiguous forwarded prefix | Browser/proxy header to `WebClientServer`; routing | **Implemented control:** `isSafeBasePath` decodes and rejects encoded separators, dot segments, repeated encoding, and malformed escapes ([code](../src/vs/server/node/webClientServer.ts), [test](../src/vs/server/test/node/webClientServer.test.ts), [commit](https://github.com/bolanosmanny/vscode/commit/11855e8888a)). Provenance of the header still depends on the reverse proxy. |
| Denial of service / layout integrity: invalid resize amount | Local command/service to grid; editor layout | Fixed command amount plus finite-value, bounds, and pairwise-clamp checks. No new network entry point. |

The earlier review maps the webview case to OWASP A01, the cookie/authentication case to A07, proxy misconfiguration to A05, vulnerable dependencies to A06, and source-to-artifact provenance to A08. Those are risk categories, not declarations that the fork passes or fails a formal OWASP audit.

### 7.3 Supply chain

The existing [CycloneDX SBOM](sbom.json) was generated from `pnpm-lock.yaml` with Syft 1.57.0 and records **1,532 component entries**, including development and optional dependencies; it is not an inventory of only shipped runtime files. The [security analysis](Security-Analysis.md) records a pnpm audit with **42 findings** (4 low, 23 moderate, 15 high). It examines `minimatch` 10.2.6 and the optimizer-triggered availability advisory: the lockfile paths inspected lead into development tools, and the record found no project call passing `optimizationLevel >= 2` or remote runtime path. Thus package presence is verified, while exploitability in the shipped editor is **not demonstrated**. The analysis also found code-signing and release hashes but no public commit-bound provenance artifact in the inspected release evidence. The new resize feature adds no dependency.

## 8. Global and Cultural Impact

### 8.1 Reach and evidence limits

The [README](../README.md) explicitly names Windows, macOS, Linux, remote containers/Codespaces, built-in language support, and community development. The code includes localization contribution points ([localization contribution](../src/vs/workbench/contrib/localization/common/localization.contribution.ts)) and accessible Search status/help ([requirements record](requirements-and-use-cases.md)). These support a cross-platform, multilingual developer audience; they do **not** establish counts or country distribution. The fork has English-language assignment documents and issue links; I did not derive contributor nationalities from names or commit time zones. The repository describes a general development tool, not a medical, banking, or government deployment; organizations in those sectors may use it, but this record does not identify a specific one.

### 8.2 Assumptions located in the architecture

| Assumption, evidence | Location in section 4 | Who is affected and change cost |
| --- | --- | --- |
| The four command titles are authored in English and passed through `localize2` ([actions](../src/vs/workbench/browser/actions/layoutActions.ts)); translated display depends on language packs/localization coverage. | Workbench Action/UI. | Users whose preferred language lacks a translation see English fallback. Adding translations is a localization workflow, not a grid redesign. |
| One resize action means **60 CSS px**, with no command argument or setting ([actions](../src/vs/workbench/browser/actions/layoutActions.ts), [issue record](DESIGN.md)). | Workbench Action; amount crosses service and Grid. | Keyboard users needing a finer step must accept coarse increments. A configurable setting/argument needs API validation, tests, documentation, and localization but little Grid redesign. |
| `Left/Right/Up/Down` mean physical grid sides, and `Grid` maps them to horizontal/vertical orientation ([grid](../src/vs/base/browser/ui/grid/grid.ts)). | Workbench and Foundation Grid. | Users of right-to-left interfaces may expect different semantic navigation; changing to reading-order-relative directions would alter the command contract and tests, so it needs a deliberate product decision. This is a possible mismatch, not proof that current RTL users reject the behavior. |
| The new actions are Command Palette-visible (`f1: true`) and carry no default keybinding ([actions](../src/vs/workbench/browser/actions/layoutActions.ts)). | Workbench Action and keybinding platform service. | Keyboard-only users can invoke them via the palette or bind keys, but must discover and configure them for one-keystroke use. A default binding needs conflict review across platforms. |

**Who is served badly, based on the request and code:** developers who need *fine, repeatable keyboard resizing*. The original issue explicitly asked for a configurable increment; this branch fixes which side moves but hardcodes 60 CSS px. The narrower claim is evidenced by the issue/design record and command source. I did not run screen-reader or RTL usability sessions, so I cannot claim those experiences pass or fail. The feature is local and adds no download, so a slower connection does not change this resize path after the editor has loaded; access to web/remote VS Code still depends on the broader product's connection.

**Legal/regulatory reach.** This MIT source fork must preserve its license terms ([LICENSE](../LICENSE.txt)); Microsoft's branded distribution has separate terms ([README](../README.md)). GDPR can apply where a provider processes EU users' personal data, including remote workspaces and telemetry, but this local geometry operation itself processes no new personal data ([European Commission](https://commission.europa.eu/law/law-topic/data-protection/information-individuals_en)). The EU Cyber Resilience Act addresses software products placed on the EU market; duties depend on the actor and distribution, so this public source contribution alone is not a compliance certification ([EU Commission](https://digital-strategy.ec.europa.eu/en/policies/cra-summary)). WCAG is a relevant accessibility benchmark for the web UI, and Section 508 applies when US federal agencies develop, procure, maintain, or use covered ICT; neither is automatically proven satisfied by the command tests ([W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/), [US Access Board](https://www.access-board.gov/508/)).

**One change worth making:** accept a validated positive increment argument on the four actions and expose a documented user setting for the default. This directly addresses the unmet issue request and helps fine-control keyboard users. It belongs at command/configuration registration, with service/grid tests for bounds and invalid values. Maintainers would carry a stable setting, translation strings, migration/default decisions, and regression tests; the pairwise grid algorithm can stay as it is.

## 9. Testing

### 9.1 Feature validation and gaps

The feature branch has a design commit (`bc9043b3b20`), implementation plus initial tests (`ea02d444250`), extra limit/maximized tests (`dab6ec0b03b`), edge-case tests (`5cb16255f14`), and final review records (`6b444167a4a`, `ca783e5aecf`). The browser tests exercise three columns, nested ancestors, missing boundaries, neighbor minimum, maximized restoration, negative amounts, vertical directions, and registered command handlers ([grid tests](../src/vs/base/test/browser/ui/grid/grid.test.ts), [split tests](../src/vs/base/test/browser/ui/splitview/splitview.test.ts), [editor service tests](../src/vs/workbench/services/editor/test/browser/editorGroupsService.test.ts)). The recorded focused Chromium run had **146 passing**; client typecheck, targeted oxlint, hygiene, a client build, and the full Electron unit suite (**77,129 passing, 569 pending**) also passed ([feature review record](Final-Project-Code-Complete-Draft.md)). These are existing recorded runs; documentation edits here did not rerun the suites.

There is **no measured directional-resize coverage percentage** in the record. The full browser suite and integration suite were not run for this feature. The code review included manual Code - OSS checks in three-column and nested layouts, but no screen-reader, RTL, or cross-platform manual matrix is recorded. The fixed 60 px command path has tests; a configurable increment is excluded and therefore untested.

### 9.2 Actual Red, Green, Refactor sequence and coverage

The semester's genuine TDD sequence was a **different webview-port-mapping defect**, not the directional feature: `650e2497a56` added the failing regression test and [red output](A7-red-failure.txt); `cefb225950a` added the two-line fix and [green output](A7-green-test-output.txt); `9b961e06666` refactored redirect construction with [refactor output](A7-refactor-test-output.txt). Characterization tests preceded the Red commit (`dce5be7e088`). That history demonstrates TDD practice but does not make the resize work test-first.

The recorded c8 full Node baseline measured **26.99% lines (610,198/2,260,569)** and **84.27% branches (128,600/152,603)**; final measured **26.99% lines (610,269/2,260,571)** and **84.26% branches (128,544/152,545)** across 7,919 compiled core files with `--all` ([before](a7-project-coverage-before/README.md), [after](a7-project-coverage-after/README.md)). There were 31,870 passing baseline Node tests and 31,880 final. The line numerator increased by 71 while the rounded percentage stayed the same; the branch percentage slightly decreased because branch counts changed. This broad report cannot establish the resize path's coverage because it measures Node core, excludes extensions, and predates the feature's Chromium tests. The project testing history shows many suites and platform lanes, so targeted browser tests plus one Electron run are useful evidence, not comprehensive validation.

## 10. Activity and State Diagrams

No Week 12 activity/state source was present in `/docs` when this final document was assembled; these diagrams reconstruct the feature's **final** behavior from `GridView.resizeViewInDirection` and `SplitView.resizeSash`, including the later maximized and clamping cases. They do not pretend an earlier diagram was updated in place. Activity [source](final-resize-activity.mmd); state [source](final-resize-state.mmd).

```mermaid
flowchart TD
  Start([Command invoked]) --> Boundary{Nearest boundary exists?}
  Boundary -- no --> End([No layout change])
  Boundary -- yes --> Restore[Restore maximized layout if needed]
  Restore --> Clamp[Clamp delta to adjacent limits]
  Clamp --> Moved{Nonzero movement?}
  Moved -- no --> End
  Moved -- yes --> Save[Layout pair and save proportions]
  Save --> Updated([Layout updated])
```

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Busy: resizeSash(valid index, finite delta)
  Busy --> Busy: clamp and resize adjacent pair
  Busy --> Idle: finally after layout or no movement
  Idle --> Idle: invalid index or zero/nonfinite delta
  Busy --> Busy: concurrent mutation rejected
```

`Idle` and `Busy` here are the actual `SplitView` mutation guard states, not user-visible editor modes. A concurrent mutation while busy throws; the `finally` block restores `Idle`. The activity diagram begins at the user action, while the state diagram narrows to the reusable SplitView object.

## 11. Architecture Decision Records

### ADR-001: Move the selected grid boundary

**Status:** Accepted in this fork. **Date:** 2026-11-22. **Context:** The existing target-size `Grid.resizeView` could grow a middle column by shrinking the wrong neighbor; the recorded 900 px three-column reproduction became `[300, 360, 240]` when leftward intent required the right column to stay unchanged ([design record](DESIGN.md)). **Decision:** Add `Grid.resizeViewInDirection`, search the nearest matching ancestor in `GridView`, and move only the adjacent pair with `SplitView.resizeSash`; expose it through `IEditorGroupsContainer`. **Alternatives:** shrinking `findGroup`'s neighboring leaf was rejected because a leaf is not always the adjacent grid subtree; extending `resizeView` with a side parameter was rejected because target size and boundary movement have different contracts. **Consequences:** the requested three-column and nested behavior is expressible and tested; base and workbench public surfaces grow, requiring maintainers to support more API and tests. This design was substantially influenced by upstream [PR #337462](https://github.com/microsoft/vscode/pull/337462); this fork is a local adaptation, not an independent invention.

### ADR-002: Keep the resize increment fixed in this iteration

**Status:** Accepted with known gap. **Date:** 2026-11-22. **Context:** The issue asked for configurable increments, while existing resize commands already used 60 CSS px and the core defect was boundary selection. **Decision:** Register four localized `Action2` commands using the existing 60 px constant, with no default keybinding or new setting. **Alternatives:** optional command arguments or a configuration setting were deferred because they require validation, defaults, documentation, and a product decision on keybinding behavior. **Consequences:** the feature is focused and compatible with existing resize commands, but fine-control keyboard users remain underserved and this portion of the issue is unsatisfied ([action source](../src/vs/workbench/browser/actions/layoutActions.ts), [design record](DESIGN.md)).

### ADR-003: Validate decoded forwarded prefixes at the server edge

**Status:** Accepted, partial control. **Date:** 2026-11-07. **Context:** `WebClientServer` used a browser-supplied `x-forwarded-prefix` in redirects and workbench paths; raw syntax checks accepted encoded separators or dot segments. **Decision:** decode once and reject ambiguous separators, dot segments, repeated encoding, controls, and malformed escapes in `isSafeBasePath` ([implementation](../src/vs/server/node/webClientServer.ts)). **Alternatives:** checking only the raw prefix left normalization mismatches; moving all validation to a downstream redirect builder would miss other uses. **Consequences:** focused tests passed and unsafe forms are refused, but the code still cannot prove the header came from a trusted proxy; deployment/proxy configuration must enforce that provenance ([security analysis](Security-Analysis.md)).

## 12. Conclusion

The feature now follows a traceable requirement-to-code path: issue #145890, UC4, the command/service/grid/split interaction, ADR-001/002, focused browser tests, and a bounded security assessment. In the next iteration I would add the requested configurable step with range validation, then test screen-reader announcements and RTL expectations with users rather than infer them from code. I would also obtain a browser coverage report for this path and run the integration suite before proposing an upstream PR, especially because overlapping upstream PRs already exist.

AI assistants accelerated repository search, drafted diagrams and prose, and helped find missing edge cases; they also produced claims that required correction. The [earlier AI logs](A1b-ai-use-log.md) and [feature draft](Final-Project-Code-Complete-Draft.md) record code checks and the disclosure that PR #337462 substantially influenced the implementation. I verified method names, commit history, test outputs, and coverage scope against this fork; I cannot claim independent invention, a feature-specific TDD Red/Green/Refactor cycle, measured resize coverage, or an opened/merged upstream PR. The separate final assignment AI log is a `.txt` file outside the fork, as requested.

## 13. Evidence index

| Claim | Primary artifact |
| --- | --- |
| User request and alternatives | [issue #145890](https://github.com/microsoft/vscode/issues/145890), [feature design](DESIGN.md) |
| Command-to-grid implementation | [actions](../src/vs/workbench/browser/actions/layoutActions.ts), [service contract](../src/vs/workbench/services/editor/common/editorGroupsService.ts), [grid view](../src/vs/base/browser/ui/grid/gridview.ts), [split view](../src/vs/base/browser/ui/splitview/splitview.ts) |
| Feature tests and recorded run | [browser tests](../src/vs/workbench/services/editor/test/browser/editorGroupsService.test.ts), [feature review](Final-Project-Code-Complete-Draft.md) |
| TDD and coverage | [Red](A7-red-failure.txt), [Green](A7-green-test-output.txt), [Refactor](A7-refactor-test-output.txt), [coverage](a7-project-coverage-after/README.md) |
| Security and supply chain | [analysis](Security-Analysis.md), [SBOM](sbom.json), [implemented control](../src/vs/server/node/webClientServer.ts) |
| Earlier use cases and patterns | [requirements](requirements-and-use-cases.md), [patterns](Design-Patterns.md) |
