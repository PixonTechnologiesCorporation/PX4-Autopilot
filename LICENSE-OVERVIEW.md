# License overview: Pixon v1 firmware

This branch is PX4-Autopilot with the Pixon v1 board support and its drivers.
It is firmware only. There are no hardware source files here.

The build target is `pixon_v1_default`. The third-party list below was taken
from the dependency files of that build, so it covers what is compiled into the
firmware, not every submodule in the tree.

## Written for Pixon v1

BSD-3-Clause, Copyright (c) 2026 Pixon Technologies Corporation, unless noted.

| Path | Content | Origin |
|---|---|---|
| `boards/pixon/v1/` | Board support | Derived from PX4 `boards/px4/fmu-v2` and `boards/px4/fmu-v3` |
| `boards/pixon/v1/nuttx-config/include/board.h` | NuttX board header | Copyright (C) 2009 Gregory Nutt, BSD-3-Clause |
| `boards/pixon/v1/nuttx-config/scripts/script.ld` | Linker script | Copyright (C) 2011 Gregory Nutt, BSD-3-Clause |
| `src/drivers/imu/st/lsm303agr_accel/` | LSM303AGR accelerometer driver | New |
| `src/drivers/lights/rgbled_is31fl3193/` | IS31FL3193 LED driver | New, structured like PX4 `rgbled_is31fl3195` |
| `docs/en/flight_controller/pixon_v1.md`, `docs/assets/flight_controller/pixon_v1/` | Documentation page and pictures | New. CC BY 4.0 like the rest of the PX4 documentation, see `docs/LICENSE` |

Files without a header in `boards/pixon/v1/` (build configuration and startup
scripts) are under the same BSD-3-Clause terms, see `LICENSE`.

This branch also changes three existing PX4 drivers. They keep their original
copyright and license (BSD-3-Clause, PX4 Development Team):
`src/drivers/magnetometer/lsm303agr/`, `src/drivers/imu/invensense/icm40609d/`
and `src/drivers/uavcan/uavcan_main.cpp`.

## PX4

Everything not listed on this page is upstream PX4, BSD-3-Clause, see `LICENSE`.
Some files name other copyright holders in their header, under the same license.

## Third-party code compiled into the firmware

| Path | Project | License | Copyright |
|---|---|---|---|
| `platforms/nuttx/NuttX/nuttx/` | [Apache NuttX](https://github.com/PX4/NuttX) | Apache-2.0. Some files are BSD, see its `LICENSE` | The Apache Software Foundation and others, see its `NOTICE` |
| `platforms/nuttx/NuttX/apps/` | [Apache NuttX Apps](https://github.com/PX4/NuttX-apps) | Apache-2.0. Some files have other licenses, see its `LICENSE` | The Apache Software Foundation and others, see its `NOTICE` |
| `src/drivers/uavcan/libdronecan/` | libuavcan (DroneCAN) | MIT | Pavel Kirienko |
| `src/drivers/uavcan/libdronecan/dsdl/` | DroneCAN message definitions | MIT | Pavel Kirienko |
| `src/drivers/uavcan/uavcan_drivers/` | libuavcan platform drivers | MIT, from the libuavcan project. The copies here have no license file of their own | Pavel Kirienko, PX4 Development Team |
| `src/modules/mavlink/mavlink/` | [MAVLink](https://github.com/mavlink/mavlink) | The generated headers used here are MIT. The generator is (L)GPL-3.0 and is not in the firmware | See its `COPYING` |
| `src/lib/events/libevents/` | [libevents](https://github.com/mavlink/libevents), used to generate the event headers | BSD-3-Clause | 2020 MAVLink Development Team |
| `src/lib/heatshrink/heatshrink/` | heatshrink | ISC | Scott Vokes |
| `src/drivers/gps/devices/` | [PX4-GPSDrivers](https://github.com/PX4/PX4-GPSDrivers) | BSD-3-Clause | PX4 Development Team |

## Bootloader

`boards/pixon/v1/extras/pixon_v1_bootloader.bin` is built from
[PX4-Bootloader](https://github.com/PixonTechnologiesCorporation/PX4-Bootloader/tree/pr/bl-hw-config),
target `pixon_v1_bl`. The bootloader is BSD-3-Clause and links libopencm3, which
is LGPL-3.0.
