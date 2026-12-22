<!-- workline
sources: [install-mmd.sh, install.sh, bin/mmd.js, lib/documentalist/, docs/readme-usage.md]
checked: 08e0c15
-->
# Make My Dreams (MMD)

> An accessibility and orchestration layer for AI-driven development. From a 13-year-old kid to a 30-year veteran — same tool, adapted experience.

## What this is

Make My Dreams (MMD) lets any human describe an application need in natural language and see a working MVP delivered quickly, then enriched iteratively.

MMD is built **on the shoulders of** existing frameworks rather than replacing them:

- **[Spec Kit](https://github.com/github/spec-kit)** — versioned constitution + spec-driven workflow
- **[OpenSpec](https://github.com/Fission-AI/OpenSpec)** — lightweight spec-first alternative
- **[BMAD](https://github.com/bmad-code-org/BMAD-METHOD)** — agent personas (Mary, Winston, Amelia…) and structured workflows
- **[gStack](https://github.com/garrytan/gstack)** — 41 mature skills covering the full sprint cycle
- **[Ralph Loop](https://ghuntley.com/loop/)** — minimalist bounded loop pattern

What MMD adds: multi-audience accessibility (Kid → Pro), reflexive bootstrap (MMD improves MMD), stateless hierarchical orchestration, brownfield Project Onboarder.

**MMD's success is the success of the projects it stands on.**

## Install

One-liner:

```bash
curl -fsSL https://raw.githubusercontent.com/JN0V/make-my-dreams/main/install.sh | bash
```

This clones MMD into `~/Documents/make-my-dreams/` (override with `MMD_HOME=/path`), installs the **foundation MMD stands on** (BMAD + the auto-dev workflow + the project constitution), and installs `bun` + gStack by default (recommended). Hard prerequisites for the MMD **core**: `git`, `node` (v20+), `npx`, `claude` (Claude Code CLI) — the core (`mmdream serve`, `mmdream "<dream>"`, `mmdream --here`, `discover`, `document-*`, `test-health`, `secret-scan`, `deps-gate`, …) runs on these alone.

> **The stacks MMD stands on are the foundation, not extras — but MMD is honest when one is absent.** `bun` + gStack power the review commands `mmdream qa` / `mmdream cso` / `mmdream document-release`, so the installer offers to install them **by default**. If you decline (or in CI without a terminal), MMD does **not** silently ship a half-working install: it tells you exactly which commands are unavailable and how to enable them later. The env-vars are the **escape hatch**, not the price of entry: `MMD_AUTO_INSTALL_BUN=1` / `MMD_AUTO_INSTALL_GSTACK=1` provision them non-interactively (CI), and `MMD_SKIP_GSTACK_PROMPT=1` / declining the prompt opts out.

> **Piped one-liner stays interactive.** `curl … | bash` makes stdin a pipe; the installer prompts via the controlling terminal (an actual open-test on `/dev/tty`, so a terminal-less container/CI falls cleanly through to non-interactive mode rather than crashing).

Manual install (if you prefer to read the script first or operate offline):

```bash
git clone https://github.com/JN0V/make-my-dreams.git
cd make-my-dreams
bash install-mmd.sh .
```

> **v0.2.f install hardening** (2026-05-17): `install-mmd.sh` now installs `bun` + `gStack` *functionally* (verifies they respond, not just present), and writes `bin/mmdream` — a shell shim that prepends `~/.bun/bin` to `PATH` before delegating to `node bin/mmd.js`. This closes the L-012 gap (`docs/lessons-learned.md`) where gStack-dependent subprocesses could not find `bun` in non-interactive `PATH`. Toggles: `MMD_AUTO_INSTALL_BUN=1` (skip the y/N prompt), `MMD_AUTO_INSTALL_GSTACK=1` (same for gStack), `MMD_REQUIRE_GSTACK=1` (make bun + gStack mandatory: declining or broken exits non-zero). See [`install-mmd.sh`](./install-mmd.sh) for the full phase layout.

> **v0.2.m all-five-pillars install** (2026-05-30): `install-mmd.sh` now detects, offers to install, and functionally verifies **all five** "stands on the shoulders of" pillars — not just bun + gStack. Three new phases follow the v0.2.f detect→offer→verify shape: **Phase 5 — Spec Kit** (`specify --version`, installed via `uv tool install specify-cli`), **Phase 6 — OpenSpec** (`openspec --version`, via `npm install -g openspec`), **Phase 7 — Ralph Loop** (Claude Code plugin `ralph-loop`, via `claude plugin install`; pre-check skips cleanly on pre-2.1 Claude Code). Each honors `MMD_AUTO_INSTALL_<PILLAR>=1` and `MMD_REQUIRE_<PILLAR>=1`. The run ends with an **`═══ Install summary ═══`** banner showing each pillar's status at a glance. This is the install-side closure of L-012 (every claimed pillar is now installable + verifiable on a fresh machine). See [ADR-017](./docs/adr/017-three-pillars-install-hardening.md) for the design rationale.

## Usage

See [Usage](docs/readme-usage.md) for the full usage.

## History

See [History](docs/readme-history.md) for the full history.

## Status

<!-- mmd:readme:status:start -->
- **Version**: `0.22.0` (package.json)
- **Latest tag**: `v0.22.0`
- **ADRs**: 60 (ADR-001..ADR-061)
- **Active lessons**: 21 active
- **Reflexive slices (release tags)**: 64
- **Tests**: (run `npm test` to refresh — pass `mmdream document --tests N`)
- _Mechanical block — regenerated by `mmdream document`; the prose History and command docs are human-authored._
<!-- mmd:readme:status:end -->

The bulleted block above (version, tag, counts) is machine-maintained by `mmdream document`; the prose below is the human-owned story.

**v0.3.4** (2026-06-01) — actively developed and **usable today**: the CLI, the `mmdream serve` web UI, and the auto-dev pipeline all work. MMD is built through a **reflexive bootstrap** (MMD develops MMD) — the live slice/test/ADR/lesson counts are in the mechanical block above (they used to drift in this prose until `mmdream document-readme` started maintaining them).

What works now: **Dream Catcher** (conversational dream refinement on web *and* CLI — pick who it's for and how involved you want to be, get a small buildable scope, edit it, launch); `mmdream serve` (local web UI for non-technical users); `mmdream "<dream>"` / `mmdream --here` (greenfield + brownfield auto-dev); plus `mmdream document`, `mmdream unblock`, `mmdream discover`, `mmdream ship`, `mmdream qa`, `mmdream cso`, `mmdream document-release`, `mmdream document-lessons`, `mmdream lessons`, `mmdream bench`. Audience **profiles** (Kid / Curious / Pro) now shape the generated app via the constitution composer.

The Documentalist (`mmdream document`) now keeps docs true across all three drift directions: **unbuilt-claimed-as-done** (capability-lie), **deprecated-as-current** (deprecated-surface), and **done-claimed-as-future** — v0.22 adds detection of **obsolete forward-looking narrative** (a "next / coming / planned / then vX" line describing a capability that already shipped or a version already released). `mmdream document --check` fails on it; a cleanly-removable shipped list-item is deleted, a stale forward prose sentence is flagged for review.

For the current roadmap and what remains, see [MAKE_MY_DREAMS.md](./MAKE_MY_DREAMS.md) §9, [BOOTSTRAP.md](./BOOTSTRAP.md) for the active plan, [docs/adr/](./docs/adr/) for decisions, and [PROBLEMS.md](./PROBLEMS.md) for the 26 documented dev-by-AI problems.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full changelog.

## Components

- [`MAKE_MY_DREAMS.md`](./MAKE_MY_DREAMS.md) — full scoping document (v19, ~1700 lines)
- [`PROBLEMS.md`](./PROBLEMS.md) — annex: 26 documented problems and techniques
- [`BOOTSTRAP.md`](./BOOTSTRAP.md) — step-by-step execution plan
- [`HANDOVER.md`](./HANDOVER.md) — session handover (state + intent); its State block is auto-refreshed by `mmdream document`
- `SPEC_V0*.md` — one frozen spec per slice (the v0.1 walking skeleton onward); `docs/adr/` holds the project's architecture decision records (see the folder for the live count)
- [`install-mmd.sh`](./install-mmd.sh) — self-contained installer; installs + functionally verifies the pillars (BMAD + adv module + auto-dev workflow, bun, gStack, and — since v0.2.13 — Spec Kit / OpenSpec / Ralph Loop).

## Quick start

```bash
bash install-mmd.sh .            # install the pillars + the auto-dev workflow
npm install -g .                 # put `mmdream` on your PATH
mmdream serve                        # open the web UI (easiest — for anyone)
# …or, from a terminal:
mmdream "une appli pour dessiner"    # interactive Dream Catcher dialogue, then auto-dev
mmdream --here "add a dark-mode toggle"   # modify the current git repo in place
```

## License

MIT — see [LICENSE](./LICENSE).
