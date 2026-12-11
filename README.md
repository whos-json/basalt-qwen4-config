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
vision off. Everything else - `ram-reserve-mib`, the `adapt-*` trio, `pool-workers`,
`grammar` - is left at its stock value here: each was A/B'd on this rig and measured a
wash (table below), so the default is as good and the file stays shorter. Every deviation
that remains is measured or forced by this machine; the evidence column says which.

| knob | stock 0.7.3 | this config | why / evidence |
|---|---|---|---|
| `gpu`, `gpu-mode` | GPU 0 alone | `"0,1"`, `peer` | the second card holds and computes experts; all 10,240 stay resident instead of spilling to a RAM tier |
| `kv` | `fp16` | `int8` | halves KV VRAM at no quality cost (the docs' recommendation for this model); community rigs also measure int8 faster than fp16 |
| `max-context` | 8192 | 196608 | real chats here run ~130K-token prompts; an 8K ceiling is unusable |
| `max-running` | 1 | 4 | concurrent slots for agent traffic |
| `drafter` | `dflash2` (default beside a peer too) | `mtp` | A/B below: +6.0% conv, +14.1% prose, struct within noise |
| `spec` | 8 | 8 | kept; the 12-10 sweep had spec 8 at or above 6 and 4 on chat/prose |
| `mtp-window` | 32768 | 0 | the drafter attends to every cell; set together with the pack |
| `ple-io` | `direct` (SSD reads) | `ram` | A/B below: +10.3% conv, +5.6% prose; locks the PLE table in RAM, which 64 GB makes free |
| `vision` | off | `dynamic` | images; the encoder borrows cache slots and holds no VRAM between images |
| `peer-reserve-mib` | 600 | 1500 | A/B a wash on speed (+1.3% conv); kept for headroom beside the peer's experts and prompt buffers, both cards drive displays |
| `prefill` | `auto` | 8192 | explicit prompt chunk size |
| `expert-profile-save` | off | learned profile path | a continuing workload starts from its saved expert placement |
| `presence-penalty` / `repetition-penalty` / `penalty-last-n` | model defaults (none) | 0.3 / 1.05 / 128 | chat-quality sampling choices, not speed knobs; zero measured speed effect |
| `ram-reserve-mib`, `adapt-every`, `adapt-swaps`, `adapt-decay`, `pool-workers`, `grammar` | their stock values | omitted = stock | all measured washes below; `grammar` is on either way because the server launches the engine with grammar on |

## A/B evidence (this rig, ABBA order, seed 1, 2 reps each)

All rounds at the 250 W power cap above with expert placement pinned identical across arms.

Drafter, 2026-12-11, live engine args — MTP wins chat and prose; struct sits inside run-to-run noise:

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

Knob reverts, 2026-12-11 — the five rounds that decided what stays and what goes back to
stock. `ple-io` is the only clear win; the rest are washes inside run-to-run spread, so
their stock values were restored and the knobs omitted from the file:

| round | stock tok/s | tuned tok/s | delta (conv / struct / prose) | outcome |
|---|---:|---:|---|---|
| ple-io direct vs ram | 205.1 / 445.1 / 173.8 | 226.2 / 463.5 / 183.7 | +10.3% / +4.1% / +5.6% | **ram kept** |
| pool-workers 15 (auto) vs 8 | 221.3 / 472.4 / 184.3 | 222.2 / 468.0 / 182.5 | +0.4% / -0.9% / -1.0% | wash → auto restored |
| ram-reserve 2048 vs 8192 | 214.8 / 455.9 / 178.7 | 218.4 / 455.5 / 177.5 | +1.7% / -0.1% / -0.7% | wash → 2048 default; RAM tier identical (18.61 GiB) both arms |
| adapt 1/96/0.85 vs 64/256/0.7 | 227.2 / 464.4 / 179.7 | 221.1 / 466.3 / 181.8 | -2.7% / +0.4% / +1.2% | wash → stock cadence restored |
| peer-reserve 600 vs 1500 | 224.2 / 457.0 / 178.8 | 227.2 / 463.8 / 179.4 | +1.3% / +1.5% / +0.3% | wash, but 1500 kept for headroom |

The workers wash supersedes the 12-10 sweep's "16 workers contend" note: that sweep ran
under the old config (max-running 8); at today's max-running 4, auto and 8 are equal.

## Usage

Copy `basalt_config.json` into the Basalt checkout root and run:

```bat
bin\basalt.exe serve --config basalt_config.json
```

Paths inside the config are absolute for this machine (`C:/Users/jus/...`); adjust `model`
and `expert-profile-save` if the pack or profile lives elsewhere.