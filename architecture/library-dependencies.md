# ZenWave library dependencies

Only ZenWave libraries; public ones (kotlinx, ANTLR, ELK, LSP4J, React…) are left out. Taken from the build files on 2026-12-02: `settings.gradle.kts`, `build.gradle.kts`, `pom.xml` and `package.json` of each repository.

An arrow `A --> B` reads "A depends on B". The label on a box is its repository. Kotlin Multiplatform libraries publish a JVM artifact (`-jvm`, on Maven Central) and a JS one; the npm packages are named in the VS Code diagram.

## 1. The DSL: parser, diagrams and documents

```mermaid
flowchart TB
    subgraph DSL["dsl-kotlin"]
        dsl["dsl-kotlin<br/><small>ZDL/ZFL parser, model, validation,<br/>walk and flow explorer</small>"]
        views["dsl-views<br/><small>diagrams: Mermaid, EventFlow, state machines</small>"]
        docs["dsl-docs<br/><small>Markdown documents and previews</small>"]
        em["dsl-eventmodeling<br/><small>event models: readers and checks (proposed)</small>"]
    end
    views --> dsl
    em --> dsl
    docs --> views
```

`dsl-kotlin` depends on no other ZenWave library. To parse you need `dsl-kotlin`; for diagrams, `dsl-views` (which brings `dsl-kotlin`); for documents, `dsl-docs` (which brings both). `dsl-eventmodeling` (which brings `dsl-kotlin`) reads and checks [event models](../flows/event-modeling.md).

## 2. Up to Visual Studio Code

```mermaid
flowchart TB
    subgraph JSRP["json-schema-ref-parser-kmp"]
        jsrp["json-schema-ref-parser-kmp"]
    end
    subgraph DSL["dsl-kotlin"]
        dsl["dsl-kotlin<br/><small>npm @zenwave360/dsl</small>"]
        views["dsl-views"]
        docs["dsl-docs"]
    end
    subgraph ARCH["zenwave-architecture"]
        manifest["architecture-manifest"]
        agraph["architecture-graph"]
        runtime["workspace-runtime"]
    end
    subgraph LSP["zenwave-lsp"]
        core["lsp-core"]
        lspjs["lsp-js<br/><small>npm @zenwave360/lsp-js</small>"]
    end
    subgraph VISTAS["zenwave-architectural-vistas"]
        ef["vistas-eventflow"]
        efpage["vistas-eventflow-page"]
        efwv["vistas-eventflow-webview<br/><small>npm, bundles the webview apps</small>"]
    end
    vscode["zenwave-platform-vscode"]

    views --> dsl
    docs --> views
    manifest --> jsrp
    agraph --> manifest
    agraph --> dsl
    runtime --> agraph
    core --> dsl
    core --> views
    core --> docs
    core --> manifest
    core --> runtime
    core --> jsrp
    lspjs --> core
    efpage --> ef
    efwv --> efpage
    vscode --> lspjs
    vscode --> efwv
    vscode --> dsl
```

The extension takes three npm packages:
- `@zenwave360/lsp-js`: the language server, compiled to JS with everything in `lsp-core` bundled in. It is the one that brings the DSL, diagrams, documents and the architecture manifest.
- `@zenwave360/vistas-eventflow-webview`: the EventFlow page, a finished bundle.
- `@zenwave360/dsl`: the parser on its own, for the SDK view (`src/sdk/model.ts`), which reads the ZDL without the server.

The lsp is not published to Maven Central. VS Code takes it through npm, and the IntelliJ plugin (`ZenWaveDomainModelEditor`, in maintenance) builds against the `lsp-jvm` and `lsp-core` snapshots and bundles them in its zip.

## 3. Up to ZenWave SDK

```mermaid
flowchart TB
    subgraph JSRP["json-schema-ref-parser-kmp"]
        jsrp["json-schema-ref-parser-kmp-jvm"]
    end
    subgraph AAPI["asyncapi-parser-kmp"]
        aapi["asyncapi-parser-kmp-jvm"]
    end
    subgraph DSL["dsl-kotlin"]
        dsl["dsl-kotlin-jvm"]
        views["dsl-views-jvm"]
        docs["dsl-docs-jvm"]
    end
    subgraph ARCH["zenwave-architecture"]
        manifest["architecture-manifest-jvm"]
        agraph["architecture-graph-jvm"]
    end
    subgraph SDK["zenwave-sdk"]
        cli["zenwave-sdk-cli<br/><small>core: ZDL, AsyncAPI, OpenAPI</small>"]
        pdocs["plugins/dsl-docs"]
        pcat["plugins/event-catalog-generator"]
        plugins["the other plugins<br/><small>zdl-to-openapi, zdl-to-asyncapi,<br/>asyncapi-generator, backend-application-default…</small>"]
    end

    aapi --> jsrp
    views --> dsl
    docs --> views
    manifest --> jsrp
    agraph --> manifest
    agraph --> dsl
    cli --> dsl
    cli --> jsrp
    cli --> aapi
    pdocs --> docs
    pdocs --> cli
    pcat --> manifest
    pcat --> agraph
    pcat --> cli
    plugins --> cli
```

The SDK takes only `-jvm` artifacts from Maven Central. `zenwave-sdk-cli` brings in the parsers. Only two plugins add other ZenWave libraries:
- `dsl-docs` adds the document generator;
- `event-catalog-generator` adds the architecture manifest and graph.

The SDK does not use the lsp or the vistas.

## 4. The architecture graph

```mermaid
flowchart TB
    subgraph ARCH["zenwave-architecture"]
        agraph["architecture-graph<br/>services, aggregates, events,<br/>commands, flows, who emits and consumes"]
        manifest["architecture-manifest<br/>loads the manifest, catalogs<br/>its artifacts, reads the APIs"]
    end
    subgraph DSL["dsl-kotlin"]
        dsl["dsl-kotlin<br/>ZDL and ZFL parser"]
    end
    subgraph JSRP["json-schema-ref-parser-kmp"]
        jsrp["json-schema-ref-parser-kmp<br/>YAML/JSON with $ref"]
    end
    mf[/"zenwave manifest .yml"/]
    zdl[/"ZDL models"/]
    zfl[/"ZFL flows"/]
    apis[/"AsyncAPI and OpenAPI"/]

    agraph --> manifest
    agraph --> dsl
    manifest --> jsrp
    manifest -.reads.-> mf
    jsrp -.reads.-> apis
    dsl -.reads.-> zdl
    dsl -.reads.-> zfl
```

The graph is built in `architecture-graph` from four kinds of files:
- **The manifest**: `architecture-manifest` loads it and catalogs its artifacts.
- **ZDL and ZFL**: read by `dsl-kotlin`, for aggregates, commands, events and flows.
- **AsyncAPI and OpenAPI**: read by `architecture-manifest` through `json-schema-ref-parser-kmp`, to know which operations each service sends, receives or calls.

It does not use `asyncapi-parser-kmp`, `dsl-views` or `dsl-docs`. Above it are `workspace-runtime`, which the language server uses, and `workspace-mcp` and `workspace-cli`; the SDK's `event-catalog-generator` uses it directly.

## Versions pinned today

| Consumer | ZenWave library | Version |
| --- | --- | --- |
| zenwave-sdk (develop, 2.10.0) | dsl-kotlin-jvm, dsl-docs-jvm | 1.11.0 |
| | architecture-manifest-jvm, architecture-graph-jvm | 0.9.6 |
| | json-schema-ref-parser-kmp-jvm | 0.9.24 |
| zenwave-lsp (develop) | dsl-kotlin, dsl-views, dsl-docs | 1.11.1-SNAPSHOT |
| | architecture-manifest, workspace-runtime | 0.9.6 |
| | json-schema-ref-parser-kmp | 0.9.24 |
| zenwave-architecture | dsl-kotlin, json-schema-ref-parser-kmp | from `gradle/libs.versions.toml` |
| asyncapi-parser-kmp | json-schema-ref-parser-kmp | 0.9.22 |
| zenwave-platform-vscode (develop) | @zenwave360/dsl | 1.11.0 |
| | @zenwave360/lsp-js | 0.9.0 |
| | @zenwave360/vistas-eventflow-webview | 0.2.0 |
