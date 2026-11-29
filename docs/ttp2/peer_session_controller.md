---
title: Peer Session Controller
sidebar_position: 6
---

# Peer Session Controller

## Include

Include Peer UDP Networking:

```cpp
#include <peer_session_controller.h>
```

This gives you a fast UDP Networking controller that you can use to
send packets over UDP easy, reliably and fast. 


```cpp
PeerSessionController(const char *ip, int port, const std::string cryptSecret = "");
```

```cpp
void networkingSession();
```


```cpp
struct AddressedPacket {
  std::string ip;
  int port = 0;
  Packet::Packet packet;
};
```


```cpp
void sendPacket(AddressedPacket addressedPacket);
```

```cpp
AddressedPacket popReceivedPacket();
```

```cpp
bool hasPacket();
```

```cpp
bool isConnected();
```

```cpp
void disconnect();
```
