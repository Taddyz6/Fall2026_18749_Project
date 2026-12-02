# 18-749 Fault-Tolerant System

A Python client-server application for the 18-749 distributed systems milestones.

## Milestone 2

M2 runs **10 independent processes**: three active replicas (S1–S3), three local fault detectors (LFD1–LFD3), one global fault detector (GFD), and three clients (C1–C3). Each client continuously broadcasts the same numbered increment to every connected replica, delivers the first valid reply, and prints and discards duplicates. A duplicate with a different counter value also produces a `replica state divergence` warning.

Each LFD reports its replica's health to the GFD. GFD starts with zero members, adds replicas after successful local heartbeats, and removes them after failures.

## Visual demo: ten Terminal windows on macOS

From the repository root, with Python 3.11 or newer:

```bash
python3 scripts/m2_demo.py
```

Like the [M1 five-window launcher](docs/milestone-1-instruction_zh.md), this opens **one visible Terminal window per process** and labels it `M2 - GFD`, `M2 - LFD1`, and so on. It waits for GFD membership to grow 0 → 1 → 2 → 3 before starting the three clients. The windows stay open, and clients send automatically in an infinite loop. The first run may prompt for permission to control Terminal.

For the live fault demonstration, **press Ctrl-C yourself** in the S1 window. Watch LFD1 report the failure, GFD show only S2 and S3, and all clients continue. After several more requests, press Ctrl-C in S2; GFD should show only S3 while clients keep receiving replies. Stop the remaining processes in their own windows when finished. `--interval 0.5` changes the client delay; the default is one second. The visual launcher uses the fixed ports in `configs/m2.local.toml` and refuses to start if they are occupied.

The [English M2 guide](docs/milestone-2-instructions.md) and [Chinese M2 guide](docs/milestone-2-instructions_zh.md) give the observation checklist. For the required four-computer layout, follow the separate [Chinese distributed deployment tutorial](docs/milestone-2-distributed-deployment_zh.md), including IP discovery, shared config distribution, and per-machine startup commands.

## Automated regression check

```bash
python3 scripts/m2_smoke.py
```

## Milestone 3

M3 adds passive replication in `configs/m3.local.toml`. S1 is the configured primary: clients establish their rubric-required connections to S1-S3 but send requests and receive replies only through S1. S1 periodically sends a state checkpoint over each backup's dedicated checkpoint port; S2 and S3 log receipt and replace their state. Backup failures do not interrupt primary service.

```bash
python3 scripts/m3_smoke.py
```

The M3 smoke test launches GFD, three LFDs, S1-S3, and C1-C3, verifies primary-only replies and checkpoint transfer, then stops S2 and S3 one at a time while clients continue through S1. Evidence is written to `logs/m3-smoke/`.

For the required four-computer setup and classroom demo sequence, use the [Chinese M3 distributed demo guide](docs/milestone-3-distributed-demo_zh.md).

## Milestone 4

M4 adds the Replication Manager (`ft_system.rm.main`) and manual recovery, in both active (`configs/m4.active.local.toml`) and passive (`configs/m4.passive.local.toml`) modes. The GFD reports membership to the RM, which prints `RM: N members` and pushes views to replicas and clients. A relaunched replica starts with `i_am_ready = 0`, logs requests without replying, receives a checkpoint from a ready replica, replays its log, and resumes. In passive mode, the RM elects a new primary when the primary fails, and clients follow it.

```bash
python3 scripts/m4_smoke.py
```

See the [M4 guide](docs/milestone-4-instructions.md) for the 11-window demo sequences, four-computer commands, design, and trade-offs.

## Milestone 5

M5 uses **manual startup and automatic recovery** in active and warm-passive modes.

1. On A start RM, then GFD. On B, C and D start LFD1, LFD2 and LFD3 in any order.
   With all three detectors registered, RM and GFD show `0 members` until you start a server.
2. On B, C and D open a second Terminal window and manually start S1, S2 and S3
   respectively. In passive mode start your chosen primary's **server** first and wait
   for RM to show it ready, then start the other two. Once all three are ready, start C1–C3 on A.
3. Press **Control+C** in a server window. Its LFD reports the loss to GFD, GFD
   updates RM, and RM asks that LFD to relaunch the replica. On the distributed Mac
   configs a **new Terminal window** opens on that replica's host. The new process
   installs a checkpoint and rejoins. You can stop it again in its new window.
   A recovered passive primary rejoins as a backup.

For example, on C run these commands in **two separate terminals**, following steps 1 and 2.
Both the original S2 window and its replacements show colored events. The same events
append as plain text to `logs/m5-active/S2.log`.

```bash
.venv/bin/python -m ft_system.lfd.main --config configs/m5.active.distributed.toml --lfd-id LFD2 --replica-log logs/m5-active/S2.log
.venv/bin/python -m ft_system.server.main --config configs/m5.active.distributed.toml --server-id S2 --log-file logs/m5-active/S2.log
```

**One-command local tests** run from the repo root after installing the project.

```bash
.venv/bin/python scripts/m5_smoke.py
.venv/bin/python scripts/m5_smoke.py --mode passive --first S2
.venv/bin/python scripts/m5_smoke.py --demo-timing
```

To see the original windows and the automatic replacements on a single Mac, run
the desktop test. It starts the initial replicas for you and exercises both modes.

```bash
M5_TEST_TERMINAL=1 .venv/bin/python -m pytest -q tests/integration/test_m5_mac_terminal.py
```

The smoke test starts all 11 application processes, including one direct CLI launch
per server. It injects three successive crashes in each mode, checks client progress
and state recovery, and saves the results under `logs/m5-smoke/`. Only LFDs launch
replacements. Each client completes 240 requests in the default test. The live demo
runs indefinitely. Pytest repeats both modes with S1, S2 and S3 starting first.
`--demo-timing` keeps the demo's original recovery/heartbeat/checkpoint periods and
timeouts, using 1200 active or 30 passive requests per client. Passive replies
follow the checkpoint period; both modes require every reply value and final
counter to equal the number of completed requests.

Use the [English four-computer guide](docs/milestone-5-instructions.md) or
[中文四机演示文档](docs/milestone-5-instructions_zh.md) for exact startup, PID-based
fault injection, recovery observations and shutdown commands. The
[M5 design and bootstrap test results](docs/m5-design.md) cover the current startup flow.
The [original verification report](docs/m5-verification.md) records the initial M5 implementation.
The [pre-push review](docs/m5-review-verification.md) records the additional fixes
and their regression evidence.
The [passive confirmation report](docs/m5-passive-commit-verification.md) records
the subsequent acknowledged-request retention fix and current validation results.
M1–M4 configs keep their original manual process lifecycle. RM-managed passive
replication replies only after a periodic checkpoint covering the request has
been installed on all current backups (at least one). This retains acknowledged
updates through a primary crash, at the cost of waiting for the next checkpoint.
RM runtime configuration changes remain deferred.

## Milestone 2 smoke test details

This separate, headless test chooses available loopback ports, launches ten child processes, automatically stops S1 and S2, and checks membership, duplicate replies, client progress, and S3 state. It finishes after each client delivers requests 1–60 exactly once, then cleans up. Per-process logs, the generated config, and `result.json` are saved in `logs/m2-smoke/`; use `--output PATH` to select another directory. The **60-request limit belongs to this test**, not to the live M2 demo or the course requirement.

## Client and replica behavior

Clients send automatically by default in all configurations; `--interactive` enables manual requests. Without an RM (M1–M3 configs), a client continues with the surviving replicas after a connection fails and does not reconnect, so restart the **whole system** for a fresh demonstration. With an RM (M4), clients reconnect to replicas when the RM's view shows that they have rejoined. Active clients also retry failed connections to current members without waiting for another view.

Each replica preserves the M1 per-client counter state machine. It remembers the last reply for each client so retrying that client's latest request does not increment twice. Independent client counters converge after every surviving replica has processed the same requests. This design does not provide a general cross-client total order.

## Verify

```bash
python3 -m pytest -q
python3 scripts/m1_smoke.py
python3 scripts/m2_smoke.py
python3 scripts/m3_smoke.py
python3 scripts/m4_smoke.py
python3 scripts/m5_smoke.py
```

The tests need pytest installed; the smoke scripts and visual launcher use the Python standard library. Local loopback testing does not establish that the course's four-machine network setup works. See [design notes](docs/DESIGN.md), the [demo checklist](docs/DEMO.md), and the milestone-specific distributed deployment guides.

The M1 single-server configuration remains at `configs/local.toml`. Its client still sends automatically by default; the [M1 guide](docs/milestone-1-instructions.md) documents that setup.

## Project structure

```text
src/ft_system/     protocol, replicas, clients, LFDs, GFD, RM
configs/           M1-M5 local configs and distributed examples
scripts/           M1-M5 smoke tests, M2 visual launcher
tests/             unit and integration tests
docs/              milestone guides, design, and demo checklist
```
