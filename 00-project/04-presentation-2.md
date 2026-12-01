<!-- @slide Title -->

<!-- 5xl -->
# Visual ETL Application

*Specification, initial technical proposal, and Semester-2 plan*

<!-- @set-align left -->
<!-- @set-width 70% -->

**Author:** Hugo Alberto Lugo Esperilla

**Neptun:** ADFUXK

**Supervisor:** Gergely Laborci

**Project ID:** 2026-LG-02
---
<!-- @slide Specification summary -->

## Specification summary

<!-- @set-align left -->
<!-- @set-width 78% -->

**Problem:** Spreadsheet-familiar users often repeat data cleaning and transformation steps manually, while scripting and professional ETL tools can be difficult to approach.

**Proposed solution:** A **local-first, node-based application** where users build and run data workflows visually, without needing to program.

**Goal:** Load data, configure transformations, inspect intermediate results, understand problems, and export a usable result.

<!-- @callout info -->
> Primary user: someone comfortable with tables, but not necessarily with programming or ETL terminology.
---
<!-- @slide Main user journey -->

## Main user journey

```mermaid
flowchart LR
    A["Load CSV / JSON / XML / API"] --> B["Add and connect nodes"]
    B --> C["Configure transformations"]
    C --> D["Validate and run"]
    D --> E["Preview results"]
    E --> F["Export CSV / JSON"]
    D -->|warning / error| G["Explain and fix issue"]
    G --> D
```

<!-- @set-align left -->
<!-- @set-width 76% -->

**The user can inspect intermediate results and resolve warnings or errors before exporting.**
---
<!-- @slide Core requirements -->

## Main requirements and constraints

<!-- @columns 2 4 -->

### Functional

- **Sources:** CSV, JSON, XML, JSON API GET
- **Transformations:** Filter, Select/Rename, Aggregate, Combine Tables
- **Workflows:** typed connections, no cycles, dependency ordering
- **Feedback:** previews, warnings, errors, cancellation
- **Output:** CSV / JSON export
- **Advanced:** isolated Custom Code

<!-- @col-break -->

### Quality

- **Privacy:** process local files on the device
- **Performance:** at least **50,000 rows** without crashing
- **Usability:** clear errors and bounded previews
- **Reliability:** independent branches can still execute
- **Code quality:** strict TypeScript and testable modules

<!-- @columns -->
---
<!-- @slide Proposed technology stack -->

## Proposed technologies and tools

<!-- @columns 2 4 -->

### Application

- **TypeScript:** main language and workflow engine
- **Svelte 5 + SvelteKit:** user interface
- **Svelte Flow:** visual node editor
- **Tauri 2:** desktop packaging and native access

**Why Tauri?** Local-first desktop delivery with a web-based interface. Electron and Electrobun were considered.

<!-- @col-break -->

### Processing and Custom Code

- **TypeScript modules:** filter, aggregate, join, export
- **Web Workers:** keep heavy tasks off the UI thread
- **CodeMirror 6:** Custom Code editor
- **QuickJS/WASM:** sandbox candidate to test

**Rust** supports Tauri's native layer; the ETL engine stays in TypeScript.

<!-- @columns -->
---
<!-- @slide System architecture -->

## Proposed system architecture

```mermaid
flowchart LR
    UI["1. User interface<br/>Svelte + Svelte Flow"]
    E["2. Workflow engine<br/>TypeScript"]
    P["3. Processing layer<br/>Nodes + Workers"]
    A["5. Platform layer<br/>Tauri"]
    S["4. Custom Code<br/>Isolated runtime"]

    UI <--> E
    E <--> P
    P <--> A
    E <--> S
```

**The editor defines the workflow; the engine controls execution.**
---
<!-- @slide Workflow execution -->

## Workflow execution and data contracts

<!-- @set-width 85% -->

1. **Validate:** cycles, missing inputs, configuration, and port types.
2. **Order:** calculate dependencies in a directed acyclic graph (DAG).
3. **Execute:** run nodes when required inputs are ready.
4. **Share results:** forward outputs and provide limited previews.
5. **Handle errors:** block dependent nodes; preserve independent branches.

**Data shapes:** Single value · List · Object · Table
---
<!-- @slide Semester 2 implementation plan -->

## Semester-2 implementation plan

<!-- @columns 2 4 -->

### Weeks 1–7

- **1–2: Feasibility** — Tauri, Svelte Flow, sandbox prototype
- **3–4: First workflow** — CSV → Filter → Preview → Export
- **5–7: Core engine** — schemas, DAG execution, validation, cancellation

<!-- @col-break -->

### Weeks 8–14

- **8–10: Complete features** — remaining sources, transformations, Custom Code
- **11–12: Verify** — 50k-row, security, integration, usability tests
- **13–14: Deliver** — fixes, packaging, documentation, demonstration

<!-- @columns -->

**First milestone:** a complete source → transform → preview → export workflow.
---
<!-- @slide Open risks and next steps -->

## Open risks and next steps

<!-- @columns 2 4 -->

### Risks to verify

- **Custom Code:** prove isolation, time limits, and safe outputs
- **Performance:** benchmark joins and **50,000-row** workflows
- **Desktop:** test Tauri file access, API calls, and cancellation

<!-- @col-break -->

### Immediate next steps

1. Prototype **Svelte Flow + Tauri**.
2. Implement graph validation and a minimal executor.
3. Build **CSV → Filter → Preview → Export**.
4. Test sandbox feasibility and large datasets.

<!-- @columns -->

**Note:** Web Workers improve responsiveness; they are not a security sandbox.

