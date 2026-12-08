# Drone Network Protocol

A peer-to-peer messaging protocol for a simulated fleet of drones, written in C on top of UDP sockets.

I built this as a research project for a computer networking class while earning my Computer Science degree. The goal was to design and implement a protocol from scratch, rather than only use existing ones: define a wire format, then solve range-limited delivery, multi-hop forwarding, acknowledgments, retransmission and node mobility with nothing but datagrams.

![Three drones relaying a message across the grid](docs/screenshots/multi-hop-relay.png)

*A message from drone 20001 reaches drone 20015 through drone 20007, and the ACK travels back the same way. All screenshots in this README are rendered from the captured output of a live run of three drones on localhost.*

## Contents

- [The problem](#the-problem)
- [How it works](#how-it-works)
- [Message format](#message-format)
- [Protocol rules](#protocol-rules)
- [Build and run](#build-and-run)
- [Examples](#examples)
- [Code tour](#code-tour)
- [Known limitations](#known-limitations)
- [What I learned](#what-i-learned)

## The problem

Drones flying over an area cannot all hear each other. A radio only reaches so far, drones move, and there is no central tower to route traffic. To get a message from one side of the fleet to the other, the drones have to cooperate: each one passes along traffic that is not meant for it.

This project simulates that situation:

- Every drone is a separate process with its own UDP port.
- Drones sit on cells of a rectangular grid. Two drones can only "hear" each other when they are within 2 cells.
- There is no router and no server. Every drone runs the same program and is sender, receiver and relay at once.
- UDP gives no delivery guarantee, so the protocol adds its own acknowledgments, duplicate detection and retransmission.

All drones run on real sockets, so the "radio range" is enforced in software: every packet carries the grid location of the drone that transmitted it, and a receiver drops anything that came from too far away.

## How it works

### The grid

Each drone is started with the grid dimensions. Cells are numbered from 1, left to right, top to bottom. This is the 3 x 5 grid used in the examples, with the three drones from `config.file`:

```
        col 0   col 1   col 2   col 3   col 4
row 0  [ 1 A ] [ 2 B ] [ 3   ] [ 4   ] [ 5   ]
row 1  [ 6   ] [ 7   ] [ 8   ] [ 9   ] [10   ]
row 2  [11   ] [12   ] [13   ] [14   ] [15 C ]

A = drone 20001    B = drone 20007    C = drone 20015
```

A location is turned into coordinates with `x = (loc - 1) % cols` and `y = (loc - 1) / cols`. The distance between two drones is the Euclidean distance between their cells, truncated to an integer. A packet is accepted only if that distance is 2 or less.

In the layout above A and B are neighbours (distance 1). C is out of range of both (distance 4 from A, 3 from B).

### The event loop

Each drone is a single-threaded process built around `select()`. It watches two file descriptors:

| Source | Meaning |
| --- | --- |
| `stdin` | The operator typed a message. Stamp it with protocol headers and send it to every known drone. |
| UDP socket | A packet arrived. Parse it, then deliver, forward or drop it. |
| 20 second timeout | Nothing happened. Resend stored messages that are still waiting. |

### Life of a message

1. The operator types `msg:"hello" toPort:20015` on drone A.
2. A appends its headers (location, source port, TTL, version, send-path, sequence number) and sends the datagram to every drone listed in `config.file`.
3. Each receiver computes its distance to the `location` in the packet. Out of range: dropped silently.
4. An in-range drone that is not the destination decrements the TTL, appends its own port to `send-path`, overwrites `location` with its own, and forwards the packet to every drone not already in the path.
5. The destination prints the message and broadcasts an ACK carrying the same sequence number, with source and destination swapped.
6. The ACK travels back under the same range and forwarding rules until it reaches the original sender.

## Message format

A message is one UDP datagram of plain text: `key:value` pairs separated by spaces. A value containing spaces is wrapped in double quotes.

```
msg:"hello drone 7" toPort:20007 location:1 fromPort:20001 TTL:2 version:8 send-path:20001 seqNumber:1
```

| Field | Set by | Purpose |
| --- | --- | --- |
| `msg` | operator | The payload. |
| `toPort` | operator | Destination drone. A drone's port is its identity. |
| `move` | operator | Tells the destination drone to relocate to this grid cell. |
| `fromPort` | sender | Original source drone. |
| `location` | sender, rewritten by each relay | Grid cell of the drone that last transmitted the packet. Used for the range check. |
| `TTL` | sender, decremented by each relay | Hop budget. Packets with a TTL of 0 are ignored. |
| `version` | sender | Protocol version (8). Packets from other versions are ignored. |
| `send-path` | sender, appended by each relay | Comma-separated ports the packet has passed through. Prevents loops. |
| `seqNumber` | sender | Per-destination counter, used to match ACKs to messages. |
| `type` | destination | `ACK` marks an acknowledgment. |

The operator only types `msg`, `toPort` and `move`. The drone fills in the rest.

## Protocol rules

**Range.** A packet is processed only when the truncated Euclidean distance between the receiver and the packet's `location` is 0 to 2. Because every relay rewrites `location`, range is always checked against the previous hop, not the original sender.

**Forwarding.** A drone that receives an in-range packet for someone else forwards it to every peer not already listed in `send-path`.

**TTL.** Messages start with a TTL of 2 and each relay subtracts 1. A packet is only accepted while its TTL is above 0, which bounds how far a message can spread and keeps a flood from circulating forever.

**Acknowledgments.** The destination answers every delivered message with an ACK that reuses the message's `seqNumber`. ACKs are routed exactly like data. The sender tracks, per peer, the last sequence number it sent and the last one acknowledged. A second ACK for an already acknowledged message is reported as `DUPLICATE ACK`.

**Store and resend.** A drone keeps a copy of each message it sees that is not addressed to it. Stored messages are sent again when the drone has been idle for 20 seconds, and immediately after the drone moves. Each stored message gets 2 resends and is then deleted. This is what lets a message reach a drone that was out of range when it was first sent.

**Mobility.** `move:<cell> toPort:<port>` relocates a drone at runtime. The drone updates its own location and immediately resends what it has stored, since it may now be in range of new neighbours. Move commands are control traffic and are not range-limited.

**Version filtering.** Every packet carries a protocol version. Drones ignore packets whose version differs from their own.

## Build and run

Requirements: a C compiler and a POSIX system (Linux or macOS).

```sh
make
```

If the linker complains about `sqrt` or `pow` on Linux, build directly:

```sh
gcc -g -Wall -o drone drone.c -lm
```

### Configure the fleet

`config.file` lists every drone in the network, one per line, as `<ip> <port> <grid location>`:

```
127.0.0.1 20001 1
127.0.0.1 20007 2
127.0.0.1 20015 15
```

### Start the drones

Run one drone per terminal, from the directory that contains `config.file`:

```sh
./drone <port> <rows> <cols>
```

```sh
./drone 20001 3 5    # terminal 1
./drone 20007 3 5    # terminal 2
./drone 20015 3 5    # terminal 3
```

Each drone looks up its own port in `config.file` to find its starting location. All drones must be given the same grid size.

### Commands

Type these into any running drone:

| Command | Effect |
| --- | --- |
| `msg:"some text" toPort:20007` | Send a message to drone 20007. |
| `move:4 toPort:20015` | Move drone 20015 to grid cell 4. |

## Examples

All three examples use the `config.file` in this repository on a 3 x 5 grid.

### 1. Direct delivery

Drones 20001 (cell 1) and 20007 (cell 2) are neighbours.

```
msg:"hello drone 7" toPort:20007
```

![Direct delivery between two neighbouring drones](docs/screenshots/direct-delivery.png)

- **Left, sender.** The message goes out to all three drones in the config. A moment later the ACK for sequence number 1 comes back and is printed as a table of its fields.
- **Right, destination.** The message arrives with `TTL 2` and a `send-path` of just `20001`, so it came straight from the source. The drone prints it and broadcasts an ACK.
- Drone 20015 at cell 15 also receives both datagrams, but it is out of range and drops them without printing anything.

### 2. Moving a drone and relaying over two hops

Drone 20015 starts at cell 15, out of everyone's range. First it is moved to cell 4, which is 2 cells from drone 20007 but 3 cells from drone 20001. Then 20001 sends it a message:

```
move:4 toPort:20015
msg:"relay this to drone 15" toPort:20015
```

![Multi-hop relay through drone 20007](docs/screenshots/multi-hop-relay.png)

- **Destination (right).** `[MOVE] Changing my location to 4` shows the relocation. It prints twice because the move command arrives once directly and once through the relay.
- **Relay (bottom left).** Drone 20007 is in range of both ends. It logs `[FORWARDING]` for the data and `[FORWARDING-ACK]` for the reply.
- **Proof of the route.** The delivered message shows `send-path 20001,20007`, `location 2` (the relay's cell, not the sender's) and `TTL 1` (one hop used). The ACK the sender receives shows the reverse path, `20015,20007`.

The direct copy from 20001 also reached 20015, but it was dropped: cell 1 to cell 4 is a distance of 3.

### 3. Store and resend to a drone that was out of range

This time the message is sent while drone 20015 is still at cell 15 and unreachable. Nothing is delivered. A few seconds later, drone 20007 moves it into range:

```
msg:"are you out there?" toPort:20015      (typed on drone 20001)
move:4 toPort:20015                        (typed on drone 20007)
```

![A stored message delivered after the destination moves into range](docs/screenshots/store-and-resend.png)

- The first attempt dies quietly. Drone 20007 forwards it, but 20015 is too far away to accept it.
- After the move, the network goes idle. Twenty seconds later every drone prints `timeout!` and resends its stored copies.
- Drone 20015, now at cell 4, is in range of the relay. The message is delivered with the path `20001,20007` and acknowledged.
- The message arrives twice, because more than one drone resends its stored copy, so two ACKs are sent. The sender accepts the first and flags the second as `DUPLICATE ACK`.

## Code tour

Everything lives in `drone.c`.

| Area | Functions | Notes |
| --- | --- | --- |
| Socket setup | `verifyPortNumber`, `setupAddressAndBind`, `serverAddressConfig` | Creates and binds the UDP socket, builds peer addresses. |
| Main loop | `main` | `select()` over stdin and the socket, plus all deliver / forward / drop decisions. |
| Receiving | `recieveMsg`, `encodeMessage`, `parseMessage` | Reads a datagram and tokenizes it into key/value pairs. Spaces inside quoted values are temporarily swapped for `^` so the tokenizer does not split them. |
| Sending | `sendMessagesToServers`, `forwardMessagesToServers`, `sendMessage` | Originating a message and forwarding someone else's. |
| Acknowledgments | `broadcastAcknowledgment`, `msgFromStructToStringACK` | Builds the ACK by swapping the ports and resetting the TTL. |
| Reliability | `reSend`, `duplicateMessageCheck`, `deleteMessage` | Stored-message retransmission and cleanup. |
| Grid | `euclideanDistance` | Cell number to coordinates, then distance. |
| Peer table | `droneStructInit`, `findPartnerGivenPort`, `incrementMraForDrone`, `updateMyLocation` | Peers from `config.file`, with per-peer sequence and ACK counters. |

Main data structures:

- `struct messages` holds one parsed message: up to 30 key/value pairs, flags for ACK and move messages, and a resend counter. A drone stores up to 999 messages.
- `struct drones` holds one peer: address, port, location, last sequence number sent and most recent ACK received. A drone tracks up to 99 peers.

Protocol constants (`VERSION`, `TTL`, `RESEND`) are `#define`s at the top of the file.

## Known limitations

This was a class project, and it shows in a few places:

- Sequence numbers and TTL are encoded as a single character, so a drone can send only 9 messages to a given peer before the counter breaks.
- The peer list is static. Drones are read from `config.file` at startup and cannot join later. Log lines print a peer's configured location, even after it has moved.
- Duplicate suppression is best effort. As example 3 shows, the same message can be delivered more than once.
- Messages are plain text with no authentication or encryption. Any process that can reach the port can send a `move`.
- Input is trusted. Malformed messages and oversized fields are not handled gracefully.
- Tested with all drones on one machine over localhost.

## What I learned

- **Reliability is a design problem, not a feature of the network.** UDP hands you a datagram and nothing else. Sequence numbers, ACKs, timeouts and duplicate handling all had to be decided and built, and each one interacts with the others.
- **Flooding is easy; stopping the flood is the work.** TTL and the send-path exist only to keep forwarded messages from multiplying or looping.
- **`select()` makes a single thread go a long way.** One loop handles keyboard input, network traffic and timers without any threads or locks.
- **A wire format is a contract.** Every drone has to agree on field names, quoting and versioning, which is why the protocol carries a version number and ignores anything it does not recognize.
- **C makes you earn string handling.** Far more of the code is parsing and rebuilding messages than making networking calls.
