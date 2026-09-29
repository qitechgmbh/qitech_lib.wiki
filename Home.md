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
