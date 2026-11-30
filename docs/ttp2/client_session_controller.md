---
title: Client Session Controller
sidebar_position: 4
---

# Client Session Controller

This extends the [TCP core](./core/tcp_networking.md) as a client controller. This should be used in combination with [ServerSessionController](./server_session_controller.md).

## Include

Include the `client_session_controller.h` in your project first.

```cpp
#include <client_session_controller.h>
```

This provides you with a fast TCP client network controller, allowing you to send packets via TCP in a simple and reliable way.

## Create TCP networking session

You can now create an instance of the `ClientSessionController` using the following code:

```cpp
auto clientSessionController = std::make_shared<ttp2::ClientSessionController>(ip, port);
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
std::thread networkingSession([clientSessionController]() {
    clientSessionController->networkingSession();
});
```

:::info

Make sure to include `<thread>` when creating a `thread`.

```cpp
#include <thread>
```

:::

Done! You are ready to use the `ClientSessionController` with the functions below.

## Function overview

### Constructor

The `client_session_controller.h` contains two constructors. If you do not want to
create the socket yourself you can use the following constructor:

```cpp
ClientSessionController(std::string ipV4, int port);
```

If you want to create the socket yourself you can use the constructor below:

```cpp
ClientSessionController(int &socket);
```

### Networking Session

This handles send and receive.

```cpp
void networkingSession();
```

#### IsInitCompleat

This function checks if the client has finished connecting to the server.

```cpp
bool isInitCompleat();
```

### Api functions

#### PushRequest

```cpp
void pushRequest(ttp2::Packet::Packet request)
```

#### PopResponse

```cpp
ttp2::Packet::Packet popResponse();
```

#### GetResponseQueueSize

```cpp
int getResponseQueueSize();
```

#### HasResponse

```cpp
bool hasResponse();
```

### Packet Info

If you want to peek the response queue you can get insights of the id and `packet_type`
with the following functions:

```cpp
PacketInfo peekResponse();
```

```cpp
PacketInfo peekResponse(int index);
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

If you want to check if the `networkingSession` is still up, you can check with
the following function if it is still connected:

```cpp
bool isConnected();
```
