# Exit codes, and two host conditions of a VM bed

Load before reading a run's result, and when a VM bed fails on a locked snapshot or a missing libvirt.

## Exit codes

`charly check` uses a goss/pytest-style exit convention so automation
(and `charly check run <bed>`) can tell "the thing under test is broken" apart from
"the check couldn't run":

| Code | Meaning |
|---|---|
| `0` | All checks passed. |
| `1` | Command / usage / infra error — bad args, undeclared deploy, container not running, image build/deploy/vm-create failed. The check never produced a pass/fail verdict. |
| `2` | The check RAN and one or more **checks FAILED** (`sdk.CheckFailExitCode`). |
| `3` | The run proved nothing: a bed skipped for an absent host prerequisite, or a declared check that did not run (`CheckSkippedExitCode`). A skip is neither a failure nor a pass. |

`charly check box` / `charly check live` return `2` directly when checks fail.
`charly check run <bed>` propagates `2` when the bed's **check step** (check-image /
check-live) fails on checks, but `1` when an **infra step** (build / deploy /
vm-create) fails — so a broken bed image is distinguishable from a genuine
test failure. The `kind:check-roster` engine aggregates the per-bed
exit codes — reporting `2` only when *every* failing bed failed on checks, and
`1` when any bed hit an infra failure. Implementation:
the sdk owns the error/exit types — `sdk.ExitCodeError` + `sdk.CheckFailExitCode` /
`sdk.CheckSkippedExitCode` — and charly's `main()` maps them to the process exit
code via `errors.As`.

## Golden snapshots: stop the keeper after capture

A bed with a `snapshot: {on_finalize: <name>, mode: external}` policy
(`keep_venue: true`) captures a golden at install finalize and is re-used as
the shared clone SOURCE by anchored lanes (their `from: <bed>:golden`). The
capture creates an EXTERNAL snapshot whose disk is the clone backing — and
**the keeper domain must be STOPPED immediately after the capture**, because
a running domain holds an exclusive qemu write lock on that file; any clone
that then opens it as a read-only backing fails:

```
qemu-system-x86_64: ... Failed to get shared "write" lock
  Is another process using the image [.../snapshots/golden/disk.qcow2]?
```

`keep_venue: true` forces `--keep`, which suppresses the teardown's `vm
destroy`, so the release MUST be an explicit step: the runner emits
`snapshot-stop-keeper` (`vm stop <entity> --domain <bed-domain>`, idempotent;
the venue stays KEPT — disk + definition preserved, only the process
released). The capture and the keeper-stop share ONE predicate
(`capturesGolden`: VM bed, fresh lane, non-empty `on_finalize`), so they
cannot diverge. This is a *bed-runner* invariant, not a per-repo one — every
golden-cloning bed depends on it. Diagnostic when a clone hits the lock:
`qemu-img info <golden>` reproduces the same `Failed to get shared "write"
lock` while the keeper runs and succeeds once it is stopped.

## Prereq for the vm bed

`check-k3s-vm` depends on the **libvirt user-session daemon**. Enable once:

```bash
systemctl --user enable --now virtqemud.service     # libvirt >= 8 (modular)
# OR (older monolithic):
systemctl --user enable --now libvirtd.service
```

(The host libvirt daemon is host infrastructure, not a charly-managed
resource — enabling it via systemctl sits outside the charly-CLI-only
mandate's scope.)

`charly check run check-k3s-vm` best-effort starts the unit before `charly vm create`
(via `vmshared.StartLibvirtUserSession()`, called from `candy/plugin-vm/vm_backend_resolve.go`'s
`resolveVmBackendPlugin`), and the backend resolver
spawns it too **before** probing the socket — so a cold socket is never mistaken
for "libvirt absent" (Arch/CachyOS ship no persistent `virtqemud.socket`; the
socket appears only after an autospawn). Never gauge libvirt readiness with
`systemctl is-active virtqemud.service` — a socket-activated / autospawn daemon
reports the service `inactive` while libvirt works fine; check the socket
(`$XDG_RUNTIME_DIR/libvirt/virtqemud-sock`) or `virsh -c qemu:///session list`
instead. `resolveVmBackend()` surfaces
a clear error when libvirt is absent. The `k3s-vm:` vm template pins
`backend: libvirt` explicitly so the silent `auto -> qemu` fallback can't mask
a missing daemon. See `/charly-vm:vm` "Prereq", `/charly-check:libvirt`.
