---
title: Server Session Controller
sidebar_position: 5
---

# Server Session Controller

This extends the [TCP core](./core/tcp_networking.md) by adding a server controller. It should be used in combination with the [ClientSessionController](./client_session_controller.md).

## Include

Include the `server_session_controller.h` in your project first.

```cpp
#include <server_session_controller.h>
```

This provides you with a fast TCP server network controller, allowing you to send packets via TCP in a simple and reliable way.

## Create TCP networking session

Create a TCP server socket and implement a loop that accepts clients. If you are unsure how to implement a server socket,
take a look at the implementation provided [here](https://github.com/Sobottasgithub/TTP2/blob/main/test/server/main.cpp). Afterward,
you can create an instance of the `ServerSessionController` using the following code:

```cpp
auto serverSessionController = std::make_shared<ttp2::ServerSessionController>(int serverSocket, int clientSocket);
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
std::thread networkingSession([serverSessionController]() {
    serverSessionController->networkingSession();
});
```

:::info

Make sure to include `<thread>` when creating a `thread`.

```cpp
#include <thread>
```

:::

Done! You are ready to use the `ServerSessionController` with the functions below.

## Function Overview

### Constructor

```cpp
ServerSessionController(int serverSocket, int clientSocket);
```

### Networking Session

This handles send and receive.

```cpp
void networkingSession();
```

### Api functions

#### PushResponse

```cpp
void pushResponse(ttp2::Packet::Packet request)
```

#### PopRequest

```cpp
ttp2::Packet::Packet popRequest();
```

#### GetRequestQueueSize

```cpp
int getRequestQueueSize();
```

#### HasRequest

```cpp
bool hasRequest();
```

### Packet Info

If you would like to gain insight into the request queue, you can use the following functions
to retrieve information regarding the ID and the `packet_type`:

```cpp
PacketInfo peekRequest();
```

```cpp
PacketInfo peekRequest(int index);
```

The `PacketInfo` struct contains the following:

```cpp
struct PacketInfo {
  int id;
  Packet::payloadVariants payloadType;
};
```

### Connection

If you want to terminate the controller you can use the `disconnect function`:

```cpp
void disconnect();
```

If you want to check whether the `networkingSession` is still active, you can
use the following function to determine if it is still connected:

```cpp
bool isConnected();
```
