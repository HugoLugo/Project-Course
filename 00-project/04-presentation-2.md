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

**Primary user:** someone comfortable with tables, but not necessarily with programming or ETL terminology.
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

<!-- @set-align left -->
<!-- xl -->
<!-- @columns 2 4 -->

### Functional

- **Sources:** CSV, JSON, XML, JSON API GET
- **Transformations:** Filter, Select / Rename, Aggregate, Combine Tables
- **Workflows:** typed connections, no cycles, dependency ordering
- **Feedback:** previews, warnings, errors, cancellation
- **Output:** CSV / JSON export
- **Advanced:** isolated Custom Code node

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

<!-- @set-align left -->
<!-- @columns 2 4 -->

### Application

- **TypeScript:** main language and workflow engine
- **Svelte 5 + SvelteKit:** user interface
- **Svelte Flow:** visual node editor
- **Tauri 2:** desktop packaging and native access

<!-- @col-break -->

### Processing and Custom Code

- **TypeScript modules:** filter, aggregate, join, export
- **Web Workers:** keep heavy tasks off the UI thread
- **CodeMirror 6:** Custom Code editor
- **QuickJS/WASM:** sandbox candidate to test

<!-- @columns -->
---
<!-- @slide System architecture -->

## Proposed system architecture

```mermaid
flowchart TB
    UI["1. User interface<br/>Svelte UI + Svelte Flow + CodeMirror<br/>canvas, configuration, code editor, previews"]
    E["2. Workflow engine<br/>TypeScript module<br/>validation, DAG scheduler, states"]
    P["3. Processing layer<br/>processing nodes / Web Workers<br/>source, filter, join, aggregate, export"]
    S["4. Custom Code runtime<br/>QuickJS/WASM candidate<br/>restricted execution"]
    A["5. Platform layer<br/>browser development / Tauri desktop<br/>file and platform integration"]

    UI <--> E
    E <--> P
    E <--> S
    P <--> A
```

<!-- @callout info -->
> The visual editor describes the workflow; the **execution engine** decides how it runs.
---
<!-- @slide Workflow execution -->

## Workflow execution

<!-- @set-align left -->
<!-- @set-width 84% -->

1. **Validate:** cycles, missing inputs, configuration, and port types.
2. **Order:** calculate dependencies in a directed acyclic graph (DAG).
3. **Execute:** run nodes when required inputs are ready.
4. **Share results:** forward outputs and provide limited previews.
5. **Handle errors:** block dependent nodes; preserve independent branches.
---
<!-- @slide Semester 2 implementation plan -->

## Semester-2 implementation plan

<!-- @set-align left -->
<!-- @columns 2 4 -->

### Early semester

**Weeks 1–2 — Feasibility**  
Prototype Svelte Flow + Tauri; investigate sandbox and file access.

**Weeks 3–4 — End-to-end slice**  
CSV → Filter → Preview → Export.

**Weeks 5–7 — Core engine**  
Schemas, graph validation, DAG execution, node states, cancellation.

<!-- @col-break -->

### Later semester

**Weeks 8–10 — Complete scope**  
Remaining transformations and sources; Custom Code integration.

**Weeks 11–12 — Verification**  
Integration, security, usability, and 50k-row performance tests.

**Weeks 13–14 — Delivery**  
Fixes, desktop packaging, documentation, final demonstration.

<!-- @columns -->

<!-- @callout info -->
> First milestone: a **working source → transform → preview → export** workflow.
---
<!-- @slide Open risks and next steps -->

## Open risks and next steps

<!-- @set-align left -->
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
