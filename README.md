# basalt-qwen4-config

The tuned [Basalt](https://github.com/jesdga95/basalt) server config for
**Qwen4-35B-A3B (Unbound v1.2 NVFP4 pack)** on a dual-RTX-5080 box, explained against the
engine's stock v0.7.3 defaults. One file: `basalt_config.json`.

## Hardware

2x RTX 5080 16 GB (peer-paired, 250 W cap each, Gen4 x8 per card), Ryzen 9 7950X,
64 GB DDR5, Windows 11. The benchmark narrative, helper scripts (start/stop/restart,
watchdog) and the MoE research notes live in the Basalt checkout:
`docs/benchmarks/dual-5080-qwen4-35b-a3b.md` there.

## Stock 0.7.3 vs this config

A bare `bin/basalt serve PACK` on 0.7.3 runs one card (GPU 0; a start warning names the
rest), fp16 KV, an 8K context, one slot, DFlash 2 drafting, PLE rows read from the SSD,
vision off, and the adaptive tier rounding every window with 96 swaps at 0.85 decay.
Every deviation below is measured or forced by this machine; the evidence column says which.

| knob | stock 0.7.3 | this config | why / evidence |
|---|---|---|---|
| `gpu`, `gpu-mode` | GPU 0 alone | `"0,1"`, `peer` | the second card holds and computes experts; all 10,240 stay resident instead of spilling to a RAM tier |
| `kv` | `fp16` | `int8` | halves KV VRAM at no quality cost (the docs' recommendation for this model); community rigs also measure int8 faster than fp16 |
| `max-context` | 8192 | 196608 | real chats here run ~130K-token prompts; an 8K ceiling is unusable |
| `max-running` | 1 | 4 | concurrent slots for agent traffic |
| `drafter` | `dflash2` (default beside a peer too) | `mtp` | A/B below: +6.0% conv, +14.1% prose, struct within noise |
| `spec` | 8 | 8 | kept; the 12-10 sweep had spec 8 at or above 6 and 4 on chat/prose |
| `mtp-window` | 32768 | 0 | the drafter attends to every cell; set together with the pack |
| `ple-io` | `direct` (SSD reads) | `ram` | locks the PLE table in RAM for faster row reads; 64 GB makes the cost free |
| `vision` | off | `dynamic` | images; the encoder borrows cache slots and holds no VRAM between images |
| `pool-workers` | auto (15 on this CPU) | 8 | the 12-10 sweep: 16 workers contended (prose 159 vs 200 tok/s); 8 for the dual-card live config |
| `peer-reserve-mib` | 600 | 1500 | both cards drive displays; the peer needs headroom beside its experts and prompt buffers |
| `ram-reserve-mib` | 2048 | 8192 | an 8 GiB floor for OS + desktop beside the resident expert tier |
| `checkpoint-pool-mib` | 4096 | 4096 | kept at the default |
| `adapt-every` / `adapt-swaps` / `adapt-decay` | 1 / 96 / 0.85 | 64 / 256 / 0.7 | basalt-probe candidates; fewer, larger rounds cost less link traffic |
| `prefill` | `auto` | 8192 | explicit prompt chunk size |
| `expert-profile-save` | off | learned profile path | a continuing workload starts from its saved expert placement |
| `presence-penalty` / `repetition-penalty` / `penalty-last-n` | model defaults (none) | 0.3 / 1.05 / 128 | chat-quality sampling choices, not speed knobs |
| `grammar` | on | false in the file | the server still launches the engine with grammar on, so behaviour is unchanged either way |

## A/B evidence (this rig, ABBA order, seed 1, 2 reps each)

Both rounds ran at the 250 W power cap above with expert placement pinned identical
across arms. Drafter, 2026-12-11, live engine args — MTP wins chat and prose; struct sits
inside run-to-run noise:

| test | dflash2 tok/s | mtp tok/s | delta |
|---|---:|---:|---:|
| conv | 227.9 | 241.7 | +6.0% |
| struct | 471.4 | 461.5 | -2.1% |
| prose | 183.4 | 209.3 | +14.1% |

KV format, 2026-12-11, mtp drafter — nvfp4 a wash; int8 kept (no KLD cost, and its memory
saving does not bind while every expert is resident):

| test | int8 tok/s | nvfp4 tok/s | delta |
|---|---:|---:|---:|
| conv | 241.6 | 243.0 | +0.6% |
| struct | 447.3 | 463.3 | +3.6% |
| prose | 201.8 | 204.3 | +1.2% |

## Usage

Copy `basalt_config.json` into the Basalt checkout root and run:

```bat
bin\basalt.exe serve --config basalt_config.json
```

Paths inside the config are absolute for this machine (`C:/Users/jus/...`); adjust `model`
and `expert-profile-save` if the pack or profile lives elsewhere.
