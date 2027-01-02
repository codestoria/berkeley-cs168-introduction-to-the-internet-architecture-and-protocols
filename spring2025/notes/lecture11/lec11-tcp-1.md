# The Transport Layer: Ports, Reliability, Windows, Smarter ACKs, and Fast Retransmit

> Based on UC Berkeley CS168 Lecture 11.

## Table of Contents

- [1. Why Do We Need a Transport Layer?](#1-why-do-we-need-a-transport-layer)
- [2. Demultiplexing with Ports](#2-demultiplexing-with-ports)
  - [2.1 The Demultiplexing Problem at Layer 4](#21-the-demultiplexing-problem-at-layer-4)
  - [2.2 Well-Known Ports vs. Private Ports](#22-well-known-ports-vs-private-ports)
- [3. What Does Reliability Mean?](#3-what-does-reliability-mean)
  - [3.1 Delivery Models](#31-delivery-models)
  - [3.2 What "Guarantee" Really Means](#32-what-guarantee-really-means)
- [4. Building Reliability for a Single Packet](#4-building-reliability-for-a-single-packet)
  - [4.1 The Acknowledgment (ACK)](#41-the-acknowledgment-ack)
  - [4.2 Packet Loss and Timeouts](#42-packet-loss-and-timeouts)
  - [4.3 Corruption](#43-corruption)
  - [4.4 Delay](#44-delay)
  - [4.5 Duplication](#45-duplication)
  - [4.6 Reordering](#46-reordering)
  - [4.7 The Complete Single-Packet Protocol](#47-the-complete-single-packet-protocol)
  - [4.8 Key Takeaways](#48-key-takeaways)
- [5. Extending to Multiple Packets](#5-extending-to-multiple-packets)
  - [5.1 Sequence Numbers](#51-sequence-numbers)
  - [5.2 ACKs Must Also Carry Numbers](#52-acks-must-also-carry-numbers)
- [6. The Efficiency Problem: Stop-and-Wait](#6-the-efficiency-problem-stop-and-wait)
  - [6.1 In-Flight Packets](#61-in-flight-packets)
  - [6.2 Why Not Send Everything at Once?](#62-why-not-send-everything-at-once)
- [7. The Window: Limiting Packets in Flight](#7-the-window-limiting-packets-in-flight)
  - [7.1 Example](#71-example)
- [8. Setting the Window Size W](#8-setting-the-window-size-w)
  - [8.1 Goal 1: Fill the Pipe](#81-goal-1-fill-the-pipe)
  - [8.2 Goal 2: Flow Control](#82-goal-2-flow-control)
  - [8.3 Goal 3: Congestion Control](#83-goal-3-congestion-control)
  - [8.4 Putting It All Together](#84-putting-it-all-together)
- [9. Smarter Acknowledgments](#9-smarter-acknowledgments)
  - [9.1 The Problem with Individual Packet ACKs](#91-the-problem-with-individual-packet-acks)
  - [9.2 Full-Information ACKs](#92-full-information-acks)
  - [9.3 Cumulative ACKs](#93-cumulative-acks)
  - [9.4 Comparing the Three ACK Strategies](#94-comparing-the-three-ack-strategies)
- [10. Detecting Loss Early: Fast Retransmit](#10-detecting-loss-early-fast-retransmit)
  - [10.1 Timeout-Based Loss Detection Is Slow](#101-timeout-based-loss-detection-is-slow)
  - [10.2 Detecting Gaps with Individual and Full-Information ACKs](#102-detecting-gaps-with-individual-and-full-information-acks)
  - [10.3 Duplicate ACKs with Cumulative ACKs](#103-duplicate-acks-with-cumulative-acks)
  - [10.4 Fast Retransmit in Action with Individual ACKs](#104-fast-retransmit-in-action-with-individual-acks)
  - [10.5 The Ambiguity Problem with Cumulative ACKs](#105-the-ambiguity-problem-with-cumulative-acks)
  - [10.6 What the Sender Still Knows](#106-what-the-sender-still-knows)
- [11. An Alternative Approach: Redundancy and Coding](#11-an-alternative-approach-redundancy-and-coding)
- [12. Design Choices and Summary](#12-design-choices-and-summary)

---

## 1. Why Do We Need a Transport Layer?

Layer 3, the network layer, gives us global routing: any host can send a packet to any other host on the Internet. But IP has two fundamental limitations that make it insufficient for application programmers.

**First, IP is best-effort.** Packets can be lost, corrupted, reordered, delayed, or duplicated. Layer 3 makes no promises about delivery.

**Second, thinking in terms of individual packets is painful.** If you wanted to write a program that sends a file to someone, you would have to split the file into packets yourself, handle reassembly yourself, and deal with all the failure modes yourself. That is an unreasonable burden on every application developer.

Layer 4 exists to solve both problems. It builds new features on top of Layer 3 and gives programmers a more convenient abstraction. There are two main Layer 4 protocols:

| Protocol | Reliability | Abstraction |
|----------|-------------|-------------|
| TCP | Yes | Byte stream |
| UDP | No | Datagrams |

Both provide **demultiplexing with ports** and a **better programming abstraction**. TCP additionally provides **reliability**. This tutorial focuses on reliability, but ports and abstractions are equally important features of Layer 4.

A key structural fact: **the transport layer is implemented only at end hosts, not at intermediate routers.** Routers process Layers 1–3. End hosts process Layers 4 and 7. This follows from the end-to-end principle: reliability can be implemented in end hosts without router support, and implementing it in routers does not give you correctness anyway. Demultiplexing to applications and providing better abstractions are inherently end-host operations.

---

## 2. Demultiplexing with Ports

### 2.1 The Demultiplexing Problem at Layer 4

At Layer 3, a protocol field tells the receiver whether the payload is TCP or UDP. That is how Layer 3 demultiplexes to Layer 4.

At Layer 4, after you unwrap the TCP header, you face a similar problem: **which application at Layer 7 should receive this payload?** Your computer might be running Slack, an email server, and a web browser simultaneously, all using the Internet. Ports solve this problem. A port identifies the attachment point between an application and the operating system. The OS uses the port number to pass the packet to the correct application.

### 2.2 Port Ranges: Well-Known, Registered, and Dynamic Ports

Ports are 16 bits long, so the range is 0–65,535.

- **Well-known / system ports** (`0–1,023`): Public services use fixed, universally known port numbers, such as port 80 for HTTP.
- **Registered ports** (`1,024–49,151`): Assigned by IANA for specific applications or services, though often still used by user-space programs.
- **Dynamic / private / ephemeral ports** (`49,152–65,535`): Temporarily assigned by the OS for client-side connections. Nobody cares which specific number an ephemeral client socket gets.

Do not confuse **logical ports**, which are what we discuss here, with **physical ports**, which are hardware interfaces. This entire discussion is about logical ports.

---

## 3. What Does Reliability Mean?

Reliability has three goals:

1. **Correctness**: The destination receives all packets, with no corruption, in order.
2. **Timeliness**: We do not waste unnecessary time delivering packets.
3. **Efficiency**: We do not waste unnecessary bandwidth.

A protocol that sends every packet 1,000 times would be correct but extremely inefficient. We want something much better.

### 3.1 Delivery Models

- **Best effort**: Packets might arrive, might not. No guarantees.
- **At least once delivery**: Each packet arrives one or more times. Duplicates are acceptable.
- **Exactly once delivery**: Each packet arrives exactly once. Duplicates are not acceptable.

Going directly to exactly-once delivery is tricky. So we use **at-least-once delivery as a stepping stone**: first build a protocol that guarantees each packet arrives at least once, then discard duplicates to achieve exactly-once delivery. This two-step approach is much easier to design and reason about.

### 3.2 What "Guarantee" Really Means

TCP is not magic. If your computer has no Internet connection, TCP cannot deliver packets. When we say reliability is guaranteed, we mean: **either the packet successfully reaches its destination, or the protocol gives up and tells the application that it gave up.** You can never fail to deliver a packet and then falsely claim success.

---

## 4. Building Reliability for a Single Packet

We start with the simplest possible goal: reliably deliver **one single packet** with at-least-once delivery. We must solve the five best-effort problems: loss, corruption, delay, duplication, and reordering.

### 4.1 The Acknowledgment (ACK)

**Problem**: How does the sender know whether the packet was received?

**Solution**: The recipient sends back a confirmation message — an **acknowledgment (ACK)** — upon receiving the packet. Think of it as a receipt. This unlocks the ability to implement reliability.

### 4.2 Packet Loss and Timeouts

**Problem**: The packet is dropped in the network.

**Solution**: If the sender does not receive an ACK, the packet must have been dropped, so the sender should retransmit. But how long should the sender wait?

Set a **timer** when sending the packet. If the timer expires before an ACK arrives, retransmit the packet and restart the timer. When an ACK arrives, cancel the timer and stop.

**What if the ACK itself is dropped?** The sender times out, assumes the packet was lost, and retransmits. The recipient may receive the packet twice. That is fine — we are targeting at-least-once delivery, so duplicates are acceptable.

**How should the timer be set?** There is a trade-off:

- **Too long**: If the packet is dropped, the sender waits unnecessarily long before retransmitting, delaying delivery.
- **Too short**: The sender retransmits even though the original packet and ACK are still in flight, wasting bandwidth with unnecessary copies.

Ideally, the timer should be roughly equal to the **round-trip time (RTT)** — the time to send a packet and receive the reply. In practice, RTT is not fixed: packets take different paths, queues vary, and estimating RTT is difficult.

### 4.3 Corruption

**Problem**: The packet arrives, but some bits are corrupted.

**Solution**: Add a **checksum** to the packet. The recipient verifies the checksum; if it fails, the recipient **silently drops** the corrupted packet so it never enters delivery or reordering state.

There are two ways to inform the sender:

1. **Explicit negative acknowledgment (NACK)**: The recipient sends a message saying "I did not receive a correct packet, please resend." The sender retransmits immediately.
2. **No NACK, just silence**: The recipient sends neither ACK nor NACK. The sender times out and retransmits.

Both work. TCP does not use explicit NACK packets on the normal data path to request retransmissions, relying instead on timeouts and duplicate ACKs (with extensions such as SACK/DSACK providing selective feedback rather than full NACK semantics).

### 4.4 Delay

**Problem**: The packet is delayed in a queue.

Minor delays are not a problem: the ACK arrives before the timeout, and we win. If the delay is very long, the sender times out and retransmits. The recipient may receive two copies of the packet and send two ACKs. Both are fine under at-least-once delivery. As long as the sender receives one ACK, it knows the packet was received.

### 4.5 Duplication

**Problem**: The network duplicates the packet.

This is totally fine under at-least-once delivery. The recipient receives two copies, sends two ACKs, and the sender wins. Duplicates typically arise when some link implements link-level reliability incorrectly, but the end-to-end protocol does not care.

### 4.6 Reordering

With only one packet in flight, reordering is irrelevant. We will address it when we move to multiple packets.

### 4.7 The Complete Single-Packet Protocol

**Sender rules:**

1. Send the packet and start a timer.
2. If the timer expires before an ACK arrives, resend the packet and reset the timer.
3. Repeat until an ACK arrives.
4. When an ACK arrives, cancel the timer and stop.

**Recipient rules:**

1. When a packet arrives, send an ACK.

That is the entire protocol — four rules for the sender and one for the recipient — and it solves all five best-effort problems.

### 4.8 Key Takeaways

This simple protocol introduces four ideas that will appear repeatedly in more complex protocols:

- **Checksums** to detect corruption
- **Feedback** from the recipient to the sender, such as ACKs and optionally NACKs
- **Retransmission** of lost packets
- **Timeouts** to decide when to retransmit

It also demonstrates the value of **at-least-once delivery as a stepping stone**: because duplicates are acceptable, the protocol can be simple. To achieve exactly-once delivery, the recipient must track seen identifiers, such as sequence numbers, and discard duplicates rather than relying on stateless retransmission alone.

---

## 5. Extending to Multiple Packets

To send multiple packets reliably, reuse the single-packet protocol repeatedly: run it for packet 1, then packet 2, and so on.

### 5.1 Sequence Numbers

**Problem**: Packets may arrive out of order. If packet 2 arrives before packet 1, the recipient cannot deliver them to the application in the correct order.

**Solution**: Stamp each packet with a unique, increasing **sequence number**. The recipient uses sequence numbers to reorder packets before delivering them to the application.

### 5.2 ACKs Must Also Carry Numbers

An ACK that just says "ACK" is ambiguous when multiple packets are in flight. So ACKs must identify which packet they are acknowledging: "I acknowledge receipt of packet 1," "I acknowledge receipt of packet 2," and so on.

At this point, you have a correct reliability protocol, though it is extremely slow. Real TCP numbers bytes rather than discrete packets and typically uses cumulative ACKs indicating the next expected byte, but the same conceptual issues apply.

---

## 6. The Efficiency Problem: Stop-and-Wait

The protocol described above is called **stop-and-wait**: the sender sends one packet and then sits idle waiting for the ACK before sending the next packet. Each packet takes one full RTT to complete. To send four packets, you wait four RTTs. This is correct but wasteful.

**Why did we wait for the ACK before sending the next packet?** We did not have to. We can send multiple packets immediately, without waiting for ACKs, subject only to link bandwidth constraints.

### 6.1 In-Flight Packets

A packet is **in-flight** if it has been sent but not yet acknowledged. It is currently traveling through the network, or its ACK is traveling back. The sender knows it sent the packet but does not yet know whether it was received.

In the stop-and-wait approach, only one packet is in-flight at any time. In the improved approach, multiple packets are in-flight simultaneously, which dramatically shortens total transfer time.

### 6.2 Why Not Send Everything at Once?

If you have a large file, shoving the entire file into the network immediately is a bad idea:

- The network has bandwidth limits. Overloading it causes queues to build up and packets to be dropped.
- The sender itself may not have the capacity to transmit everything at once.
- The destination may not be able to process everything at once.

We need discipline. That discipline is the **window**.

---

## 7. The Window: Limiting Packets in Flight

The **window** is a limit $W$ on the number of packets that can be in-flight at any given time. Packets not yet sent are not in-flight. Packets that have been sent and acknowledged are not in-flight. Only packets that have been sent but not yet acknowledged count toward the window.

**How the window works:**

1. At the start, send up to $W$ packets.
2. When an ACK arrives, one packet leaves the window, so you can send the next packet in line.
3. Repeat.

This is not necessary for correctness — sending everything at once would work, and stop-and-wait would work — but it balances correctness with efficiency and avoids overloading the network.

### 7.1 Example

Suppose you want to send six packets and $W = 4$:

- Send packets 1, 2, 3, 4. Now the window is full; stop.
- When ACK 1 arrives, packet 1 leaves the window, so send packet 5.
- When ACK 2 arrives, send packet 6.

The first four packets go out immediately; packets 5 and 6 follow as ACKs return.

---

## 8. Setting the Window Size W

Choosing $W$ is a balancing act among three goals:

1. **Fill the pipe** — keep the sender busy and take advantage of network capacity. This pushes $W$ **up**.
2. **Flow control** — do not overload the recipient. This pushes $W$ **down**.
3. **Congestion control** — do not overload the network. This pushes $W$ **down**.

In practice, $W$ is set to the **minimum** of the values dictated by these three constraints.

### 8.1 Goal 1: Fill the Pipe

If $W$ is too small, the sender hits the limit and sits idle waiting for ACKs even though the network could handle more packets. We want the sender to be continuously transmitting.

**The formula:**

$$
W = \text{RTT} \times \text{Bandwidth}
$$

**Intuition**: During the first RTT — the time between sending packet 1 and receiving ACK 1 — the sender should be able to send packets continuously without stopping. Using illustrative teaching numbers, if the sender can transmit 10 packets per second and the RTT is 5 seconds, then it can send 50 packets before ACK 1 returns (real-world RTTs are typically much shorter, often milliseconds or less). So set $W = 50$. If $W$ were 20, the sender would send 20 packets and then idle for the remaining time, wasting capacity.

**What is "bandwidth" here?** It is the bandwidth of the **bottleneck link** — the slowest link on the path. If the worst link can carry 5 packets per second, your bandwidth is 5.

**A note on units**: Sometimes bandwidth is expressed in bits per second rather than packets per second. In that case, the left-hand side must also be in bits: multiply $W$, the number of packets, by the packet size. If bandwidth is 70 bits per second and each packet is 30 bits, then $W \times 30 = \text{RTT} \times 70$.

**Important**: This formula gives an **upper bound** on $W$. It pushes $W$ as high as necessary to keep the pipe full. The other two constraints will reduce it.

### 8.2 Goal 2: Flow Control

**Why the recipient can be overloaded**: TCP may deliver packets out of order. If the recipient receives packet 4 before packet 3, it cannot deliver packet 4 to the application — the byte stream abstraction requires in-order delivery. So the OS must **buffer** packet 4 in memory until packet 3 arrives. If packets 5, 6, and 7 also arrive before packet 3, they must all be buffered.

**The problem**: OS memory is finite. If too many out-of-order packets arrive, the buffer overflows.

**The solution**: Every time the recipient sends an ACK, it includes an **advertised window** — the amount of buffer space it has left. For example: "I only have space for two more packets." The sender must then set $W$ no greater than that number. If the recipient says it can hold 7 more packets, $W$ cannot exceed 7.

**Effect on $W$**: Flow control can only **decrease** $W$. You might have calculated $W = 50$ to fill the pipe, but if the recipient advertises space for only 10 packets, you must reduce $W$ to 10.

### 8.3 Goal 3: Congestion Control

**Why the network can be overloaded**: The Internet is shared. If you set $W$ to consume the entire bottleneck link bandwidth, you are hogging the link and starving other flows. That is rude and unfair.

**The solution**: You should only consume your **fair share** of the bandwidth. If two flows share a 1 Gbps link, a reasonable allocation is 0.5 Gbps each. Since $W$ is proportional to bandwidth, reducing your share of bandwidth means reducing $W$.

**How do you compute your fair share?** This is the job of **congestion control algorithms**. They monitor network conditions and output a bandwidth value to plug into the $W = \text{RTT} \times \text{Bandwidth}$ formula. If the network is congested, the algorithm outputs a small value, and $W$ decreases. If the network is empty, it outputs a large value, and $W$ increases.

Congestion control is a complex topic covered in later lectures. For now, treat it as a function that outputs a number: "I have decided you should send at most 7 packets at a time."

### 8.4 Putting It All Together

| Constraint         | Effect on $W$ | How it is determined                     |
| ------------------ | ------------- | ---------------------------------------- |
| Fill the pipe      | Increases $W$ | $W = \text{RTT} \times \text{Bandwidth}$ |
| Flow control       | Decreases $W$ | Advertised window, often called `rwnd`   |
| Congestion control | Decreases $W$ | Congestion window, often called `cwnd`   |

Ideally, $W = \min(\text{fill-pipe}, \text{flow-control}, \text{congestion-control})$.

**In practice**, end hosts cannot directly observe the bottleneck link or exact RTT distribution, and TCP caps sending by `rwnd` and `cwnd`, subject to socket and buffer limits. Under the simplifying assumption that `cwnd` stays within BDP-aligned bounds, notes often write:

$$
W = \min(\text{flow-control}, \text{congestion-control})
$$

This gives the same answer without needing to compute the difficult first term. In fact, one can show that the congestion window is always less than or equal to the fill-pipe value: with no congestion they are equal, and with congestion the congestion window is smaller.

---

## 9. Smarter Acknowledgments

So far, we have assumed that each received packet triggers an ACK, and that each ACK identifies the packet that triggered it. That works, but it is not always efficient. The ACK strategy is a major design choice.

There are three important strategies:

1. **Individual packet ACKs**
2. **Full-information ACKs**
3. **Cumulative ACKs**

### 9.1 The Problem with Individual Packet ACKs

With **individual packet ACKs**, each ACK corresponds to exactly one packet. If you send packet 2, the ACK says, "I received packet 2." If you send packet 4, the ACK says, "I received packet 4."

This is compact and simple. But it has an efficiency problem when an ACK is lost.

Suppose the sender sends packets 1, 2, 3, and 4, and all four packets are successfully received. However, the ACK for packet 2 is dropped. The sender hears:

- ACK 1: packet 1 was received.
- ACK 3: packet 3 was received.
- ACK 4: packet 4 was received.

The sender does **not** hear ACK 2. From the sender's point of view, packet 2 might have been lost. So the sender retransmits packet 2.

That works, but it is unnecessarily slow and wasteful. The sender spends extra time retransmitting packet 2 and waiting for its ACK again. It also wastes bandwidth by sending packet 2 twice. The sender is missing information: packet 2 was actually received, but the sender cannot know that from individual ACKs alone.

### 9.2 Full-Information ACKs

To fix this, make ACKs more informative. With a **full-information ACK**, the recipient does not just acknowledge the packet that triggered the ACK. It bundles all the information about packets received so far.

For example:

- When packet 1 arrives, the ACK says: "I have received packet 1."
- When packet 2 arrives, the ACK says: "I have received packets 1 and 2."
- When packet 3 arrives, the ACK says: "I have received packets 1, 2, and 3."
- When packet 4 arrives, the ACK says: "I have received packets 1, 2, 3, and 4."

Now suppose the ACK for packet 2 is dropped. That is okay. The later ACK for packet 3 says that packets 1, 2, and 3 were received, and the ACK for packet 4 says that packets 1, 2, 3, and 4 were received. The sender can conclude that packet 2 was received. There is no need to retransmit packet 2.

This is the core benefit of full-information ACKs: **they avoid unnecessary retransmissions because later ACKs carry information about earlier packets.**

But full-information ACKs have a scaling problem: the lists can get long.

To make the list more compact, the recipient can abbreviate consecutive packets. Instead of writing "1, 2, 3, 4, 5, ..., 100," it can say: "I have received everything from 1 to 100." If it has also received packet 112, it can say: "I have received everything from 1 to 100, plus packet 112."

In general, a full-information ACK can be written as:

- "I have received all packets up to and including $n$."
- "I have also received these scattered packets beyond $n$."

This is more compact than listing every packet individually.

Unfortunately, even this compact format can become very long. Suppose every even-numbered packet is dropped, so only packets 1, 3, 5, 7, 9, and so on arrive. The recipient can say "I have received everything up to 1," but it cannot extend the consecutive range to 2 because packet 2 was not received. So the ACK becomes:

- "I have received everything up to 1, plus 3, 5, 7, 9, ..."

If this continues for a long time, the list of scattered packets becomes very long. Full-information ACKs give complete information, but they do not scale well in pathological cases.

### 9.3 Cumulative ACKs

A **cumulative ACK** is a middle ground. It is essentially a full-information ACK without the bonus list of out-of-order packets.

A cumulative ACK contains a single number $n$, meaning:

> "I have received all packets up to and including $n$."

For example, if the recipient has received everything up to 100, plus a bunch of scattered packets after 100, the cumulative ACK says only: "I have received everything up to 100." The scattered packets after 100 are not mentioned. They could be included, but that would take more space, so cumulative ACKs throw that information away.

This is very compact: it is just one number. It also fixes some of the individual-ACK problem. If ACK 2 is lost, but a later cumulative ACK says "I have received everything up to 10," the sender knows that packet 2 was received because packet 2 is part of the range up to 10.

However, cumulative ACKs lose information. In the case where every even packet is dropped, every cumulative ACK may say:

- "I have received everything up to 1."
- "I have received everything up to 1."
- "I have received everything up to 1."

Even though packets 3, 5, 7, and 9 were received, the cumulative ACK cannot extend the range beyond 1 because packet 2 is missing. So all of those ACKs look identical. The sender cannot tell whether packets 3, 5, 7, and 9 were received or not.

That is the trade-off: cumulative ACKs are compact, and they often help recover from lost ACKs, but they can introduce ambiguity when there are gaps.

TCP uses cumulative ACKs as its middle-ground approach. TCP typically numbers bytes rather than packets, but the same idea applies: the ACK number says that all bytes up to that number have been received.

### 9.4 Comparing the Three ACK Strategies

| Strategy | Information | Size | Main Strength | Main Weakness |
|----------|-------------|------|---------------|---------------|
| Individual packet ACK | Only the packet that triggered the ACK | Very compact | Simple; gap is obvious | Lost ACK can cause unnecessary retransmission |
| Full-information ACK | All packets received so far | Can be large | Complete information; avoids unnecessary retransmission | Lists can grow very long |
| Cumulative ACK | Highest number such that all previous packets were received | Very compact | Good middle ground; often recovers from lost ACKs | Loses information about out-of-order packets; can create ambiguity |

The key lesson is that ACK design is a trade-off between **information** and **compactness**. Individual ACKs are compact but give little information. Full-information ACKs give complete information but can be verbose. Cumulative ACKs are compact and often sufficient, but they can hide important details.

---

## 10. Detecting Loss Early: Fast Retransmit

So far, the main way to detect a lost packet is to wait for a timeout. The timeout is roughly proportional to the RTT, and in real life it is usually a few milliseconds. That works, but it is slow: the sender must wait for the timer to expire before retransmitting.

ACKs can help detect loss earlier. This is the idea behind **fast retransmit**.

### 10.1 Timeout-Based Loss Detection Is Slow

With timeout-based loss detection, the sender starts a timer when it sends a packet. If the timer expires before an ACK arrives, the sender assumes the packet was lost and retransmits it.

The sender keeps a timer for every packet it sends. If it sends 10 packets, it starts 10 timers based on when those packets were initially sent. If any timer expires, the sender assumes the corresponding packet was lost and retransmits it. If an ACK arrives for a packet, the sender cancels that packet's timer.

Timeouts are still useful as a fallback. But they are not the fastest way to detect loss.

### 10.2 Detecting Gaps with Individual and Full-Information ACKs

Suppose the sender receives ACKs for packets 1, 2, 3, 4, 6, 7, and 8. What probably happened to packet 5?

Packet 5 was probably lost. The sender received everything around 5, but not 5 itself. That gap is a clue.

More formally, a packet can be declared lost if $K$ later packets have been acknowledged. A common choice is $K = 3$. So if packet 5 is missing, and packets 6, 7, and 8 have been acknowledged, that is a strong indication that packet 5 was lost. The sender can retransmit packet 5 immediately instead of waiting for the timeout.

This is much faster than waiting for a timeout. Depending on the network, inter-packet arrival gaps are often on the order of microseconds (or sub-microsecond/nanoseconds inside a datacenter), whereas RTO timeouts are typically on the order of milliseconds or longer. Waiting for a few later packets is much faster than waiting for a timeout.

With **individual ACKs**, the gap is obvious. The sender receives separate ACKs for packets 1, 2, 3, 4, 6, 7, and 8. It can see that packet 5 is missing and that three later packets, 6, 7, and 8, have arrived. So it retransmits packet 5.

With **full-information ACKs**, the gap is also clear. An ACK might say: "I have received everything up to 4, plus 6, 7, and 8." The sender can deduce that packet 5 is missing and that three later packets arrived. So it retransmits packet 5.

### 10.3 Duplicate ACKs with Cumulative ACKs

Cumulative ACKs make gap detection trickier. When there is a gap, a cumulative ACK does not tell you what happened after the gap.

Suppose packets 1, 2, 3, and 4 arrive normally. Then packet 5 is dropped. Packet 6 arrives. The recipient has received 1, 2, 3, 4, and 6, but not 5. What cumulative ACK should it send?

It cannot say "I have received everything up to 6," because packet 5 is missing. The highest number it can claim is 4. So the ACK for packet 6 says: "I have received everything up to 4."

Now packet 7 arrives. The recipient has received 1, 2, 3, 4, 6, and 7, but still not 5. The cumulative ACK again says: "I have received everything up to 4."

Packet 8 arrives. The cumulative ACK again says 4. The sender sees a sequence of ACKs like:

- ACK 1
- ACK 2
- ACK 3
- ACK 4
- ACK 4
- ACK 4
- ACK 4

The ACK number has stopped increasing. That is the clue. The recipient is receiving later packets, but it cannot report them because it is stuck at the gap. The sender sees **duplicate ACKs**.

If the sender receives three duplicate ACKs for the same number, it can infer that later packets are arriving but the next packet is missing. For example, if ACK 4 is repeated three times beyond the original ACK 4, the sender can infer that packet 5 is missing and retransmit packet 5.

This is the cumulative-ACK version of fast retransmit: **duplicate ACKs signal a gap.**

### 10.4 Fast Retransmit in Action with Individual ACKs

Consider an example with individual ACKs. Assume:

- $K = 3$: after three later ACKs, declare the missing packet lost.
- $W = 6$: at most six packets can be in flight.
- Packets 3 and 5 are lost.
- Packets 1 and 2 have already been acknowledged.

Packets 3, 4, 5, 6, 7, and 8 are in-flight. The window is full.

Packet 3 is lost, so no ACK arrives for 3. Packet 4 arrives, so ACK 4 arrives. The sender can now send packet 9 because one packet has left the window. Packet 5 is lost, so no ACK arrives for 5. Packet 6 arrives, so ACK 6 arrives, and the sender can send packet 10. Packet 7 arrives, so ACK 7 arrives, and the sender can send packet 11.

Now the sender has received ACKs for 4, 6, and 7. Those are three packets after packet 3. The sender can declare packet 3 lost and retransmit packet 3.

Later, packet 8 arrives. The sender has now received ACKs for 6, 7, and 8, which are three packets after packet 5. So the sender can declare packet 5 lost and retransmit packet 5.

Both lost packets are retransmitted quickly, without waiting for a timeout. This is fast retransmit working as intended.

### 10.5 The Ambiguity Problem with Cumulative ACKs

Now consider the same situation with cumulative ACKs. Assume the same parameters: $K = 3$, $W = 6$, and packets 3 and 5 are lost.

Packets 1 and 2 have been acknowledged. Packets 3 through 8 are in-flight. Packet 3 is lost. Packet 4 arrives, but because packet 3 is missing, the cumulative ACK says: "I have received everything up to 2." This is a duplicate ACK, because the ACK for packet 2 also said 2.

Packet 5 is lost. Packet 6 arrives, and the cumulative ACK again says 2. Packet 7 arrives, and the cumulative ACK again says 2. Now the sender has seen three duplicate ACKs for 2. That is a clear signal that packet 3 is missing. The sender retransmits packet 3.

So far, so good. The first retransmission is unambiguous: duplicate ACK 2 means the gap starts at packet 3.

But now packet 8 arrives, and the cumulative ACK still says 2. Packet 9 arrives, and it still says 2. Packet 10 arrives, and it still says 2. The duplicate ACK counter keeps growing: it goes from 3 to 4, 5, 6, and beyond.

Now the sender faces a problem. It knows that later packets are arriving, but the cumulative ACK does not say which ones. The sender does not know whether packets 4, 5, 6, 7, 8, 9, or 10 were received. It only knows that everything up to 2 was received, and that some later packets arrived.

So which packet should the sender retransmit next? Packet 4? Packet 5? Packet 3 again? The sender cannot tell. The cumulative ACK has discarded the information about out-of-order packets, and that information is exactly what the sender needs.

This is the ambiguity problem with cumulative ACKs. The first retransmission is usually clear: duplicate ACKs for 2 mean packet 3 is missing. But after that, if multiple packets are lost, the duplicate ACK number alone does not reveal which later packets arrived and which were lost.

TCP lives with this ambiguity. In practice, there are ad hoc heuristics, but cumulative ACKs do not provide enough information to resolve every case perfectly. This is a downside of using cumulative ACKs.

### 10.6 What the Sender Still Knows

Even when cumulative ACKs are ambiguous, the sender still has a pacing signal:

- **In this simplified sliding-window model**: each ACK — including a duplicate ACK — is treated as freeing one conceptual slot, so the sender can keep sending new packets up to the window bound.
- **In real TCP**: duplicate ACKs do **not** advance `SND.UNA` or retire bytes from the send buffer; instead, **Fast Recovery** inflates `cwnd` (typically by 1 MSS per duplicate ACK after the threshold) to allow new transmissions while keeping total in-flight data bounded.

In both cases, the ambiguity lies in *which* specific out-of-order packets were lost or delivered after the gap, not in whether the sender has any rule for pacing further packets.

This is an important distinction:

- **Sending new packets**: safe, because each ACK frees one window slot.
- **Retransmitting lost packets**: sometimes ambiguous with cumulative ACKs when multiple packets are lost.

---

## 11. An Alternative Approach: Redundancy and Coding

Everything so far has assumed that reliability is achieved by **retransmitting lost packets**. That is the TCP approach. But there is another world of reliability protocols that does not rely on retransmission at all.

The idea is to **encode redundancy into the data itself**. This is related to error-correcting codes and coding schemes.

Suppose you want to send five packets. Instead of sending those five packets directly, you encode them into 20 packets. Each of the 20 packets contains some useful information about the original five packets. With a strong erasure code (such as an MDS code), receiving any $k$ coded packets suffices to reconstruct all five original packets; fountain/Raptor codes generalize this idea so a receiver can decode once it collects roughly $k(1 + \varepsilon)$ packets from a large stream.

That is a powerful property. It does not matter which 10 packets arrive. Any 10 of them are enough.

This kind of scheme is used in coding theory and appears in systems such as fountain codes and raptor codes. It is not free, however. Encoding redundancy costs bandwidth: to send five packets of original data, you may need to send 20 packets. The efficiency depends on the ratio between the number of packets you must receive and the number of packets you send.

For example:

- A strong scheme might require only 8 of 20 packets to recover the original five.
- A weaker scheme might require 15 of 20 packets to recover the original five.

Historically, TCP-style retransmission won as the dominant approach to reliability. But coding-based approaches may become more attractive in some modern applications. For example, in video streaming, sending 20 packets where any 10 can reconstruct the video may be better than waiting for one stuck packet to be retransmitted repeatedly while the video buffers.

This is an exotic alternative, but it is worth knowing that reliability does not have to mean retransmission. It can also mean **redundant encoding**.

---

## 12. Design Choices and Summary

The building blocks of TCP-style reliability are:

- **Checksums** for detecting corrupt packets
- **Acknowledgments** to indicate that a packet was received
- **Timeouts** for deciding when to retransmit
- **Retransmissions** for resending lost packets
- **Sequence numbers** for reordering lost and out-of-order packets
- **Windows** to limit how many packets can be sent but not yet acknowledged

Along the way, there are many design choices. TCP made one set of choices, but other protocols could make different ones.

| Design Choice | TCP's Choice | Alternatives |
|---------------|--------------|--------------|
| Corruption feedback | No NACK; let the sender time out | Explicit NACK |
| ACK type | Cumulative ACKs | Individual packet ACKs; full-information ACKs |
| Loss detection | Timeouts plus fast retransmit | Timeouts only; ACK-based detection only |
| Window size | Set by flow control and congestion control | Fixed window; $W = 1$ gives stop-and-wait |
| Reliability mechanism | Retransmission | Redundancy and coding |

For example, setting $W = 1$ turns the protocol into **stop-and-wait**: send one packet, wait for the response, then send the next. That is a valid design, just a slow one.

Another related protocol family is **Go-Back-N**, which is a cousin of TCP-style reliability. It is not exactly TCP, but it illustrates that reliability protocols can differ in how they handle retransmission and acknowledgments.

The main lesson is that these design choices are **trade-offs**. It is useful not only to know what TCP does, but also to understand the alternatives and why TCP's designers chose one option over another. TCP chose cumulative ACKs as a middle ground between compact individual ACKs and verbose full-information ACKs. TCP uses timeouts as a fallback and duplicate ACKs as an early signal for fast retransmit. TCP accepts some ambiguity when multiple packets are lost because cumulative ACKs do not carry full information.

That is the conceptual side of TCP reliability. The next step is to turn these ideas into an actual TCP implementation.
