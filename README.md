# cicd

CI/CD and release-automation tooling for DragonFly BSD.

This repository holds the Jenkins pipelines, scripts, schemas, and design docs
used to automate the DragonFly release process. It is intentionally **separate
from the DragonFly source repository** — nothing here is part of the OS source
tree. The release Git workflow currently operates against a writable Gitea clone
of the DragonFly repo for testing, not the canonical repository.

## Layout

```
jenkins/
  Jenkinsfile.dragonflybsd             Main repository build (job
                                       "DragonFlyBSD"): world, kernel, and a
                                       package-less nrelease ISO, for master
                                       and the release branch (Multibranch).
  Jenkinsfile.dragonflybsd-complete    Complete build (job
                                       "dragonflybsd-complete"): ISO/IMG and
                                       world tarball, uploaded as DEV (master)
                                       or REL (release branch) snapshots.
  Jenkinsfile.release-git              Release Git-workflow pipeline (derived
                                       from the release-rehearsal pipeline).
  Jenkinsfile.rust-bootstrap-ci        PR CI for rust-bootstrap-dragonfly, built
                                       via a Multibranch job that sources this
                                       file (Remote Jenkinsfile Provider).
  active-choices/                      Reference copies of the Active Choices
                                       parameter scripts (BASE_BRANCH).
docs/
  dragonflybsd-builds.md               Source build pipelines: branches and
                                       Multibranch job setup.
  release-pipeline.md                  Design/plan for the release pipeline.
  signing.md                           Release signing model and known keys.
  rust-bootstrap-ci.md                 How rust-bootstrap-dragonfly PRs are
                                       built in Jenkins (no file in that repo).
scripts/
  sign-release-tag                     Create a signed release tag from a request.
  verify-release-tag                   Verify a signed tag against its request.
  approve-release                      Review and create the second public approval.
  verify-release-approval               Enforce two different authorized primary keys.
  fetch-release-approval                Fetch only approval data from a moving branch.
  validate-release-signing-request      Validate request schema and release fields.
  sign-release-artifacts               Build + sign a sha256 CHECKSUM manifest.
  verify-release-artifacts             Verify the manifest signature and hashes.
schemas/
  release-signing-request.schema.json  Schema for the signing request document.
  release-approval.schema.json         Schema for the second approval manifest.
approvals/                            Public manifests and detached second signatures.
keys/
  authorized-signers/                  Public keys of authorized release signers
                                       (the verification allowlist).
```

## Start here

- `docs/release-pipeline.md` — what the pipeline does, parameters, stages, and
  guardrails.
- `docs/signing.md` — two-person release signing, pinned trust configuration,
  and public approvals.
