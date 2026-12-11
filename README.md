# UniXNU-erhai-sm8750

OnePlus Pad 2 Pro (OPD2413 / erhai, SM8750P) on UniXNU: an arm64e iPadOS 27
bring-up from configuration through the first kernel checkpoint.

Follow [Port a device](https://unixnu.com/porting/) from input collection through
publication, and complete the
[driver adaptation checklist](https://unixnu.com/porting/drivers) before
selecting board-dependent components.

## State

| Area | Status |
| --- | --- |
| Configuration | `implemented` |
| Firmware and boot | `planned` |
| CPU and interrupts | `planned` |
| Memory and DMA | `planned` |
| Storage and root | `planned` |
| Display | `planned` |
| Input | `planned` |
| GPU | `planned` |
| Network | `not-applicable` |
| Audio | `not-applicable` |
| Power | `planned` |
| Image assembly | `planned` |
| Diagnostics | `planned` |

The configuration resolves and the arch, SoC, OS and device patch series apply in
order. The kernel, the firmware volume and the boot image have **not** been
built: that step needs the macOS toolchain.

## What is verified on the host

- `unixnu status` resolves the arm64e arch profile, the `ipados-27.0.1-24A446`
  OS profile, the SM8750 shared layer and this board.
- The board device tree compiles with no `dtc` warning and the ADT generator
  produces a 10948-byte tree with one CPU, the GIC as `intc`, a 256 MiB
  DarwinBoot window, `chip-id` 0x207 and the platform seed.
- `scripts/porting-record.py check` reports thirteen structured areas and no
  error.

## Hardware values

Measured on the unit unless marked otherwise.

| Resource | Value | Source |
| --- | --- | --- |
| DRAM window | `0x80000000` + 2 GiB | `/proc/iomem` `gunyah_hyp_region` |
| Splash region | `0xfc800000` + `0x2b00000` | live DT `/reserved-memory/splash_region` |
| Hypervisor region | `0x80000000` + `0x600000` | live DT reserved-memory node names |
| GICD | `0x16000000` + `0x10000` | vendor DT, `/proc/iomem` `GICD` |
| GICR | `0x16080000` + `0x200000`, stride `0x40000` | vendor DT, `/proc/iomem` `GICR` |
| Timebase | 19.2 MHz | `CNTFRQ_EL0`, vendor DT |
| MPIDRs | `0x000`–`0x500`, `0x10000`, `0x10100` | vendor DT |
| UFS host | `0x1d84000` + `0x3000` | `/proc/iomem` `1d84000.ufshc` |
| Panel | 3392x2400 | `dumpsys SurfaceFlinger`, vendor DT |
| Touch | `novatek,nf_nt36536` | `/sys/bus/spi/drivers` |

The unit carries 16 GB of DRAM. The board declares 2 GiB on purpose: the physmap
and the page allocator must not reach addresses the kernelcache was never
qualified against.

## Building

The shared SM8750 layer is not published yet, so `feeds.toml` carries a
placeholder commit. Build against a local checkout:

```sh
scripts/package.sh --check --no-deps \
  --local-module soc:sm8750=../UniXNU-sm8750-common
```

The full build runs the same script without `--check`, on macOS or on the
workflow's macOS runner, with the platform seed supplied as
`UNIXNU_UNIQUE_CHIP_ID`.

`scripts/package.sh` is identical in every device repository and must not be
edited: a board changes `board.toml`, never the script.

## Decisions worth knowing

- **One CPU.** The secondary-core entry path, the per-core stacks and the GIC
  redistributor bring-up have not been exercised on this board, so the ADT
  publishes one core and `kernel_args` carries `cpus=1`. Publishing eight while
  the kernel is told `cpus=1` leaves seven CPUs nothing ever brings online.
- **`kt_fixed_zones=240`, not 120.** The type allocator asserts
  `n_zones_sig + n_zones_type + 1 <= 32` (`kalloc.c:1779`). 120 zones is below
  what a source XNU needs and is a guaranteed panic.
- **256 MiB owned window.** That is the largest single Reserved descriptor in
  this board's firmware memory map. DarwinBoot does
  `AllocatePages(AllocateAddress)` against one descriptor and prints
  `NO WINDOW <requested> BIG RUN <biggest> @ <start>` when the request cannot be
  satisfied.
- **`embed_payload = true`.** The OnePlus ABL replaces the ramdisk field of a
  `fastboot boot` image with the init_boot ramdisk, so the payload rides in the
  kernel field.
- **`panic_screen = false`.** `payload.py` shells out to
  `scripts/patch-xnu-entry-probe.py` for it, and that script is not in this tree.
  Enabling it fails the payload step after the whole kernel has been built.
- **`CONFIG_XNU_CRYPTO_BOOTSTRAP="prelinked"`.** The prelink carries Apple's own
  kexts, so registering the source provider as well trips
  `assert(!prng_ready)` during `early_boot`.
- **No sheng `offline-*` arguments.** Those are read by patches that live in
  sheng's own repository, not by the 79 patches this tree applies.

## Kernel arguments

Only arguments something in this tree reads:

```
-v serial=3 debug=0x14e kt_fixed_zones=240 boot-progress=2 cpus=1
armcpu-spi-ipi=1 armcpu-self-ipi=1 -no_slto_panic -enable_kprintf_spam
use_contiguous_hint=0 aks=1 buttons=1 backlight=1 log=1 disable-watchdogd=1
appsync=1
```

`boot-progress=2` is read by
`patches/xnu-12377/native-work-interval-trace.patch`. Without it,
`CONFIG_XNU_BOOT_PROGRESS=y` is a no-op and a silent hang looks identical to a
kernel that never started.

## Next steps

1. Publish `UniXNU-sm8750-common` and replace the placeholder commit in
   `feeds.toml`.
2. Build the kernel on macOS and record the artifacts.
3. Pin the official firmware package in `[firmware.image]` and populate
   `proprietary-files.txt`.
4. Reduce the OS profile's prelink roots: `com.apple.driver.AppleMobileFileIntegrity`
   panics with `AMFI: No PMGR` when no policy manager publishes a nub, and
   nothing on this board publishes one.

## Related

- [Device repository](https://unixnu.com/porting/device-repository)
- [Device tree](https://unixnu.com/porting/device-tree)
- [Component catalog](https://unixnu.com/reference/components)
- [Boot arguments](https://unixnu.com/xnu/boot-arguments)
- [Debugging](https://unixnu.com/guide/debugging)
