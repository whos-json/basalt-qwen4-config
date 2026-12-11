# basalt-qwen4-config

The tuned [Basalt](https://github.com/jesdga95/basalt) server config for
**Qwen4-35B-A3B (Unbound v1.2 NVFP4 pack)** on a dual-RTX-5080 box. One file: `basalt_config.json`.

## Hardware

2x RTX 5080 16 GB (peer-paired, 250 W cap each, Gen4 x8 per card), Ryzen 9 7950X,
64 GB DDR5, Windows 11. The full benchmark narrative, helper scripts (start/stop/restart,
watchdog) and the MoE research notes live in the Basalt checkout:
`docs/benchmarks/dual-5080-qwen4-35b-a3b.md` there.

## The config

| knob | value | why |
|---|---|---|
| `model` | `Qwen4-35B-A3B-Unbound-NVFP4.basalt` | Unbound v1.2 pack; all 10,240 experts stay resident across the two cards |
| `gpu` / `gpu-mode` | `"0,1"` / `peer` | both cards, peer transport; GPU 0 is the main card |
| `peer-reserve-mib` | 1500 | headroom on the peer card beside its experts and prompt buffers (both cards drive displays) |
| `kv` | `int8` | halves KV vs fp16 at no quality cost; nvfp4 measured a wash here (below) |
| `max-context` | 196608 | served ceiling |
| `max-running` | 4 | batch slots |
| `drafter` | `mtp` | A/B winner over DFlash 2 on this rig (below); drafting never changes output |
| `mtp-window` | 0 | the drafter attends to every cell |
| `ple-io` | `ram` | PLE table locked in system RAM |
| `vision` | `dynamic` | image encoder borrows cache slots, holds no VRAM between images |
| `pool-workers` | 8 | CPU expert-pool workers |
| `prefill` | 8192 | prompt chunk size |
| `adapt-every` / `adapt-swaps` / `adapt-decay` | 64 / 256 / 0.7 | adaptive tier cadence (basalt-probe candidates) |
| `presence-penalty` / `repetition-penalty` / `penalty-last-n` | 0.3 / 1.05 / 128 | sampling defaults |
| `grammar` | false | |
| `ram-reserve-mib` | 8192 | 8 GiB OS floor |
| `checkpoint-pool-mib` | 4096 | page-locked conversation checkpoints |
| `server` | `127.0.0.1:8080` | OpenAI/Anthropic-compatible |

## What the A/Bs measured (this rig, ABBA order, seed 1, 2 reps each)

Drafter, 2026-12-11, live engine args — MTP wins chat and prose; struct within run noise:

| test | dflash2 tok/s | mtp tok/s | delta |
|---|---:|---:|---:|
| conv | 227.9 | 241.7 | +6.0% |
| struct | 471.4 | 461.5 | -2.1% |
| prose | 183.4 | 209.3 | +14.1% |

KV format, 2026-12-11, mtp drafter — nvfp4 a wash; int8 kept (no KLD cost, memory not binding):

| test | int8 tok/s | nvfp4 tok/s | delta |
|---|---:|---:|---:|
| conv | 241.6 | 243.0 | +0.6% |
| struct | 447.3 | 463.3 | +3.6% |
| prose | 201.8 | 204.3 | +1.2% |

Both runs at the 250 W power cap stated above; expert placement identical across arms.

## Usage

Copy `basalt_config.json` into the Basalt checkout root and run:

```bat
bin\basalt.exe serve --config basalt_config.json
```

Paths inside the config are absolute for this machine (`C:/Users/jus/...`); adjust `model`
and `expert-profile-save` if the pack or profile lives elsewhere.
