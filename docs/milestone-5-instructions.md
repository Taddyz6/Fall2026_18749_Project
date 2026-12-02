# M5 automatic recovery on four Macs

[中文版](milestone-5-instructions_zh.md) · [System design](m5-design.md) · [Verification](m5-verification.md)

## Files and setup

Connect all four Macs to the same LAN and use the `m5` branch with Python 3.11+. Run the commands from each Mac's repository root.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -e '.[dev]'
```

On each Mac, run `networksetup -listallhardwareports` and find the `Device` for the demo Wi-Fi or Ethernet adapter. Use that device in place of `en0` to get its IPv4 address.

```bash
ipconfig getifaddr en0
```

B, C and D send their IPs to A. A sets `advertised_host` in `configs/m5.active.distributed.toml` and `configs/m5.passive.distributed.toml` using the table. **A pushes to `m5`, then B, C and D pull.**

| Mac | Processes | Sections that use this Mac's IP | Inbound TCP ports |
| --- | --- | --- | --- |
| A (sacred) | RM, GFD, C1–C3 | `[rm]`, `[gfd]` | 7300, 7200 |
| B | LFD1, S1 | `[server.S1]` | 5201, 6201, 8201 |
| C | LFD2, S2 | `[server.S2]` | 5202, 6202, 8202 |
| D | LFD3, S3 | `[server.S3]` | 5203, 6203, 8203 |

## Start the active demo

**A** starts RM first, then GFD, in separate terminals. Both should show `0 members`.

```bash
.venv/bin/python -m ft_system.rm.main --config configs/m5.active.distributed.toml
.venv/bin/python -m ft_system.gfd.main --config configs/m5.active.distributed.toml
```

**B, C and D** can each check connectivity to A. Replace the example IP with A's actual IP. Port 7300 is RM and 7200 is GFD. Both commands should report `succeeded` or `open`.

```bash
nc -vz 192.168.1.42 7300
nc -vz 192.168.1.42 7200
```

**Start all three LFDs.** B, C and D each run their own command in a Terminal window, in any order.

```bash
# B
.venv/bin/python -m ft_system.lfd.main \
  --config configs/m5.active.distributed.toml \
  --lfd-id LFD1 --replica-log logs/m5-active/S1.log
```

```bash
# C
.venv/bin/python -m ft_system.lfd.main \
  --config configs/m5.active.distributed.toml \
  --lfd-id LFD2 --replica-log logs/m5-active/S2.log
```

```bash
# D
.venv/bin/python -m ft_system.lfd.main \
  --config configs/m5.active.distributed.toml \
  --lfd-id LFD3 --replica-log logs/m5-active/S3.log
```

**A shows the clean bootstrap.** Look for `LFD1 registered`, `LFD2 registered` and `LFD3 registered` on RM and all three registrations on GFD. Membership stays at `0 members` while you show the TA.

**Start the three servers by hand.** Leave the LFDs running. B, C and D each open a second Terminal and run their own line. To show membership growing one replica at a time, wait for RM to mark each replica ready before starting the next.

```bash
# B
.venv/bin/python -m ft_system.server.main --config configs/m5.active.distributed.toml --server-id S1 --log-file logs/m5-active/S1.log
# C
.venv/bin/python -m ft_system.server.main --config configs/m5.active.distributed.toml --server-id S2 --log-file logs/m5-active/S2.log
# D
.venv/bin/python -m ft_system.server.main --config configs/m5.active.distributed.toml --server-id S3 --log-file logs/m5-active/S3.log
```

Once RM shows `ready: S1, S2, S3`, start C1, C2 and C3 in three separate terminals on A.

```bash
.venv/bin/python -m ft_system.client.main --config configs/m5.active.distributed.toml --client-id C1 --interval 0.2
.venv/bin/python -m ft_system.client.main --config configs/m5.active.distributed.toml --client-id C2 --interval 0.2
.venv/bin/python -m ft_system.client.main --config configs/m5.active.distributed.toml --client-id C3 --interval 0.2
```

### Active demo

In each round, press `Control+C` in the target **server window**, or click its red close button and confirm **Terminate**. Keep the LFDs and clients running. While RM shows two members, **A** shows the TA a fresh reply in each of C1, C2 and C3. A calls the next round only when RM again shows **`ready: S1, S2, S3`**.

The first fault stops the server you started by hand. Each recovery opens a new Terminal window on the same Mac. Choose **Allow** if macOS asks for permission to control Terminal. Both the original and replacement windows show colored events, and the same log file accumulates plain-text copies.

Start once all three clients have received replies. The TA can choose any replica for the first round. This example starts with S2 on C.

1. **C stops S2.** LFD2 detects the failure and GFD updates membership. A shows RM's `asking LFD2 to ensure replica S2 is running`. C shows the new S2 window that opens automatically and the new PID in LFD2's log.
2. **C stops S2 again in the new window from round one.** Watch the next replacement log requests while unready. On receipt of a checkpoint it replays outstanding requests and resumes replies. The `installed checkpoint` line confirms the state transfer completed.
3. **D stops a different replica, S3.** D shows S3 restarting automatically and recovering its state. A confirms all three replicas are ready. Each client delivers one reply per request. The other replicas return the same value and the client logs `Discarded duplicate reply`.

## Start the passive demo

If Active is running, stop the three clients first, then RM, then the three LFDs. Each LFD stops the replacement it owns. Press `Control+C` in any original server window still running, then stop GFD.

**A** opens two terminals. Start RM first, then GFD, running one line in each terminal. Both should show `0 members`.

```bash
.venv/bin/python -m ft_system.rm.main --config configs/m5.passive.distributed.toml
.venv/bin/python -m ft_system.gfd.main --config configs/m5.passive.distributed.toml
```

**B, C and D** can each check connectivity to A. Replace the example IP with A's actual IP. Port 7300 is RM and 7200 is GFD. Both commands should report `succeeded` or `open`.

```bash
nc -vz 192.168.1.42 7300
nc -vz 192.168.1.42 7200
```

**Start all three LFDs.** B, C and D each run their own command in a Terminal window, in any order.

```bash
# B
.venv/bin/python -m ft_system.lfd.main \
  --config configs/m5.passive.distributed.toml \
  --lfd-id LFD1 --replica-log logs/m5-passive/S1.log
```

```bash
# C
.venv/bin/python -m ft_system.lfd.main \
  --config configs/m5.passive.distributed.toml \
  --lfd-id LFD2 --replica-log logs/m5-passive/S2.log
```

```bash
# D
.venv/bin/python -m ft_system.lfd.main \
  --config configs/m5.passive.distributed.toml \
  --lfd-id LFD3 --replica-log logs/m5-passive/S3.log
```

**A shows the initial state.** Check for `LFD1 registered`, `LFD2 registered` and `LFD3 registered` on RM and all three registrations on GFD. You can pause here to show the TA `0 members`.

**Start the chosen primary's server first.** Leave the LFDs running and open a second terminal on B, C and D. Wait until RM shows that the chosen replica is primary and ready before starting the other two. For example, if the TA chooses S2, C runs the S2 command first. Once A sees `ready: S2` and `primary: S2`, B and D start S1 and S3.

```bash
# B
.venv/bin/python -m ft_system.server.main --config configs/m5.passive.distributed.toml --server-id S1 --log-file logs/m5-passive/S1.log
# C
.venv/bin/python -m ft_system.server.main --config configs/m5.passive.distributed.toml --server-id S2 --log-file logs/m5-passive/S2.log
# D
.venv/bin/python -m ft_system.server.main --config configs/m5.passive.distributed.toml --server-id S3 --log-file logs/m5-passive/S3.log
```

Once RM shows `ready: S1, S2, S3`, **A** starts C1, C2 and C3 in three separate terminals.

```bash
.venv/bin/python -m ft_system.client.main --config configs/m5.passive.distributed.toml --client-id C1 --interval 0.2
.venv/bin/python -m ft_system.client.main --config configs/m5.passive.distributed.toml --client-id C2 --interval 0.2
.venv/bin/python -m ft_system.client.main --config configs/m5.passive.distributed.toml --client-id C3 --interval 0.2
```

### Passive demo

Before the first round, A shows a reply in each client window, and the operator on the initial primary shows it sending checkpoints to both backups. In each round, press `Control+C` in the target **server window** and keep the LFDs and clients running. While RM shows two members, A shows a fresh reply in each client. Wait for RM to show `ready: S1, S2, S3` again before starting the next round.

1. **Stop the initial primary.** A identifies the new primary in RM and shows `primary changed` followed by replies in all three clients. The new primary continues sending checkpoints. On the original primary's Mac, show `role = backup` and `installed checkpoint` in the replacement window.
2. **Stop that same replica again.** Press `Control+C` in the window that opened in round one. The current primary keeps replying and sending checkpoints to the remaining backup. The stopped replica returns as a backup again.
3. **Stop the other backup.** A checks the current primary in RM and picks the backup that was still running throughout the first two rounds. Its operator shows `installed checkpoint` in the replacement window. A confirms all three replicas are ready.

For example, if S2 is the initial primary and S1 takes over, the three stops are **S2 on C → the new S2 window on C → S3 on D**. After the demo, follow the shutdown order at the start of the passive section.

### Passive consistency and latency

The default checkpoint period is one second. The primary sends a successful reply only after every current backup (at least one) installs and acknowledges a checkpoint containing the request. Waiting adds latency and preserves acknowledged updates across a primary crash.

All three clients keep looping and retry the same request number on failover. Show successful replies during each two-member interval and check that each client's `request_num N` yields `client_value = N` before and after the switch. [Measured results](m5-passive-commit-verification.md)

## Troubleshooting and local tests

| Symptom | What to check |
| --- | --- |
| `nc` reports `Connection refused` or `timed out` | For a refusal, check the corresponding RM or GFD on A. For a timeout, check A's IP, the LAN and the firewall. |
| A previously joined replica exits but no replacement window opens | Check the GFD removal, RM's `asking LFD…` line and the local LFD launch result. In System Settings → Privacy & Security → Automation, allow the launching app to control Terminal. |
| Three members but fewer than three ready | Check the replacement's `installed checkpoint`, the sender's logs and checkpoint ports 8201–8203. |
| Passive heartbeats continue but replies wait | Check that the current backups installed the checkpoint and sent their ACKs. |

For a headless run, set `[recovery].mac_terminal = false`. First press `Control+C` in S2's foreground terminal. After automatic recovery, `tail -F logs/m5-active/S2.log` on C follows its output and `kill -KILL "$(cat logs/m5-active/S2.pid)"` stops the replacement. The LFD creates the PID file when it launches a replacement.

Run pytest and the smoke demo locally. Smoke logs go to `logs/m5-smoke/`.

```bash
.venv/bin/python -m pytest -q
.venv/bin/python scripts/m5_smoke.py
.venv/bin/python scripts/m5_smoke.py --demo-timing
```

On a Mac with a desktop session, run the real Terminal window test. To confirm the red close button by hand, use `M5_TEST_TERMINAL=confirm-close`.

```bash
M5_TEST_TERMINAL=1 .venv/bin/python -m pytest -q tests/integration/test_m5_mac_terminal.py
```
