<!-- Generated from rdf/knowledge.ttl; edit RDF, not this file. -->
# Workflow

[Overview](../../README.md) · [Architecture](../../docs/en/architecture.md) · [Deployment](../../docs/en/deployment.md) · [Sizing](../../docs/en/sizing.md) · [Workflow](../../docs/en/workflow.md) · [Toolchain](../../docs/en/toolchain.md) · [Governance](../../docs/en/governance.md) · [Deutsch](../../docs/de/workflow.md)

## Migration lifecycle

```mermaid
flowchart TD
    A["Inventory and rights check"] --> B["Parse and model behaviour"]
    B --> C["Capture tests and golden masters"]
    C --> D["Generate a bounded migration slice"]
    D --> E["Compile, test, scan, compare"]
    E -->|"fail"| D
    E -->|"pass"| F["Human review and release evidence"]
```

## Capability stages

| Stage | Capability | Promotion test |
|---|---|---|
| 0 | deterministic inventory, parsing, and graphs | coverage and correctness |
| 1 | local RAG and tool use | grounded answers and bounded changes |
| 2 | private LoRA adapter post-training | measurable gain over RAG-only |
| 3 | federated adapter post-training | cross-site gain without prohibited leakage |
| 4 | preference- or RL-based post-training | robust verifier and anti-gaming evidence |

Stages 2–4 are all forms of post-training because they change adapter or model weights. Stages 0–1 analyse or retrieve code without changing weights. [Sizing](../../docs/en/sizing.md) separates source-estate scale from model, training and inference capacity.

## Vertical slice

A useful first POC chooses one narrow path, for example a COBOL batch calculation with copybook data and golden-master cases transformed into a small Java service. It does not attempt to migrate an entire estate.

The slice records:

- source dialect and build environment;
- behavioural contract and transaction boundaries;
- generated assumptions and unresolved semantics;
- compiler, unit, integration, security, and licence results;
- output similarity to protected source;
- human acceptance or rejection.

## Federation is optional

Federation begins only after the local pipeline is useful and measurable. Candidate shared objects are synthetic transformation patterns, generic error corrections, verifier outcomes, or explicitly approved abstractions. Complete files, ASTs, embeddings, symbols, customer identifiers, and individual updates remain local by default.

The workflow is a blueprint. Customer execution belongs in a separately approved private repository and environment.
