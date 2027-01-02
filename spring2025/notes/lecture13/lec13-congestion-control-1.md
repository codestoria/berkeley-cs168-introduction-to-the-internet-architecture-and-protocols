# Congestion Control: Dynamic Adjustment, AIMD, and TCP Implementation

> Based on UC Berkeley CS168 Lecture 13.  
> This lecture explains the problem, the design choices, the fairness/efficiency model, and how the ideas become real TCP code.

## Table of Contents

- [1. Why Congestion Control Is Needed](#1-why-congestion-control-is-needed)
- [2. Three Solution Spaces for Congestion Control](#2-three-solution-spaces-for-congestion-control)
  - [2.1 Reservation-Based](#21-reservation-based)
  - [2.2 Pricing-Based](#22-pricing-based)
  - [2.3 Dynamic Adjustment](#23-dynamic-adjustment)
- [3. Host-Based vs. Router-Assisted Dynamic Adjustment](#3-host-based-vs-router-assisted-dynamic-adjustment)
- [4. The Dynamic Adjustment Algorithm](#4-the-dynamic-adjustment-algorithm)
  - [4.1 Two Phases of Dynamic Adjustment](#41-two-phases-of-dynamic-adjustment)
  - [4.2 Three Core Questions](#42-three-core-questions)
  - [4.3 The Hidden Fourth Question: What Is a “Time Step”?](#43-the-hidden-fourth-question-what-is-a-time-step)
- [5. How to Detect Congestion](#5-how-to-detect-congestion)
  - [5.1 Loss-Based Detection](#51-loss-based-detection)
  - [5.2 Delay-Based Detection](#52-delay-based-detection)
  - [5.3 Comparing Loss and Delay](#53-comparing-loss-and-delay)
- [6. How to Pick the Initial Rate: Slow Start](#6-how-to-pick-the-initial-rate-slow-start)
  - [6.1 Start Slow, but Ramp Fast](#61-start-slow-but-ramp-fast)
  - [6.2 Why Not Ramp Slowly?](#62-why-not-ramp-slowly)
  - [6.3 Slow Start in Action](#63-slow-start-in-action)
- [7. How Much to Increase and Decrease: AIMD](#7-how-much-to-increase-and-decrease-aimd)
  - [7.1 Additive vs. Multiplicative Changes](#71-additive-vs-multiplicative-changes)
  - [7.2 The Intuition for AIMD](#72-the-intuition-for-aimd)
  - [7.3 The Two-Flow Fairness and Efficiency Model](#73-the-two-flow-fairness-and-efficiency-model)
  - [7.4 Reading the Two-Flow Graph](#74-reading-the-two-flow-graph)
  - [7.5 Why AIAD Is Not Fair](#75-why-aiad-is-not-fair)
  - [7.6 Why MIMD Is Not Fair](#76-why-mimd-is-not-fair)
  - [7.7 Why MIAD Is the Worst](#77-why-miad-is-the-worst)
  - [7.8 Why AIMD Works](#78-why-aimd-works)
  - [7.9 Numeric Examples for the Four Schemes](#79-numeric-examples-for-the-four-schemes)
- [8. From Concept to TCP Implementation](#8-from-concept-to-tcp-implementation)
  - [8.1 Window and Rate Are the Same Idea](#81-window-and-rate-are-the-same-idea)
  - [8.2 TCP Events as the Clock](#82-tcp-events-as-the-clock)
  - [8.3 Event-Driven Slow Start](#83-event-driven-slow-start)
  - [8.4 Event-Driven AIMD](#84-event-driven-aimd)
  - [8.5 Leaving Slow Start and Remembering Safety: `ssthresh`](#85-leaving-slow-start-and-remembering-safety-ssthresh)
  - [8.6 Loss Events: Duplicate ACKs vs. Timeouts](#86-loss-events-duplicate-acks-vs-timeouts)
- [9. The Sawtooth and What It Achieves](#9-the-sawtooth-and-what-it-achieves)
- [10. Key Takeaways](#10-key-takeaways)
- [11. Review Questions](#11-review-questions)

---

## 1. Why Congestion Control Is Needed

The Internet is shared. Many hosts send packets through the same links. A link has finite capacity: if packets arrive faster than the link can forward them, they queue in a router buffer. If the queue fills up, packets are dropped.

This creates a classic problem:

- If every sender sends as fast as possible, queues build up.
- Queues cause delay.
- Full queues cause packet loss.
- Packet loss causes retransmissions.
- Retransmissions add even more traffic.

The result can be **congestion collapse**: the network is busy doing useless work, and everyone gets poor performance.

Congestion control is the set of mechanisms that keeps senders from overwhelming the network. The goal is not merely “avoid loss.” The goal is to use the network efficiently while sharing it reasonably fairly.

---

## 2. Three Solution Spaces for Congestion Control

There are three broad ways to solve the congestion control problem.

### 2.1 Reservation-Based

In a reservation-based system, a host asks the network for capacity before sending. The network reserves resources for that flow.

This can work well when the network has strong control and resource reservation is practical. But it does not fit the existing Internet model well: the Internet is decentralized, routers are simple, and flows arrive and depart dynamically.

### 2.2 Pricing-Based

A pricing-based system uses economic signals. For example, a highway may have an express lane that costs more during busy times. Similarly, a network could charge more for sending during congestion.

This can incentivize users to spread their traffic. But it requires billing, accounting, and policy infrastructure that the current Internet does not naturally provide.

### 2.3 Dynamic Adjustment

In dynamic adjustment, each sender continuously observes the network and adjusts its sending rate.

The sender:

1. Starts at some rate.
2. Detects whether the network is congested.
3. Increases the rate when there is no congestion.
4. Decreases the rate when there is congestion.

This is the approach used by TCP, and it is the best fit for the existing Internet model because it works without reservations, pricing, or special router support.

This tutorial focuses on dynamic adjustment.

---

## 3. Host-Based vs. Router-Assisted Dynamic Adjustment

Within dynamic adjustment, there are two subcategories based on where detection and adjustment happen.

| Approach | Who detects congestion? | Who adjusts? | Router support? |
|---|---|---|---|
| Host-based | End hosts | End hosts | None required |
| Router-assisted | Routers signal hosts | End hosts | Routers provide explicit feedback |

In **host-based congestion control**, routers do nothing special. They forward packets, queue packets, and drop packets as usual. There is **no explicit feedback** from routers. The host must infer congestion from clues such as packet loss.

In **router-assisted congestion control**, routers can explicitly signal the end host: “My queue is getting long; slow down.” The host can then use that explicit feedback.

The implementation difference is important:

- Host-based: change only the code at the host.
- Router-assisted: change the code at the host and also add support at routers.

TCP uses host-based congestion control as its baseline. Historically, this made sense because designers worked inside end-host TCP stacks rather than deploying new router algorithms across the global Internet. Note that explicit feedback does exist in modern deployments — such as ECN (Explicit Congestion Notification, RFC 3168) — but it is not universally enabled on every path, so host-based inference remains essential.

The key point: in the standard TCP model, the host runs the algorithm independently, without coordinating with other hosts and without a global view of the network.

---

## 4. The Dynamic Adjustment Algorithm

Every host runs the same algorithm independently. Host A does not coordinate with Host B. Each host must discover a good rate on its own.

The high-level algorithm is:

```text
Pick an initial sending rate.
While sending data:
    Check whether the network is congested.
    If not congested:
        Increase the sending rate.
    If congested:
        Decrease the sending rate.
```

This is simple, but it leaves several important questions unanswered.

### 4.1 Two Phases of Dynamic Adjustment

Dynamic adjustment is not only “increase until loss, then decrease.” It has two phases:

1. **Initial rate discovery**: The host must figure out a reasonable starting rate without knowing the rest of the network. For example, a host might need to discover that 10 Gbps is a good rate, even though it has no global view of the network.
2. **Ongoing adjustment**: The network changes. A link may go down and traffic may take a new route. Other hosts may join and share the same links. The old rate, such as 10 Gbps, may no longer be correct. The host must detect that the rate is too high and adjust downward, for example from 10 to 1.

So the algorithm has three logical parts:

```text
Discover an initial rate.
Detect that the current rate is no longer correct.
Adjust the rate to match the current network state.
```

That is why it is called **dynamic adjustment**: the sender continuously fixes its rate as the network changes.

### 4.2 Three Core Questions

| Question | Why it matters |
|---|---|
| How do you pick the initial rate? | You do not know the bottleneck capacity in advance. |
| How do you detect congestion? | Routers do not explicitly tell a standard TCP host “I am congested.” |
| How much do you increase or decrease? | The adjustment rule determines efficiency and fairness. |

A fourth question appears when we try to implement the algorithm.

### 4.3 The Hidden Fourth Question: What Is a “Time Step”?

The conceptual algorithm says, “Every so often, check congestion and adjust.”

But what does “every so often” mean?

- One second?
- Ten seconds?
- One round-trip time?

Ideally, we would adjust once per RTT, because an RTT is roughly the time to send a packet and receive its ACK. But RTT is hard to measure precisely: paths change, queues vary, and congestion itself changes the RTT.

So the implementation cannot rely on an arbitrary timer. It must use events that TCP already generates. This is why the real implementation is **event-driven**.

---

## 5. How to Detect Congestion

A host does not have a global view of the network. It cannot look inside routers and see queue lengths. It must use clues.

There are two main clues:

1. Packet loss.
2. Packet delay.

### 5.1 Loss-Based Detection

In loss-based detection, the host declares congestion when it notices that a packet was lost.

TCP detects loss in two common ways:

- The sender receives duplicate ACKs, indicating a gap.
- A retransmission timer expires before an ACK arrives.

Loss-based detection has two practical advantages:

1. **Relatively clear at the sender interface.** In classic TCP logic, loss maps to concrete triggers (duplicate ACKs or retransmission timeouts) rather than tuning a continuous delay threshold — though reordering, ACK loss, or spurious timeouts can still introduce ambiguity.
2. **TCP already implements loss detection.** TCP already has timers and duplicate-ACK logic. Congestion control can reuse that code instead of building a new loss detector.

But loss is not a perfect congestion signal:

- A packet can be corrupted by a checksum error even when the network is empty. The host may mistakenly declare congestion.
- A delayed packet can be declared lost by a timeout even though it was not dropped.
- Loss usually happens **after** congestion has already built up. Routers drop packets when queues are full. By the time the sender sees loss, queues are already long and delay is already high.

So loss-based detection is simple and practical, but it reacts late and can produce false positives.

TCP uses loss-based detection.

### 5.2 Delay-Based Detection

In delay-based detection, the host declares congestion when packets are delayed more than expected.

This sounds attractive: delay increases before queues overflow, so delay-based detection could react earlier than loss-based detection.

But it is much harder to implement. The central problem is: **what does “delayed” mean?**

- What is the expected RTT?
- How much delay counts as “too much”?
- If a packet arrives 5 seconds late, is that congestion?
- What about 6 seconds?
- What about 6.1 seconds?
- The path may change.
- Queuing delay varies naturally.
- Congestion itself changes delay.

Unlike loss, delay does not give a clean yes/no answer. That is why TCP did not initially use delay-based detection. Modern protocols and research systems have explored it, but it remains trickier.

### 5.3 Comparing Loss and Delay

| Detection method | Signal | Strength | Weakness |
|---|---|---|---|
| Loss-based | Packet dropped or timeout | Concrete triggers; already in TCP | Reacts late; false positives from corruption, reordering, or delay |
| Delay-based | Packet arrives later than expected | Could react earlier | Hard to define expected RTT; noisy signal |

For the rest of this tutorial, we use loss-based detection, because that is what TCP uses.

---

## 6. How to Pick the Initial Rate: Slow Start

A host does not know the bottleneck capacity when a connection begins. It could start fast or slow.

Starting fast is dangerous. If the initial rate is too high, the host immediately causes congestion for itself and everyone else.

Starting slow is safer. But if the host increases too slowly, it wastes time and leaves bandwidth unused.

So the goals are:

1. Start slow to be safe.
2. Ramp up quickly to discover available capacity.

The mathematical function that starts slow but grows quickly is an exponential function. TCP calls this **slow start**.

### 6.1 Start Slow, but Ramp Fast

In slow start, the sender starts at a small rate and doubles it after each successful round.

Conceptually:

```text
Start at rate 1.
If no loss: rate = 2.
If no loss: rate = 4.
If no loss: rate = 8.
If no loss: rate = 16.
If no loss: rate = 32.
If no loss: rate = 64.
```

If loss is detected at 64, the sender concludes that 64 is too high. It drops back to 32, the last rate that appeared safe.

The exact correct rate might be 40 or 30, but 32 is the best estimate available. Slow start is not trying to find the exact number; it is trying to find a reasonable operating point quickly.

The name “slow start” is a bit misleading. It starts slow, but it ramps exponentially. The important property is that it does not immediately blast the network at a high rate.

### 6.2 Why Not Ramp Slowly?

Suppose the sender starts at 0.5 and adds 0.5 each time:

```text
0.5 → 1 → 1.5 → 2 → 2.5 → ...
```

On a 1 Gbps link, this would waste a huge amount of time. The sender would leave most of the link unused while slowly climbing.

So slow start uses exponential growth to satisfy both goals:

1. Start slow to be safe.
2. Ramp up quickly to discover available capacity.

### 6.3 Slow Start in Action

Once `cwnd` reaches `ssthresh` (covered in Section 8.5), TCP transitions from exponential growth to additive increase so it does not overshoot the bottleneck repeatedly.

---

## 7. How Much to Increase and Decrease: AIMD

Now we reach the hardest question: when there is no congestion, how much should the sender increase? When there is congestion, how much should it decrease?

There are two natural styles of adjustment:

- **Additive**: add or subtract a constant.
- **Multiplicative**: multiply or divide by a factor.

This gives four combinations:

| Increase | Decrease | Name |
|---|---|---|
| Additive | Additive | AIAD |
| Multiplicative | Multiplicative | MIMD |
| Multiplicative | Additive | MIAD |
| Additive | Multiplicative | AIMD |

TCP uses **AIMD**: additive increase, multiplicative decrease.

This is not obvious. We need a model to see why AIMD is the best choice for both efficiency and fairness.

### 7.1 Additive vs. Multiplicative Changes

Additive increase means:

```text
rate = rate + a
```

Additive decrease means:

```text
rate = rate - b
```

Multiplicative increase means:

```text
rate = rate × c
```

Multiplicative decrease means:

```text
rate = rate / d
```

Multiplicative changes are fast because they work on an exponential curve. Additive changes are slow because they move by a constant amount.

### 7.2 The Intuition for AIMD

TCP uses **AIMD**: additive increase, multiplicative decrease.

The one-line intuition is:

- Sending too much is very bad. It causes congestion, loss, delay, and headaches for everyone.
- Sending too little is also bad because it wastes bandwidth, but it is not as bad as congestion.
- Therefore, when congestion is detected, back off quickly.
- When there is no congestion, increase gently so you do not immediately create congestion again.

That is AIMD: **gentle increase, fast decrease**.

### 7.3 The Two-Flow Fairness and Efficiency Model

Consider a simple model:

- Two flows share one link.
- The link capacity is $C = 1$.
- Flow 1 sends at rate $x$.
- Flow 2 sends at rate $y$.
- The flows run the same algorithm independently and cannot talk to each other.

We want two properties:

1. **Efficiency**: use all available capacity.
2. **Fairness**: each flow gets an equal share.

With $C = 1$, efficiency means:

$$
x + y = 1
$$

Fairness means:

$$
x = y
$$

If we plot $x$ on the horizontal axis and $y$ on the vertical axis:

- The line $x + y = 1$ is the efficiency line.
- The line $x = y$ is the fairness line.
- The ideal point is their intersection:

$$
(x, y) = (0.5, 0.5)
$$

Points below the efficiency line are inefficient: the network is underused. Points above the efficiency line are congested: the flows are sending more than capacity.

Points on the fairness line are fair. Points off the fairness line are unfair.

### 7.4 Reading the Two-Flow Graph

With capacity $C = 1$:

- Efficiency line: $x + y = 1$.
- Fairness line: $x = y$.
- Ideal point: $(0.5, 0.5)$.

Examples:

| Point $(x, y)$ | Efficient? | Fair? | Explanation |
|---|---|---|---|
| $(0.2, 0.5)$ | No | No | Total is 0.7, so bandwidth is wasted; $x \ne y$. |
| $(0.7, 0.5)$ | No | No | Total is 1.2, so the link is congested; $x \ne y$. |
| $(0.7, 0.3)$ | Yes | No | Total is 1, so efficient, but $x \ne y$. |
| $(0.5, 0.5)$ | Yes | Yes | Total is 1 and $x = y$. |

The goal of congestion control in this model is to move toward $(0.5, 0.5)$ using only local decisions, with no coordination between the two flows.

### 7.5 Why AIAD Is Not Fair

In AIAD, both flows increase by the same constant when there is no congestion, and both decrease by the same constant when there is congestion.

Suppose:

- Flow 1 starts at 1.
- Flow 2 starts at 3.
- Capacity is 5.

The gap is $3 - 1 = 2$.

If both increase by 1, the new rates are 2 and 4. The gap is still 2.

If both decrease by 2, the new rates are 0 and 2. The gap is still 2.

Additive changes preserve the difference between the two flows. The flows never become more equal.

Graphically, additive changes move along a line with slope 1. That line is parallel to the fairness line $x = y$. So the flows can slide up and down, but they never get closer to fairness.

Therefore, AIAD is not fair.

### 7.6 Why MIMD Is Not Fair

In MIMD, both flows multiply when there is no congestion and divide when there is congestion.

Suppose Flow 2 always has twice the rate of Flow 1. If both double, Flow 2 still has twice the rate of Flow 1. If both halve, Flow 2 still has twice the rate of Flow 1.

Under synchronized loss and similar RTTs, multiplicative changes preserve the ratio between the flows, so the flows never become more equal (asymmetric loss or differing RTTs can shift trajectories away from this idealization).

Graphically, multiplicative changes move along a ray toward the origin. That ray does not move the system closer to the fairness line unless it already lies on it.

Therefore, MIMD is not fair.

### 7.7 Why MIAD Is the Worst

In MIAD, flows increase multiplicatively and decrease additively.

This makes the rich richer and the poor poorer.

Suppose Flow 2 has more bandwidth than Flow 1. When both double, the gap doubles. When both subtract the same constant, the gap stays the same. The gap never shrinks.

Eventually, the smaller flow can be pushed down to zero and stay there. The larger flow takes all the bandwidth.

MIAD is the least fair of the four options.

### 7.8 Why AIMD Works

AIMD has:

- Additive increase.
- Multiplicative decrease.

When both flows increase additively, the gap between them stays the same.

When both flows decrease multiplicatively, the gap is cut in half.

So the gap never grows. It either stays the same or shrinks. Over time, the flows converge toward fairness.

Graphically, AIMD produces a zigzag:

1. Additive increase moves parallel to the fairness line.
2. Multiplicative decrease moves along a ray toward the origin, which moves the system closer to the fairness line.
3. The system bobs around the efficiency line while approaching the fairness line.

This is why AIMD is both efficient and fair.

### 7.9 Numeric Examples for the Four Schemes

#### AIAD example

Capacity $C = 5$. Add 1 when there is no congestion; subtract 2 when there is congestion.

Start at $(1, 3)$. Total is 4, so no congestion.

```text
(1, 3) → increase by 1 each → (2, 4)
```

Total is 6, so congestion.

```text
(2, 4) → decrease by 2 each → (0, 2)
```

Total is 2, so no congestion.

```text
(0, 2) → increase by 1 each → (1, 3)
```

We are back where we started. The gap $3 - 1 = 2$ never changes. AIAD does not converge to fairness.

#### MIMD example

Capacity $C = 5$. Double when there is no congestion; divide by 4 when there is congestion.

Start at $(0.5, 1)$. Total is 1.5, so no congestion.

```text
(0.5, 1) → double → (1, 2)
```

Total is 3, so no congestion.

```text
(1, 2) → double → (2, 4)
```

Total is 6, so congestion.

```text
(2, 4) → divide by 4 → (0.5, 1)
```

We are back where we started. The ratio $y/x = 2$ never changes. MIMD does not converge to fairness.

#### MIAD example

Capacity $C = 5$. Double when there is no congestion; subtract 1 when there is congestion.

Start at $(1, 3)$. Total is 4, so no congestion.

```text
(1, 3) → double → (2, 6)
```

Total is 8, so congestion.

```text
(2, 6) → subtract 1 each → (1, 5)
```

Still congested.

```text
(1, 5) → subtract 1 each → (0, 4)
```

No congestion now.

```text
(0, 4) → double → (0, 8)
```

In this idealized mathematical model, Flow 1 is pinned at `0` (since doubling `0` stays `0`) while Flow 2 jumps to `8`, widening the gap further. Real TCP implementations enforce minimum window/retransmission floors, so treat this as an intuition for why MIAD amplifies disparity rather than a literal packet trace.

#### AIMD example

Capacity $C = 5$. Add 1 when there is no congestion; cut in half when there is congestion.

Start at $(1, 2)$. Total is 3, so no congestion.

```text
(1, 2) → increase by 1 each → (2, 3)
```

Total is 5, still okay.

```text
(2, 3) → increase by 1 each → (3, 4)
```

Total is 7, so congestion.

```text
(3, 4) → cut in half → (1.5, 2)
```

The gap was $4 - 3 = 1$. After cutting in half, the gap is $2 - 1.5 = 0.5$. The gap shrank.

Continue: the rates approach $(2.5, 2.5)$. AIMD converges toward fairness and efficiency.

---

## 8. From Concept to TCP Implementation

The conceptual algorithm is clean. Real TCP implementation requires details.

### 8.1 Window and Rate Are the Same Idea

TCP does not directly set a “rate” in packets per second. It uses a **window**: the number of packets that can be in flight at once.

A packet is in flight if it has been sent but not yet acknowledged.

If the window is larger, the sender can have more packets in flight, so it can send faster. If the window is smaller, it sends slower.

Thus, adjusting the rate and adjusting the window are essentially the same idea.

The window has three goals:

1. **Fill the network**: increase the window as much as possible so the sender is not idle.
2. **Flow control**: do not overload the receiver. This is `rwnd`.
3. **Congestion control**: do not overload links. This is `cwnd`.

TCP has two important window limits:

| Limit | Purpose | Name |
|---|---|---|
| Flow control | Do not overload the receiver | `rwnd` |
| Congestion control | Do not overload the network | `cwnd` |

The effective window is:

$$
W = \min(\text{rwnd}, \text{cwnd})
$$

In practice, congestion control focuses on `cwnd`. Flow control is a separate mechanism. In this tutorial, we focus on congestion control, so we pretend `rwnd` is very large and focus on `cwnd`.

In real TCP, `cwnd` is measured in bytes. For intuition, this tutorial thinks in packets. To convert, multiply by MSS, the maximum segment size.

As a first-order approximation over steady RTTs ($\text{rate} \approx \text{cwnd} / \text{RTT}$), adjusting the window acts like adjusting the rate — though RTT jitter and packet bursts break strict equivalence. In real deployments, you also have to size `cwnd` against the bandwidth-delay product (BDP) so the pipe stays full without excessive buffering.

### 8.2 TCP Events as the Clock

We cannot simply say “wait one time step and adjust.” There is no reliable time step.

Instead, TCP adjusts `cwnd` when interesting TCP events happen. The table below reflects the **classic Reno/NewReno teaching model** (modern TCP stacks may also use SACK or RACK-TLP rather than relying strictly on a 3-duplicate-ACK threshold):

| TCP event | Meaning | Congestion-control action |
|---|---|---|
| New ACK for new data | A packet was received; no loss detected | Increase `cwnd` (Slow Start if `cwnd < ssthresh`; AIMD otherwise) |
| Three duplicate ACKs | A packet was likely lost, but later packets are arriving | Set `ssthresh = max(cwnd / 2, 1)`, set `cwnd = ssthresh` (enter AIMD) |
| Timeout | Severe loss; no ACKs are arriving | Set `ssthresh = max(cwnd / 2, 1)`, set `cwnd = 1` (restart Slow Start) |

This is event-driven congestion control.

The two loss signals are not equally bad:

- **Three duplicate ACKs** mean one packet was probably lost, but later packets are still arriving. This is a minor loss. Classic TCP cuts `cwnd` in half, updates `ssthresh`, and continues in congestion avoidance (AIMD). *(Full Fast Recovery details are omitted here for clarity; real Reno/NewReno typically inflates `cwnd` to `ssthresh + 3` MSS during recovery rather than literally jumping straight to `cwnd = ssthresh`.)*
- **Timeout** means the sender has not received ACKs for a long time. It may have lost several packets. This is a severe loss. TCP records the new `ssthresh`, drops `cwnd` to `1`, and restarts slow start until `cwnd` reaches `ssthresh`.

### 8.3 Event-Driven Slow Start

Conceptually, slow start doubles every RTT. But TCP does not wait for an RTT timer.

Instead, in slow start, TCP increases `cwnd` by 1 for every new ACK.

Why does this double per RTT?

Suppose `cwnd = 4`. The sender can send 4 packets. If all 4 are acknowledged, the sender receives 4 ACKs. Each ACK adds 1 to `cwnd`, so `cwnd` grows by 4:

$$
4 + 4 = 8
$$

So after one RTT, `cwnd` doubles from 4 to 8.

More precisely, each ACK does two things:

1. It slides the window forward, allowing one new packet to be sent.
2. It grows `cwnd` by 1, allowing one more packet to be sent.

So each ACK can lead to **two new sends**: one from sliding the window and one from growing the window.

Example:

```text
cwnd = 1 → send 1 packet → get 1 ACK → cwnd = 2
cwnd = 2 → send 2 packets → get 2 ACKs → cwnd = 4
cwnd = 4 → send 4 packets → get 4 ACKs → cwnd = 8
```

This continues until loss is detected or `cwnd` reaches `ssthresh`.

### 8.4 Event-Driven AIMD

In AIMD, the goal is to increase by about 1 per RTT when there is no congestion.

TCP implements this by increasing `cwnd` by:

$$
\frac{1}{\text{cwnd}}
$$

for every new ACK.

Why?

Suppose `cwnd = 3`. The sender sends 3 packets. If all 3 are acknowledged, each ACK adds $1/3$. Three ACKs add:

$$
3 \times \frac{1}{3} = 1
$$

So `cwnd` goes from 3 to 4 after one RTT.

On the next RTT, `cwnd = 4`. Each ACK adds $1/4$. Four ACKs add 1, so `cwnd` goes from 4 to 5.

This gives gentle additive increase (note that if delayed ACKs coalesce multiple segments into fewer ACKs, per-RTT growth slows proportionally).

### 8.5 Leaving Slow Start and Remembering Safety: `ssthresh`

Slow start continues until either loss is detected or `cwnd` reaches `ssthresh` (the **slow-start threshold**).

`ssthresh` is the sender's memory of the last rate that appeared safe. When loss occurs, TCP cuts `cwnd` in half to update `ssthresh` (clamped to at least `1`, since a window cannot be zero or negative).

In the **classic TCP Reno/NewReno teaching model** (omitting Fast Recovery mechanics for simplicity), the state transitions work as follows:

- **On a new ACK:**
  - If `cwnd < ssthresh`: stay in **Slow Start** ($\text{cwnd} \leftarrow \text{cwnd} + 1$).
  - If `cwnd >= ssthresh`: stay in **Congestion Avoidance / AIMD** ($\text{cwnd} \leftarrow \text{cwnd} + 1/\text{cwnd}$).
- **On three duplicate ACKs (mild loss):**
  ```text
  ssthresh = max(cwnd / 2, 1)
  cwnd = ssthresh  # immediately enters AIMD
  ```
- **On timeout (severe loss):**
  ```text
  ssthresh = max(cwnd / 2, 1)
  cwnd = 1  # restarts Slow Start until cwnd >= ssthresh
  ```

Notice the key difference after a timeout: `cwnd` does **not** jump straight into AIMD. It climbs exponentially through Slow Start back up to `ssthresh`, and only then switches to gentle additive increase.

### 8.6 Loss Events: Duplicate ACKs vs. Timeouts

As summarized in Sections 8.2 and 8.5, classic TCP treats duplicate-ACK loss as a mild signal (enter AIMD via `ssthresh`) and timeout loss as a severe signal (reset `cwnd = 1` and re-enter Slow Start up to `ssthresh`). In modern deployments (such as Linux CUBIC or BBR), loss/pacing behavior can diverge from this classic Reno/NewReno baseline.

---

## 9. The Sawtooth and What It Achieves

With AIMD, the congestion window graph looks like a sawtooth:

- It rises slowly as TCP adds approximately 1 per RTT.
- When loss is detected, it drops sharply, usually by half.
- Then it rises slowly again.

This behavior is intentional:

- The slow increase explores available capacity without immediately causing congestion.
- The fast decrease quickly relieves congestion.
- The system oscillates around the efficient operating point.
- The multiplicative decrease gradually reduces unfairness between flows.

Every host runs this algorithm independently. Each connection has its own sawtooth graph. There is no central coordinator. Yet the combined behavior tends to be efficient and reasonably fair.

---

## 10. Key Takeaways

1. **Congestion control is necessary** because the Internet is shared and uncoordinated senders can overwhelm links.
2. **Dynamic adjustment** is the best fit for the Internet: senders adjust their rates based on observed congestion.
3. **TCP uses host-based congestion control**: routers do not need special congestion-control support.
4. **Loss-based detection** is practical and reuses TCP mechanisms, but it reacts late and can still suffer false positives.
5. **Slow start** begins small and ramps exponentially until loss or `cwnd >= ssthresh`, then shifts to congestion avoidance.
6. **AIMD** means additive increase and multiplicative decrease.
7. **AIMD is fair and efficient** because additive increases preserve gaps while multiplicative decreases shrink gaps, moving flows toward equal shares.
8. **TCP implements this with `cwnd`**, not an abstract rate. Larger window means more packets in flight and a higher rate.
9. **TCP events are the clock**: new ACKs increase `cwnd`; three duplicate ACKs update `ssthresh` and cut `cwnd` in half; timeouts update `ssthresh`, reset `cwnd` to 1, and restart slow start.
10. **The sawtooth pattern** is the visible result of AIMD: slow climb, fast backoff.

---

## 11. Review Questions

1. Why is starting at a very high initial rate dangerous?
2. Why does loss-based detection react late to congestion?
3. Why is delay-based detection harder to implement than loss-based detection?
4. In the two-flow model, what does the line $x + y = 1$ represent?
5. Why does AIAD fail to converge to fairness?
6. Why does MIMD fail to converge to fairness?
7. Why does MIAD make the rich richer and the poor poorer?
8. Why does AIMD converge toward fairness?
9. What is the difference between `rwnd` and `cwnd`?
10. Why does adding 1 per ACK in slow start double `cwnd` per RTT?
11. Why does adding $1/\text{cwnd}$ per ACK in AIMD produce additive increase?
12. What is the role of `ssthresh`?
13. Why does TCP treat three duplicate ACKs differently from a timeout?
