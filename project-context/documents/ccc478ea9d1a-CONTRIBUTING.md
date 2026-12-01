<!-- Generated from rdf/knowledge.ttl; edit RDF, not this file. -->
# Contributing

## Authoritative local project operation (2026-10-17)

The current project folder below `C:\of\srv` is authoritative. Development, checks and local delivery require neither Git nor a `.git` directory. This workspace is outside OneDrive; automatic cloud synchronization and OneDrive version history do not cover new changes. Independent backup and recovery have not been verified.

Saved results and relevant local checks complete local work. Commits, branches, pushes, pull requests, remote parity, CI and cloud deployment are not general completion requirements. GitHub/GitLab accounts remain available; fetch, pull, push, PR/MR and publication require an explicit instruction. Publication retains its own confidentiality, licence, security and provider reviews.

This operating rule supersedes earlier GitOps, GitHub-first, mandatory commit/push and hosting requirements in this project. Historical Git hashes, source URLs and release evidence remain provenance. Optional release tooling may retain fail-closed Git-bound publication checks; those checks are not a prerequisite for normal local development.

Contributions are welcome when they satisfy [PUBLICATION_POLICY.md](../../PUBLICATION_POLICY.md).

External contributors use a fork and submit a pull request. Do not request or grant direct write access merely to contribute documentation. Security-sensitive reports follow [SECURITY.md](../../SECURITY.md) and must never be placed in a public issue or pull request.

Before opening a pull request:

1. Add documentation, Mermaid, project-owned visuals, or small synthetic non-operational fragments only.
2. Reference open-source tools by canonical link, version, and licence; do not vendor their code here.
3. Record every incorporated external excerpt or asset in `THIRD_PARTY_NOTICES.md`.
4. Run `python scripts/check_public_content.py`.
5. Confirm that no client, employer, partner, personal, confidential, or credential data is present.
6. Confirm that the change contains no dataset, model artefact, POC implementation, production configuration, or customer-project material.
7. Explain whether AI helped create the contribution and which inputs were used.
8. Submit a small pull request with one clear purpose.
9. If the presentation configuration or navigation changed, run `bash scripts/build_pages.sh` after installing `requirements-pages.txt` and review both language paths.
10. Wait for the publication check and CODEOWNER approval; never ask a maintainer to bypass the default-branch ruleset.

By contributing, you confirm that you have the right to submit the material under this repository’s licence. Passing automation does not replace human review.

## Repository and Pages synchronisation

The versioned Markdown is the single source of truth. GitHub Pages is generated from the same commit by `.github/workflows/pages.yml`; generated directories are never edited or committed. A Pages build or deployment failure is a publication failure and must be resolved before the public site is considered current.
