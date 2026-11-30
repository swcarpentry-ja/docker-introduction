# CLAUDE.md

This repo is a Japanese translation of the Carpentries lesson
[Reproducible Computational Environments Using Containers: Introduction to Docker](https://github.com/carpentries-incubator/docker-introduction), built with the Carpentries
Workbench and translated with the dovetail `locale/ja/` overlay.

The general method (branches, overlay, translation rules, local build, CI) is
in the user-level skill `carpentries-translate`. Load it before touching
translations, CI or branches. This file records only what is specific to this
repo.

## Repo facts

- Fork: `swcarpentry-ja/docker-introduction` (always pass `-R swcarpentry-ja/docker-introduction` to `gh`)
- Upstream: `carpentries-incubator/docker-introduction` (git remote `upstream`)
- Language code: `ja` (repo variable `LANG_CODE`)
- Deploy workflow: Docker `docker_build_deploy.yaml` (unmodified)
- Published site: https://swcarpentry-ja.github.io/docker-introduction/ (from `gh-pages`)
- Maintainer: Joel Nitta
- Translation base (upstream commit the translation matches): `c8efd67` (2026-11-24), plus the Docker revert below

## Deliberate differences from upstream

- **The fork teaches Docker, not Podman.** Upstream switched the lesson to
  Podman in PR #265 (merge `17e058c`, plus `ec20325`). This fork reverts both,
  so `main` deliberately diverges from upstream `main`, and upstream changes are
  not expected to flow back cleanly. When merging upstream later, keep the
  Docker text; only take changes that are not part of the Podman conversion.
- Ported Docker-compatible fixes from that PR (typos, CentOS → AlmaLinux,
  multi-stage build link).
- `learners/setup.md`: added a "Docker Desktop licensing" callout.
- `CITATION.cff`: abstract and keywords describe Docker.
- `CLAUDE.md` (this file).

## Lesson-specific notes

- Plain Markdown (`.md`) episodes; no R code is run, so no extra packages are
  needed for a local build beyond sandpaper and dovetail.
- Spacing: put a half-width space between Latin words / product names and
  Japanese text (`Docker の`, `Docker Hub から`), as well as around inline code.
- Glossary: container = コンテナ, container image = コンテナイメージ,
  registry = レジストリ, host = ホスト, build = ビルド, tag = タグ,
  volume = ボリューム, bind mount = バインドマウント, base image = ベースイメージ,
  virtualization = 仮想化, shell = シェル, image layer = レイヤー.
