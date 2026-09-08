# t2saild

`t2saild` is a root-required POSIX-shell daemon for an Apple T2 battery that
keeps your derived usable charge capacity within a configured window. Charging a
battery to 100% and keeping it there is bad for the capacity of the battery over
time. This daemon allows you to set a maximum charge limit to reduce battery
degradation. The ideal state for a battery is half charged / half discharged,
but for practicality 4/5 of the charge capacity gives the best of both worlds:
Ready to go capacity and longevity.

However, a fixed upper limit can cause repeated shallow charging after about 1%
of AC-connected drain, as the battery tends to very slowly lose charge, even
when connected to AC. This daemon doesn't just allow you to set a charge limit,
but it also allows you to avoid that repeated shallow cycling by introducing
`sailing` mode. So, you set an upper `MAX` and a lower `MIN` limit and the
daemon will charge to `>=MAX` and then "sail" to `<MIN` before charging again.

An optional profile pair lets `t2saild` manage CPU governors from battery
status. Omitting the pair disables governor management; there are no implicit
performance/powersave defaults.

## Requirements

- Linux on Apple T2 hardware with a usable battery and supported charge-limit
  interface
- OpenRC (optional)
- root access
- `findutils` and util-linux (`/usr/bin/logger`)
- `cpupower` in `PATH`, with the configured governors available, only when using
  an explicit profile pair

## Installation

From the checkout, install directly:

```sh
#

sudo make install

#
```

You will need to build your service files.

On Artix Linux (OpenRC) however, build and install the package instead:

```sh
#

makepkg -si

#
```

This will install the service file as well, but installation does not enable or
start the service.

## Getting Started

```
t2saild [-v|--verbose] [-V|--version] [-h|--help] MAX MIN [PROFILE BATPROFILE]
```

`MAX` is the upper threshold and `MIN` is the lower threshold. Both are
decimal-integer percentages satisfying exactly `20 <= MIN < MAX <= 99`. Options
must precede positional operands. `PROFILE` and `BATPROFILE` are optional only
as a pair. When omitted, governor management is disabled; there are no implicit
profile defaults. A lone, empty, or incomplete profile pair is invalid. Each
supplied profile must be an exact token in the CPU `scaling_available_governors`
list. Configuration changes require a restart; there is no configuration reload.

The two-operand mode manages BCLM only. It does not require, inspect, or
diagnose `cpupower` or governor sysfs paths; handled cleanup restores BCLM to
`100` only. The four-operand mode enables governor control: preflight validates
`cpupower` and the governor paths before mutation, then exact five-sample
selection uses `PROFILE` for the first four consecutive `Discharging` samples
and `BATPROFILE` from the fifth. Other nonempty status resets the count and
selects `PROFILE`. On handled exit, cleanup independently restores configured
`PROFILE` and BCLM to `100`; it does not restore the launch-time governor.
Profile operands that are lone, empty, incomplete, malformed, or unavailable
fail before mutation. Abrupt termination cannot run applicable cleanup.

Verbose mode logs each poll. Every mode transition is logged, even without
verbose mode.

Direct invocation runs in the foreground and requires root for hardware control:

```sh
#

sudo /usr/bin/t2saild 83 77
sudo /usr/bin/t2saild --verbose 83 77

#
```

With OpenRC, configure `/etc/conf.d/t2saild`, then enable and start it
explicitly. The shipped defaults are logical `MAX=83` and `MIN=77`; charging
uses physical BCLM target `84` (`MAX+1`), while sailing uses physical BCLM
target `76` (`MIN-1`).

```conf
t2saild_min=77
t2saild_max=83
t2saild_profile=performance
t2saild_batprofile=powersave
t2saild_args=""
```

`t2saild_args` passes optional daemon flags before positional operands in the
order `MAX`, `MIN`, `PROFILE`, `BATPROFILE`. Leave it empty for no optional
flags. The shipped OpenRC values explicitly supply `performance` and
`powersave`, so that service remains governor-enabled. For verbose polling, use
`t2saild_args="--verbose"`; OpenRC then invokes
`t2saild --verbose MAX MIN PROFILE BATPROFILE`.

```sh
#

sudo rc-update add t2saild default
sudo rc-service t2saild start

#
```

## Topping up / Shutdown

Stopping while AC remains connected can let the battery top up toward 100.
Remove AC before shutdown unless topping up while powered off is intended.

A handled shutdown independently attempts configured `PROFILE` restoration and
BCLM `100` restoration only for the explicit profile pair. BCLM-only shutdown
restores BCLM `100` without governor access. Any applicable failure emits
diagnostics and makes the exit nonzero. `SIGKILL`, power loss, and equivalent
abrupt termination cannot run applicable cleanup.
