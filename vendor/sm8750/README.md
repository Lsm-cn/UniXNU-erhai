# UniXNU-sm8750-common

Shared support for boards using the Qualcomm SM8750 / SM8750P
(Snapdragon 8 Elite, Oryon).

This repository supplies what every SM8750 board needs and no board should
repeat: the CPU topology, PSCI, the GICv3 frames, and the SoC-wide kernel
configuration. Board memory maps, reserved regions, peripherals and firmware
inputs belong to each device repository.

## Scope

| File | Contents |
| --- | --- |
| `soc.toml` | SoC identity, the vendor source the values were read from, and the shared component selection |
| `dts/sm8750.dtsi` | Oryon cluster layout, `/psci`, GICv3 distributor and redistributors, UFS host |
| `configs/sm8750.config` | Kernel switches every SM8750 board needs |
| `patches/xnu/series` | SoC patches for the arm64 profile (currently empty) |
| `patches/xnu-12377/series` | SoC patches for the arm64e profiles (currently empty) |

## Hardware values

Every value in `dts/sm8750.dtsi` comes from the vendor kernel's
`dts/qcom/sm8750.dtsi` at the revision pinned in `soc.toml`:

| Resource | Value |
| --- | --- |
| CPU clusters | 6 Oryon cores in cluster 0 (`reg` 0x000-0x500), 2 prime cores in cluster 1 (`reg` 0x10000, 0x10100) |
| Timebase | 19.2 MHz |
| GICv3 distributor | `0x16000000` + `0x10000` |
| GICv3 redistributors | `0x16080000` + `0x200000`, stride `0x40000` |
| UFS host | `0x1d84000` + `0x3000`, SPI 265 |
| UFS PHY | `0x1d80000` + `0x2000` |
| PSCI | `arm,psci-1.0`, `method = "smc"` |

The peripheral nodes are `status = "disabled"`. A board enables the ones it has
verified.

## Components

`ArmCpu` drives the GICv3 distributor, redistributors and the generic timer.
`ArmDTPlatform` is the device-tree platform expert both OS profiles need.

Nothing else is shared yet. GPU, storage and display code for this SoC lives in
the device repository until it is reviewed into a component of its own.

## Using this repository

Pin a reviewed commit in the device repository's `feeds.toml`:

```toml
[[source]]
name = "sm8750"
kind = "soc"
git = "https://github.com/<owner>/UniXNU-sm8750-common"
commit = "<reviewed 40-character commit>"
```

Then include the DTSI from the board DTS and name the config fragment:

```text
/dts-v1/;
/include/ "sm8750.dtsi"
```

```toml
[device_tree]
include_dirs = ["soc:dts"]

[kernel]
config_fragments = ["arch:configs/common.config", "soc:configs/sm8750.config", "os:configs/ipados.config"]
```

## Verified devices

None. No SM8750 board has reached a verified XNU checkpoint with this shared
layer yet.

## Related

- [Select and add SoC support](https://unixnu.com/porting/soc-support)
- [Device tree](https://unixnu.com/porting/device-tree)
- [Component catalog](https://unixnu.com/reference/components)
