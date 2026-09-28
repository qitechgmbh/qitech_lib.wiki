# Introduction
This Library supplies an Abstraction Layer over EtherCAT Masters (only ethercrab right now), to make it less of a pain to run an EtherCAT 
Master alongside your machine logic. There are also tweaks to achieve realtime-latency on PREEMPT_RT Linux and a lot of Struct definitions and functions for logic.

Instead of the terminals being hardcoded to only work with Ethercrab, with or our abstraction we aim to make them data-oriented and loosely coupled, so a terminal essentially just supplies/modifies the data, but doesn't send it. Essentially you just read/write buffers.
There are also some structs/helpers for Wago-Terminals to determine modules and use them as you would beckhoff terminals.

Additionally there are some non EtherCAT Abstractions like for the xtrem-protocol, which is used for certain load-cells and modbus.

This code was part of https://github.com/qitechgmbh/control but is now here due to an effort to seperate machine logic from EtherCAT logic.

