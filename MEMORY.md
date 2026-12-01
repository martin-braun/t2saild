<!-- SECTION MAP BEGIN -->
- [Process](#process) — scope; ownership; retired gate; docs split
- [Charge window](#charge-window) — BCLM vs capacity; margins; field samples
- [Discovery and records](#discovery-and-records) — charge path vs battery rank; logs vs decision; status
- [CPU control](#cpu-control) — profiles; grammar; observation
- [Lifecycle](#lifecycle) — foreground; cleanup; signals
- [Compatibility and fixtures](#compatibility-and-fixtures) — non-goals; test seams
- [Verified deployment procedures](#verified-deployment-procedures) — reserved; empty
- [Recovery field notes](#recovery-field-notes) — reserved; empty
<!-- SECTION MAP END -->

## Process

Narrow Linux/T2 local admin. Foreground POSIX shell + OpenRC owns lifecycle and logging. Daemon does not own an app PID.

Non-goals: fan, temperature, GPU, SMC control; Python runtime; systemd; network; GUI; metrics; remote control; adaptive scheduling; reload; generated configs; full-charge action.

Retired spec gate stays retired. `MEMORY.md` is maintainer regression notes, not an operator manual. README is for operators. `AGENTS.md` covers onboarding, routing, safety, and protected surfaces. Help text is daemon-owned. Explain charge margins in the operator guide.

CLI stays positional so the surface stays small and OpenRC does not translate thresholds. Former `MIN MAX` (MAX=100, implicit performance/powersave) superseded by `MAX MIN`, max 99, explicit paired profiles. Earlier omission of `t2saild_args` was a documentation error, not a removed feature. Optional args precede operands.

Historical operator observations ≠ static source inspection. Neither is hardware, OpenRC, logger, or package guarantee. Source backing: `t2saild`, initd/confd, tests. Pasted history backs reasons.

Before deployment, verify actual models, kernel, distros, and alias behavior; unplug, BCLM, governor, and EPP; cleanup; target permissions; OpenRC directives, respawn, and stop; logger delivery, order, destination, and persistence; install, staging, build, release, and provenance (checksums skipped). Operator's namcap packaging workflow handles PKGBUILD checksum updates. Builder does not update them, create checksum handoffs, or treat them as blockers. Not a claim about stock namcap. No documented monitoring cadence, backup, upgrade, or rollback procedure.

CONTEXT sync did not execute `make test`. That is not an assertion the suite was never run anywhere.

## Charge window

Timeline:

1. Legacy `capacity` file controlled state. No BCLM write readback.
2. Derived capacity informational. BCLM controlled (`> MAX` / `< MIN`).
3. Derived capacity became the sole sensor.

Former BCLM-driven logic stuck at MIN/MAX 77/83: sailing at limit 77 with capacity 62; charging at limit 83 with capacity 84. Old display added 1 to charging capacity (dishonest). Former sailing target was logical MIN.

Reported sample: `charge_now=5773000`, learned `charge_full=6829000`, `charge_full_design=8790000`. The legacy `capacity` file reported 66; integer `100 * charge_now / charge_full` gives 84. Neither design capacity nor the legacy reading is a policy input. Never add a point to displayed capacity.

Apply margins to the actuator, not the measurement: `MAX+1` is intended to let capacity reach MAX; `MIN-1` avoids placing the sailing target on logical MIN. Only `capacity < MIN` leaves sailing. These targets do not guarantee hardware response. No plug sensor. No hardware guarantees.

## Discovery and records

Auditability over ambiguity rejection. Charge control keeps the selected path. Alias dedup, rediscovery, and drift repair are not the retained model. Legacy battery selection is ranked, not first-match.

Prefer `charge_control_end_threshold`. Legacy `battery_charge_limit` is `find -quit` only when that node is absent or a successful read is empty. No later switch. One non-verbose `record=charge-limit path=...`; no added telemetry.

Modern path uses the same `macsmc-battery` for telemetry when the threshold exists or `type=Battery`. Legacy ignores `scope=Device`, ranks `System` over absent/`Unknown`, and aborts equal best matches before writing the limit. Usable means readable `charge_now`, `charge_full`, and `status`. A user's MX Anywhere 2 (`type=Battery`, `scope=Device`) matched a naive type scan and failed discovery; device scope is why it is excluded. No later battery switch. Evidence: `discover_battery` and `DiscoveryAndIoTests`.

`cpupower` could not show validated current, chosen target, streak, or daemon attempt. Stdout/stderr did not identify the daemon decision. Quiet attempt vs success/readback. Formerly polled before correction. Startup record still precedes; then transition, correction, poll — not external timing. Attempt records are not success (governor/EPP records near 289/313 precede the command and readback).

Exact Battery status `Discharging` is distinct from emitted `state=discharging`. Immediate discharging log is distinct from optional CPU five samples (incl. startup/reset). Neither is a charge input. Neither is controller charge state (`charging`/`sailing`).

Status was log-only fallback even on read failures. Intended: one-line target endpoint. Missing, empty, or unreadable is now fatal. Multiline fallback not required.

Former CPU-blind verbose polls are now nonfatal observation even without CPU control.

## CPU control

Profile grammar: governor-only, then `powersave:EPP` only, then all available governor/EPP pairs on all affected policies.

## Lifecycle

Validation before mutation. Direct validated same-path write/readback retained. One EXIT path avoids handler I/O. Signal request flags superseded by a handled exit trap.

Cleanup formerly left the last governor. Now independent configured `PROFILE` (incl. composite EPP) and BCLM=100 on handled post-control exit. BCLM-only mode restores only the limit. Abrupt failure is not rollback.

Parent owns the child and drains streams.

## Compatibility and fixtures

Older MIN/MAX and implicit CPU defaults are not compatibility promises. Handled cleanup restores configured targets (BCLM=100; explicit profile restores configured PROFILE), not the prior launch state.

Only the canonical test root other than `/sys` is exempt. Aliases that resolve to `/sys` require root. Finite polling and no delay are not operator interfaces. Files replaced FIFO. Real delay for mutations. Zero delay for finite static tests.

## Verified deployment procedures

## Recovery field notes
