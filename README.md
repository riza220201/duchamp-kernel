# PublicSpeaking Kernel — Xiaomi POCO X6 Pro / Redmi Turbo 3 (`duchamp`)

A custom GKI kernel for the POCO X6 Pro / Redmi Turbo 3 (MediaTek Dimensity 8300 Ultra,
MT6897), built on Google's `android14-6.1` common kernel with the KMI kept byte-compatible
with the stock HyperOS kernel (`module_layout 0xea759d7f`): every stock vendor and
`system_dlkm` module loads unmodified.

## Variants

| Variant | Name | Root |
|---|---|---|
| `vanilla` | **PublicSpeaking** | none |
| `ksunext` | **Jago PublicSpeaking** | KernelSU-Next 33767 (uapi 7) + SusFS v2.4.0 |

## What's inside

- **Scheduler**: BORE 7.0.0 (runtime toggle `/proc/sys/kernel/sched_bore`)
- **CPU governor**: Reflex 0.4.0 (selectable per policy; schedutil stays default)
- **Balance**: `duchamp_balance` — boot boost, touch floor, screen-off cap
  (`/sys/module/duchamp_balance/parameters/`)
- **Network**: BBRv3 default + `fq`, CAKE, TTL targets
- **I/O**: ADIOS 3.3.0 (opt-in; `mq-deadline` stays default), Kcompressd 0.5
- **Memory**: le9uo 1.14 workingset protection (dormant; `vm.workingset_protection=1`),
  MGLRU (stock), LZ4HC/zstd/deflate reachable from the stock `zram.ko`
- **Wine/Proton**: ntsync (`/dev/ntsync`)
- **Controllers**: DualShock 4 clone fallbacks (hid-sony)

## Install (recovery, ROM-agnostic)

Flash the AnyKernel3 zip in a recovery. It keeps the running ROM's ramdisk and swaps only
the kernel. `do.devicecheck=0`, so both `duchamp` and `duchamp_global` flash.

## Install (fastboot)

```
fastboot flash boot duchamp-boot-<variant>-<date>.img
```

The prebuilt `boot.img` carries the stock ramdisk — stock firmware only.

## KernelSU-Next manager

The `ksunext` kernel speaks **uapi 7**; pair it with the KernelSU-Next CI manager built from
the same pin (see the release notes for the link). The stable v3.4.x release manager does not
bind a uapi-7 kernel.

## KMI discipline

Every build is gated before packaging:

| layer | check |
|---|---|
| 1 | all 445 vendor module import CRCs vs the built kernel |
| 2 | protected-exports table (emptied on purpose; stock GKI modules stay loadable) |
| 3 | all 25,656 vendor + 3,591 `system_dlkm` import edges, whitelist accounting |
| 4 | all 8,117 stock vmlinux exports, CRC-identical |
| 5 | no duplicate vmlinux/module exports |
| 6 | kCFI type-ids vs the stock compiler's |

## Build

```
./build.sh vanilla --stock   # control build (pure ACK, no features)
./build.sh all --pack        # both variants + AnyKernel3 + boot.img
```

Neutron clang 24, `pahole` ≥ 1.23, `pyelftools`. See `sources.lock` for every pin.

## Base

- Google ACK `android14-6.1-lts` @ `9025edaf0` (6.1.195)
- stock: HyperOS 3 `OS3.0.10.0.WNLMIXM`, kernel `6.1.138-android14-11-g44bda9e8f6e9`
