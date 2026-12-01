# FederatedCoding: local RDF authority

Source: [knowledge.ttl](de2b9bc75ec3-knowledge.ttl). Fixed views: output-paths.json (historical local source: `output-paths.json`). Original checksums: migration-baseline.json (historical local source: `migration-baseline.json`).

Use the verified bundled Python to run `scripts/rdf_project.py validate`, `preview`, then `apply`. Validation reports pending views until they are applied. Repeat validation and preview after applying. The optional `serve --port 8787` editor binds to loopback only and edits drafts; rules require explicit Turtle changes and apply.

The shared engine, editor, existing runtime and original-byte backups stay in the local pc-setup project; project.json (historical local source: `project.json`) records relative paths and engine SHA-256 pins. No install or network action occurs on startup. This is a local workspace dependency, not a portable publication bundle.

Existing native code, domain Turtle/JSON, BPMN, private runtime data, binary assets, historical evidence and other generators remain authoritative in their own formats. Generated product handbooks and archived research are excluded. Publication requires a separate instruction.
