# P-1: the 8 GB 540p numbers need the render-scale port, not a profile

The newer Leonida continuation tree (`ubiquitarianism/leonida`, `d3d12/`) gets
**18-19 fps** on this PC's RTX 3060 Ti 8 GB at **540p**. That number does not
transfer to this fork as a `gpu-profiles.json` entry: the continuation renders
the world at half scale through its `LEONIDA_RENDER_SCALE` /
`LEONIDA_OWN_UPSCALER` patches, and this fork's loader has no such patch. The
same environment switches without that patch are slower, not faster.

## The continuation run

Series S, 540p, Windows 11, after the shader warm-up:

```text
LEONIDA_TEXTURE_BUDGET_MB=4000
LEONIDA_TEXTURE_STAGE_MB=1024
LEONIDA_CARD_BUFFERS_MB=1024
LEONIDA_CARD_ROOM_FOR_TARGETS_MB=3584
LEONIDA_TEXTURE_NO_WAIT=1
LEONIDA_JOIN_PARTS=1
LEONIDA_BAKE_TEXTURES_MS=0
LEONIDA_PAGE_WRITES=262
LEONIDA_HEAP_RECHECK_EVERY=120
```

| | |
|---|---|
| Prison interiors | 18-19 fps |
| Card memory | 7.76-7.82 GB of 8.2 GB |
| Free RAM | about 1.2 GB of 16 GB |
| Faces | guard's face and Lucia's hair textured and intact |
| Heaviest cutscene | faulted after 6m54s in the NVIDIA driver (read 0xc), tile heap 3,290/3,977 MB |

The explicit `TEXTURE_BUDGET_MB=4000` is the part that matters for the
missing textures: it overrides the 90 % DXGI rule, or the indexed textures
stay untextured. `CARD_BUFFERS_MB=1024` is the 8 GB end of the reported range.

## The same switches on this fork

The switches this tree has were set through a local
`gpu-profiles.local.json` profile named `nvidia-8gb-540p` and measured
unattended at Series S:

```text
TEXTURE_BUDGET_MB=4000  TEXTURE_STAGE_MB=512  CARD_BUFFERS_MB=1024
CARD_ROOM_FOR_TARGETS_MB=3584  TEXTURE_NO_WAIT=1  JOIN_PARTS=1
BAKE_TEXTURES_MS=0  PAGE_WRITES=262  ASYNC_PRESENT=1
```

`scripts\measure-run.ps1 -Profile nvidia-8gb-540p -Console series-s`, 180 s,
world at 82 s:

| | |
|---|---|
| Usual frame | **191 ms** (about 5.2 fps) |
| Median frame | 401 ms |
| Mean over the run | 0.8 fps (startup and paging outliers) |
| On the GPU | 7.5 ms |
| Preparing | 137.9 ms |
| Copying back | 39.5 ms |
| Draws | 2,820 |
| Crash or device loss | none |

That is **worse** than this fork's existing `nvidia-8gb` pair (first gameplay
room 130 ms, courtyard 129 ms), so the profile was not added to the catalog.
`TEXTURE_STAGE_MB=512` is kept deliberately: this fork's 2026-11-27 sweep
measured 512 MB at 288 ms and 1,024 MB at 1,007 ms. The continuation's
1,024 MB does not transfer.

## What has to happen for 18-19 on this fork

Port the continuation's render-scale / own-upscaler patch into this tree's
loader (`crates/leonida-loader/src/hooks.rs` there: `LEONIDA_RENDER_SCALE`,
`LEONIDA_OWN_UPSCALER`, the minimum/maximum scale immediates and the upscaler
choice). This fork's loader has no title-patch path for either. A profile
alone cannot halve the render resolution.

Two other findings from the continuation runs:

- **Do not carry the fork's 256 KiB / tails windows here.** On the
  continuation, `WINDOW_KB=256` + `WINDOW_TAILS=1` created 37,579 windows /
  36 GB of PC memory and the game ran at 1 fps; the fork's `WINDOW_PLAIN` /
  host-copy patch is not in that tree.
- On 16 GB of RAM the second limit is **paging**, not the card. The
  continuation needed about 1.2 GB free; closing background processes was
  worth more than another 100 MB of VRAM tuning.

Measured on the RTX 3060 Ti 8 GB, Ryzen 5 5600, 16 GB, driver 621.40,
Windows 11 26H2. No game data in this note.
