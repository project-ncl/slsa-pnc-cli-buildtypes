# Build Type: PNC-CLI Orchestrated Workflow Spec v1

This is a community-maintained [SLSA Provenance](https://slsa.dev/provenance/v1)
`buildType` that describes an **end-to-end PNC-CLI‑orchestrated workflow** executed via
[PNC-CLI](https://github.com/project-ncl/bacon) and PiG.

Unlike the PNC-triggered build type, this specification models **PNC-CLI as the primary
builder and orchestrator**, coordinating not only PNC builds but also the **generation of
derived deliverables** such as Maven repositories, sources, javadocs, and license archives.

This definition is hosted and maintained by the PNC team and is intended for tooling
that needs to reason about **product-level workflows**, not just individual builds.

---

## Description

```jsonc
"buildType": "https://project-ncl.github.io/slsa-pnc-cli-buildtypes/workflow/v1"
```

This `buildType` describes a workflow where:

- Execution is initiated via the PNC CLI (for example `bacon pig run`)
- Build and generation configuration is read locally (YAML + CLI flags)
- PNC is used as a **remote execution service** for builds
- The CLI orchestrates multiple phases, including:
  - PNC configuration
  - PNC builds
  - Maven repository generation
  - Sources, Javadocs, and Licenses generation
  - Add-ons producing additional derived artifacts
- SLSA provenance is emitted **per produced deliverable**

This build type is suitable for:
- Product releases
- Multi-build, multi-output workflows
- Reproducible release automation
- Provenance for *derived artifacts*, not only binaries

---

## Conceptual model

In this build type:

- **Builder** = the PNC CLI invocation
- **Steps** = PiG phases (`configure`, `build`, `repo`, `sources`, `licenses`, `javadocs`, `addons`, …)
- **Inputs** = build configuration, source repositories, PNC build outputs
- **Subjects** = final deliverables (ZIPs, metadata, analysis outputs)
- **Execution backend** = PNC, SCM, Brew, and other external services

PNC builds might be therefore **inputs** to later steps, not just the final outcome of the workflow.

---

## Build Definition

### External parameters

All external parameters are **REQUIRED unless otherwise noted**.  


| Parameter | Type | Description |
|---------|------|-------------|
| `commandLine` | string | Full command line used to invoke PNC-CLI (best-effort capture, sanitized). |
| `prefix` | string | Output prefix used for generated deliverables. |
| `fullVersion` | string | Full product version including milestone (for example `3.20.5.CR1`). |
| `tempBuild` | boolean | Whether the invocation used temporary PNC builds. |
| `targetPath` | string | Base target directory where deliverables are written. |
| `releaseDirName` | string | Resolved release directory name under the target path. |
| `pigConfiguration` | object | Fully resolved PiG configuration used for the run, after preprocessing and variable substitution. |

#### `pigConfiguration` object

The `pigConfiguration` field captures the effective configuration used to generate the deliverables and includes (but is not limited to):

- Product metadata (name, abbreviation, stage, issue tracker)
- Versioning information (version, milestone, group)
- Default build parameters
- Build definitions and SCM details
- Output prefixes
- Generation flow configuration
- Add-on configuration
- Release storage URL

---

### Internal parameters

All internal parameters are **OPTIONAL**. They are populated entirely by PNC-CLI and are not user-controlled.  


| Parameter | Type | Description |
|---------|------|-------------|
| `deliverableType` | string | Logical type of the produced deliverable (for example `MAVEN_REPO_ZIP`, `SOURCES_ZIP`, `JAVADOC_ZIP`, `LICENSES_ZIP`, `OTHER`). |
| `createdBy` | string | PiG phase or add-on responsible for producing the deliverable (for example `repo-generation`). |
| `createdAt` | string (RFC 3339 timestamp) | Timestamp indicating when the deliverable was produced. |
| `releasePath` | string | Resolved filesystem path where the deliverable was written, relative to the working directory. |
| `extrasPath` | string | Path used for auxiliary outputs such as provenance files, lock files, and metadata. |

---
### Resolved dependencies

The `resolvedDependencies` describe the **inputs that materially influenced the produced deliverable**.

Each entry represents a concrete input artifact, configuration, or tool used during execution.

#### Dependency entry format

Each resolved dependency contains:

- A human-readable `name`
- One or more of the following:
  - `uri` — source location of the dependency
  - `digest` — cryptographic digest identifying the exact content used
  - `annotations` — additional metadata about the dependency (for example version information)

#### Common resolved dependency types

| Name | Description |
|------|-------------|
| `bacon` | The PNC-CLI tool used to execute the workflow. The optional `annotations.version` field records the exact Bacon version and source revision used. |
| `build-config.yaml (preprocessed)` | Fully resolved build configuration after variable substitution and preprocessing. The digest uniquely identifies the exact configuration input used for the run. |
| `pig-config-dir` | Directory containing PiG configuration files. The digest represents the complete contents of the directory as consumed during execution. |


#### Example resolved dependencies

```json
{
  "resolvedDependencies": [
    {
      "name": "bacon",
      "uri": "https://github.com/project-ncl/bacon",
      "annotations": {
        "version": "3.3.2-SNAPSHOT ( SHA: 46f75056 )"
      }
    },
    {
      "name": "build-config.yaml (preprocessed)",
      "digest": {
        "sha256": "e8ee2385ea92a5bdd11c623b42423255112a272842d5a7c0440d7ac135a0737c"
      }
    },
    {
      "name": "pig-config-dir",
      "digest": {
        "sha512": "956e0a44d965dc66158cbd67274dce3d625dd7e3b31a8f8f7a9fb746daa9dcf14a0cfeda81275eaede99ea9888625c89b2350d1bcf4dc2de7a29e45ac21d2b0d"
      }
    }
  ]
}
```

---

## Run details

Run details capture information about **where and how the workflow was executed**.


---

### Metadata

Execution metadata for the PNC-CLI invocation.

| Field | Type | Description |
|------|------|-------------|
| `invocationId` | string | Globally unique identifier for this CLI invocation. MUST match the identifier used in `builder.id`. |
| `startedOn` | string (RFC 3339 timestamp) | Timestamp indicating when the workflow execution started. |
| `finishedOn` | string (RFC 3339 timestamp) | Timestamp indicating when the workflow execution finished. |

**Requirements**

- `invocationId` MUST uniquely identify the CLI invocation.
- `startedOn` and `finishedOn` MUST reflect the full duration of the workflow.

---

### Builder

The builder represents the **PNC-CLI orchestrator** responsible for executing the workflow, not an individual build system.

| Field | Type | Description |
|------|------|-------------|
| `id` | string (URI) | Stable identifier for the CLI invocation. |
| `version` | object | Environment and toolchain information for the invocation host. |

**Requirements**

- `id` field MUST be a stable URI derived from the invocation identifier.

  Example:
  ```
  urn:uuid:<invocation-id>
  ```

- `version` field SHOULD include:
  - Bacon version
  - Host OS and Java runtime
  - CI environment identifiers (allow‑listed)

---

## Examples

[Examples]: #examples

See [example.json](example.json).

## Version history

### v1

Initial version describing PNC-CLI / PiG orchestrated workflows producing multiple deliverables.
