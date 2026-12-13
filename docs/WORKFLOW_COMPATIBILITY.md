# Workflow Compatibility Contract

This node is used by existing n8n workflows. The compatibility contract is the set of values saved in workflow JSON plus the node metadata n8n uses to hydrate the editor.

## Stable Node Identity

| Surface | Current Value | Why It Matters |
| --- | --- | --- |
| Package name | `n8n-nodes-onevision` | Part of the saved workflow node type. |
| Node internal name | `oneVision` | Saved workflows use `n8n-nodes-onevision.oneVision`. |
| Display name | `OneVision` | Editor-facing node name. |
| Credential name | `oneVisionApi` | Existing node credentials reference this credential type. |
| Declared versions | `[1, 2, 3, 10]` | Live saved workflows include `typeVersion: 10`. |
| Subtitle | `={$parameter["operation"] + ": " + $parameter["resource"]}` | Editor-visible proof that saved resource and operation hydrate correctly. |

Do not rename these fields without an explicit migration plan.

## Saved Values Are Public API

n8n stores selected node options as plain values inside workflow JSON. For this node, the critical saved values are:

- `type`
- `typeVersion`
- `credentials`
- `parameters.resource`
- `parameters.operation`
- operation-specific parameter names
- expression strings that reference upstream or downstream node output

Changing a display name is usually safe. Changing a saved `value` is not safe.

## Resource Compatibility

Current resource values:

```text
assemblyLine
authentication
jmf
job
jobStart
module
statistics
storage
substrate
system
apiRequest
```

Current operations by resource:

| Resource | Value | Operations |
| --- | --- | --- |
| Assembly Line | `assemblyLine` | activate, activateGet, deactivate, deactivateGet, getAll, getXml |
| Authentication | `authentication` | alive, login, logout |
| JMF | `jmf` | sendToAssemblyLine, sendToAssemblyLinePut, sendToMachine, sendToMachinePut |
| Job | `job` | delete, getAll, getFiles, getLog, getOverview, resumeActions, update |
| Job Start | `jobStart` | startHttp, startPace, startTicket |
| Module | `module` | getAll, getInfo, resumeContinueOnRest |
| Statistics | `statistics` | getCurrentAssemblyLines, getCurrentJobs, getCurrentMachines, getCurrentModules, getHistoryAssemblyLines, getHistoryMachines, getHistoryMetadata, getHistoryModules, getHistoryRunningJobs, getHistoryStartedFinished |
| Storage | `storage` | createFolder, deleteFile, getFile, getFolder, getMetadata, uploadFile |
| Substrate | `substrate` | getAll, getLastChanged |
| System | `system` | getBuildNumber, getJobStartEnabled, getSystemProblems, getVersion, setJobStartEnabled |
| API Request | `apiRequest` | make |

## Type Version Rules

This node currently declares:

```ts
version: [1, 2, 3, 10]
```

Live workflow observation: 10 saved OneVision nodes currently use typeVersion 10 in the live n8n database.

Treat `typeVersion` as public API. If a future change needs a new version, add support for old and new versions first, migrate saved workflows deliberately, then verify representative workflows in the editor.

## UI Compatibility

The editor must be part of validation. A workflow can pass database-level checks and still be visibly broken.

Check:

- node icon renders;
- subtitle shows the expected operation and resource;
- operation dropdown shows the expected selected operation;
- required fields hydrate with saved values;
- expressions are still present;
- no unknown-node or missing-credential state appears.

## Mutation Policy

Some operations write to external systems. Do not execute mutating workflows end-to-end during compatibility validation unless live writes are approved.

Use non-mutating checks first:

1. Static build.
2. Saved workflow row validation.
3. n8n logs.
4. Browser/editor hydration.
5. Read-only node execution only where the selected operation is safe.

## Service-Specific Guardrails

- Job start, storage upload/delete, module resume, and system setting operations are mutating operations.
- Base URL should point at the OneVision server root; the node appends /ws/rest paths.
- API Request appends the requested path under `/ws/rest`, strips a copied leading `/rest/` path segment, and preserves the configured `X-API-Key` header.
- The current authenticated OpenAPI export exposes both GET and PUT variants for assembly line activate/deactivate and JMF POST/PUT variants. Existing POST/PUT operation values were preserved and new explicit method variants were added.
- Live validation on 2026-05-22 after the workflow migration found 196 current workflows, 17 published workflows, and 10 current OneVision nodes.
- Published workflow validation is clean: 5 published OneVision nodes, 0 unsupported resource/operation issues, and 0 missing required parameter issues.
- Current workflow validation has one remaining inactive scratch/manual warning: `GXD FileCheck: Manual Submission` has a blank OneVision node that resolves to `job/getOverview` without `jobId`.
- `ZiFlow Decision` was migrated in both draft and published versions. `Resume continue on REST module` now explicitly uses `module/resumeContinueOnRest` with literal `machineIdentifier` value `Preflight`. This value comes from the OneVision Continue on REST module configuration, not from job overview and not from the `PREFLIGHT_*` pass-through prefix. `jobIdentifier` still comes from the extracted job ID.
- `New Order Products - OPS` and `OPS Proof Decision` were migrated in current and published versions so their OneVision job-start nodes explicitly use `jobStart/startHttp`.
- The runtime manifest points at dist/nodes/OneVision/OneVision.node.js, not the older flat dist node file.

## Recovery Rule

If saved workflow parameters are corrupted, prefer restoring from workflow history or exported workflow JSON:

1. Back up current workflow rows or workflow JSON.
2. Find the latest known-good snapshot.
3. Patch only affected nodes.
4. Preserve node type, typeVersion, resource, operation, credentials, and expressions.
5. Restart n8n if the node package changed.
6. Validate in the browser editor.

Do not blindly overwrite workflow JSON or guess at parameter values.
