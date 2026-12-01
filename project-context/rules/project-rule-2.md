## Authoritative local project operation (2026-10-17)

The current project folder below `C:\of\srv` is authoritative. Development, checks and local delivery require neither Git nor a `.git` directory. This workspace is outside OneDrive; automatic cloud synchronization and OneDrive version history do not cover new changes. Independent backup and recovery have not been verified.

Saved results and relevant local checks complete local work. Commits, branches, pushes, pull requests, remote parity, CI and cloud deployment are not general completion requirements. GitHub/GitLab accounts remain available; fetch, pull, push, PR/MR and publication require an explicit instruction. Publication retains its own confidentiality, licence, security and provider reviews.

This operating rule supersedes earlier GitOps, GitHub-first, mandatory commit/push and hosting requirements in this project. Historical Git hashes, source URLs and release evidence remain provenance. Optional release tooling may retain fail-closed Git-bound publication checks; those checks are not a prerequisite for normal local development.

These instructions apply to the entire repository. They are deliberately kept outside the executive-facing `README.md`.
