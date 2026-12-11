# AGENTS.md — layer-charly-check

Standalone candy repo for the `charly-check` concept candy — it ships no install
content and owns the `check` family of `skill:` entities that document charly's
evaluation surface and probe verbs. The entities live in `charly.yml` at the
repo root and a skill's BODY lives beside it, in `.agents/skills/<name>/SKILL.md`;
`candy/plugin-marketplace` regenerates the standalone opencharly/marketplace
corpus from them.

Canonical files:

- `charly.yml` — the `charly-check:` concept candy entity plus 9 `skill:` nodes
  (`check`, `cdp`, `check-sway-browser-vnc`, `dbus`, `libvirt`, `record`, `spice`,
  `vnc`, `console-automation`), each carrying its routing metadata
  (`name`, `family`, `owner`, `triggers`).
- `.agents/skills/<name>/SKILL.md` — a skill's BODY, one directory per node's
  `name:`, with its `references/` beside it. The files are the source of record for the prose; the node routes.
- `candy/distro-core/charly.yml` — the `distro-core` candy: the one set of checks
  every distro's core check box (`check-<distro>-core` in each `distro-<distro>`
  repo) composes, so all five distros run the same steps. A distro repo never
  copies these checks; it composes this candy. Changing it changes the core gate
  of every distro, so its C11 proof is a `check-<distro>-core` run on each distro
  whose VM recipe builds today. The core box's shape and the `AGENTS.md` section
  every distro repo carries verbatim, with its own name, are in the `check` skill's
  `core-check-box` reference ("The core check box").
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — user overview only; never agent guidance.

## Load these skills first (R0)

- `/charly-check:check` — the owning skill for this repo's family (orchestration,
  plans, disposable beds, R10). Load before editing the concept candy or any of
  its `skill:` entities.
- `/charly-image:layer` — the candy authoring reference (`charly.yml` schema,
  `plan:` step verbs incl. `check:`, package sections, service declarations).
  Load before editing any entity field or plan step.

## Build / validate / test

- `charly box validate` at the repo root — the structural check: the manifest
  must parse and validate at the installed charly.
- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`); this repo has no
  per-repo candy gate.
- `charly-check` is documentation-only: its `plan:` is a `true` no-op plus a
  `true` `check:` that the skill entities are present and generated into the
  marketplace. It has no live bed.
- `distro-core` has no bed here: it is proven where it is composed, by the
  distro repos' `check-<distro>-core` boxes (`charly check run check-<distro>-core`).

## Modify this repo

- A skill's prose is authored in its `SKILL.md` under `.agents/skills/<name>/`,
  and its routing in the matching node in `charly.yml` — never the generated
  `SKILL.md` in the marketplace corpus; a corpus regeneration
  (`charly marketplace generate`) projects both.
- When a check verb's behaviour or a bed's roster changes, update the matching
  skill in the same change so the corpus does not drift.
- Keep the concept candy's `plan:` no-op; it exists only to carry the entities.

## Landing

- PR-only. Every change lands through a pull request; the org-required
  `charly/pr-validator` validates the diff and body and arms native auto-merge
  on PASS. Direct pushes to `main` are blocked.
- History is `git log`: one squash commit per PR, whose message is the PR title and
  body, at its CalVer tag.
- The authoritative rulebook is the umbrella `AGENTS.md` in
  `opencharly/opencharly` and `charly/AGENTS.md` in the charly repo. Do not
  restate its rules here.
