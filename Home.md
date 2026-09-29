# qitech_lib wiki

`qitech_lib` is a set of Rust building blocks for industrial machines: EtherCAT, Modbus RTU/TCP,
serial, and GRAM XTREM scales over UDP.

> The API is not stable yet and may change drastically. If you want to avoid refactoring, wait for
> the first "stable" release.

## Start here

- **New to the repository?** Read [Development](Development) for building, testing and the sudo
  prompt you'll get from `cargo run`.
- **Writing a machine program with EtherCAT?** Read [EtherCAT HAL](EtherCAT-HAL), then
  the [Application guide](Application-Guide).
- **Adding support for a terminal?** Read [Writing device drivers](Device-Drivers).
- **Reading GRAM XTREM scales?** Read [XTREM](XTREM), then the [XTREM scale driver](XTREM-Scale).

## Crates

The root crate `qitech_lib` has no code of its own. It re-exports `common`, `ethercat_hal`, `modbus`,
`units` and `xtrem` (so `qitech_lib::ethercat_hal::…` works). `ethercat_hal_derive` isn't re-exported;
`ethercat_hal` uses it internally.

| Crate | What it is | Docs |
|---|---|---|
| `ethercat_hal` | EtherCAT master thread, lock-free cyclic data exchange, and device drivers for Beckhoff, WAGO and Panasonic terminals | [EtherCAT HAL](EtherCAT-HAL) |
| `ethercat_hal_derive` | proc macros that generate PDO (de)serialization and `EthercatDevice` glue | [Derive macros](Derive-Macros) |
| `units` | typed physical quantities (`Length`, `Velocity`, `Mass`, …) built on `uom` | [Units](Units) |
| `xtrem` | GRAM XTREM / XTREM-S weighing modules over UDP | [XTREM](XTREM) |
| `modbus` | Modbus RTU/TCP devices | none yet; see `modbus/examples/` |
| `common` | shared helpers: the multi-threaded async runtime, IRQ affinity | none yet |

## All pages

- [Home](Home)
- [Development](Development)
- **EtherCAT HAL**
  - [Overview](EtherCAT-HAL)
  - [Architecture](Architecture): threads, state machine, process image, diagnostics
  - [Application guide](Application-Guide): from bus bring-up to the control loop
  - [Writing device drivers](Device-Drivers): the EL1002/EL2002 walkthrough
  - [Derive macros](Derive-Macros): what each derive requires and generates
  - **Devices**
    - [EL4732](EL4732): 2 × analog output ±10 V with oversampling
    - [EL6021](EL6021): serial RS422/RS485
    - [EL70x1 steppers](EL70x1-Steppers): EL7031, EL7031-0030, EL7041-0052
    - [WAGO 750](WAGO-750): 750-354 coupler and slot modules
- [Units](Units)
- **XTREM**
  - [Overview](XTREM): layers, quick start, examples, tests
  - [XTREM protocol](XTREM-Protocol): frame format, registers, payload decoding
  - [XTREM bus and discovery](XTREM-Bus-and-Discovery): the shared UDP socket, discovery, device IDs
  - [XTREM scale driver](XTREM-Scale): `XtremScale` polling, streaming, tare and zero
