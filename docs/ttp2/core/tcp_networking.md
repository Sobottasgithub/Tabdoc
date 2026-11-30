---
title: TCP Networking
sidebar_position: 1
---

# TCP Networking

This is the implementation of the TTP2-TCP core. It is used by [`client_session_controller.h`](../client_session_controller.md) and [`server_session_controller.h`](../server_session_controller.md).
If you extend this class to implement your own controller, you will have access to all the functions needed to send TTP2
packet types over the network. You should only use this class if you intend to build your own controller upon it.
Do not consider it a finished controller; it serves merely as a foundation to facilitate efficient TCP network traffic.
See the full implementation [here](https://github.com/Sobottasgithub/TTP2/blob/main/lib/ttp2/include/core/tcp_networking.h).

## Include

In your controller implementation include the tcp core

```cpp
#include<core/tcp_networking.h>
```

## Public

### Api Functions

The following functions give access to the receive and response queues. Make sure to only expose the functions
you want the user of your controller to use.

#### Has Request/Response

```cpp
bool hasRequest();
```

```cpp
bool hasResponse();
```

#### Pop Request/Response

```cpp
Packet::Packet popRequest();
```

```cpp
Packet::Packet popResponse();
```

#### Get Request/Response Queue Size

```cpp
int getRequestQueueSize();
```

```cpp
int getResponseQueueSize();
```

#### Push Request/Response

```cpp
void pushResponse(Packet::Packet);
```

```cpp
void pushRequest(Packet::Packet request);
```

#### Send

Send a ttp2 packet.

```cpp
int sendPacket(int socket, Packet::Packet packet);
```

If you already have an unpacked packet you can use the following function to send it.

```cpp
int sendMessage(int socket, int id, Packet::payloadVariants payload);
```

#### Receive

```cpp
Packet::Packet receiveMessage(int socket);
```

### Peek

The following implemented functions give `PacketInfo` in form of the
`PacketInfo` struct about the response and request queue.

```cpp
struct PacketInfo {
  int id;
  Packet::payloadVariants payloadType;
};
```

```cpp
PacketInfo peekResponse();
```

```cpp
PacketInfo peekResponse(int index);
```

```cpp
PacketInfo peekRequest();
```

```cpp
PacketInfo peekRequest(int index);
```

### Connection

The disconnect function needs to be implemented by your controller. Make sure to lock
the `connectedMutex` mutex.

```cpp
virtual void disconnect();
```

This function returns the value of `connected`. It locks the `connectedMutex` mutex.

```cpp
bool isConnected();
```

## Protected

### Functions

The following are helper functions that can eather help you implement your controller or are
used by the core itself.

#### Arrow tableToBuffer

```cpp
std::shared_ptr<arrow::Buffer> tableToBuffer(const std::shared_ptr<arrow::Table>& table);
```

#### Arrow bufferToTable

```cpp
std::shared_ptr<arrow::Table> bufferToTable(const uint8_t* rawData, int64_t dataSize);
```

#### isNumeric

```cpp
bool isNumeric(const std::string& string);
```

#### bytesToInt

```cpp
int bytesToInt(std::vector<char> bytes, int size);
```

#### configureLogger

```cpp
void configureLogger(std::string name);
```

#### sendBytes

```cpp
ssize_t sendBytes(int socket, const char* buffer, size_t max);
```
