# Congestion Control in Practice and Router Assistance: Loss-Based Limits, Fair Queuing, and Explicit Signals

> Based on UC Berkeley CS168 Lecture 15 (Part 1).

## Table of Contents

- [1. From the Throughput Model to Practical Problems](#1-from-the-throughput-model-to-practical-problems)
- [2. Five Problems with Host-Only Loss-Based Congestion Control](#2-five-problems-with-host-only-loss-based-congestion-control)
  - [2.1 Corruption Is Mistaken for Congestion](#21-corruption-is-mistaken-for-congestion)
  - [2.2 Short Connections Get Stuck in Slow Start](#22-short-connections-get-stuck-in-slow-start)
  - [2.3 Loss Arrives Too Late: Queues and Buffer Bloat](#23-loss-arrives-too-late-queues-and-buffer-bloat)
  - [2.4 Cheating and Fairness](#24-cheating-and-fairness)
  - [2.5 Reliability and Congestion Control Are Intertwined](#25-reliability-and-congestion-control-are-intertwined)
- [3. Router-Assisted Congestion Control](#3-router-assisted-congestion-control)
  - [3.1 Fairness Enforcement with Multiple Queues](#31-fairness-enforcement-with-multiple-queues)
  - [3.2 Max-Min Fairness and Round-Robin Scheduling](#32-max-min-fairness-and-round-robin-scheduling)
  - [3.3 A Formal View of Max-Min Fairness](#33-a-formal-view-of-max-min-fairness)
  - [3.4 Unequal Packet Sizes and Fair Queuing](#34-unequal-packet-sizes-and-fair-queuing)
  - [3.5 Practical Limits, Isolation, and Fairness Granularity](#35-practical-limits-isolation-and-fairness-granularity)
  - [3.6 Fair Queuing Does Not Eliminate Congestion](#36-fair-queuing-does-not-eliminate-congestion)
- [4. Explicit Congestion Notification](#4-explicit-congestion-notification)
- [5. Summary](#5-summary)

---

## 1. From the Throughput Model to Practical Problems

Congestion control is the set of mechanisms that decide how fast a sender should transmit so that it does not overload the network. In TCP-style congestion control, the sender mainly uses **packet loss** as a congestion signal: if an ACK does not arrive, the sender assumes the network is congested and reduces its sending rate.

A previous lecture derived an approximate throughput model for TCP under loss-based congestion control:

$$
\text{Throughput} \approx \frac{\text{MSS}}{\text{RTT}} \cdot \frac{C}{\sqrt{p}}
$$

where:

- **MSS** is the maximum segment size,
- **RTT** is the round-trip time,
- **p** is the packet loss probability,
- **C** is a constant.

The exact constant matters less than the dependencies.

### Key lessons from the model

1. **Lower RTT gives higher throughput.**  
   Two hosts that are close together exchange packets and ACKs faster. Under AIMD, each ACK allows the sender to increase its rate. Therefore, nearby connections can ramp up faster and achieve better performance than distant connections. This is an inherent consequence of ACK-clocked congestion control, not an implementation bug.

2. **Higher loss reduces throughput.**  
   More loss means a lower sending rate. The $1/\sqrt{p}$ term captures this.

3. **The model suggests an alternative to sawtooth behavior.**  
   TCP congestion control oscillates: the rate increases, then is cut in half, then increases again. This is the familiar **sawtooth** pattern. Some applications dislike this choppy behavior. Instead, an application could estimate a suitable rate from the equation and send at a nearly constant rate, adjusting only when MSS, RTT, or loss probability changes. This approximates TCP's average bandwidth without the sawtooth, though it is not exactly equivalent.

The model is useful, but real congestion control still has several practical problems. Some are limitations we try to fix. Others are consequences we simply have to live with.

---

## 2. Five Problems with Host-Only Loss-Based Congestion Control

TCP detects congestion mainly by observing **loss**. If an ACK does not arrive, TCP assumes the network is congested and reduces its rate. This design is simple and decentralized, but it creates five important issues.

The phrase **host-only** matters here: end hosts run the congestion-control algorithm, while routers simply forward packets and drop them when queues overflow. Routers do not explicitly tell hosts how fast to send. That simplicity is attractive, but it also creates the problems below.

---

### 2.1 Corruption Is Mistaken for Congestion

TCP treats any lost packet as evidence of congestion. But a packet can be lost for reasons other than congestion. For example, a bit may be corrupted on a wireless link. The receiver detects the corruption with a checksum and drops the packet. No ACK comes back, so TCP assumes congestion and slows down.

That is wrong: the network may not have been congested at all. The packet was simply corrupted.

This matters because loss-based congestion control cannot distinguish:

- **Congestion loss**: a queue overflowed because the network is busy.
- **Corruption loss**: a bit error caused the packet to be discarded.

If a link corrupts many packets, TCP will reduce its rate even when the network is not congested. The throughput equation can still be used to estimate what TCP will do on such a link, but the behavior is clearly suboptimal.

**Core idea:** loss is not always a congestion signal. A host-only loss-based design cannot tell the difference.

---

### 2.2 Short Connections Get Stuck in Slow Start

Many TCP connections are very short. A user may open a web page, fetch a small object, and close the connection after sending only one packet or a few packets. In real Internet traffic, a large fraction of connections send very little data.

Congestion control, however, is designed to start cautiously. TCP begins with **slow start**:

- Start with a small congestion window, typically `cwnd = 1`.
- Send one packet.
- When the ACK returns, increase the window and send more packets.

If a connection only needs to send three packets, it may proceed as follows:

1. Send one packet and wait for the ACK.
2. After the ACK, send two more packets.
3. The connection is done.

That takes roughly two round trips just to send three packets. The sender never had time to discover a good rate. It spent the entire connection ramping up and then finished.

Short connections also suffer another problem: they may never generate enough duplicate ACKs to trigger fast retransmit or fast recovery. If a connection sends only two packets, it cannot produce three duplicate ACKs. If a packet is lost, the only recovery mechanism may be a timeout, which is slower.

A partial fix is to start with a larger initial window, such as `cwnd = 10`, instead of `cwnd = 1`. Very short connections can then send all their packets immediately. This improves small transfers, but it is only a partial fix.

**Core idea:** congestion control is optimized for long-lived flows that have time to ramp up. Short flows often finish before they ever reach an efficient rate.

---

### 2.3 Loss Arrives Too Late: Queues and Buffer Bloat

TCP uses loss as a congestion signal. But loss occurs only **after** a queue is already full and packets are being dropped. By that time, congestion has already happened.

This is like driving a car until the wheels fall off and only then taking it to a mechanic. A better system would warn you before the breakdown.

Because TCP waits for loss, routers build up large queues before anyone slows down. Those queues increase delay for everyone sharing the router. A large file transfer can fill the queue, and a small request from another user may get stuck behind it. Thus, one flow's congestion control can hurt other flows' latency.

This problem becomes worse with very long router queues. A long queue sounds good because it avoids drops, but it can cause **buffer bloat**:

- The queue fills up.
- Packets wait a long time.
- No packet is dropped, so no sender receives a loss signal.
- Nobody reduces their rate.
- Everyone experiences high delay.

Eventually a packet is dropped, but only after everyone has already suffered. Sometimes shorter queues are better: they produce an earlier loss signal, so senders back off sooner.

One alternative is **delay-based congestion control**. Instead of waiting for loss, the sender measures RTT. If RTT starts increasing, queues are building, so the sender slows down. This is attractive, but the signal is murky. Is 10 seconds delayed? Is 10.1 seconds delayed? Loss is binary and clear; delay is continuous and harder to interpret. Delay-based congestion control is an active research area.

**Core idea:** loss is a late signal. By the time a packet is dropped, queues may already be long and delay may already be high.

---

### 2.4 Cheating and Fairness

TCP congestion control is decentralized. Every host runs its own algorithm. There is no central police enforcing that everyone follows the rules.

That creates an incentive to cheat. A malicious or aggressive user could:

- Ignore congestion control and send at the maximum rate.
- Increase the congestion window faster than AIMD allows.
- Start with a much larger initial window.
- Open many connections and get more total bandwidth.

In the simple AIMD fairness picture, two honest flows increase equally. If one flow cheats by increasing twice as fast, the system can settle at an unfair point. In the lecture's illustrative example, the cheating flow ends up with roughly twice the bandwidth of the honest flow (such as a 2/3 versus 1/3 split), though exact equilibrium shares depend on backoff rules, RTTs, and loss synchronization.

Why doesn't the Internet collapse from cheating?

There are several reasons:

1. **Most users do not modify TCP in their operating system.**  
   TCP is implemented in the OS. Cheating requires changing system code, which is difficult and offers little practical benefit for most users.

2. **Even cheaters often still adjust.**  
   A user who increases faster may still slow down when congestion occurs. The network is not overwhelmed by a flow that never backs off.

3. **Multiple connections still back off.**  
   Opening ten connections gives more bandwidth, but those connections still run congestion control and reduce their rates under congestion.

4. **Cheating is hard to measure.**  
   Since TCP runs on end hosts, there is no global view of what every host is doing.

There have been real accidents. A large company once released a delay-based congestion-control algorithm that was unintentionally unfair because of a bug. Other users noticed, reported it, and the company fixed the code.

**Core idea:** decentralized congestion control depends on voluntary cooperation. Fairness is not enforced by the network, so cheating is possible, but deployment realities keep the Internet from collapsing.

---

### 2.5 Reliability and Congestion Control Are Intertwined

TCP implements both reliability and congestion control in the same protocol. They are tightly coupled.

For example, TCP uses **duplicate ACKs** both as a reliability signal and as a congestion signal. Duplicate ACKs help trigger fast retransmit, and they also tell congestion control that a packet was lost. If TCP changed from cumulative ACKs to selective ACKs, congestion control would also need to change, because its loss-detection logic depends on duplicate ACKs.

This coupling creates a modularity problem. Sometimes an application wants one feature but not the other:

- **Video streaming** may want congestion control but not reliability. If a packet is late, the application may prefer to skip it and continue rather than wait for retransmission.
- **A sensor that sends one packet per hour** may want reliability but not congestion control. One packet per hour will not congest the network.

With TCP as commonly implemented, you get both reliability and congestion control together. If you want only one, you often need a different design. Bare UDP itself provides no ACKs or duplicate ACKs, so doing congestion control over UDP is not built in — though modern protocols like QUIC implement their own ACK, loss-detection, and congestion-control machinery on top of UDP.

**Core idea:** TCP bundles reliability and congestion control. That is convenient for many applications, but it makes it hard to separate the two when an application needs only one.

---

## 3. Router-Assisted Congestion Control

So far, congestion control has been entirely host-based. End hosts run algorithms, observe ACKs and losses, and adjust their rates. Routers simply forward packets and drop them when queues overflow.

Routers could help. They see traffic from many flows and can enforce fairness or give congestion hints. This section examines router-assisted congestion control.

---

### 3.1 Fairness Enforcement with Multiple Queues

One way routers can help is to enforce fairness directly. Instead of putting every packet into one FIFO queue, a router can classify packets into separate queues by flow, customer, or group.

If each flow has its own queue, the router can schedule packets fairly among the queues. For example, suppose a router receives:

- 8 packets from flow A,
- 6 packets from flow B,
- 2 packets from flow C,

and it can send only 10 packets in the current time step.

A fair scheduler might use **round-robin scheduling**:

1. Send one packet from A, then B, then C.
2. Repeat: A, B, C.
3. C has no more packets, so continue alternating A and B.

The result is:

- A gets 4 packets sent,
- B gets 4 packets sent,
- C gets all 2 packets it wanted.

C is fully satisfied. A and B are not satisfied, but they receive equal shares of the remaining capacity. This is the intuition behind **max-min fairness**.

**Core idea:** instead of letting one FIFO queue mix everyone's packets, the router can isolate flows into separate queues and schedule them fairly.

---

### 3.2 Max-Min Fairness and Round-Robin Scheduling

Max-min fairness has a simple property:

- If your demand can be fully satisfied, you get everything you asked for.
- If your demand cannot be fully satisfied, you get the same amount as every other unsatisfied flow.

In the example above, C asked for 2 packets and got 2. A and B asked for more than they received, but both received 4.

Round-robin scheduling approximates this behavior by taking turns among queues. If a queue becomes empty, the scheduler skips it and continues with the remaining queues.

**Core idea:** max-min fairness protects small demands first, then divides the remaining capacity equally among the unsatisfied flows.

---

### 3.3 A Formal View of Max-Min Fairness

Max-min fairness can also be written as a resource-allocation problem.

Let:

- $C$ be the total capacity,
- $R_i$ be the demand of flow $i$,
- $A_i$ be the allocation given to flow $i$.

The max-min fair allocation satisfies:

$$
A_i = \min(R_i, F)
$$

where $F$ is the unique value such that:

$$
\sum_i A_i = C
$$

In words: every flow gets either its full demand $R_i$, or a common fair share $F$, whichever is smaller. The value $F$ is chosen so that all capacity is used.

For the earlier example, $C = 10$, demands are $R_A = 8$, $R_B = 6$, and $R_C = 2$. Solving gives $F = 4$. Therefore:

- $A_A = \min(8, 4) = 4$,
- $A_B = \min(6, 4) = 4$,
- $A_C = \min(2, 4) = 2$.

This matches the round-robin result.

---

### 3.4 Unequal Packet Sizes and Fair Queuing

Round-robin packet scheduling assumes packets are roughly the same size. If packet sizes differ, sending one packet per turn is not fair: a flow with large packets gets more bytes than a flow with small packets.

The ideal solution is **bit-level round-robin**: send one bit from A, one bit from B, one bit from C, and repeat. In reality, routers cannot send individual bits; they must send whole packets with headers.

**Fair queuing** approximates bit-level round-robin. The router imagines what would happen if it could send fractions of packets in round-robin order. For each packet, it computes the time at which that packet would finish in this ideal fluid model. That finish time is the packet's **deadline**. The router then serves packets in order of their deadlines.

This gives a good approximation of max-min fairness even when packet sizes differ.

However, fair queuing is complex. Routers must track many queues, classify packets, and compute deadlines. Modern routers process billions of packets per second, so perfect fair queuing is impractical. Real routers use approximate algorithms, such as deficit round robin, and often group traffic by customer or IP address rather than by every individual connection.

**Core idea:** fairness should be measured in bytes, not packets, because packet sizes can differ. Fair queuing approximates byte-level fairness using a fluid model and deadlines.

---

### 3.5 Practical Limits, Isolation, and Fairness Granularity

Fair queuing has several advantages:

- **Isolation**: If one user fills their queue, other users' queues are still served. One aggressive flow cannot easily ruin everyone else's performance.
- **RTT independence**: With host-based congestion control, nearby hosts can ramp up faster because ACKs return sooner. With router-enforced fairness, each queue gets a fair turn regardless of RTT.
- **Host independence**: Hosts can use different congestion-control algorithms, and the router still enforces fair sharing.

It also has disadvantages:

- Routers need multiple queues and packet classification.
- Perfect fair queuing is too expensive.
- The definition of fairness is not obvious.

Should fairness be **per flow**? If one user opens eight connections and another opens four, per-flow fairness gives the first user twice the bandwidth. Should fairness be **per customer** or **per IP address**? What about flows that use congested links versus flows that use empty links? There is no universally correct answer. The right granularity depends on the network and policy.

**Core idea:** fair queuing provides isolation, but it introduces complexity and a policy question: what exactly counts as a fair unit?

---

### 3.6 Fair Queuing Does Not Eliminate Congestion

Fair queuing manages congestion; it does not magically solve it.

Consider this example:

- A wants to send 5 Gbps to B.
- X wants to send 1 Gbps to Y.
- Router R1 uses fair queuing and has a 3 Gbps outgoing link.

R1 gives each flow 1.5 Gbps. That is fair at R1. But downstream, router R2 may have a link to B with only 0.1 Gbps capacity. R2 still receives 1.5 Gbps from A's flow and must drop most of it.

Fair queuing at R1 did not prevent congestion at R2. The only real solution is for A to slow down. Therefore, host-based congestion control is still needed. Fair queuing is a tool for managing fairness and isolation, not a replacement for end-to-end congestion control.

**Core idea:** local fairness at one router does not guarantee global fairness or end-to-end feasibility. Congestion can still appear downstream.

---

## 4. Explicit Congestion Notification

Routers can also help by giving hosts an explicit congestion signal. This is **Explicit Congestion Notification (ECN)**.

In the simplified lecture description, an IP header carries an ECN mark that is normally clear. When a router experiences congestion, it can set the congestion-experienced mark before forwarding the packet. In real protocols, the IP header uses a 2-bit ECN field (`ECT(0)`, `ECT(1)`, `CE`), and the receiver echoes congestion back via TCP flags (such as `ECE`/`CWR` or `AE`) rather than leaving the IP header bit unchanged in the ACK. The sender can then slow down, for example by treating the ECN signal like a loss and cutting its rate.

ECN has several benefits:

1. **It distinguishes congestion from corruption.**  
   ECN is set only when a router is actually congested. A corrupted packet is not confused with congestion.

2. **It can signal congestion earlier.**  
   A router can set ECN when a queue is half full, before packets are dropped. Senders slow down before delays become extreme.

3. **It is lightweight.**  
   In the simplified model, it is only one bit.

But ECN has deployment problems. There is no universal standard for when a router should set the bit. Some routers set it early, some late, and many never set it at all. If behavior is inconsistent, ECN is not a robust global congestion-control mechanism. It is most useful in controlled environments such as data centers, where all routers can be configured consistently. On the public Internet, host-based congestion control remains the main mechanism.

**Core idea:** ECN gives routers a way to say “congestion is starting” before loss occurs, but inconsistent deployment limits its value on the public Internet.

---

## 5. Summary

This lecture covered two major topics.

First, we examined practical problems with host-based loss-based congestion control:

- **Corruption can be mistaken for congestion**, causing unnecessary rate reductions.
- **Short connections get stuck in slow start** and may never reach a good rate.
- **Loss arrives after queues are already full**, causing delay and buffer bloat.
- **Cheating is possible** because congestion control is decentralized, though the Internet still functions because most users run standard TCP and even aggressive flows usually back off.
- **Reliability and congestion control are intertwined** in TCP, making it hard to get one without the other.

Second, we studied router-assisted approaches:

- Routers can enforce fairness using multiple queues, round-robin scheduling, and max-min fairness.
- Fair queuing approximates bit-level fairness for unequal packet sizes.
- Fair queuing provides isolation but is complex and does not eliminate congestion by itself.
- ECN lets routers signal congestion explicitly, but deployment is inconsistent.

| Problem or tool | Core issue | Main lesson |
|---|---|---|
| Corruption mistaken for congestion | Loss is not always congestion | Host-only loss-based control cannot distinguish causes |
| Short connections and slow start | Flows finish before ramping up | Larger initial windows help partially |
| Buffer bloat | Loss arrives too late | Delay matters; earlier signals can help |
| Cheating | Decentralized control has no enforcement | Cooperation and OS deployment matter |
| Reliability/congestion coupling | TCP bundles two functions | Applications may want one without the other |
| Router fair queuing | Can enforce fairness and isolation | Does not replace end-to-end congestion control |
| ECN | Explicit early congestion signal | Useful, but deployment is inconsistent |

The central theme is that Internet protocols are shaped by trade-offs. Congestion control must balance efficiency, fairness, latency, and deployability. Host-based loss-based control is simple and scalable, but it is late, ambiguous, and cheatable. Router assistance can improve fairness and provide earlier signals, but it adds complexity and does not eliminate the need for end hosts to adapt.
