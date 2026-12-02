# M5 四机自动恢复演示

[English](milestone-5-instructions.md) · [系统设计](m5-design.md) · [验证记录](m5-verification.md)

## 文件与环境准备

四台 Mac 连同一局域网，使用 `m5` 分支和 Python 3.11+。以下命令均在各机的仓库根目录运行。

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -e '.[dev]'
```

各机用 `networksetup -listallhardwareports` 找到演示用 Wi-Fi 或有线网卡的 `Device`，用它替换下面的 `en0`，查本机 IPv4。

```bash
ipconfig getifaddr en0
```

B/C/D 把各自的 IP 发给 A。A 按表填写 `configs/m5.active.distributed.toml` 和 `configs/m5.passive.distributed.toml` 中的 `advertised_host`。**A push 到 `m5`，B/C/D pull。**

| 电脑 | 运行的进程 | 填本机 IP 的配置节 | 入站 TCP 端口 |
| --- | --- | --- | --- |
| A（sacred） | RM、GFD、C1–C3 | `[rm]`、`[gfd]` | 7300、7200 |
| B | LFD1、S1 | `[server.S1]` | 5201、6201、8201 |
| C | LFD2、S2 | `[server.S2]` | 5202、6202、8202 |
| D | LFD3、S3 | `[server.S3]` | 5203、6203、8203 |

## 启动 Active

**A** 开两个终端，先启动 RM，再启动 GFD。两个窗口都应显示 `0 members`。

```bash
.venv/bin/python -m ft_system.rm.main --config configs/m5.active.distributed.toml
.venv/bin/python -m ft_system.gfd.main --config configs/m5.active.distributed.toml
```

**B/C/D** 可分别检查能否连到 A。把示例 IP 换成 A 的实际 IP。7300 对应 RM，7200 对应 GFD，两行都显示 `succeeded` 或 `open` 即可。

```bash
nc -vz 192.168.1.42 7300
nc -vz 192.168.1.42 7200
```

**先开三个 LFD。** B/C/D 分别在自己的终端执行本机对应的命令，顺序不限。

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

**A 展示初始状态。** RM 窗口有 `LFD1 registered`、`LFD2 registered` 和 `LFD3 registered`，GFD 也已登记三个 LFD。此时成员数保持 `0 members`，可以停在这里给 TA 看。

**再手动开三个 server。** B/C/D 保留 LFD 窗口，各开一个新终端，分别执行本机那一行。为了展示成员数从 0 逐个增加，可以等 A 看到上一个副本 ready 再启动下一个。

```bash
# B
.venv/bin/python -m ft_system.server.main --config configs/m5.active.distributed.toml --server-id S1 --log-file logs/m5-active/S1.log
# C
.venv/bin/python -m ft_system.server.main --config configs/m5.active.distributed.toml --server-id S2 --log-file logs/m5-active/S2.log
# D
.venv/bin/python -m ft_system.server.main --config configs/m5.active.distributed.toml --server-id S3 --log-file logs/m5-active/S3.log
```

**A** 确认 RM 显示 `ready: S1, S2, S3` 后，在三个独立终端分别启动 C1、C2、C3。

```bash
.venv/bin/python -m ft_system.client.main --config configs/m5.active.distributed.toml --client-id C1 --interval 0.2
.venv/bin/python -m ft_system.client.main --config configs/m5.active.distributed.toml --client-id C2 --interval 0.2
.venv/bin/python -m ft_system.client.main --config configs/m5.active.distributed.toml --client-id C3 --interval 0.2
```

### Active 演示

每轮在目标 **server 窗口**按 `Control+C`，或点红色关闭按钮并确认“终止”。保持 LFD 和客户端运行。**A** 在 RM 只剩两个成员时，给 TA 看 C1、C2、C3 各自收到的新回复。等 RM 再次显示 **`ready: S1, S2, S3`**，A 再通知开始下一轮。

第一次停的是亲手启动的进程。之后每次恢复，LFD 都在该机另开一个 Terminal 窗口。macOS 首次询问是否允许控制“终端”时，点**允许**。原窗口和恢复窗口都按事件类型显示颜色，同一份 `.log` 文件追加纯文本，方便搜索。

三个客户端都收到回复后开始。第一轮可任选副本，下面以 C 上的 S2 为例。

1. **C 停 S2。** LFD2 报告故障，GFD 更新成员。A 展示 RM 的 `asking LFD2 to ensure replica S2 is running`，C 展示自动弹出的 S2 窗口和 LFD2 打印的新 PID。
2. **C 在第一轮弹出的新窗口里再停一次 S2。** 看第二次弹出的窗口。S2 未就绪时先记录请求，收到 checkpoint 后补处理积压请求并恢复回复。日志中的 `installed checkpoint` 确认这次状态同步已完成。
3. **D 停另一个副本 S3。** D 展示 S3 自动重启并同步状态。A 确认三个副本都 ready。客户端对同一请求只采纳一个回复，其余副本的回复值一致，日志显示 `Discarded duplicate reply`。

## 启动 Passive

如果刚演示完 Active，先按 **三个客户端 → RM → 三个 LFD → 仍在运行的手动启动的 server → GFD** 的顺序停机。LFD 退出时会关闭它自动重启的副本。仍在原窗口运行的 server 由该机组员按 `Control+C` 关闭。

**A** 开两个终端，先启动 RM，再启动 GFD，每个终端执行一行。两个窗口都应显示 `0 members`。

```bash
.venv/bin/python -m ft_system.rm.main --config configs/m5.passive.distributed.toml
.venv/bin/python -m ft_system.gfd.main --config configs/m5.passive.distributed.toml
```

**B/C/D** 可分别检查到 A 的连接。把示例 IP 换成 A 的实际 IP。7300 对应 RM，7200 对应 GFD，两行都应显示 `succeeded` 或 `open`。

```bash
nc -vz 192.168.1.42 7300
nc -vz 192.168.1.42 7200
```

**先开三个 LFD。** B/C/D 分别在自己的终端执行本机的命令，顺序不限。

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

**A 展示初始状态。** 在 RM 窗口确认 `LFD1 registered`、`LFD2 registered` 和 `LFD3 registered`。GFD 也已登记三个 LFD。此时可以停在 `0 members` 给 TA 看。

**手动开三个 server，先开指定的初始主。** B/C/D 保留 LFD 窗口，各开一个新终端。初始主所在的组员先执行自己那一行，等 A 在 RM 确认它是主且 ready，再启动另外两个。例如选 S2 当主，就由 C 先开 S2，等 RM 显示 `ready: S2` 和 `primary: S2`，B 和 D 再开 S1 和 S3。

```bash
# B
.venv/bin/python -m ft_system.server.main --config configs/m5.passive.distributed.toml --server-id S1 --log-file logs/m5-passive/S1.log
# C
.venv/bin/python -m ft_system.server.main --config configs/m5.passive.distributed.toml --server-id S2 --log-file logs/m5-passive/S2.log
# D
.venv/bin/python -m ft_system.server.main --config configs/m5.passive.distributed.toml --server-id S3 --log-file logs/m5-passive/S3.log
```

**A** 确认 RM 显示 `ready: S1, S2, S3` 后，在三个独立终端分别启动 C1、C2、C3。

```bash
.venv/bin/python -m ft_system.client.main --config configs/m5.passive.distributed.toml --client-id C1 --interval 0.2
.venv/bin/python -m ft_system.client.main --config configs/m5.passive.distributed.toml --client-id C2 --interval 0.2
.venv/bin/python -m ft_system.client.main --config configs/m5.passive.distributed.toml --client-id C3 --interval 0.2
```

### Passive 演示

开始前，A 展示三个客户端各自收到的回复，初始主所在的组员展示它向两个 backup 发送 checkpoint。每轮都在目标 **server 窗口**按 `Control+C`，保持 LFD 和客户端运行。RM 只剩两个成员时，A 展示三个客户端各自收到的新回复。等 RM 再次显示 `ready: S1, S2, S3`，再开始下一轮。

1. **停初始主。** A 在 RM 窗口指出谁接任，在三个客户端展示 `primary changed` 和后续回复。新主继续发 checkpoint。原主所在的组员在自动弹出的窗口展示 `role = backup` 和 `installed checkpoint`。
2. **再停刚恢复的同一个副本。** 在第一轮弹出的新窗口里按 `Control+C`。当前主继续回复客户端并给剩下的 backup 发 checkpoint。刚停的副本会再次自动恢复为 backup。
3. **停另一个 backup。** A 根据 RM 的当前主，从两个 backup 中选出前两轮没停过的那个。该机组员展示新窗口中的 `installed checkpoint`，A 确认三个副本都已 ready。

例如，若初始主是 S2、S1 接任，三轮依次是 **C 停 S2 → C 停新窗口里的 S2 → D 停 S3**。演示结束后，按「启动 Passive」开头的顺序停机。

### Passive 的一致性与延迟

默认每秒发一次 checkpoint。当前所有 backup（至少一个）安装了包含本次请求的 checkpoint 并确认后，主副本才回复成功。这样切主后能保住已确认的更新，代价是回复要等 checkpoint。

三个客户端持续循环，切主时用原请求号自动重试。验收时看两个成员期间的成功回复，以及切主前后每个客户端的计数是否都满足 `request_num N` 对应 `client_value = N`。[实测记录](m5-passive-commit-verification.md)

## 排错与本机自测

| 现象 | 看哪里 |
| --- | --- |
| `nc` 显示 `Connection refused` 或 `timed out` | 拒绝连接时查 A 上对应的 RM/GFD。超时时核对 A 的 IP、局域网和防火墙。 |
| 已加入过的副本退出后，没有弹出新窗口 | 看 GFD 是否移除了该副本、RM 是否打印 `asking LFD…`、对应 LFD 是否报告启动错误。在本机“系统设置 → 隐私与安全性 → 自动化”允许启动 LFD 的应用控制“终端”。 |
| 三个成员但没全 ready | 查新副本的 `installed checkpoint`、发送方日志及 checkpoint 端口（8201–8203）。 |
| Passive 有心跳但回复一直等 | 查当前 backup 是否安装 checkpoint 并回 ACK。 |

无图形桌面时设 `[recovery].mac_terminal = false`。首次在 S2 的前台终端按 `Control+C`。自动重启后，在 C 用 `tail -F logs/m5-active/S2.log` 查看输出，用 `kill -KILL "$(cat logs/m5-active/S2.pid)"` 停掉新进程。`.pid` 文件由 LFD 在自动重启时创建。

本机自测可跑 pytest 和 smoke。Smoke 日志保存在 `logs/m5-smoke/`。

```bash
.venv/bin/python -m pytest -q
.venv/bin/python scripts/m5_smoke.py
.venv/bin/python scripts/m5_smoke.py --demo-timing
```

在已登录桌面的 Mac 上可单独测真实 Terminal 窗口。手动验证红色关闭按钮时，把环境变量设为 `M5_TEST_TERMINAL=confirm-close`。

```bash
M5_TEST_TERMINAL=1 .venv/bin/python -m pytest -q tests/integration/test_m5_mac_terminal.py
```
