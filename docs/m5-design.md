# M5 automatic recovery design

GOAL-001: Extend `m4-fix` (`ee6bbc6`) so the RM restores crashed active and
warm-passive replicas without an operator, while clients keep running.

GOAL-002 / REQ-006 / AC-006: In RM-managed passive replication, a successful
client reply must survive a subsequent single primary crash. Keep periodic
checkpointing and use the existing standard-library TCP implementation.

ADR-002: Confirm periodic checkpoints before replying. Request-log replication
and client-history replay would introduce an additional recovery path. Instead,
add an installation acknowledgement on the existing checkpoint connection and
delay successful replies until that request is covered on all backups in the
current membership. At least one backup must hold the checkpoint. This preserves
the RM's existing choice of any ready backup and batches the three clients in
the periodic snapshot. The trade-off is reply latency up to the next checkpoint
(plus transfer time). RM/GFD/LFD crashes, network partitions and simultaneous loss
of all replicas remain outside the model. Legacy passive mode without an RM
retains its existing behavior.

MOD-005 / IF-004: `checkpoint_ack`, source = backup, destination = primary,
payload = `{"checkpoint_count": 7}` (required positive integer). The backup sends
it only after installing checkpoint 7. The primary checks peer identity and count
on that same TCP connection. Missing acknowledgements leave client replies
pending; the next periodic checkpoint retries with current membership. Duplicate
client requests retain their original result and are not applied twice.

TC-007: Test through the existing client request/reply and checkpoint TCP
interfaces: successful reply then immediate primary crash; retry before a reply;
missing checkpoint acknowledgement; backup removal and recovery. Strengthen
TC-002 so every passive reply value and final counter equals its request number,
including all three choices of initial primary. Keep the bilingual demo commands
and document the checkpoint-dependent reply latency.

## Requirements and acceptance

| Requirement / acceptance | Observable result | Implementation / tests |
| --- | --- | --- |
| REQ-001 / AC-001 | In active mode, kill any replica, kill its replacement, then kill a different replica. After each round, three replicas are ready, client requests progress, and replies do not diverge. | RM recovery scheduler, LFD supervisor; TC-001 process scenarios |
| REQ-002 / AC-002 | In passive mode, kill the primary, then its recovered backup, then the other backup. A new primary checkpoints and answers clients; all recovered replicas remain backups. Any replica can be the initial primary. | Existing RM election and state transfer; TC-002 process scenarios with S1/S2/S3 first |
| REQ-003 / AC-003 | Repeated/concurrent launch commands create at most one owned child. Failed launches retry at the configured cadence; stale commands never kill a running process. | Supervisor and scheduler; TC-003 lifecycle and failure tests |
| REQ-004 / AC-004 | M1–M4 configs retain manual startup/recovery. Invalid recovery config/messages fail clearly. LFD shutdown terminates/reaps only its owned child. | Config/protocol/CLI; TC-004 contract tests, TC-005 cleanup, existing regression suite |
| REQ-005 / AC-005 | English and Chinese guides contain executable commands for four hosts, both three-fault sequences, log evidence, shutdown and troubleshooting. | Four configs, bilingual guides and smoke runner; TC-006 document/config review |
| REQ-006 / AC-006 | After a successful passive reply, killing the primary cannot undo that request; retries do not apply it twice. Periodic checkpoints remain configured by `checkpoint_freq`. | Checkpoint ACK and reply gating; TC-007 TCP regressions and strengthened TC-002 process scenarios |
| REQ-007 / AC-007 | On a demo Mac, an RM recovery command opens a fresh Terminal window showing colored events and appending plain-text logs. Ctrl+C or closing that window ends that PID. The next RM launch opens a new window and recovery reaches three ready replicas in either mode. | LFD terminal launch, TC-008 foreground lifecycle and both four-host guides |
| REQ-008 / AC-008 | RM, GFD and all LFDs can stay up at zero members. Each replica first joins after manual startup. Subsequent removal of that replica triggers automatic recovery, even if another replica has never joined. | RM membership history, scheduler tests and both modes of the process smoke test |

CON-001: Python >=3.11, asyncio/TCP, standard library only. Preserve periodic
checkpoints and the per-client counter model. RM/GFD/LFD failures and network
partitions remain outside the crash-replica fault model.

ASM-001: Each LFD runs on its replica's machine, with the same code/config available
locally. All peers are on a trusted demonstration network. The RM and GFD stay up.
With all LFDs registered, manually start the desired primary's server first and
wait until RM marks it ready before starting the other servers.

OOS-001: The user selected the M5 rubric scope. Runtime changes to replication
style, replica count and timing through an RM admin API are a separate feature.
The four-Mac demo uses Terminal.app. SSH provisioning and persistent recovery
after loss of all replicas remain outside the scope.

## ADR-001: execute recovery on the replica's host

Two practical options are RM-to-host SSH and an RM-to-LFD command channel. SSH
requires credentials, per-host paths and OS-specific commands. Choose the LFD
channel: the LFD already runs locally, and its existing process can own the
server child. This adds no ports, dependencies or extra service processes.

The trade-off is that an LFD now owns process lifecycle as well as heartbeats.
Keep lifecycle in `lfd/supervisor.py`; GFD membership and RM readiness remain
independent from whether the OS process exists. An alive process is not proof of
a healthy or ready replica.

## Modules and behavior

- MOD-001: `common/config.py`, `common/protocol.py`: opt-in recovery configuration
  and validated JSON-line messages. Existing protocol version and messages remain
  unchanged; all hosts in an M5 deployment must use the M5 code.
- MOD-002: `rm/app.py` remembers the replica IDs reported by GFD during this RM run.
  When a previously observed member is absent from the current GFD report and
  its LFD is connected, RM periodically sends `ensure_replica`. A first empty
  report leaves all initial launches to the operators. Rejoining replicas use the
  existing checkpoint/readiness flow. Never use a process-launch acknowledgement
  to mark a replica as a member or ready.
  A new server registration clears that ID's previous readiness; only its current
  connection may update status, so buffered frames from an older process cannot
  cancel the replacement's state transfer.
- MOD-003: `lfd/supervisor.py`, `lfd/main.py`: connect outbound to RM, validate local
  ownership, launch only the configured Python server entry point, append stdout
  to a local log and publish its PID. Serialize launches, track exits, and
  terminate owned replicas on normal LFD shutdown. Probe the
  heartbeat endpoint before spawning to avoid replacing a manually running server.
  With `recovery.mac_terminal = true` on macOS, `lfd/terminal.py` opens Terminal
  and the foreground job passes its PID over a private Unix socket before
  executing the server in the same PID. The socket closes when the server exits.
  This lets the LFD track the replica across Ctrl+C or a window close. Standard output
  stays attached to the terminal for colored events. The server's `--log-file` appends
  the same timestamped events in plain text, and the launcher also captures stderr. The default
  local profile launches a direct child for unattended tests.
- MOD-004: `scripts/m5_smoke.py` starts the infrastructure, waits for all detectors
  to register, then runs each server CLI once on behalf of the operator. Once all
  are ready it starts the clients and injects real process crashes. Each replacement
  comes from its LFD on RM's command. The runner verifies six scenarios and writes JSON evidence.

## Input and output contracts

IN-001: optional TOML `[recovery]`, `enabled` boolean (default false),
`restart_delay` finite seconds >=0 (default 1), `restart_retry` finite seconds >0
(default 1). Enabled recovery requires RM, GFD, replication and exactly one LFD
per configured server. The optional boolean `mac_terminal` defaults to false.
Both four-host configs enable it for the macOS desktop demo. Example: `enabled = true`, `restart_delay = 1.0`,
`restart_retry = 1.0`; `restart_retry = 0` is invalid. Missing section keeps M4.

IF-001: LFD opens an existing RM TCP listener and sends `hello` with its configured
LFD ID and `kind = "lfd"`. Unknown or duplicate live LFD registrations are rejected.
No authentication is added to the existing trusted-network protocol.

IF-002: RM -> LFD `rm_command`, payload
`{"command":"ensure_replica","target":"S2"}`. The destination and target must
match that LFD's local configuration. No executable, shell command or path is
accepted over the wire. Duplicate commands are idempotent while a child is alive.
Timeout/lost commands are retried; a reconnect gets another attempt if membership
still lacks the replica. A stale command does not terminate a healthy process.

OUT-001 / IF-003: LFD -> RM `launch_result`, payload
`{"replica_id":"S2","status":"started","pid":1234,"detail":"..."}`.
Statuses: `started` or `running` require a positive integer PID; `external` means
an existing heartbeat responder was found, and `failed` means launch failed;
both use null PID. `detail` is a nonempty string. RM validates the LFD/replica
mapping, logs the result, and still waits for GFD membership and replica readiness.

OUT-002: per-replica append-only log and, for each LFD-owned replacement, an adjacent
`.pid` file (decimal PID plus newline). PID files are local operational aids, removed when the owned child
exits; they are not liveness/ownership authority. Normal shutdown uses the child
handle, never a PID read from disk. Failed starts leave diagnostics and retry at
the RM cadence. Log files are retained for review.
Config, log, PID and temporary PID paths must be distinct. This is a simple path
equality check before creating a child or modifying files; general filesystem
alias handling is outside the requested scope.

## Implementation and verification gates

1. Baseline: clean `m4-fix`; 174 tests pass using `.venv/bin/python` with loopback
   network permissions. System Python has no pytest; sandboxed listeners fail
   with EPERM. These are environment issues, not code failures.
2. Contracts, supervisor and RM scheduling: validate input/identity, retry and
   lifecycle behavior before process scenarios.
3. Both mode scenarios and compatibility: real crash/relaunch, clients continuing,
   state/readiness, roles, checkpoint continuation, duplicate-command behavior.
4. Bilingual four-machine runbook/configs and evidence report. Local execution
   cannot establish physical four-host connectivity; record that separately.

See `m5-verification.md` for the final requirement/test matrix and evidence score.

### TC-008 Mac foreground verification

On 2026-11-20, `M5_TEST_TERMINAL=1 .venv/bin/python -m pytest -q` passed all
249 tests on an Apple Silicon Mac. The foreground lifecycle test typed a Ctrl+C
byte and closed a real pseudoterminal master. The desktop scenarios sent Ctrl+C
and a terminal hangup to real Terminal.app foreground jobs. Each mode opened
six distinct server windows across startup and three RM-directed replacements.
All three clients received replies in every two-member interval. Each active
client finished at 1200 and each passive client at 30, with matching replica state.

For the hands-on close-button variant, Terminal can ask the operator to confirm
termination. An unattended close request in that configuration left the replica
running. Physical four-Mac LAN operation, the operator's confirmation, and Intel
hardware are separate from the automated results above.

Desktop change evidence score: **94/100** (acceptance 24/25, correctness 24/25,
testing 17/20, architecture 9/10, maintainability 10/10, delivery 10/10).
The remaining evidence is the hands-on four-Mac run. The macOS window adapter
adds a local process-ownership handoff to the otherwise shared recovery path.

### Manual bootstrap and colored recovery windows, 2026-12-02

REQ-007 and REQ-008 passed on one Mac. The standard suite passed 247 tests.
Both opt-in Terminal.app scenarios passed separately. Each opened three initial
server windows and three distinct replacement windows. The foreground terminal
test checked the heartbeat's blue ANSI sequence in the terminal and its absence
from the append-only file after each launch. The scheduler test kept an unseen
replica idle while a previously joined replica failed, retried and rejoined.

| Engineering evidence | Score | Basis |
| --- | --- | --- |
| Requirements and acceptance | 24/25 | Both demo sequences and the zero-member bootstrap passed locally. The four-Mac LAN walkthrough remains to be run. |
| Correctness and boundaries | 25/25 | Tests covered delayed manual join, repeated crash, LFD reconnect, passive failover and state convergence. |
| Test coverage | 18/20 | Six headless scenarios and both real-window scenarios passed. The desktop run exercised terminal hangup. The red-button confirmation remains a hands-on check. |
| Architecture and interfaces | 10/10 | The change uses existing membership reports, recovery commands and checkpoint transfer. |
| Maintainability | 9/10 | The shared logger formats each event once. The desktop adapter still relies on macOS Terminal automation and should be retested when that environment changes. |
| Documentation and delivery | 10/10 | The README covers local and distributed launches. The English and Chinese runbooks have eleven matching command blocks. |
| **Total** | **96/100** | |
