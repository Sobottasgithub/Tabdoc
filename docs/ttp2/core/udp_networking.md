---
title: UDP Networking
sidebar_position: 2
---

# UDP Networking

This is the implementation of the TTP2-UDP core. It is used by [`peer_session_controller.h`](../peer_session_controller.md). If you extend
this class to implement your own controller, you will have access to all the functions needed to send TTP2 packet types over the network.
You should only use this class if you intend to build your own controller upon it.
Do not consider it a finished controller; it serves merely as a foundation to facilitate efficient UDP network traffic.

## Include

```cpp
#include<core/udp_networking.h>
```

# Protected functions

You can use the following functions when extending this class to implement your own controller.

## Create UDP Socket

This creates a sending socket and a receiving socket. Both sockets use the same IP address. The
receiving port corresponds to the specified port, while the sending port corresponds to the specified port plus 1.

```cpp
void createServerSocket(const char *ip, int port);
```

## Send Packet To

This function sends a TTP2 packet to the specified IP address and port.
It encodes the packet and uses `sendMessageTo` in the background.

```cpp
void sendPacketTo(std::string ip, int port, ttp2::Packet::Packet packet);
```

## Send Message To

This function sends the encoded packet to the IP address and port provided to it.

```cpp
void sendMessageTo(std::string ip, int port, const char *buffer, size_t size);
```

## Receive Packet From

This function receives the packet and decodes it. It also provides information about the sender's IP address and port.

```cpp
std::tuple<std::string, int, Packet::Packet> receivePacketFrom();
```
