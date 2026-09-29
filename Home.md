# qitech_lib wiki

`qitech_lib` is a set of Rust building blocks for industrial machines: EtherCAT, Modbus RTU/TCP,
serial, and GRAM XTREM scales over UDP.

> The API is not stable yet and may change drastically. If you want to avoid refactoring, wait for
> the first "stable" release.

## Start here

- **New to the repository?** Read [Development](Development.md) for building, testing and the sudo
  prompt you'll get from `cargo run`.
- **Writing a machine program with EtherCAT?** Read [EtherCAT HAL](ethercat-hal/EtherCAT-HAL.md), then
  the [Application guide](ethercat-hal/Application-Guide.md).
- **Adding support for a terminal?** Read [Writing device drivers](ethercat-hal/Device-Drivers.md).

## Crates

The root crate (`src/lib.rs`) only re-exports these sibling crates.

| Crate | What it is | Docs |
|---|---|---|
| `ethercat_hal` | EtherCAT master thread, lock-free cyclic data exchange, and device drivers for Beckhoff, WAGO and Panasonic terminals | [EtherCAT HAL](ethercat-hal/EtherCAT-HAL.md) |
| `ethercat_hal_derive` | proc macros that generate PDO (de)serialization and `EthercatDevice` glue | [Derive macros](ethercat-hal/Derive-Macros.md) |
| `units` | typed physical quantities (`Length`, `Velocity`, `Mass`, …) built on `uom` | [Units](Units.md) |
| `xtrem` | GRAM XTREM / XTREM-S weighing modules over UDP | xtrem/README.md |
| `modbus` | Modbus RTU/TCP devices | none yet; see `modbus/examples/` |
| `common` | shared helpers: the multi-threaded async runtime, IRQ affinity | none yet |

## All pages

- [Home](Home.md)
- [Development](Development.md)
- **EtherCAT HAL**
  - [Overview](ethercat-hal/EtherCAT-HAL.md)
  - [Architecture](ethercat-hal/Architecture.md): threads, state machine, process image, diagnostics
  - [Application guide](ethercat-hal/Application-Guide.md): from bus bring-up to the control loop
  - [Writing device drivers](ethercat-hal/Device-Drivers.md): the EL1002/EL2002 walkthrough
  - [Derive macros](ethercat-hal/Derive-Macros.md): what each derive requires and generates
  - **Devices**
    - [EL6021](ethercat-hal/devices/EL6021.md): serial RS422/RS485
    - [EL70x1 steppers](ethercat-hal/devices/EL70x1-Steppers.md): EL7031, EL7031-0030, EL7041-0052
    - [WAGO 750](ethercat-hal/devices/WAGO-750.md): 750-354 coupler and slot modules
- [Units](Units.md)
- XTREM (lives in the crate)
