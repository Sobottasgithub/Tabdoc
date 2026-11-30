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

This provides you with a fast UDP network controller,
allowing you to send packets via UDP in a simple, reliable, and speedy manner.

## Create UDP networking session

You can now create an instance of the `PeerSessionController` using the following code:

```cpp
auto peerSessionController = std::make_shared<ttp2::PeerSessionController>(ip, port);
```

:::info

Make sure to include `<memory>` when creating the `shared_ptr`.

```cpp
#include <memory>
```

:::

Once you have created the shared instance, you can generate a thread for the `networkingSession`.
This will handle sending and receiving for you.

```cpp
std::thread networkingSession([peerSessionController]() {
    peerSessionController->networkingSession();
});
```

:::info

Make sure to include `<thread>` when creating a `thread`.

```cpp
#include <thread>
```

:::

Done! You are ready to use the `PeerSessionController` with the functions below.

## Function overview

### Constructor

The constructor creates all the sockets.

```cpp
PeerSessionController(const char *ip, int port);
```

### Networking Session

This function handles send and receive.

```cpp
void networkingSession();
```

### AddressedPacket

This struct is send and received by the `PeerSessionController`.

```cpp
struct AddressedPacket {
  std::string ip;
  int port = 0;
  Packet::Packet packet;
};
```

### Send Packet

This function sends an addressed Packet.

```cpp
void sendPacket(AddressedPacket addressedPacket);
```

### Pop Received Packet

This function returns the first packet in the queue.

```cpp
AddressedPacket popReceivedPacket();
```

### Has Packet

This function returns if there is one or more packet ready to be poped.

```cpp
bool hasPacket();
```

### Is Connected

This function checks if the `networkingSession` is still connected.

```cpp
bool isConnected();
```

### Disconnect

This function disconnects the `networkingSession`.

```cpp
void disconnect();
```
