## Language

User input may be in any language. English is the leading and canonical output language for both repositories. Normal agent responses, plans, reports, commit messages, issues, and pull requests use English unless the user explicitly asks for another language in the conversation.

Public presentation content follows two controlled, monolingual paths:

- English: `README.md` and `docs/en/`
- German: `de/README.md` and `docs/de/`

Every material presentation change updates both language paths in the same local change. The two paths use the same information architecture, navigation order, diagrams, decisions, and semantic content. Do not create bilingual body text. A compact language-switch link is permitted. English resolves ambiguity and is updated first; German is a faithful branch, not an independent concept.

Top-level governance files are canonical English. German reader-facing translations live under `de/`. Machine-facing configuration and code remain language-neutral where practical.

The `Federated` and `FederatedCoding` repositories may share structure and governance while that saves work. They are allowed to diverge when their partner-specific concepts require it; cross-repository synchronisation is not a permanent requirement. Language-path synchronisation inside each repository remains required.
