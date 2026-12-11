---
name: check
description: Every `charly check` mode, candy or box plan authoring, disposable test
  beds, R10 runs, agent grading, baked plan labels, or check operation. Covers image/live/run,
  the plugin-provided live probe verbs, deterministic verb catalog, runtime variables,
  overlays, plan inclusion, cross-deployment probing.
---

# Check — unified declarative + AI-iteration evaluation

## Bed & entity naming — dot-free, always

Deploy-tree keys and entity names must be DOT-FREE: an entity named
`check-mise-26.04` breaks the deploy-tree keying (the dot reads as a
namespace separator) — keep dots out of every `check-*` entity name
(e.g. `check-mise-ubuntu-2604`, not `…-26.04`).

## Overview

`charly` ships a goss-inspired declarative testing framework built into the
CLI. Plan steps — each one intent keyword (`run:`/`check:`/`agent-run:`/
`agent-check:`/`include:`) carrying prose, plus at most one verb-position key for
`run:`/`check:` — are authored as an ordered unnamed list under `plan:` inside a
`candy:` entity (layer or image) in `charly.yml`; an optional `id:` names a step.
They are baked into the `ai.opencharly.description` OCI label
(`LabelDescriptionSet`, which carries the collected plan steps with
`candy:`/`box:`/`deploy` origin annotations) so any pulled image is self-testable
without its source repo. A local `charly.yml` overlay can add steps or override
baked ones by `id:`. The runner resolves deploy-time variables (actual host port
mappings, volume backings, env vars, container IP, DNS) at execution time, so a
check written once works unchanged when `charly.yml` remaps ports.

The surface is three orthogonal verbs: **`charly check box <image>`** evaluates
the built image artifact in an isolated disposable container (build-context
`check:` steps only); **`charly check live <name>`** evaluates a running
deployment (deploy-context steps too, with full runtime-variable resolution);
**`charly check run <bed>`** runs a `disposable: true` R10 deploy end to end —
or, when the bed carries an `iterate:` block, drives an AI runner through
plateau-bounded iterations instead. Mode is explicit in the verb; there is no
autodetect. Full detail: `references/beds-and-r10.md`.

## DESIGN §16.7 puts a candy's checks on its `on:`; the tool runs beds

D-CHK-1..3: a candy's `on:` names the deployments its checks run on, `charly check run <candy>` generates a check
instance `check-<entry>` per entry, realizes, checks and removes it, `check-` is a reserved name prefix, and no
repository writes a deployment for its checks alone. The tool implements the declaration only:

| §16.7 | In the tool |
|---|---|
| `on:` on a candy, a box and a `check:` step; a `candy:` pipeline stage | the contract schema declares them; nothing reads them |
| `charly check run <candy>` | not implemented: `check run` takes a bed, an `iterate:` entity or a `check-roster`, and answers a candy name with `no entity` |
| an `on:` entry names a node charly creates (D-VAL-20) | not checked: `node: no-such-node` loads |
| `check-` is reserved (D-NAME-2) | not checked: a top-level `check-*` name loads |
| `charly migrate` turns `check-*` deployments into `on:` entries | not implemented |

So an `on:` entry runs nothing. The checks that run are those of `charly check box`, `check live` and `check run` on
hand-written `disposable: true` beds, which this skill describes. A new check is never a new hand-written bed: the work
that needs one implements D-CHK first, producer-first (umbrella `AGENTS.md` C3, `/charly-internals:design`), and writes
the check on its candy's `on:`.

## MODE DISCIPLINE — `check live` is VERIFY-ONLY, never an R10 gate

**`charly check live <name>` skips every `run:` and `agent-run:` step** (`skipped — verify-only mode (mutating
step)`). It proves the CURRENT state of a running deployment and cannot create the state its checks depend on: a `vnc:`
step that needs a session an earlier `run:` step creates fails.

**The R10 gate is `charly check run <bed>`** (build -> check box -> deploy -> check live -> fresh update -> teardown on a
`disposable: true` deploy). Its live stage executes the bed's OWN `run:` steps, in authored order between its checks
(`check live --bed-actions`, refused on a deployment that is not `disposable: true`). The `run:` steps of the box and of
the candies, those the bed adds with `add_candy:` included, stay skipped: the build and the deploy applied that install
timeline. Never substitute `charly check live` for the gate against a still-up deployment.

### Host orchestration in a bed — the bed's own `run:` step

A bed that mutates the HOST (builds a VM, bakes a disk, pushes an image) authors that as its OWN `run:` step with
`context: [runtime]`, and a `check:` step asserts what it left behind:

- **The live stage runs it, `deploy add` does not**, and `charly check live` skips it.
- **`${CHARLY_BIN}` is the active binary** in the step, so it drives the build under test, not a PATH selection.

  ```yaml
  # a host: local bed whose run: step drives the host through the active binary
  my-produce-bed:
      local:
          from: my-app
          host: local
          disposable: true
          plan:
              - run: build and bake a VM and push its containerDisk
                id: produce
                context: [runtime]
                timeout: 3600s   # REQUIRED for a long step (see below)
                command:
                    command: |
                        set -eu
                        ${CHARLY_BIN} vm create my-base-vm --domain my-produce
                        ${CHARLY_BIN} vm bake my-base-vm --from-snapshot golden --domain my-produce --container-disk --push localhost:5099/img:1
                    in_container: false
  ```

- **`timeout:` is MANDATORY for any step longer than the never-hang ceiling
  (~120s).** A host-orchestration step (a VM build/bake) far exceeds it; without
  an explicit `timeout:` the probe is killed mid-run (`probe killed by never-hang
  ceiling`) and the bed fails. Set it generously (e.g. `3600s`).
- **A bed with a fresh-rebuild re-verify runs the step again** (`check-live-rebuild`), so it MUST be idempotent
  (reuse a running registry, capture a golden only once, tolerate a pre-existing domain). Guard each sub-action on its
  own precondition.
- **`timeout:` is a hard CAP; `eventually:` is the RETRY MATCHER — a probe that must POLL needs the
  second, and the first alone turns a slow service into a "defect".** Measured on the Strata family's
  GPU bed (`opencharly/opencharly#1174`): a single-shot `/health` probe against a server whose first
  start legitimately takes minutes failed with `connection reset` — and the CHECK was the defect, not
  the server, because that same server's projection needed 20 attempts over 4m55s on a cold volume and
  5 over 1m1.7s on a warm one. `eventually: "1800s"` + `retry_interval: "15s"` makes it poll; keep the
  `timeout:` ABOVE the `eventually:` window so the cap never cuts the poll short. **Any runtime probe
  into a service with a start-up cost is a poll by nature** — a check that fails for being EARLY
  teaches operators to ignore the gate, which is worse than no check.
- **Read `summary.yml` with its two denominators straight, and say which one a paste is.** The bed's
  heading (`PASS (steps=16, skipped_checks=12)`) counts PHASES and DECLARED CHECK IDs that did not run
  across the whole run, while a phase's own report (`45 steps: 35 passed, 0 failed, 10 skipped`) counts
  THAT PHASE's steps and skipped STEPS. Measured on the same bed: 16 phases, 12 unrun declared checks
  (8 runtime-context checks skipped in `check-image` plus a composed candy's `agent-check` in each of
  four live phases), and, inside `check-live` alone, 45 steps of which 10 skipped. The two do not add
  up and are not meant to — pasting them as one witness is what gets a body blocked. A skipped STEP
  and an unrun declared CHECK are different counters.
- **Destroy only a `disposable: true` DEPLOY's domain.** Key the created/destroyed
  VMs to a per-run `vm:` deploy (`--domain my-produce`) declared `disposable:
  true` — never the shared `kind: vm` entity. See `/charly-vm:vm` "Disposability".

Agent Driven Evaluation (ADE) runs an entity's own baked plan as acceptance
tests: a `check:` step's inline verb is graded deterministically, while an
`agent-check:` step (prose only) is graded by an AI agent via `charly box/check
feature run`. A candy MUST ship a non-empty `description:`; its `check:` steps are
its acceptance when it declares them — a `check:` step is optional, and no loader,
validator or build rejects a candy for having none (D-VAL-1); a candy without checks
is proven by the checks of the stacks that compose it. The live agent grader stays
opt-in.

## The three-step bed shape — a gate that can FAIL without the change

*This is the shape every `check:` bed the R10 gate selects should have, and the one this org's best beds use.*

**A bed that only inspects the FINAL state cannot tell "my change worked" from "something else made it true" — and
cannot fail without the change, which is R7's real test.** The shape that can:

1. **ASSERT THE ABSENCE — before the change.** *Probe the thing your change will produce, and assert it is NOT there
   yet: `nothing-served-before-the-delivery`. If the probe already succeeds on the un-changed tree, the bed proves
   nothing about your change.*
2. **PERFORM THE CHANGE.** *The `run:` step, or the deploy the bed exists to exercise.*
3. **ASSERT THE PRESENCE — after it, in terms ONLY the change could produce.** *`delivers-the-built-tree`,
   `venue-serves-the-delivered-word`.* **The assertion must be specific enough that a coincidence does not satisfy it.**

**A working example in this org:** `spec#245`'s `check-spec-delivery` bed, whose three steps are named exactly along this
shape. *Six PRs in one leg failed by omitting step 1.* **If you cannot write step 1, you have not decided what your change
produces — which is worth knowing before the gate runs, not after.**

## The uppercase-token trap — a step that SKIPS is not a step that PASSES

**A step's body is scanned for variables INCLUDING ITS COMMENTS, and an unresolvable UPPER-CASE token makes the step
SKIP rather than fail.** This is the single most expensive authoring trap in the check system, because a skipped step
reads as a satisfied one in the summary.

**So:**
- **do not put an upper-case `${...}`-looking token in a step's body or in a comment inside it**, even to explain
  something. *A comment is scanned.*
- **verify the step table says `PASS`, not `SKIP`**, after a run that you are quoting as evidence. `2 steps: 2 passed,
  0 skipped` is the line to look for; a bed that reports skips has not proven what you are claiming it proved.
- **when a variable genuinely is needed, use the bed's declared `var:` mechanism** so the value is resolvable at the
  point the step runs.
## Assert the artifact, not the status line — and what a bed cannot observe

**A step's evidence is what the run LEAVES BEHIND — a marker file it wrote, the JSON of a lowered
file, the recorded exit of the process it started — never a CLI status line it printed.** Under
contention a front-end can lose its own stdout while the work still ran — a
`pipeline run --mode tool` status line is not guaranteed under load — and the engine answers a
step error with a nil Go error, so the CLI exits 0 either way. A step that greps the status line flakes where the artifact does not, and it passes
where the artifact is absent.

**Two bounds a bed can assert, and one it cannot.**
- A property of the artifact is checkable: the gate paused (its `pending.json` exists), the answer
  marker is written, the lowered file carries the key the front-end under test writes.
- A deterministic bound over a fan-out is checkable: every item visited exactly once with its own
  binding, the pool never wider than `concurrency:`, one failed lane halting the next stage.
- A wall-clock peak of parallel overlap is NOT, when the work items serialize below the bed:
  `charly task` sub-steps hold one host cache lock, so the interleaving is non-deterministic and a
  `peak == width` lower bound passes or fails by luck. Assert the upper bound and the
  once-per-item set; a timing peek that depends on the host's scheduler is a flake, not a proof.

## The core check box — one per distro, composed from `distro-core`

*Every distro repository has exactly one core check box, `check-<distro>-core`, and all five run the same checks: the
`distro-core` candy in this repo (`candy/distro-core`). These boxes are hand-written beds, the shape §16.7 retires
(its checks belong on `distro-core`'s `on:`). They are the distro gate that runs; no other hand-written bed is added.*

- **The box writes no plan of its own.** It is a `disposable: true` VM built from the distro's VM recipe.
  Its `add_candy:` is `distro-core` at its release tag, plus `plugin-deploy-vm`. The VM deploy substrate must be in the
  box's own candy closure, and the `plugin-deploy-vm` release the box pins must run the walk and the rebuild under the
  deploy's options. A distro-specific check goes in another box, never in the core box.
- **A core box pins a released `distro-core` tag, never a branch or a sha.** A candy that is only on a local branch
  protects nothing: no box can compose it. Land `distro-core` first, then the boxes pin its tag (producer first).
- **It proves the build under test, not a published charly** (D-CHK-4). `core-charly-is-the-build` compares the guest's
  `charly version` with `${CHARLY_VERSION}`, which kit's runtime resolver stamps from the dispatching binary.
  `core-charly-repo-configured` proves the repository the build replaced is still configured. A core box passes only on a
  charly whose package vocabulary configures a build-only section's repository without installing from it, and whose
  sdk keeps that repository configured in a check instance while it installs the build under test. Without the sdk
  half the build section's repository is not configured, and `core-charly-repo-configured` fails. Without the
  vocabulary half pac's charly repository is also a system-upgrade source, and the deploy warns
  `charly: local (…) is newer than charly (…)`.
- **A change to `distro-core` is proven where it is composed:** `charly check run check-<distro>-core` on each distro
  whose VM recipe builds today. This repo has no bed of its own for it.
- **Every distro repo's `AGENTS.md` carries this section verbatim, with `<distro>` replaced by the distro's name**
  (`check-arch-core` in a name, `Arch` in prose), so all five state the same gate and each names its own box:

```markdown
## The core check box

`check-<distro>-core` is this repository's one core check box. Every distro repository has
exactly one, under the same name pattern (`check-arch-core`, `check-cachyos-core`,
`check-debian-core`, `check-fedora-core`, `check-ubuntu-core`), and all five run the same
checks: none of them writes a check of its own — each composes the shared `distro-core` candy
(opencharly/layer-charly-check, `candy/distro-core`), and the checks are that candy's.

Run it with:

    charly check run check-<distro>-core

It is the required C11 gate for every runtime change to this repository — a box, a candy, a VM,
a builder, a package or a `default:` value. A change that touches only prose runs the
documentation-only change class instead (`/charly-check:check`, "the R10 gate by change class").

The box's VM is built from <distro>'s VM recipe, so a run first proves that the recipe builds
and boots. On that fresh disposable VM it then proves:

1. charly is installed as <distro>'s own package and `/usr/bin/charly` runs;
2. the installed charly is the build under test (`charly version` equals the build's own);
3. the charly package repository stays configured (the build replaced only the package);
4. the welded command plugins work with no project (`charly doctor` prints its summary);
5. a package from <distro>'s own repository installs and runs;
6. the deployment answers on its derived publication, never on a fixed port;
7. after the fresh `charly update` rebuild, checks 1–6 pass again.

Every other check box in this repository proves something specific to <distro>. Those boxes are
extras: run the one whose surface a change touches, in addition to `check-<distro>-core`, never
instead of it.
```

## Quick Reference

| Action | Command | Description |
|--------|---------|-------------|
| Pure-box check (disposable, build-context) | `charly check box <image>` | Candy + box sections only, in `podman run --rm` (no host port mappings, no volumes attached) |
| Live full-stack check (running deployment) | `charly check live <name> [-i instance]` | All three sections run via `podman exec` / SSH / nested chain, with full runtime variable resolution |
| R10 bed (full sequence) | `charly check run <bed>` | Build → check image → deploy → check live → fresh update → tear down on a `disposable: true` deploy (ONE bed per invocation). Canonical R10 gate; for a whole roster declare a `kind:check-roster` entity and run it with `charly check run <roster>` (bounded `lanes`, exclusive-token serial chains, host-local refusal) |
| AI iteration loop | `charly check run <bed>` | Drives an AI through plateau-bounded iterations against a bed carrying an `iterate:` block |
| Validate authored tests at config time | `charly box validate` | Schema, context/variable consistency, id uniqueness |
| Inspect effective spec | `charly box inspect <image>` | JSON includes merged check structure |
| Filter by verb | `charly check live <name> --filter file --filter port` | Repeatable |
| Filter by section | `charly check live <name> --section deploy` | One of: candy / box / deploy |
| Output format | `charly check live <name> --format json\|tap\|text` | Default text |

## Reference index

Detail lives in sibling `references/*.md` files, loaded on demand:

| Topic | Reference | Covers |
|---|---|---|
| Disposable beds, R10 acceptance gate | `references/beds-and-r10.md` | The bed roster, the "R10 gate by change class" matrix (sole owner), the 11 Testing Standards, "Flag discipline" (sole owner), exit codes, the three primary modes, wall-clock/timing data |
| Deterministic verb catalog | `references/verb-catalog.md` | The `plan:` authoring model, the file/package/service/port/process/command/http/... verb catalog, shared modifiers, matcher forms, verb routing (executor selection), runtime variables, `charly.yml` overlay rules |
| Live-container probe verbs | `references/live-probe-verbs.md` | The out-of-process `cdp`/`wl`/`dbus`/`vnc`/`mcp` verbs — method allowlists, worked examples, artifact-validation modifiers |
| Authoring gotchas, ADE, AI harness | `references/authoring-gotchas.md` | Agent Driven Evaluation (the six-stage loop, the agent-grader contract), the 12 numbered authoring gotchas, the AI-iteration harness pgrep-deadlock defense |
| Cross-deployment probing | `references/cross-deployment-probing.md` | Image preflight (host-target runs), venue-from-position members, `${HOST:...}` addressing, the pod→pod and host→pod/VM worked examples |

## Related skills

- **Live-container probe verbs — ALL out-of-process** — the `wl:` Wayland verb (`/charly-check:wl`), the `cdp:` Chrome-DevTools verb (`/charly-check:cdp`), the `vnc:` VNC-framebuffer verb (`/charly-check:vnc`), the `dbus:` D-Bus verb (`/charly-check:dbus`), the `mcp:` MCP-protocol verb (`/charly-build:charly-mcp-cmd`), the `record:` recording verb (`/charly-check:record`), the `kube:` cluster-probe verb (`/charly-kubernetes:check-k8s`), the `spice:` SPICE-wire verb (`/charly-check:spice`), and the `libvirt:` VM-probe verb (`/charly-check:libvirt`) are NOT host `charly check` subcommands — each is a declarative check verb served out-of-process by its plugin (`candy/plugin-wl`, `candy/plugin-cdp`, `candy/plugin-vnc`, `candy/plugin-dbus`, `candy/plugin-mcp`, `candy/plugin-record`, `candy/plugin-kube`, `candy/plugin-spice`, `candy/plugin-vm`). See `references/live-probe-verbs.md`.
- `/charly-image:layer` — layer authoring; the ordered `plan:` step list is part of every `charly.yml`.
- `/charly-image:image` — image-level plan steps at composition time.
- `/charly-core:deploy` — local `charly.yml` overlay rules and the plan-step merge.
- `/charly-build:validate` — static schema + cross-scope variable checks; the first
  gate before `charly box build`.
- `/charly-build:build` — how check entries are embedded into the OCI label at build
  time; LABELs-at-end cache behavior.
- `/charly-build:inspect` — view the merged plan / description structure as JSON.
- `/charly-build:migrate` — `charly migrate` brings legacy configs up to the
  current schema (one flat ordered `plan:` list per entity).
- `/charly-internals:go` — implementation map. Core keeps the check-harness
  host seams + verb-catalog semantics: `checkspec.go` (`opActsInBuildDeploy`),
  `planrun_adapter.go` (the op-context grammar `opEffectiveContexts`/`opInContext`
  + `hostVerbResolver`/`hostCheckCarrier`), `checkrun.go` (verdict helpers +
  committed-APK anchoring data), `checkrun_charly_verbs.go`,
  `check_endpoint_resolve.go`, `check_graphics_endpoint.go`, `checkrun_act.go`,
  `check_venue_resolve.go`, `provider_checkenv.go`, the `host_build_check_*.go`
  check seams (`host_build_check_load_plugins.go`, `host_build_check_bed_gpu_prereq.go`),
  plus the `LabelDescriptionSet` type in `labels.go`. The
  op-level check validation (`validateOps` / `validateCheck`) moved out of core
  to `candy/plugin-box/validate_check.go`. The
  `charly check` CLI + AI-iteration harness (the management Cmds, the iteration
  loop, the watchdog, clone/note/synccreds/runlocal) + EVERY check-run mode body
  (box/live/feature-live/feature-box/score/preflight) live in the compiled-in
  `command:check` plugin `candy/plugin-check/` (the former "check-run" HostBuild
  seam is DELETED, K-wave 2 cone R4).
- `/charly-internals:generate-source` — how `LabelDescriptionSet` is written into the Containerfile
  via `writeJSONLabel`, and why the LABEL block lives at the end of the
  final stage.
- `/charly-internals:capabilities` — the `ai.opencharly.description` label (`LabelDescriptionSet`) carrying the baked plan is
  part of the same capability contract as `LabelService`.
- `/charly-internals:bed-runs` — the disposable, paste-proof and no-scope-shrinking
  rules that bind any agent or workflow running `charly check run`;
  `/charly-internals:delegation` — the sub-agents (`check-bed-runner`,
  `deploy-verifier`) and workflows that drive these beds.
- `/charly-internals:plugin` — a `check:` step's `<word>: <input>` verb sugar dispatches
  to a plugin-provided verb (built-in or out-of-tree); the desugared internal input is
  validated at runtime against the plugin's served CUE schema before `runPluginVerb`
  invokes it.

## When to Use This Skill

**MUST be invoked** before authoring, running, or debugging check
behavior at any level. Triggers: `charly check` (any subcommand), `charly check
run`, `charly check box`, `charly check live`, the plan steps / `description:`
field in a candy/box `charly.yml`, the disposable test-bed deploys, the
`ai.opencharly.description` OCI label, `kind: agent` (the agent grader) or a
`disposable: true` deploy (+ its `iterate:` block),
`charly check run <bed>` / `charly check run <roster>` (disposable R10 deploys; a whole roster is a `kind:check-roster` entity), or any check
verb by name (file/port/http/command/package/service/cdp/wl/dbus/vnc/mcp/...).
