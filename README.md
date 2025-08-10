# Reliable UDP-Based Socket Library (MTP)

## Overview
This project implements **My Transport Protocol (MTP)**, a reliable, in-order, message-oriented transport protocol built over UDP sockets.  
It ensures end-to-end reliable flow control over unreliable communication channels using a **sliding window protocol**.  
The library provides socket-like APIs for applications and handles packet loss, retransmissions, and buffer management internally.

---

## Features
- **Custom transport protocol (MTP)** over UDP ensuring reliability and ordering.
- **Sliding window** based flow control with dynamic window size adjustment.
- **Static library (`libmsocket.a`)** implementing socket-like APIs:
  - `m_socket`
  - `m_bind`
  - `m_sendto`
  - `m_recvfrom`
  - `m_close`
- **Packet loss simulation** using `dropMessage(probability)` for testing.
- Support for **up to 25 concurrent MTP sockets**.
- **Garbage collection** for closed/orphaned sockets.
- **Threaded architecture**:
  - **Receiver thread** for message reception and ACK handling.
  - **Sender thread** for transmissions, timeouts, and retransmissions.
- **Shared memory + semaphores + mutexes** for thread-safe inter-process communication.

---

## Implementation Details

### Data Structures
**1. `sender_window`** – Represents the sender’s window.
- `size`: Window size.
- `sequence_numbers[]`: Sequence numbers of packets in the window.

**2. `receiver_window`** – Represents the receiver’s window.
- `size`: Window size.
- `sequence_numbers[]`: Sequence numbers expected by the receiver.

**3. `SM_` (Socket Manager)** – Maintains per-socket state.
- `free`: Whether the socket is available.
- `pid`: Process ID of the creator.
- `udp_sockfd`: UDP socket file descriptor.
- `ip_other`, `port_other`: Remote IP/port.
- `send_buffer[]`: Messages pending to send.
- `send_buffer_empty[]`: Flags for empty send slots.
- `sent_unack[]`: Flags for unacknowledged messages.
- `recv_buffer[]`: Messages received.
- `recv_buffer_empty[]`: Flags for empty receive slots.
- `swnd`: Sender window structure.
- `rwnd`: Receiver window structure.

**4. `sockinfo`** – Temporary structure for socket operations.
- `sockfd`: Socket FD.
- `ip`, `port`: Connection details.
- `err`: Error code.

---

### Key Functions

**1. `m_socket()`**
- Allocates a free socket entry from shared memory.
- Creates a corresponding UDP socket via the init process.
- Returns the MTP socket descriptor or `-1` on error.

**2. `m_bind()`**
- Binds an MTP socket to local/remote IP and port.
- Updates socket manager state with binding info.
- Returns error if binding fails.

**3. `m_sendto()`**
- Verifies destination address.
- Inserts message into sender buffer in sequence order.
- Returns `-1` if buffer full.

**4. `m_recvfrom()`**
- Retrieves the first in-order message from the receiver buffer.
- Updates receiver window state.
- Returns `-1` if no message available.

**5. `m_close()`**
- Waits until buffers are empty.
- Closes UDP socket.
- Cleans up socket manager entry.

**6. `dropMessage(prob)`**
- Simulates packet loss with given probability for testing.

---

## Thread Architecture

### Receiver Thread
- Uses `select()` to listen on multiple UDP sockets.
- Drops messages probabilistically using `dropMessage()`.
- Handles:
  - ACK processing (duplicate and new ACKs).
  - In-order and out-of-order message handling.
  - Duplicate ACK generation when receiver buffer regains space.

### Sender Thread
- Sleeps for `T/5` seconds.
- Retransmits messages on timeout.
- Sends new messages from send buffer.
- Adds MTP headers before sending.

### Main Thread
- Initializes shared memory and semaphores.
- Handles socket creation/binding requests from API calls.
- Spawns receiver and sender threads.

---

## Testing

Two applications were developed:
- **`user1.c`** – Acts as sender.
- **`user2.c`** – Acts as receiver.

Tested by transferring a **101 KB** file under various simulated loss probabilities (`p` = 0.05 to 0.5).  
Measured:
- **Actual packets** (expected for no loss).
- **Transmitted packets** (including retransmissions).

### Example Results (T = 5s, sender sleep = 1s)

| p     | Actual Packets | Transmitted Packets |
|-------|---------------|---------------------|
| 0.50  | 105           | 466                 |
| 0.45  | 105           | 324                 |
| 0.40  | 105           | 262                 |
| 0.35  | 105           | 238                 |
| 0.30  | 105           | 228                 |
| 0.25  | 105           | 193                 |
| 0.20  | 105           | 166                 |
| 0.15  | 105           | 139                 |
| 0.10  | 105           | 135                 |
| 0.05  | 105           | 127                 |

---

## Build Instructions

### Prerequisites
- GCC / Clang
- Linux environment (POSIX threads, semaphores, shared memory APIs)

### Compilation
```bash
# Build static library
make lib

# Build init process
make initmsocket

# Build sender and receiver apps
make user1
make user2
