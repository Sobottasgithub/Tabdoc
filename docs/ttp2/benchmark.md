---
title: Benchmark
sidebar_position: 7
---

# Benchmark

Since TTP2 is designed for high speed, a benchmark is an essential inclusion in this documentation.
The following charts show benchmark results that I obtained using a Ryzen 7 5800X
and 48 GB of RAM on loopback. I will update this page as soon as more powerful hardware becomes available to me.
Furthermore, the benchmark was conducted with encryption disabled. If encryption is enabled,
the results will be correspondingly slower.

:::info

A packet is considered received once it has been received by the server, sent back, and subsequently arrived at the client again.
It is encoded on the client side, transmitted to the server, decoded there, re-encoded, and sent back to the client, where it is finally decoded once more.

:::

## TCP

Each benchmark lasted 60 seconds.

```mermaid
xychart-beta
    title "Throughput by Size (Mbps)"
    x-axis "Size (Bytes)" ["1024", "2048", "4096", "8192", "16384", "32768", "65536"]
    y-axis "Throughput (Mbps)" 0 --> 1100
    bar [363.584, 610.373, 778.379, 950.222, 985.017, 929.287, 458.477]
    line [389.112, 663.519, 842.301, 1019.08, 1001.26, 934.019, 474.481]
```

```mermaid
xychart-beta
    title "Packet Rate by Size (pps)"
    x-axis "Size (Bytes)" ["1024", "2048", "4096", "8192", "16384", "32768", "65536"]
    y-axis "Packets Per Second (pps)" 0 --> 50000
    bar [44382.8, 37254.2, 23754.2, 14499.2, 7515.08, 3544.95, 874.475]
    line [47499, 40498, 25705, 15550, 7639, 3563, 905]
```

```mermaid
xychart-beta
    title "Total Data Transferred in 60s (Mb)"
    x-axis "Size (Bytes)" ["1024", "2048", "4096", "8192", "16384", "32768", "65536"]
    y-axis "Total Data (Mb)" 0 --> 65000
    bar [21451.5, 36012, 45924.4, 56063.1, 58116, 54827.9, 27050.1]
```


## UDP

Each benchmark lasted 60 seconds.

```mermaid
xychart-beta
    title "Throughput (Mbps) by Packet Size"
    x-axis ["1024B", "2048B", "4096B", "8192B", "16384B", "32768B"]
    y-axis "Throughput (Mbps)" 0 --> 5200
    bar [264.886, 467.424, 893.419, 1661.62, 2899.18, 3652.01]
    line [274.08, 515.228, 921.403, 1701.77, 3160.93, 4956.88]
```

```mermaid
xychart-beta
    title "Packet Rate (pps) by Packet Size"
    x-axis ["1024B", "2048B", "4096B", "8192B", "16384B", "32768B"]
    y-axis "Packets Per Second (pps)" 0 --> 36000
    bar [32334.7, 28529.3, 27265, 25354.3, 22119, 13931.3]
    line [33457, 31447, 28119, 25967, 24116, 18909]
```

```mermaid
xychart-beta
    title "Total Data Transferred (Mb) by Packet Size (60s)"
    x-axis ["1024B", "2048B", "4096B", "8192B", "16384B", "32768B"]
    y-axis "Total Data (Mb)" 0 --> 230000
    bar [15628.3, 27578, 52711.7, 98035.6, 171052, 215468]
```
