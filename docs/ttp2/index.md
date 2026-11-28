---
title: TTP2
sidebar_position: 1
---

# Tablo Transfer Protocol 2

Any packet size, custom types, TCP or UDP - TTP2 moves data reliably and fast across your nodes with C++ and Nix reproducibility.

# What is TTP2?

The Tablo Transfer Protocol 2 (TTP2) transmits data packets of any size quickly and reliably. It is primarily designed for transferring
large data packets between clients, servers and peers within Tablo and TDFS. To accommodate a wide range of use cases, it provides
implementations for both TCP and UDP. Should the existing packet types prove insufficient for your specific requirements, TTP2 can be
extended with custom packet types with minimal effort. It is written in C++ and based on Nix.

# Benchmark

```mermaid
xychart-beta
    title "Total Data Transferred in 60s: TCP vs UDP (Mb)"
    x-axis "Packet Size (Bytes)" ["1024", "2048", "4096", "8192", "16384", "32768"]
    y-axis "Total Data (Mb)" 0 --> 230000
    line "TCP" [21451.5, 36012, 45924.4, 56063.1, 58116, 54827.9]
    line "UDP" [15628.3, 27578, 52711.7, 98035.6, 171052, 215468]
```

Tested on a [Ryzon 7 5800X](https://www.amd.com/de/products/processors/desktops/ryzen/5000-series/amd-ryzen-7-5800x.html) with 48GB RAM (DDR4) on loopback.

See more benchmark results [here](./benchmark.md).

# TTP2 on Github

Source: [Sobottasgithub/TTP2](https://github.com/Sobottasgithub/TTP2)
