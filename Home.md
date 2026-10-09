<div align="center">

<img src="https://user-images.githubusercontent.com/62501946/215290843-17a4d393-f25d-49d3-b266-630212e55e36.jpg" alt="Mandat logo" width="420" />

# MANDAT.io

**An all-in-one mentor and student matchmaking platform.**
University students teach school students. The platform handles discovery, matching, scheduling and reputation.

<!-- Badges. These are live shields, they update themselves. -->

[![CI](https://github.com/gh-training-ak/mandat-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/gh-training-ak/mandat-platform/actions/workflows/ci.yml)
[![CodeQL](https://github.com/gh-training-ak/mandat-platform/actions/workflows/codeql.yml/badge.svg)](https://github.com/gh-training-ak/mandat-platform/actions/workflows/codeql.yml)
[![Release](https://img.shields.io/github/v/release/gh-training-ak/mandat-platform?sort=semver)](https://github.com/gh-training-ak/mandat-platform/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Open issues](https://img.shields.io/github/issues/gh-training-ak/mandat-platform)](https://github.com/gh-training-ak/mandat-platform/issues)

<sub>Built with</sub>

![Stack](https://skillicons.dev/icons?i=dotnet,cs,angular,typescript,azure,docker,kubernetes,terraform,githubactions)

</div>

---

> [!NOTE]
> This repository is used as a teaching example. Every tab is populated on purpose, so that each
> GitHub feature has something real to look at.

> [!TIP]
> Start with [docs/architecture.md](docs/architecture.md) if you want the diagrams rather than the prose.

> [!IMPORTANT]
> Database migrations in `db/migrations` are applied automatically on deploy to `test` and `prod`.
> Never edit a migration that has already shipped.

> [!WARNING]
> `infra/terraform` points at a shared remote state. Run `terraform plan` before anything else.

> [!CAUTION]
> Deleting a mentor is a soft delete. A hard delete cascades to match requests and reviews and
> cannot be undone.

---