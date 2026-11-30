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
- `.github/workflows/docker_build_deploy.yaml`: the build job's `container.env`
  sets `LANG` and `LC_ALL` to `en_US.UTF-8`. The Workbench image defaults to
  `C.UTF-8`, under which sandpaper's language switch is ignored and page labels
  ("Summary and Setup", "Key Points", ...) stay English. **Re-apply this after
  merging any Workbench workflow-update PR**, which overwrites the file.

## Lesson-specific notes

- Plain Markdown (`.md`) episodes; no R code is run, so no extra packages are
  needed for a local build beyond sandpaper and dovetail.
- Spacing: put a half-width space between Latin words / product names and
  Japanese text (`Docker の`, `Docker Hub から`), as well as around inline code.
- Glossary: container = コンテナ, container image = コンテナイメージ,
  registry = レジストリ, host = ホスト, build = ビルド, tag = タグ,
  volume = ボリューム, bind mount = バインドマウント, base image = ベースイメージ,
  virtualization = 仮想化, shell = シェル, image layer = レイヤー.
- This file lives in `.claude/` on purpose: sandpaper publishes every other
  root-level `.md` as a site page (it would appear as `CLAUDE.html`).
- `README.md` and `CONTRIBUTING.md` are reserved by sandpaper and never rendered
  on the site, so they are not translated. `CODE_OF_CONDUCT.md` and `LICENSE.md`
  are rendered but kept in English (legal text); the overlay copies are identical
  to upstream.
- Link texts that point to English-only resources get a trailing `（英語）`.
- "Report an issue / pull request" links in the translated text point to
  `swcarpentry-ja/docker-introduction`, not upstream.
- Translation helper scripts used in the first pass (whitespace-insensitive
  find/replace of prose so code blocks stay byte-identical) were throwaway and are
  not kept; run `check_translation.R ja` after every edit instead.
