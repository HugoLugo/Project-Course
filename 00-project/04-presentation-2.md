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

<!-- @set-align left -->
<!-- @columns 2 4 -->

### Functional requirements

- **Sources:** CSV, JSON, XML, JSON API GET
- **Transformations:** Filter, Select / Rename, Aggregate, Combine Tables
- **Workflows:** compatible connections, cycle prevention, dependency ordering
- **Feedback:** node previews, warnings, errors, cancellation
- **Output:** CSV for tables; JSON for supported shapes
- **Advanced:** isolated Custom Code node

<!-- @col-break -->

### Quality requirements

- **Local-first:** no upload of local file contents to a processing service
- **Performance:** representative workflows with **at least 50,000 rows** without crashing
- **Usability:** clear terminology and bounded previews
- **Reliability:** independent branches can continue after an unrelated failure
- **Code quality:** strict TypeScript and testable processing logic

<!-- @columns -->
---
<!-- @slide Proposed technology stack -->

## Proposed technologies and tools

<!-- @set-align left -->
<!-- @columns 2 4 -->

### Core application

- **Language:** strict TypeScript
- **UI:** Svelte 5 + SvelteKit
- **Visual editor:** Svelte Flow
- **Desktop target:** Tauri 2 (system webview + native integration)

### Why Tauri?

Supports our **local-first desktop target** with a Svelte frontend and controlled native file access. Electrobun and Electron remain alternatives considered.

<!-- @col-break -->

### Processing and isolation

- **Workflow engine:** independent TypeScript module
- **Long tasks:** Web Workers where practical
- **CSV parsing:** streaming/chunking candidate
- **Custom Code editor:** CodeMirror 6
- **Custom Code runtime:** restricted JavaScript candidate (QuickJS/WASM)

**Rust** supports Tauri’s native layer; the ETL engine stays in TypeScript. A custom DSL was considered, but a restricted JavaScript runtime better matches the specification.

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

## Workflow execution and data contracts

<!-- @set-align left -->
<!-- @set-width 82% -->

1. **Validate:** reject cycles, missing inputs, invalid configurations, and incompatible ports.
2. **Order:** use a **directed acyclic graph (DAG)** and topological dependency ordering.
3. **Execute:** run each node when all required upstream inputs are ready; multi-input nodes wait.
4. **Propagate results:** make every completed output available to compatible downstream nodes and previews.
5. **Report outcomes:** warnings preserve useful results; errors block dependent nodes, not independent branches.

<!-- @callout info -->
> Data shapes: **Single value · List · Object · Table**. Field types are validated where needed.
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

### Risks to validate

- **Custom Code:** prototype restricted JavaScript with QuickJS/WASM; verify blocked file/network access, resource limits, and return-value validation.
- **Performance:** benchmark **50,000-row** workflows; joins may expand memory and result size.
- **Desktop integration:** verify Tauri permissions, file/API access, and cancellation.

<!-- @col-break -->

### First implementation steps

1. Prototype **Svelte Flow + Tauri** and file access.
2. Build typed graph validation and a minimal TypeScript executor.
3. Demonstrate **CSV → Filter → Preview → Export**.
4. Compare sandbox feasibility; test large-data workflows.

<!-- @columns -->

<!-- @callout warning -->
> Web Workers help responsiveness, but **do not by themselves securely isolate Custom Code**.
