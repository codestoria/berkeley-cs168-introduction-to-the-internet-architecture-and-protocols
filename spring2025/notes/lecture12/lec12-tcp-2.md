# TCP Implementation: Bytes, Handshakes, and Sliding Windows

> Based on UC Berkeley CS168 Lecture 12 (Part 1: TCP Implementation).

## Table of Contents

- [1. From Packet View to Byte View](#1-from-packet-view-to-byte-view)
  - [1.1 Why TCP Counts Bytes, Not Packets](#11-why-tcp-counts-bytes-not-packets)
  - [1.2 Building Segments from a Byte Stream](#12-building-segments-from-a-byte-stream)
  - [1.3 MSS and MTU: How Large Can a Segment Be?](#13-mss-and-mtu-how-large-can-a-segment-be)
  - [1.4 Initial Sequence Numbers and Security](#14-initial-sequence-numbers-and-security)
  - [1.5 Sequence Numbers and ACK Numbers](#15-sequence-numbers-and-ack-numbers)
  - [1.6 A Worked Example and the Off-by-One Rule](#16-a-worked-example-and-the-off-by-one-rule)
- [2. Connection State and Full Duplex Communication](#2-connection-state-and-full-duplex-communication)
  - [2.1 State Is Kept at the End Hosts](#21-state-is-kept-at-the-end-hosts)
  - [2.2 Full Duplex Means Two Byte Streams](#22-full-duplex-means-two-byte-streams)
  - [2.3 Both Sides Acknowledge Data](#23-both-sides-acknowledge-data)
- [3. Opening and Closing a TCP Connection](#3-opening-and-closing-a-tcp-connection)
  - [3.1 The Three-Way Handshake](#31-the-three-way-handshake)
  - [3.2 Encoding the Handshake in Sequence and ACK Numbers](#32-encoding-the-handshake-in-sequence-and-ack-numbers)
  - [3.3 Graceful Teardown with FIN](#33-graceful-teardown-with-fin)
  - [3.4 Abrupt Teardown with RST](#34-abrupt-teardown-with-rst)
  - [3.5 TCP States: A Simplified View](#35-tcp-states-a-simplified-view)
- [4. Piggybacking and Empty ACKs](#4-piggybacking-and-empty-acks)
  - [4.1 When There Is an ACK but No Data](#41-when-there-is-an-ack-but-no-data)
  - [4.2 The Piggybacking Trade-off](#42-the-piggybacking-trade-off)
  - [4.3 SYN-ACK Is Always Sent Immediately](#43-syn-ack-is-always-sent-immediately)
- [5. The Sliding Window in Byte Space](#5-the-sliding-window-in-byte-space)
  - [5.1 The Window Must Be Contiguous](#51-the-window-must-be-contiguous)
  - [5.2 When the Window Slides](#52-when-the-window-slides)
  - [5.3 Cumulative ACKs Define the Left Edge](#53-cumulative-acks-define-the-left-edge)
  - [5.4 Setting the Window Size](#54-setting-the-window-size)
- [6. Loss Detection and Retransmission in TCP](#6-loss-detection-and-retransmission-in-tcp)
  - [6.1 Duplicate ACKs as an Early Loss Signal](#61-duplicate-acks-as-an-early-loss-signal)
  - [6.2 One Retransmission Timer](#62-one-retransmission-timer)
  - [6.3 Retransmit the Left Edge of the Window](#63-retransmit-the-left-edge-of-the-window)
- [7. The TCP Header](#7-the-tcp-header)
  - [7.1 Ports](#71-ports)
  - [7.2 Sequence Number and Acknowledgment Number](#72-sequence-number-and-acknowledgment-number)
  - [7.3 Checksum](#73-checksum)
  - [7.4 Advertised Window](#74-advertised-window)
  - [7.5 Flags: SYN, ACK, FIN, RST](#75-flags-syn-ack-fin-rst)
  - [7.6 Other Header Fields](#76-other-header-fields)
- [8. Why TCP Has Endured and How It Has Evolved](#8-why-tcp-has-endured-and-how-it-has-evolved)
- [9. Summary](#9-summary)

---

## 1. From Packet View to Byte View

In earlier discussions, TCP was described in terms of **packets**: packet 1, packet 2, packet 3, and so on. That model is useful for intuition, but it is not how TCP is actually implemented. Real TCP counts **bytes**, not packets.

### 1.1 Why TCP Counts Bytes, Not Packets

Packets in a TCP connection are not necessarily the same size. One segment might carry 100 bytes, and another might carry 40 bytes. Because packet sizes vary, "packet number 5" is not a precise way to describe where data belongs in a stream.

TCP instead treats the connection as a **byte stream**. Each byte has a position in that stream, and TCP numbers the bytes. A TCP packet is then identified by the sequence number of its **first byte**.

This change matters because TCP's abstraction to the application is a reliable, in-order stream of bytes. The application does not think in packets. It writes bytes into a socket, and TCP decides how to package those bytes into segments for transmission.

The packet view is still useful for reasoning about windows, loss detection, and congestion control. But the implementation uses byte numbers.

### 1.2 Building Segments from a Byte Stream

A TCP sender does not usually receive the entire byte stream at once. The application may produce bytes gradually: a web server writes a response, a video application produces frames, or a program computes results and sends them as they become available.

The operating system's TCP implementation collects bytes as they arrive from the application. It forms a **segment** when one of two things happens:

1. **The segment is full.** Enough bytes have accumulated to reach the maximum segment size.
2. **A timer expires.** The sender has waited long enough for more bytes, so it sends the partial segment rather than waiting forever.

The sender then attaches a TCP header and sends the segment. The receiver processes the segment and places its bytes into the receiving byte stream.

A **segment** is simply the TCP term for a TCP packet. People often use "packet" and "segment" interchangeably when discussing TCP, but "segment" is the more precise term.

### 1.3 MSS and MTU: How Large Can a Segment Be?

TCP runs over IP. An IP packet must fit within the link's **Maximum Transmission Unit (MTU)**. The MTU is the largest packet a link can carry. In real networks, a common MTU is 1500 bytes. Packets larger than the MTU may be fragmented or dropped, and TCP wants to avoid that.

The TCP payload limit is called the **Maximum Segment Size (MSS)**. It is computed by subtracting the IP header and the TCP header from the MTU:

$$
\text{MSS} = \text{MTU} - \text{IP header size} - \text{TCP header size}
$$

The MSS tells TCP how many payload bytes it can put into one segment. A sender may send a segment smaller than the MSS, but it must not send more than the MSS in a single TCP payload.

This is the bridge between the byte-stream abstraction and the packet-based network: the application sees a stream, while TCP turns that stream into segments that fit inside IP packets.

### 1.4 Initial Sequence Numbers and Security

TCP does not start sequence numbering at zero. Instead, each side chooses an **Initial Sequence Number (ISN)** and counts upward from there.

For example, if the ISN is 120, the first data byte is numbered 121, the next is 122, and so on. The ISN itself is used during connection setup, and the first data byte comes after it.

Why not start at zero? The main reason is security. If sequence numbers were predictable, an attacker could try to inject a forged packet into a connection by guessing the sequence number. By choosing a random ISN, TCP makes that attack much harder. The attacker does not know where the byte stream begins, so it is difficult to craft a packet that the receiver will accept as part of the connection.

This does not change the basic byte-stream model. It only changes where the counting starts.

### 1.5 Sequence Numbers and ACK Numbers

TCP uses two related but different numbers:

- The **sequence number** of a segment is the number of the **first byte** in that segment.
- The **acknowledgment number** in an ACK is the number of the **next byte the receiver expects**.

Suppose a segment has sequence number $j$ and carries $b$ bytes. It contains bytes:

$$
j,\ j+1,\ \ldots,\ j+b-1
$$

The receiver has then received all bytes up through $j+b-1$. Therefore, the ACK number it sends is:

$$
j+b
$$

That is the next byte it wants to receive.

This is the **off-by-one rule** that often trips people up: the ACK number is **one more than the last byte received**, not the last byte itself. A useful way to remember it is:

> The ACK number is the first byte I have not yet received.

TCP uses **cumulative ACKs**. An ACK number $n$ means:

> I have received all bytes up to and including $n-1$. I now expect byte $n$.

If there is a gap in the received data, the ACK number stays at the beginning of the gap. For example, if the receiver has received bytes up through 100 and also bytes 105–110, but not 101–104, the cumulative ACK still says 101. It cannot advance past the missing bytes.

### 1.6 A Worked Example and the Off-by-One Rule

Suppose the sender transmits a segment with sequence number $j$ and length $b$. The segment carries bytes $j$ through $j+b-1$. The receiver responds with ACK number $j+b$.

The next segment the sender transmits should then begin with byte $j+b$, which matches the ACK number. That is a useful consistency check: the next sequence number often equals the previous ACK number.

If the receiver has a gap, the ACK number is lower than the highest byte received. This is exactly how cumulative ACKs work: they report the longest contiguous prefix of bytes received, not every out-of-order byte.

---

## 2. Connection State and Full Duplex Communication

TCP is implemented in the operating system at the end hosts. Routers in the middle of the network do not maintain TCP connection state. They forward IP packets and do not track which bytes have been acknowledged.

### 2.1 State Is Kept at the End Hosts

Each TCP connection requires state. The sender must remember:

- Which bytes have been sent.
- Which bytes have not been sent.
- Which bytes have been acknowledged.
- Which bytes have been sent but not yet acknowledged.
- When the retransmission timer should expire.

The receiver must remember:

- Which bytes have been received in order.
- Which bytes are out of order and must be buffered.
- Which bytes are still missing.

This state is maintained **per connection**. A computer with many TCP connections has separate state for each one. Routers do not need this state because TCP reliability is an end-to-end responsibility.

### 2.2 Full Duplex Means Two Byte Streams

TCP connections are **full duplex**. That means both sides can send and receive data at the same time on the same connection. We do not need one connection from A to B and a separate connection from B to A.

A full-duplex TCP connection therefore has two independent byte streams:

- The byte stream from A to B.
- The byte stream from B to A.

Each stream has its own sequence number space. A's bytes might be numbered starting at 15, while B's bytes might be numbered starting at 77. These numbers are independent.

This is conceptually like running two TCP connections in parallel, one in each direction, but bundled into a single connection.

### 2.3 Both Sides Acknowledge Data

Because both sides can send data, both sides must also send ACKs. When A sends data to B, A can also include an ACK for data that A has received from B. The same is true in the other direction.

This is why a TCP header has both a sequence number and an acknowledgment number:

- The **sequence number** refers to the sender's own byte stream.
- The **acknowledgment number** refers to the other side's byte stream.

That can be confusing at first, but it follows directly from full duplex communication. Each side is simultaneously a sender and a receiver.

---

## 3. Opening and Closing a TCP Connection

Before data can flow, both sides must agree on their initial sequence numbers. TCP uses a **three-way handshake** to do this.

### 3.1 The Three-Way Handshake

Suppose the client chooses initial sequence number $x$, and the server chooses initial sequence number $y$.

1. **Client sends SYN.**  
   The client sends a packet with the SYN flag set and sequence number $x$. This says: "I want to start a connection, and my initial sequence number is $x$."

2. **Server sends SYN-ACK.**  
   The server replies with the SYN flag set, its own sequence number $y$, and an ACK number of $x+1$. This says: "I received your initial sequence number $x$. My initial sequence number is $y$."

3. **Client sends ACK.**  
   The client replies with ACK number $y+1$. This says: "I received your initial sequence number $y$."

After this handshake, both sides know each other's ISN, and both sides know that the other side received their ISN. Data can now flow in both directions.

### 3.2 Encoding the Handshake in Sequence and ACK Numbers

TCP cannot send English messages like "My initial sequence number is 15." It encodes the information in the sequence and ACK fields.

- The SYN packet carries the sender's ISN in the sequence number field.
- The ACK number in the SYN-ACK is the client's ISN plus one, because the SYN itself consumes one sequence number.
- The final ACK carries the server's ISN plus one.

The SYN flag tells the receiver that the sequence number is an initial sequence number and should be treated specially. The ACK flag tells the receiver that the acknowledgment number is meaningful.

The very first SYN packet has the ACK flag off, because there is nothing to acknowledge yet. The SYN-ACK and the final ACK have the ACK flag on.

### 3.3 Graceful Teardown with FIN

When one side is done sending data, it sends a **FIN** packet. FIN means:

> I am done sending data, but I will still listen if you have more data to send.

This is a graceful close. The side that sends FIN may still receive data from the other side. The connection is then **half closed**: data can still flow in one direction, but not the other.

When the other side is also done sending, it sends its own FIN. Each FIN must be acknowledged, and like `SYN`, a `FIN` consumes one sequence number in its byte-stream numbering space (any payload bytes carried on a `FIN` segment also advance the sequence space). Once both sides have sent FIN and both FINs have been acknowledged on both directions, the connection is closed.

### 3.4 Abrupt Teardown with RST

TCP also has an abrupt close: the **RST** packet, or reset packet. RST means:

> This connection is over. I will not send more data, and I will not accept more data from you.

RST is used when something has gone wrong, such as a crash, a broken connection, or an invalid state. It is not acknowledged because the connection is being torn down immediately. Any data still in flight may be lost.

A graceful close is cooperative: both sides agree to finish. A reset is unilateral: one side declares the connection dead.

### 3.5 TCP States: A Simplified View

A TCP connection moves through states. A full TCP state diagram includes many error cases, but a simplified **active-closer** path looks like this (the passive closer transitions through `CLOSE_WAIT` and `LAST_ACK` during teardown):

1. **CLOSED** -> send SYN -> **SYN_SENT**
2. Receive SYN-ACK -> send ACK -> **ESTABLISHED**
3. Send FIN -> **FIN_WAIT_1**
4. Receive ACK -> **FIN_WAIT_2**
5. Receive FIN -> send ACK -> **TIME_WAIT**
6. Wait for a bounded period (typically $2 \times \text{MSL}$ so delayed segments from the old connection do not leak into a new one) -> **CLOSED**

The **ESTABLISHED** state is where normal data transfer happens. The states before it handle connection setup. The states after it handle teardown.

Different teardown orders produce different state paths. For example, the side that sends FIN first and the side that receives FIN first go through different states. The states also distinguish "I sent FIN but have not received its ACK" from "I sent FIN and have received its ACK." That distinction matters for handling errors and retransmissions.

You do not need to memorize the full diagram to understand TCP, but you should know that TCP maintains explicit connection state and that setup and teardown are part of the protocol.

---

## 4. Piggybacking and Empty ACKs

Because TCP is full duplex, a packet can carry both data and an ACK. Sometimes, however, a sender has an ACK to send but no data to send.

### 4.1 When There Is an ACK but No Data

Suppose A has received data from B and needs to acknowledge it, but A's application has no new data to send. A has two choices:

1. **Send an empty ACK immediately.**  
   The packet contains a TCP header with an ACK number but no payload.

2. **Wait and piggyback the ACK on future data.**  
   A delays the ACK, hoping that its application will soon produce data. Then A can send the ACK and the data in the same packet.

The second option is called **piggybacking**. It saves packets because the ACK rides along with data that was going to be sent anyway.

### 4.2 The Piggybacking Trade-off

Piggybacking sounds attractive, but it creates a timing problem. TCP runs in the operating system, and the operating system does not know when the application will produce more data. The application might send more data immediately, or it might never send more data.

If TCP waits too long, the sender on the other side may time out and retransmit unnecessarily; in practice, TCP stacks use **delayed ACK** timers (often capped around tens to hundreds of milliseconds) rather than waiting indefinitely, and combining delayed ACKs with Nagle's algorithm can introduce noticeable latency spikes. If TCP sends an empty ACK immediately, it avoids that delay risk at the cost of an extra packet. This is a practical trade-off in TCP implementation.

### 4.3 SYN-ACK Is Always Sent Immediately

One important exception is the SYN-ACK during connection setup. The server does not wait for application data before sending the SYN-ACK. It sends the SYN-ACK immediately because it carries the server's initial sequence number and the acknowledgment of the client's SYN. There is no reason to delay it.

---

## 5. The Sliding Window in Byte Space

Earlier, the window was described as a limit on the number of packets in flight. In TCP, the window is measured in bytes. The sender may have at most $W$ bytes in flight at a time.

### 5.1 The Window Must Be Contiguous

In the byte view, TCP uses a **contiguous sliding window**. The window is a continuous range of byte numbers. It cannot contain gaps.

For example, the window might cover bytes 15 through 26. That means bytes 15–26 are allowed to be in flight. Bytes beyond 26 are not yet allowed to be sent.

The window has a left edge and a right edge:

- The **left edge** is the first unacknowledged byte.
- The **right edge** is the left edge plus the window size.

If the window starts at byte 15 and has size 12, it covers bytes 15 through 26 inclusive, or the half-open range $[15, 27)$.

### 5.2 When the Window Slides

The window slides to the right when the byte at its left edge is acknowledged. If the sender receives an ACK that acknowledges bytes 15, 16, 17, and 18, the left edge moves to 19, and the window slides right by four bytes. The sender can then send four new bytes at the right edge.

If the receiver acknowledges bytes in the middle of the window but not the left edge, the window does **not** slide. For example, if the window is $[15, 27)$ and the receiver acknowledges bytes 19–22 but not byte 15, the left edge stays at 15. The window remains in place because TCP's cumulative ACK cannot advance past the missing byte 15.

This is the key difference between the packet view and the byte view. In the packet view, individual packets can be acknowledged independently. In the byte view, the window is contiguous, so it can only slide when the missing prefix is filled.

### 5.3 Cumulative ACKs Define the Left Edge

Cumulative ACKs and the sliding window fit together naturally. A cumulative ACK number $n$ means:

> I have received all bytes before $n$. The next byte I expect is $n$.

Therefore, the window must start at $n$. The ACK number defines the left edge of the window. The window size $W$ defines how far to the right the sender may send.

So:

- **Left edge** = ACK number from the receiver.
- **Right edge** = left edge + $W$.

### 5.4 Setting the Window Size

The window size $W$ is limited by two main factors:

1. **Flow control.**  
   The receiver advertises how much buffer space it has for out-of-order data. This is often called the **advertised window** or `rwnd` (in real TCP, the 16-bit header field can be multiplied by the **Window Scale** option negotiated during the handshake). If the receiver advertises space for only 5,000 more bytes (or `rwnd` equivalent to a few segments), the sender must not exceed that.

2. **Congestion control.**  
   The sender limits how much data it puts into the network so it does not overload the network. This limit is often called the **congestion window** or `cwnd`.

In the simplified model used in this lecture:

$$
W = \min(\text{flow control}, \text{congestion control})
$$

Flow control protects the receiver's buffer. Congestion control protects the network. The sender uses the smaller of the two limits.

| Dimension | `rwnd` (Flow Control) | `cwnd` (Congestion Control) |
| :--- | :--- | :--- |
| Primary owner | Receiver | Sender |
| Protects against | Receiver buffer overflow | Network queue buildup / loss |
| Signal source | Advertised window in TCP header | ACKs, RTT/delay, loss signals |

---

## 6. Loss Detection and Retransmission in TCP

TCP detects loss in two main ways: duplicate ACKs and a retransmission timer.

### 6.1 Duplicate ACKs as an Early Loss Signal

Suppose the receiver has received all bytes up through 100, and then byte 101 is lost. Later bytes arrive, but the cumulative ACK cannot advance past 100 because byte 101 is missing. The receiver keeps sending ACK 101.

The sender sees the same ACK number repeated. These are **duplicate ACKs**. If the sender receives three duplicate ACKs, it treats that as a strong signal that the byte at the left edge of the window is missing. It can retransmit immediately instead of waiting for a timeout.

This is the byte-level version of fast retransmit. The duplicate ACKs say: "Later data is arriving, but I am stuck at the same missing byte."

### 6.2 One Retransmission Timer

In the packet-based model, it was convenient to imagine a timer for every packet. In the byte-based implementation, packet boundaries are less clear, so TCP keeps one retransmission timer for the connection.

When the timer expires, the sender assumes that something at the left edge of the window was lost and retransmits. If the timer expires again, it retransmits again. The timer is a fallback for cases where duplicate ACKs do not arrive quickly enough.

### 6.3 Retransmit the Left Edge of the Window

TCP simplifies the ambiguity problem from cumulative ACKs by using a simple rule:

> When loss is detected, retransmit the byte at the left edge of the window.

The left edge is the first unacknowledged byte. If the sender receives three duplicate ACKs, or if the retransmission timer expires, it forms a segment starting at that left edge and sends it again.

This rule avoids having to guess which later packet was lost. With cumulative ACKs, the sender may not know exactly which out-of-order bytes arrived. But it always knows the left edge of the window, because that is defined by the cumulative ACK. Retransmitting the left edge is simple and safe.

In real TCP, receiving three duplicate ACKs typically triggers **fast recovery** (adjusting `cwnd` rather than collapsing straight to slow start, and using **SACK** when enabled to avoid blindly retransmitting already-received blocks). In this lecture's simplified model, the core takeaway remains: duplicate ACKs or a timeout trigger retransmission starting from the first unacknowledged byte.

---

## 7. The TCP Header

The TCP header contains the fields that support TCP's functionality. Each field exists for a reason.

### 7.1 Ports

TCP has a **source port** and a **destination port**. Ports provide demultiplexing at Layer 4: they tell the receiving operating system which application should receive the payload.

A server often listens on a well-known port, such as port 80 for HTTP. A client uses an ephemeral port chosen by the operating system. The pair of ports, together with the IP addresses, identifies the connection.

### 7.2 Sequence Number and Acknowledgment Number

The **sequence number** identifies the first byte of the sender's data in this segment. It refers to the sender's own byte stream.

The **acknowledgment number** is a cumulative ACK. It tells the other side which byte the sender expects next from the other side's byte stream.

Because TCP is full duplex, these two numbers refer to different directions:

- Sequence number: "Here is where my data starts."
- Acknowledgment number: "Here is the next byte I expect from you."

### 7.3 Checksum

The **checksum** detects corruption. The receiver verifies it. If the checksum fails, the segment is discarded. TCP then relies on retransmission to recover the lost data.

### 7.4 Advertised Window

The **advertised window** is used for flow control. It tells the other side how much buffer space the receiver has available for out-of-order data. If the receiver advertises a small window, the sender must slow down.

This protects the receiver from being overwhelmed by data that it cannot yet deliver to the application.

### 7.5 Flags: SYN, ACK, FIN, RST

TCP uses flag bits to indicate special control information:

- **SYN**: This segment carries an initial sequence number. Used at connection start.
- **ACK**: The acknowledgment number is meaningful. If the ACK flag is off, the acknowledgment field should be ignored.
- **FIN**: The sender is done sending data but will still listen for data from the other side.
- **RST**: Reset the connection immediately. The connection is over, and no more data will be accepted.

The first SYN packet has the ACK flag off because there is nothing to acknowledge yet. The SYN-ACK has both SYN and ACK set.

### 7.6 Other Header Fields

The TCP header also includes:

- **Header length (Data Offset)**: Tells the receiver how long the TCP header is (in 32-bit words). This is needed because TCP options can make the header variable length.
- **Urgent pointer**: Historically used to mark urgent data. It is rarely used today.
- **Reserved bits**: Set aside for future use (do not conflate them with congestion-notification **flags** such as `ECE` and `CWR` in modern TCP).
- **Options**: Variable-length fields for extra functionality (e.g., Window Scale, Timestamps, and SACK permitted).

After the header comes the TCP payload: the actual bytes of the byte stream.

---

## 8. Why TCP Has Endured and How It Has Evolved

TCP is not perfect, but it is remarkably successful. It has been the workhorse of the Internet for decades. The core ideas — byte stream abstraction, sequence numbers, cumulative ACKs, sliding windows, and retransmission — were largely correct from the beginning.

TCP has also evolved. Important changes include:

- **Congestion control** was added later. It was not part of the original TCP design.
- **RTT estimation** for retransmission timers has improved.
- **Initial sequence numbers** were changed from predictable values to random values for security.

TCP's success does not mean it is the final answer for every application. Video streaming, AI training, and other modern workloads may benefit from different reliability mechanisms, including coding-based approaches. But TCP remains the dominant reliable transport protocol, and its design choices illustrate the fundamental trade-offs in transport-layer reliability.

---

## 9. Summary

This lecture turned the conceptual reliability protocol from the previous lecture into a concrete TCP implementation (under CS168's simplified model).

- **Byte-stream numbering:** TCP numbers **bytes**, not packets; a segment's sequence number is its first byte, and a cumulative ACK is the next expected byte (the off-by-one rule). `SYN` and `FIN` each consume one sequence number.
- **Framing & ISN:** Payload size is bounded by **MSS** ($\text{MTU} - \text{IP header} - \text{TCP header}$), and initial sequence numbers are randomized for security.
- **Full duplex & lifecycle:** Connections are **full duplex** with two independent byte streams, open via a **three-way handshake**, and close gracefully (**`FIN`**) or abruptly (**`RST`**).
- **State & ACKs:** Connection state lives **per connection at end hosts** (routers stay stateless). ACKs may be empty or **piggybacked**, while `SYN-ACK` is sent immediately.
- **Sliding window:** The window is **contiguous** in byte space; cumulative ACKs set the **left edge**, `left edge + W` sets the **right edge**, and it slides only when the left edge is acknowledged.
- **Flow vs. congestion control:** Effective window size reflects the minimum of receiver-advertised flow control (**`rwnd`**) and sender-maintained congestion control (**`cwnd`**).
- **Loss & retransmission:** TCP relies on **duplicate ACKs** (3 dup ACKs for fast retransmit) and a **single retransmission timer** per connection, retransmitting the **left edge** of the window.
- **Header & evolution:** The TCP header carries ports, sequence/ACK numbers, checksum, advertised window, flags (`SYN`, `ACK`, `FIN`, `RST`), data offset, urgent pointer, reserved bits, and options — complemented over time by congestion control and better RTT estimation.
