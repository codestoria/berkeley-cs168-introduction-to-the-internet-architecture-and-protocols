# TCP Congestion Control in Practice: Event-Driven AIMD, Slow Start, Fast Recovery, and Throughput

> Based on UC Berkeley CS168 Lecture 14.  
> This tutorial follows the lecture's simplified model. Real TCP has more implementation details, but the core ideas are the same.

## Table of Contents

- [1. Where We Are: From Conceptual AIMD to TCP Events](#1-where-we-are-from-conceptual-aimd-to-tcp-events)
- [2. Event-Driven Additive Increase](#2-event-driven-additive-increase)
  - [2.1 Why TCP Increases by 1 / cwnd per ACK](#21-why-tcp-increases-by-1--cwnd-per-ack)
  - [2.2 Example: cwnd = 3](#22-example-cwnd--3)
- [3. Multiplicative Decrease, ssthresh, and Timeouts](#3-multiplicative-decrease-ssthresh-and-timeouts)
  - [3.1 Triple Duplicate ACKs: Detect Loss and Cut cwnd](#31-triple-duplicate-acks-detect-loss-and-cut-cwnd)
  - [3.2 ssthresh: Remember the Last Safe Rate](#32-ssthresh-remember-the-last-safe-rate)
  - [3.3 Timeout Is Worse Than Duplicate ACKs](#33-timeout-is-worse-than-duplicate-acks)
  - [3.4 ssthresh Also Controls Slow Start](#34-ssthresh-also-controls-slow-start)
- [4. Fast Recovery: Fixing the Frozen Window](#4-fast-recovery-fixing-the-frozen-window)
  - [4.1 The Problem Setup](#41-the-problem-setup)
  - [4.2 Primary Problem: The Window Freezes and the Sender Idles](#42-primary-problem-the-window-freezes-and-the-sender-idles)
  - [4.3 Secondary Problem: The Window Leaps Forward and Creates a Burst](#43-secondary-problem-the-window-leaps-forward-and-creates-a-burst)
  - [4.4 Key Insight: A Duplicate ACK Is Credit](#44-key-insight-a-duplicate-ack-is-credit)
  - [4.5 The Fast Recovery Mechanism](#45-the-fast-recovery-mechanism)
  - [4.6 Leaving Fast Recovery](#46-leaving-fast-recovery)
- [5. Sender State and Event Rules](#5-sender-state-and-event-rules)
  - [5.1 What the Sender Tracks](#51-what-the-sender-tracks)
  - [5.2 Event 1: New ACK](#52-event-1-new-ack)
  - [5.3 Event 2: Duplicate ACK](#53-event-2-duplicate-ack)
  - [5.4 Event 3: Timeout](#54-event-3-timeout)
- [6. The Congestion Control State Machine](#6-the-congestion-control-state-machine)
- [7. TCP Variants and Compatibility](#7-tcp-variants-and-compatibility)
- [8. Estimating TCP Throughput](#8-estimating-tcp-throughput)
  - [8.1 Simplifying Assumptions](#81-simplifying-assumptions)
  - [8.2 The Sawtooth and Average Window](#82-the-sawtooth-and-average-window)
  - [8.3 Throughput in Terms of Wmax](#83-throughput-in-terms-of-wmax)
  - [8.4 Expressing Wmax in Terms of Loss Rate p](#84-expressing-wmax-in-terms-of-loss-rate-p)
  - [8.5 Final Throughput Formula](#85-final-throughput-formula)
- [9. Summary](#9-summary)

---

## 1. Where We Are: From Conceptual AIMD to TCP Events

The previous conceptual model of congestion control said:

- Increase the sending rate additively.
- Decrease the sending rate multiplicatively when congestion is detected.
- This is **AIMD**: Additive Increase, Multiplicative Decrease.

That model is useful, but it leaves an important implementation question:

> **When exactly should TCP increase or decrease the congestion window?**

There is no natural global “time step” that every TCP sender can use. Instead, TCP updates congestion control when **interesting events** happen:

1. A **new ACK** arrives.
2. A **duplicate ACK** arrives.
3. A **timeout** occurs.

This is why TCP congestion control is **event-driven**. The sender does not update the window on a fixed clock. It updates the window in response to ACKs and losses.

The central variable is the **congestion window**, written `cwnd`. It limits how many packets or bytes the sender may have in flight because of network congestion. The sender also uses `rwnd`, the receiver’s advertised window, for flow control. The effective sending limit is constrained by both.

This tutorial explains how TCP turns the conceptual AIMD idea into event-driven rules, why fast recovery is needed, how the congestion-control state machine works, and how to estimate TCP throughput.

---

## 2. Event-Driven Additive Increase

### 2.1 Why TCP Increases by 1 / cwnd per ACK

The goal of additive increase is:

> Increase `cwnd` by approximately **1 packet per round-trip time**.

Why per RTT? Because one RTT is the natural feedback cycle: the sender sends packets, the receiver sends ACKs, and the sender learns whether those packets arrived.

But TCP does not receive one “RTT event.” It receives ACKs. If `cwnd` packets are in flight, then during one RTT the sender should receive about `cwnd` ACKs.

Therefore, to increase by 1 after `cwnd` ACKs, TCP increases by:

$$
\frac{1}{\text{cwnd}}
$$

per ACK.

So the rule is:

> For each new ACK, set  
> $$
> \text{cwnd} \leftarrow \text{cwnd} + \frac{1}{\text{cwnd}}
> $$

This looks strange at first, but it produces the desired behavior: after one full RTT, `cwnd` has increased by about 1.

### 2.2 Example: cwnd = 3

Suppose `cwnd = 3`. The sender can have three packets in flight.

During one RTT:

- The sender sends 3 packets.
- The sender receives 3 ACKs.
- Each ACK increases `cwnd` by $1/3$.

After all three ACKs:

$$
3 + \frac{1}{3} + \frac{1}{3} + \frac{1}{3} = 4
$$

So the window grows from 3 to 4 in one RTT.

On the next RTT, with `cwnd = 4`, the sender receives 4 ACKs and adds $1/4$ per ACK:

$$
4 + 4 \times \frac{1}{4} = 5
$$

This is how TCP implements **additive increase** in an event-driven way.

In **slow start**, the rule is different: each new ACK increases `cwnd` by 1. That makes `cwnd` double once per RTT, which is exponential growth. Slow start is used to discover a reasonable initial rate quickly.

In **congestion avoidance**, TCP uses the $1/\text{cwnd}$ rule. That is the gentle additive-increase phase.

---

## 3. Multiplicative Decrease, ssthresh, and Timeouts

### 3.1 Triple Duplicate ACKs: Detect Loss and Cut cwnd

TCP uses **cumulative ACKs**. An ACK number means:

> “I have received everything up to this point. The next thing I expect is this number.”

If the sender receives the same ACK number repeatedly, the ACK number is not advancing. That usually means:

- Some later packet arrived.
- But the next expected packet is missing.
- So the receiver keeps repeating the same ACK.

TCP treats **three duplicate ACKs** as a strong signal that a packet was lost.

When three duplicate ACKs are detected:

1. TCP retransmits the missing packet.
2. TCP cuts `cwnd` in half:
   $$
   \text{cwnd} \leftarrow \frac{\text{cwnd}}{2}
   $$
3. TCP remembers the new rate in `ssthresh`:
   $$
   \text{ssthresh} \leftarrow \frac{\text{cwnd}_{\text{old}}}{2}
   $$

The retransmission after three duplicate ACKs is often called **fast retransmit**. It avoids waiting for a timeout.

If halving would produce a value below one segment, TCP can round up to one segment.

### 3.2 ssthresh: Remember the Last Safe Rate

`ssthresh` means **slow-start threshold**. It serves two purposes.

First, it remembers the **last safe rate** around which TCP was operating.

For example, suppose `cwnd` was 64 and TCP detects loss through triple duplicate ACKs. TCP sets:

$$
\text{cwnd} = 32
$$

and:

$$
\text{ssthresh} = 32
$$

TCP does not know for certain that 32 is safe, but it is a reasonable estimate. As TCP begins increasing again, it treats 32 as the last known safe point.

Second, `ssthresh` tells TCP **when to stop using slow start and switch to congestion avoidance**.

This is important because exponential growth is useful when TCP is far below the safe rate. But once TCP is above the last safe rate, doubling again is dangerous: it may immediately cause another loss or timeout.

So:

- Below `ssthresh`: TCP may use slow start, doubling per RTT.
- Above `ssthresh`: TCP switches to additive increase, growing by about 1 per RTT.

### 3.3 Timeout Is Worse Than Duplicate ACKs

A timeout is a stronger signal of trouble than three duplicate ACKs.

With duplicate ACKs, some later packets are still arriving. The receiver is sending ACKs, so the network is still delivering data. Usually only one packet was lost.

With a timeout, the sender has not received an ACK for a long time. That suggests not just one packet but perhaps many packets were lost. Something has gone seriously wrong.

Therefore, TCP is more conservative after a timeout:

- It does **not** merely cut `cwnd` in half.
- It drops `cwnd` all the way back to 1.
- It sets `ssthresh` to half of the old `cwnd`.
- It re-enters **slow start**.

So the timeout rule is:

$$
\text{cwnd} \leftarrow 1
$$

$$
\text{ssthresh} \leftarrow \frac{\text{cwnd}_{\text{old}}}{2}
$$

Then TCP starts slow start again to discover a new safe rate.

### 3.4 ssthresh Also Controls Slow Start

The lecture emphasizes a subtle point: `ssthresh` is not only a memory of the last safe rate. It is also the **switch point** between slow start and congestion avoidance.

If `cwnd < ssthresh`, TCP is in slow start and increases exponentially.

If `cwnd >= ssthresh`, TCP switches to congestion avoidance and increases additively.

Why? Suppose TCP timed out at a certain rate. It drops `cwnd` to 1 but remembers half of the old rate in `ssthresh`. If TCP used exponential growth forever, it would quickly double back into the same dangerous region and time out again. Instead, once it reaches `ssthresh`, it switches to gentle additive increase.

So `ssthresh` prevents TCP from repeatedly overshooting the last safe rate.

---

## 4. Fast Recovery: Fixing the Frozen Window

Fast recovery is one of the trickiest parts of TCP congestion control. It exists because the sliding window and cumulative ACKs interact badly after a single packet loss.

### 4.1 The Problem Setup

Suppose the sender wants to send packets 101 through 110, and the window size is 10. All ten packets can be sent.

Now suppose packet 101 is lost, but packets 102 through 110 arrive successfully.

Because TCP uses cumulative ACKs:

- When 102 arrives, the receiver cannot say “I received everything up to 102,” because 101 is missing.
- It sends ACK 101, meaning “I still expect 101.”
- When 103 arrives, it again sends ACK 101.
- When 104 arrives, it again sends ACK 101.

After three duplicate ACKs for 101, the sender detects loss and retransmits 101. It also cuts `cwnd` in half, from 10 to 5.

But here is the problem: the sliding window is defined by the ACK number. The left edge of the window cannot move past 101 until 101 is acknowledged.

So even though packets 102, 103, and 104 have arrived, the sender cannot slide the window forward and cannot send new packets. The window is **frozen** at 101.

More duplicate ACKs arrive from 105, 106, 107, and so on. They all say ACK 101. The window remains frozen.

Eventually, the retransmitted 101 arrives. The receiver can now send ACK 111, meaning “I have received everything through 110; next I expect 111.” At that moment, the window suddenly leaps forward and opens space for new packets.

### 4.2 Primary Problem: The Window Freezes and the Sender Idles

The primary problem is the **idle period**.

After 101 is lost, the sender has to wait for the retransmitted 101 to arrive and be acknowledged. During that entire time, the window cannot slide. Even though later packets are arriving and being ACKed, the sender cannot send new data because the cumulative ACK number is stuck at 101.

This is wasteful. A single lost packet should not force the sender to stop sending completely for a long period.

The lecture calls this the “blue area” problem: a long period in which the sender is allowed to send nothing.

### 4.3 Secondary Problem: The Window Leaps Forward and Creates a Burst

The secondary problem appears when the missing packet finally arrives.

Suddenly, ACK 111 arrives. The window leaps forward from 101 to 111. If the window size is large, this may open a large amount of new sending capacity all at once.

For example, if the window size were 500, the sender might suddenly be allowed to send a large burst of packets. That is bad for two reasons:

1. It creates a sudden burst of traffic.
2. After the burst, the sender may again have to wait for an ACK before continuing.

So a single packet loss can cause:

- Long idle time.
- Then a big burst.
- Then another wait.

That is not the smooth sliding-window behavior we want.

### 4.4 Key Insight: A Duplicate ACK Is Credit

The key insight behind fast recovery is:

> A duplicate ACK means that **something after the missing packet arrived**.

The sender does not know exactly which packet arrived. With cumulative ACKs, duplicate ACK 101 could mean 102 arrived, or 103 arrived, or 105 arrived. The sender cannot tell which one.

But the sender does know that **one packet left the network and was received**. Therefore, one fewer packet is in flight.

If the sender originally had 10 packets in flight and receives one duplicate ACK, then at least one of those 10 packets has been received. So only 9 packets remain unacknowledged. Each additional duplicate ACK means one more packet has been received, even though the ACK number does not say which one.

Therefore, the sender can give itself **credit** for each duplicate ACK and send one new packet to keep the pipe full.

### 4.5 The Fast Recovery Mechanism

Suppose the congestion window was cut from 10 to 5 after three duplicate ACKs.

The sender has received three duplicate ACKs. That means three later packets have arrived. So even though `cwnd` should be 5, the sender temporarily inflates `cwnd` by 3:

$$
\text{cwnd} \leftarrow \frac{\text{cwnd}}{2} + 3
$$

So instead of 5, TCP temporarily uses 8.

Why? Because three of those eight packets have already been received. The real number of packets still in flight is approximately:

$$
8 - 3 = 5
$$

So the sender is still respecting the target congestion window of 5, but it is using the duplicate ACKs as credit to keep sending.

For each additional duplicate ACK:

$$
\text{cwnd} \leftarrow \text{cwnd} + 1
$$

and the sender may send one new packet.

So:

- Three duplicate ACKs trigger fast retransmit and `cwnd = cwnd/2 + 3`.
- Each extra duplicate ACK adds 1 to `cwnd`.
- Each duplicate ACK lets the sender send one new packet.
- The number of packets actually unacknowledged stays near the target window.

This fixes the frozen-window problem: instead of idling, the sender can continue sending new packets as duplicate ACKs arrive.

### 4.6 Leaving Fast Recovery

Fast recovery ends when a **new ACK** arrives — an ACK that advances the cumulative ACK number.

That means the missing packet has been received, the window has slid forward, and the frozen-window problem is over.

When the new ACK arrives, TCP exits fast recovery and sets:

$$
\text{cwnd} \leftarrow \text{ssthresh}
$$

For example, if `ssthresh` was 5, TCP returns `cwnd` to 5 and resumes normal congestion avoidance.

The temporary inflation was only a hack to keep packets flowing while waiting for the missing packet. Once the window slides, the hack is no longer needed.

---

## 5. Sender State and Event Rules

### 5.1 What the Sender Tracks

In this simplified model, the sender tracks:

| State | Meaning |
|---|---|
| Duplicate ACK count | How many duplicate ACKs have arrived for the current ACK number |
| Timer | Timeout for the leftmost unacknowledged packet |
| `rwnd` | Receiver-advertised window for flow control |
| `cwnd` | Congestion window |
| `ssthresh` | Slow-start threshold / last safe rate |
| Congestion control mode | Slow start, congestion avoidance, or fast recovery |

The receiver is simpler. It tracks out-of-order packets and sends ACKs and `rwnd` values. In real TCP, both sides are full duplex and do both jobs, but one-directional reasoning is enough to understand the algorithm.

### 5.2 Event 1: New ACK

A new ACK acknowledges data that was not previously acknowledged.

What happens?

1. **Increase `cwnd`.**
   - If in slow start: add 1. This doubles `cwnd` per RTT.
   - If in congestion avoidance: add $1/\text{cwnd}$. This adds about 1 per RTT.
2. **If in fast recovery:** exit fast recovery and set `cwnd = ssthresh`.
3. **Reset the timer** for the leftmost unacknowledged packet.
4. **Reset duplicate ACK count to 0.**
5. **Check `rwnd` and send new data** if the window allows.

### 5.3 Event 2: Duplicate ACK

A duplicate ACK repeats the same ACK number.

What happens?

1. Increment duplicate ACK count.
2. If count equals 3:
   - Retransmit the leftmost missing packet.
   - Save `cwnd_old = cwnd` and set `ssthresh = max(cwnd_old / 2, 1)`.
   - Enter fast recovery.
   - Set `cwnd = ssthresh + 3` to give credit for the three duplicate ACKs (avoiding a second halving of `cwnd`).
3. If count is greater than 3:
   - Stay in fast recovery.
   - Add 1 to `cwnd`.
   - Send one new packet if allowed.

### 5.4 Event 3: Timeout

A timeout means the leftmost packet was not acknowledged in time. This suggests serious loss.

What happens?

1. Set `cwnd = 1`.
2. Set `ssthresh = cwnd_old / 2`.
3. Enter slow start.
4. Retransmit the leftmost packet.

Timeout is more severe than triple duplicate ACKs because it suggests that not only one packet but possibly many packets were lost.

---

## 6. The Congestion Control State Machine

TCP congestion control can be described as a state machine with three main modes:

- **Slow start**
- **Congestion avoidance**
- **Fast recovery**

The transitions are:

| Current State | Event | Next State | Action |
|---|---|---|---|
| Any state | Timeout | Slow start | `cwnd = 1`, `ssthresh = old cwnd / 2`, retransmit |
| Slow start | New ACK | Slow start | `cwnd += 1` |
| Slow start | `cwnd >= ssthresh` | Congestion avoidance | Switch to additive increase |
| Slow start | Single duplicate ACK | Slow start | Stay; not enough evidence of loss |
| Slow start | Triple duplicate ACK | Fast recovery | Fast retransmit, `ssthresh = max(cwnd/2, 1)`, `cwnd = ssthresh + 3` |
| Congestion avoidance | Triple duplicate ACK | Fast recovery | Fast retransmit, `ssthresh = max(cwnd/2, 1)`, `cwnd = ssthresh + 3` |
| Congestion avoidance | Single duplicate ACK | Congestion avoidance | Stay |
| Congestion avoidance | Triple duplicate ACK | Fast recovery | Fast retransmit, cut `cwnd`, inflate by 3 |
| Fast recovery | More duplicate ACKs | Fast recovery | `cwnd += 1` per duplicate ACK |
| Fast recovery | New ACK | Congestion avoidance | `cwnd = ssthresh` |

This state machine is the practical version of AIMD inside TCP.

---

## 7. TCP Variants and Compatibility

Different TCP congestion-control variants make different choices.

| Variant | Behavior |
|---|---|
| TCP Tahoe | On triple duplicate ACKs, drops `cwnd` all the way to 1 and restarts slow start. More conservative; no fast recovery. |
| TCP Reno | Introduced fast recovery alongside fast retransmit: on triple duplicate ACKs, sets `ssthresh` to half and inflates `cwnd` during recovery; on timeout, `cwnd = 1`. |
| TCP NewReno | Refines Reno's fast recovery to handle multiple losses within one window (partial ACKs) without exiting recovery prematurely. This is the simplified model used in the lecture. |
| TCP SACK | Negotiated via `SACK-Permitted` so the receiver can report non-contiguous blocks and reduce cumulative-ACK ambiguity; falls back cleanly if the peer does not support it. |

Are different variants compatible?

It depends.

If two hosts use variants that only change **local congestion-control calculations** — how `cwnd` is increased or decreased — they are compatible. The TCP packet format, sequence numbers, ACK numbers, handshake, and teardown are unchanged. Each side can run its own local rate-control code.

But if one side uses a feature that changes the wire protocol, such as SACK, and the other side does not support it, compatibility can break. SACK requires both sides to understand selective acknowledgment information.

So:

- Local changes to `cwnd` computation are generally compatible.
- Changes to packet format or ACK semantics require compatibility.

---

## 8. Estimating TCP Throughput

The congestion-control rules tell TCP how to adjust its rate. They do not directly tell an application how fast TCP will send data. It is useful to derive a simple model for TCP throughput.

### 8.1 Simplifying Assumptions

The lecture makes several simplifying assumptions:

1. Ignore slow start. Most TCP time is spent in congestion avoidance.
2. Consider only one TCP connection.
3. Assume the network path does not change.
4. Assume RTT is fixed.
5. Assume bottleneck bandwidth is fixed.
6. Assume no timeouts.
7. Assume one packet is lost per congestion cycle.

These assumptions are not perfectly realistic, but they give a useful estimate.

Let:

- `RTT` = round-trip time
- `MSS` = maximum segment size, the number of bytes in a TCP segment
- `p` = packet loss rate
- `Wmax` = maximum congestion window before loss, measured in packets

From the “fill the pipe” idea:

$$
W_{\max} = \text{RTT} \times \text{Bandwidth}
$$

This is the window needed to keep the bottleneck link busy.

### 8.2 The Sawtooth and Average Window

TCP climbs additively from half of `Wmax` to `Wmax`, then cuts in half, then climbs again.

So the congestion window follows a sawtooth:

- Minimum: $0.5 W_{\max}$
- Maximum: $W_{\max}$
- Average:
  $$
  \frac{0.5 W_{\max} + W_{\max}}{2} = 0.75 W_{\max} = \frac{3}{4} W_{\max}
  $$

The average window is therefore:

$$
\frac{3}{4} W_{\max}
$$

packets.

In bytes, that is:

$$
\frac{3}{4} W_{\max} \times \text{MSS}
$$

### 8.3 Throughput in Terms of Wmax

The sender can send about one window’s worth of data per RTT. Therefore:

$$
\text{Throughput} \approx
\frac{\frac{3}{4} W_{\max} \times \text{MSS}}{\text{RTT}}
$$

This is the first throughput formula. If `Wmax` is known, this gives a good estimate.

But `Wmax` is not always easy to know. The loss rate `p` is easier to measure. So we rewrite `Wmax` in terms of `p`.

### 8.4 Expressing Wmax in Terms of Loss Rate p

In one sawtooth cycle:

- TCP starts at $0.5 W_{\max}$.
- It climbs to $W_{\max}$.
- It takes $0.5 W_{\max}$ RTTs to climb, because it adds 1 per RTT.
- One packet is lost per cycle.

The average window during the cycle is $\frac{3}{4} W_{\max}$ packets.

The number of packets sent in one cycle is:

$$
\text{Packets per cycle}
=
\left(\frac{3}{4} W_{\max}\right)
\times
\left(0.5 W_{\max}\right)
=
\frac{3}{8} W_{\max}^2
$$

One packet is lost per cycle, so the loss rate is:

$$
p = \frac{1}{\frac{3}{8} W_{\max}^2}
=
\frac{8}{3 W_{\max}^2}
$$

Solving for `Wmax`:

$$
W_{\max} = \sqrt{\frac{8}{3p}}
$$

### 8.5 Final Throughput Formula

Substitute `Wmax` into the throughput formula:

$$
\text{Throughput}
\approx
\frac{\frac{3}{4} \times \text{MSS}}{\text{RTT}}
\sqrt{\frac{8}{3p}}
$$

Simplify:

$$
\text{Throughput}
\approx
\frac{\text{MSS}}{\text{RTT}}
\sqrt{\frac{3}{2p}}
$$

This is the classic simplified TCP throughput formula:

$$
\boxed{
\text{Throughput}
\approx
\frac{\text{MSS}}{\text{RTT}}
\sqrt{\frac{3}{2p}}
}
$$

It shows the key trade-off:

- Larger `MSS` increases throughput.
- Larger `RTT` decreases throughput.
- Higher loss rate `p` decreases throughput, but only as $1/\sqrt{p}$.

The square-root dependence is important: TCP can still achieve reasonable throughput even with some loss, but throughput falls as loss increases.

---

## 9. Summary

TCP congestion control turns the conceptual AIMD idea into an event-driven algorithm:

- **New ACK**:
  - Slow start: `cwnd += 1`
  - Congestion avoidance: `cwnd += 1/cwnd`
- **Three duplicate ACKs**:
  - Retransmit missing packet.
  - Cut `cwnd` in half.
  - Remember the safe rate in `ssthresh`.
  - Enter fast recovery and inflate `cwnd` by 3 to account for packets that already arrived.
- **Additional duplicate ACKs**:
  - Add 1 to `cwnd` per duplicate ACK.
  - Keep sending new packets instead of idling.
- **New ACK during fast recovery**:
  - Exit fast recovery.
  - Set `cwnd = ssthresh`.
- **Timeout**:
  - `cwnd = 1`
  - `ssthresh = old cwnd / 2`
  - Re-enter slow start.

The key ideas are:

1. **Event-driven AIMD** makes congestion control practical inside TCP.
2. **ssthresh** remembers the last safe rate and controls when slow start switches to additive increase.
3. **Fast retransmit** detects loss from three duplicate ACKs.
4. **Fast recovery** fixes the frozen-window problem by treating duplicate ACKs as credit.
5. **Cumulative ACKs** are compact but can create ambiguity when multiple packets are lost.
6. **TCP variants** differ in congestion-control behavior; local window-calculation changes are generally compatible, but wire-protocol changes such as SACK require support from both sides.
7. **TCP throughput** can be estimated as:
   $$
   \text{Throughput} \approx \frac{\text{MSS}}{\text{RTT}}\sqrt{\frac{3}{2p}}
   $$

The next step after this conceptual model is to examine an actual TCP implementation and see how these rules are encoded in code.
