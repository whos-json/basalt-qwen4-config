# basalt-qwen4-config

Tuned [Basalt](https://github.com/jesdga95/basalt) server config and helper scripts for
**Qwen4-35B-A3B (Unbound v1.2 NVFP4 pack)** on a dual-RTX-5080 box.

## Hardware

2x RTX 5080 (250 W cap, peer-paired), Ryzen 9 7950X, 64 GB DDR5, Windows 11.
Full narrative and live captures: [docs/benchmarks/dual-5080-qwen4-35b-a3b.md](docs/benchmarks/dual-5080-qwen4-35b-a3b.md).

## Live config (`basalt_config.json`)

| knob | value | why |
|---|---|---|
| `model` | `Qwen4-35B-A3B-Unbound-NVFP4.basalt` | Unbound v1.2 pack — the only pack this repo serves |
| `gpu` / `gpu-mode` | `"1,0"` / `peer` | both cards, peer transport |
| `peer-reserve-mib` | 600 | left headroom on the peer card |
| `kv` | `int8` | halves KV vs fp16 at this quality level |
| `max-context` | 131072 | 128K; the pack supports 256K but 128K is the served ceiling |
| `max-running` | 4 | batch slots |
| `ple-io` | `ram` | PLE table in system RAM |
| `vision` | `dynamic` | |
| `pool-workers` | 4 | best of the decode sweep (below) |
| `ram-reserve-mib` | 8192 | 8 GiB OS floor — reserve for OS + desktop (raised from 6144, 2026-12-10) |
| `checkpoint-pool-mib` | 4096 | |
| `server` | `127.0.0.1:8080` | OpenAI/Anthropic-compatible |

`basalt_config.unbound.json` is the pack as shipped (256K context, 2048 MiB peer reserve,
8192 MiB RAM reserve) — the starting point `basalt-use-unbound.bat` restores from.

## Decode-knob sweep (2026-12-10, seed 1, one run per variant)

| variant | conv t/s | struct t/s | prose t/s |
|---|---|---|---|
| **spec 8, pool 4 (shipped)** | **223** | **521** | **200** |
| spec 6, pool 4 | 201 | 521 | 201 |
| spec 4, pool 4 | 214 | 484 | 188 |
| spec 8, pool 16 | 208 | 470 | 159 |

spec 8 / pool 4 wins or ties everywhere; 16 pool workers contend, spec 4 trades struct
throughput for accept rate. Shipped knobs are the sweep winner.

## Files

| file | role |
|---|---|
| `basalt_config.json` | live config the server runs on |
| `basalt_config.unbound.json` | Unbound pack as shipped (restore source) |
| `basalt-use-unbound.bat` | copy the pack over the live config, then restart |
| `basalt-start.bat` | idempotent starter — no-ops if port 8080 is already listening |
| `basalt-stop.bat` | kills the serve process tree |
| `restart.bat` / `restart.ps1` | stop + relaunch in a fresh window; waits for health |
| `start.bat` / `start.ps1` | launch the server with CUDA 13 DLLs from the venv on PATH |
| `guard-start.ps1` | blocks manual starts while a bench or server is already up |
| `basalt-watchdog.ps1` | per-minute keepalive: restarts the server when down, never during a bench |
| `basalt-watchdog-hidden.vbs` | windowless launcher for the watchdog (no console flash per tick) |
| `research-moe-opt-2026-12-10.md` | MoE optimization notes behind the pack choices |
| `docs/benchmarks/dual-5080-qwen4-35b-a3b.md` | full benchmark narrative, charts, raw evidence |

## Usage

The scripts assume a Basalt checkout root (`bin\basalt.exe`, `.venv\` next to them).
Copy this repo's contents into your Basalt folder (or run them from there).

```bat
basalt-use-unbound.bat   rem switch to the Unbound pack and restart
basalt-start.bat         rem start if not already up
basalt-stop.bat          rem stop
restart.bat              rem restart on the current config
```

Watchdog: create a scheduled task that runs
`wscript.exe "C:\path\to\basalt-watchdog-hidden.vbs"` every minute. It skips ticks while a
bench is active and logs to `%LOCALAPPDATA%\basalt-automation\watchdog.log`.