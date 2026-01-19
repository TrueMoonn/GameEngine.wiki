# Using GameClient and GameServer with TrueEngine

This guide explains how to plug `te::network::GameClient` and `te::network::GameServer` into your game. It assumes you already build TrueEngine and have a protocol JSON file that defines your packet layout.

## Prerequisites
- C++17 (or newer) toolchain
- TrueEngine headers and libs on your include/link path
- A protocol file (default: `config/protocol.json`) compatible with `Network/ProtocolManager`
- Choose a transport: `UDP` (default, fast) or `TCP` (reliable)

## Core ideas
- Both classes extend the low-level `net::Client` / `net::Server`
- You register callbacks for packet codes (the first byte of each packet)
- You drive networking either from your main loop (`update`) or via the built-in network thread on the server

## Minimal server (UDP)
```cpp
#include <network1/GameServer.hpp>

int main() {
    te::network::GameServer server(5000, "UDP");
    server.registerPacketHandler(1, [&](auto& data, const net::Address& from) {
        // data[0] is the code, payload starts at data[1]
        server.sendTo(from, data); // echo
    });
    server.setClientConnectCallback([](const net::Address& c){
        std::cout << "Client " << c.getIP() << ":" << c.getPort() << " joined" << std::endl;
    });

    if (!server.startGameServer()) return 1;
    while (true) {
        server.update(0.f);   // pulls queued packets and dispatches callbacks
        std::this_thread::sleep_for(std::chrono::milliseconds(1));
    }
}
```

## Minimal client
```cpp
#include <network1/GameClient.hpp>

int main() {
    te::network::GameClient client("UDP", "config/protocol.json");
    client.registerPacketHandler(1, [&](auto& data) {
        std::cout << "Got packet code " << int(data[0]) << " size=" << data.size() << std::endl;
    });
    client.setConnectCallback([](){ std::cout << "Connected!" << std::endl; });
    client.setDisconnectCallback([](){ std::cout << "Disconnected" << std::endl; });

    if (!client.connectToServer("127.0.0.1", 5000)) return 1;
    while (true) {
        client.update(0.f);  // receive, unpack, dispatch handlers
        // build a packet: first byte = code
        std::vector<uint8_t> pkt = {1, 'h', 'i'};
        client.sendToServer(pkt);
        std::this_thread::sleep_for(std::chrono::milliseconds(100));
    }
}
```

## Packet format expectations
- First byte is the packet code (`uint8_t`)
- Everything after index 0 is your payload (serialize with `Network/PacketSerializer` if you want convenience)
- `GameClient`/`GameServer` call `unpack` internally using the provided protocol config

## Running the server safely
- Call `startGameServer()` once, then:
  - Option A (single-thread): call `receive()` + `update()` regularly from your main loop
  - Option B (background): call `startNetworkThread()`; it will `receive`, queue packets, and `processOutgoingPackets`; keep calling `update()` to dispatch queued packets to your handlers
- Stop with `stopGameServer()` (automatically joins the network thread)

## Sending data
- Server → one client: `sendTo(addr, data)`
- Server → everyone: `broadcastToAll(data, optional_exclude)` or enqueue with `queueBroadcast`
- Client → server: `sendToServer(data)`
- For threaded mode, prefer `queuePacket` / `queueBroadcast` to avoid locking in your gameplay code

## Receiving data
- Register per-code handlers on both client and server via `registerPacketHandler(code, callback)`
- Client side callbacks signature: `(const std::vector<uint8_t>& data)`
- Server side callbacks signature: `(const std::vector<uint8_t>& data, const net::Address& sender)`
- Call `update()` often; it dequeues packets and triggers the right callback or logs if none is registered

## Connection lifecycle callbacks
- Client: `setConnectCallback`, `setDisconnectCallback`
- Server: `setClientConnectCallback`, `setClientDisconnectCallback`
- Server auto-drops inactive clients after 30s of silence (timeout check inside `checkClientTimeouts`)

## Choosing UDP vs TCP
- UDP (default): low latency; you must handle loss/ordering if needed
- TCP: reliability and ordering; uses internal fd map to route packets
- Both modes accept the same API surface; only the transport differs

## Threading notes (server)
- `startNetworkThread()` runs `receive*`, `processOutgoingPackets`, and timeout checks in a tight loop
- Protect shared gameplay state you touch from packet callbacks if you also mutate it elsewhere
- `queuePacket`/`queueBroadcast` are thread-safe; `sendTo` is not

## Common patterns
- **Opcode dispatcher**: keep a table of lambdas keyed by protocol codes
- **Serialization**: prepend your opcode, then use `PacketSerializer` to push ints, floats, strings
- **Lobby/game split**: use different opcode ranges; reuse the same `GameServer` instance
- **Graceful shutdown**: send a final code, then call `disconnectClient` / `stopGameServer`

## Troubleshooting
- Nothing received: confirm protocol (`UDP` vs `TCP`), firewall/port, and that first byte is set
- Handler not called: ensure `registerPacketHandler` uses the same code as the first byte
- Timeouts: clients are removed after 30s of inactivity; send heartbeats or raise the timeout in code if needed

## Where to look next
- API definitions: `include/network1/GameClient.hpp`, `include/network1/GameServer.hpp`
- Protocol example: `config/protocol.json`
- Lower-level sockets and serializer: `Network/Client.hpp`, `Network/Server.hpp`, `Network/PacketSerializer.hpp`
