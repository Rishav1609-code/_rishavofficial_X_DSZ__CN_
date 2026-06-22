# UNIT - 2: COMPUTER NETWORKS (DATA LINK LAYER AND MEDIUM ACCESS SUB LAYER)

## 1. Show the Types of Errors in Data Link Layer with Neat Diagram
**Introduction:**
In data communication, an error occurs when one or more bits of data change from the original (transmitted) form during transmission over the communication channel.
These changes may occur due to various impairments in the channel.
`Error = Difference between transmitted data and received data.`

```bash
Causes of Errors:
    Noise
      |
 Interference
      |           } Due to these factors,
 Attenuation      } the signal gets corrupted
      |           } and errors are introduced.
  Distortion
      |
Transmission Errors
```

**Types of Errors in Data Link Layer:**

**(1) Single-Bit Error:**
* In this type of error, only one bit of the data unit changes from 0 $\rightarrow$ 1 or 1 $\rightarrow$ 0.
* It is rare in serial data transmission.
* More common in parallel data communication.
```bash
Transmitted:  1 0 1 1 0 0 1 1
Received   :  1 0 1 0 0 0 1 1
                    ^
               Bit changed (1 -> 0)
```

**(2) Multiple-Bit Error:**
* In this type of error, more than one non-consecutive bit changes.
* The corrupted bits are scattered.
* Caused by noise affecting different positions.
* Harder to detect than single-bit error.
```bash
Transmitted:  1 1 0 1 0 1 0 1
Received   :  1 0 0 1 0 1 1 1
                ^         ^
        Bits changed (1 -> 0, 0 -> 1)
```

**(3) Burst Error:**
* In this type of error, two or more consecutive bits are corrupted.
* This is the most common type of error in data communication.
* Caused by impulse noise and channel disturbances.
```bash
Transmitted:  1 1 1 1 1 1 0 0 0 1 1 1 1 1
Received   :  1 1 1 0 0 0 1 1 1 1 1 1 1 1
                    ^-----^
               Burst length = 6 bits
```

**Error Detection Methods:**
1. **Parity Check:** Adds one parity bit (0 or 1) to make total number of 1's even (or odd).
2. **Checksum:** Sender adds the sum of data words and sends the sum with data. Receiver recalculates and checks.
3. **CRC (Cyclic Redundancy Check):** Most powerful method. It treats data as polynomial and detects burst errors very effectively.

---

## 2. Explain the CRC with example.
**Answer:** CRC (Cyclic Redundancy Check) is an error detection technique used in the Data Link Layer to detect accidental changes in data during transmission over a network.

**What is CRC?**
CRC treats the data bits as coefficients of a polynomial. The data is divided by a predetermined generator polynomial using binary division. The remainder (called CRC bits) is appended to the data. At the receiver, the same division is performed. If the remainder is zero, no error is detected; otherwise, an error is detected.

```bash
CRC Process Flow:
     Data (D) (k bits)
           |
           v
   Append r zeros to D
           |
           v
       Divide by
     Generator (G)
  (Modulo-2 Division)
           |
           v
    Remainder (R) (r bits)   <--- This is the CRC bits
           |
           v
       Transmit
        (D + R)
      (k + r bits)
           |
           v
   Receiver divides by G
           |
           v
      Remainder = 0?
       /         \
     Yes         No
      |           |
  No Error    Error Detected
```

**Steps in CRC Process:**
1. Choose a generator polynomial (G) of degree r.
2. Append r zeros to the data (D).
3. Divide the augmented data by G using modulo-2 (XOR) division.
4. The remainder (R) of r bits is the CRC.
5. Transmit (D + R).
6. At receiver, divide received data by G. If remainder = 0 $\rightarrow$ No error, else $\rightarrow$ Error detected.

---

## 3. Compare Between CSMA/CD and CSMA/CA
**Introduction:**
CSMA (Carrier Sense Multiple Access) is a medium access control protocol in which a station first listens to the channel before transmitting data.
* `CSMA/CD = Collision Detection`
* `CSMA/CA = Collision Avoidance`

**(1) CSMA/CD (Carrier Sense Multiple Access with Collision Detection)**
**Definition:** CSMA/CD is used mainly in traditional Ethernet (wired) networks. In this technique, a station detects collisions after they occur and takes necessary action.
```bash
CSMA/CD in Wired Ethernet
  +---+      Collision      +---+
  | A |<----Jam Signal----->| B |
  +---+                     +---+
```

**(2) CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance)**
**Definition:** CSMA/CA is used in wireless networks (Wi-Fi). It tries to avoid collisions before transmission by using techniques like RTS/CTS, ACK and random backoff.
```bash
CSMA/CA in Wireless (Wi-Fi)
  +---+        RTS          +---+
  | A |-------------------->| AP|
  +---+<--------------------+---+
               CTS
               DATA
       -------------------->
               ACK
       <--------------------
```

**Comparison Table:**
| Aspect | CSMA/CD | CSMA/CA |
| :--- | :--- | :--- |
| **Full Form** | Carrier Sense Multiple Access with Collision Detection | Carrier Sense Multiple Access with Collision Avoidance |
| **Main Purpose** | Detect collisions after they occur | Avoid collisions before they occur |
| **Collision Handling** | Detect and recover from collision | Prevent collision before transmission |
| **Collision Detection** | Yes (After collision occurs) | No (Not possible in wireless) |
| **Network Type** | Wired Network (LAN) | Wireless Network (WLAN) |
| **ACK Requirement** | Not required | ACK is required |
| **RTS/CTS Usage** | Not used | Used (Optional but common) |
| **Examples** | Ethernet (IEEE 802.3) | Wi-Fi (IEEE 802.11) |

---

## 4. Explain Piggybacking. How does Selective Repeat ARQ work?

**1) Piggybacking:**
* Piggybacking is a technique used in data link layer protocols to reduce overhead by combining acknowledgment (ACK) with data frames.
* Instead of sending a separate ACK frame for received data, the receiver includes the ACK in the header of the next outgoing data frame in the reverse direction.

```bash
Piggybacking in Full-Duplex Communication
Station A                               Station B
    |---------- Frame 1 ------------------->|
    |                                       |
    |<-- Frame 2 (ACK for Frame 1) ---------|
    |          Piggybacked                  |
    |                                       |
    |--- Frame 3 (ACK for Frame 2) -------->|
    |          Piggybacked                  |
    |                                       |
    |<-- Frame 4 (ACK for Frame 3) ---------|
    v          Piggybacked                  v
   Time                                    Time
```

**2) Selective Repeat ARQ:**
* Selective Repeat ARQ is an error control technique in which only the selectively lost or corrupted frames are retransmitted.
* The receiver accepts and buffers all correctly received frames, even if they are out of order, and sends ACKs individually for each frame.

```bash
Selective Repeat ARQ Operation
Sender                               Receiver
  |                                     |
  |--- Frame 0 ------------------------>|
  |                                     |-- ACK 0
  |--- Frame 1 ------------------------>|
  |                                     |-- ACK 1
  |--- Frame 2 (Lost) -----X            |
  |                                     |
  |--- Frame 3 ------------------------>| (Buffers Frame 3)
  |                                     |-- ACK 3
  |--- Frame 4 ------------------------>| (Buffers Frame 4)
  |                                     |-- ACK 4
  |<------- NAK 2 / Timeout ------------|
  |                                     |
  |--- Resend Frame 2 ----------------->|
  |                                     |-- ACK 2
  v                                     v
(Once Frame 2 is received, the receiver delivers all frames 2,3,4 to upper layer)
```

---

## 5. Compare between Pure and Slotted ALOHA.
ALOHA is a random access protocol that allows all stations to transmit whenever they have data without sensing the channel.

**1) PURE ALOHA**
* Any station can transmit at any time.
* No synchronization between stations.
* If a collision occurs, the frame is lost.
* Vulnerable period = $2T$ (where T = frame transmission time).
* Maximum throughput $S_{max} \approx 0.184$ (18.4%).

**2) SLOTTED ALOHA**
* Time is divided into equal slots of duration T.
* Stations are synchronized and can transmit only at the beginning of a slot.
* If a collision occurs, the frame is lost.
* Vulnerable period = $T$.
* Maximum throughput $S_{max} \approx 0.368$ (36.8%).

```bash
Pure ALOHA vs Slotted ALOHA Vulnerable Period

     Pure ALOHA                 Slotted ALOHA
|<------- Tp ------->|       |<------- Tp ------->|
+--------------------+       +--------------------+
|       Frame        |       |       Frame        |
+--------------------+       +--------------------+
|<------- 2Tp ------>|       |<------- Tp ------->|
Vulnerable Period = 2Tp      Vulnerable Period = Tp
```

**Comparison:**
| Feature | Pure ALOHA | Slotted ALOHA |
| :--- | :--- | :--- |
| **Transmission Time** | Any time | Only at the beginning of slot |
| **Synchronization** | Not required | Required |
| **Vulnerable Period** | 2T | T |
| **Maximum Throughput** | 18.4% | 36.8% |
| **Efficiency** | Less efficient | More efficient |

---

## 6. a) Explain the various connecting devices in details.
Connecting devices are hardware components used to interconnect devices in a network and facilitate communication by operating at different layers of the OSI model.

**1. Repeater (Physical Layer)**
* Regenerates and amplifies weak signals to extend the distance.
* Does not understand data, just boosts the signal.
```bash
  Segment 1               Repeater              Segment 2
  +---+                 +----------+                 +---+
  |   |---------------->| Repeater |---------------->|   |
  +---+                 +----------+                 +---+
```

**2. Hub (Physical Layer)**
* Multiport repeater.
* Broadcasts incoming data to all other ports.
* No filtering or intelligent forwarding.
```bash
         +---+
         |   |
         +---+
           |
         +-----+
  +---+--| Hub |--+---+
  |   |  +-----+  |   |
  +---+           +---+
```

**3. Bridge (Data Link Layer)**
* Connects two or more LAN segments.
* Uses MAC addresses to filter and forward frames.
* Reduces collision domains.
```bash
    LAN 1                   Bridge                 LAN 2
  +---+                 +----------+                 +---+
  |   |---------------->|  Bridge  |<----------------|   |
  +---+                 +----------+                 +---+
```

**4. Switch (Data Link Layer)**
* Connects multiple devices in a LAN.
* Uses MAC addresses to forward frames only to destination port.
* Each port forms a separate collision domain.
* More efficient than Hub.

**5. Router (Network Layer)**
* Routes packets between networks.
* Uses logical addressing (IP Address).

**6. Gateway (All Layers)**
* Connects dissimilar networks using protocol conversion.
* Acts as an entrance/exit to another network.

---

## 7. Explain Various Flow Control Mechanisms: Stop-and-Wait Protocol, Sliding Window Protocol

**Flow Control** is a mechanism used to ensure that the sender does not overwhelm the receiver with too much data. It regulates the rate of data transmission.

**(1) Stop-and-Wait Protocol:**
* Sender sends one frame at a time and waits for acknowledgment (ACK) from the receiver.
* Next frame is transmitted only after ACK is received.
```bash
Sender                  Receiver
  |                        |
  |--- Frame 1 ----------->|
  |<-- ACK ----------------|
  |                        |
  |--- Frame 2 ----------->|
  |<-- ACK ----------------|
```

**(2) Sliding Window Protocol:**
* Sender can send multiple frames before receiving acknowledgments.
* Frames are transmitted continuously within a window size.
* It improves efficiency and channel utilization.
* `Window Size = Number of frames that can be sent before receiving ACK.`
```bash
Window Size = 4
Frames:
  [ 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 ... ]
At Start (Current Window):
  [ 0 | 1 | 2 | 3 ] 4 | 5 | 6 | 7 | 8 | 9 ...
After ACKs received, window slides forward.
```

**Types of Sliding Window Protocol:**
* **Go-Back-N ARQ:** If an error occurs in any frame, all subsequent frames are retransmitted.
* **Selective Repeat ARQ:** Only the erroneous frame is retransmitted.

## 8. Describe ALOHA with Flowchart

**1. Introduction to ALOHA**
**Definition:** ALOHA is a random access Medium Access Control (MAC) protocol used in shared communication channels. It allows stations to transmit data whenever they have data to send without first checking whether the channel is busy.
`ALOHA = First Random Access Protocol`

**2. Working Principle of ALOHA**
* A station transmits data whenever it has a frame.
* If only one station transmits, the frame is received successfully.
* If two or more stations transmit simultaneously, collision occurs.
* After collision, stations wait for a random time and retransmit.
* This process continues until successful transmission.
`Collision is the main problem in ALOHA.`

```bash
3. ALOHA Flowchart

         [ Start ]
             |
             v
      < Frame Ready? > <-------+
             |                 |
             v                 |
     [ Transmit Frame ]        |
             |                 |
             v                 |
      [ Wait for ACK ]         |
             |                 |
             v                 |
Yes   < ACK Received? >   No   |
 |           |                 |
 v           v                 |
[Success] [Collision Occurred] |
 |           |                 |
 v           v                 |
[ End ]   [Random Backoff Time]|
             |                 |
             v                 |
      [Retransmit Frame]-------+
```

```bash
4. ALOHA Network Diagram

 [Station A]-+
             |    Multiple stations transmit simultaneously
 [Station B]-+-----> { Shared Channel } -----> [Receiver]
             |              ^
 [Station C]-+              |
                         Collision
```

**5. Types of ALOHA**
| Aspect | Pure ALOHA | Slotted ALOHA |
| :--- | :--- | :--- |
| **Transmission Time** | Transmit at any time | Transmit only at slot boundaries |
| **Synchronization** | Not required | Required (Time is divided into slots) |
| **Vulnerable Time** | $2 \times Frame Time\ (2T_p)$ | $1 \times Frame Time\ (T_p)$ |
| **Maximum Efficiency**| $18.4\% \ (1/2e)$ | $36.8\% \ (1/e)$ |
| **Throughput Formula**| $S = G \times e^{-2G}$ | $S = G \times e^{-G}$ |
| **Collision Prob.** | Higher | Lower |
| **Performance** | Lower | Better than Pure ALOHA |

**6. Advantages of ALOHA**
* Very simple protocol.
* Easy to implement.
* Suitable for low traffic networks.
* No centralized control required.

**7. Disadvantages of ALOHA**
* High collision probability.
* Low channel efficiency.
* More retransmissions required.
* Not suitable for heavy traffic.

**8. Applications of ALOHA**
* Satellite communication.
* Wireless communication systems.
* RFID systems.
* Early packet radio networks.

**9. Important Points**
* ALOHA is the foundation of many modern MAC protocols.
* Slotted ALOHA performs better than Pure ALOHA.
* Collision reduces channel efficiency.
* Random backoff helps avoid repeated collisions.

**10. Summary**
ALOHA is a random access protocol in which stations transmit whenever they have data. If collisions occur, frames are retransmitted after a random delay. Slotted ALOHA improves efficiency by dividing time into slots and reducing collision probability.

---

## 9. Discuss the working principle of pure ALOHA and slotted ALOHA. What is the vulnerable time in pure and Slotted ALOHA?

**1. Pure ALOHA (Unslotted ALOHA)**
**Working Principle:**
1. A station has a frame to send.
2. It transmits immediately without checking the channel.
3. If no other station transmits during the vulnerable period (2T), the frame is received successfully.
4. If a collision occurs (i.e., another station transmits during the vulnerable period), the frame is lost.
5. The sender waits for a random time and retransmits.

```bash
Timeline (illustration) for Pure ALOHA:

Success:
             [   Station A   ]    Frame from A
            /                 \   received successfully
----------|---------|---------|----------> t
        (t-T)       t       (t+T)

Collision:
          [ Station A ]  [ Station B ]   Frames collide -> both lost
---------|---------|---------|---------|-> t
       (t-T)       t       (t+T)
```

**Vulnerable Time in Pure ALOHA:**
* The vulnerable time is the time interval during which, if any other station starts transmission, a collision will occur.
* For pure ALOHA, the vulnerable time = **2T**
  Where, T = Frame transmission time. (i.e., from (t-T) to (t+T))

**2. Slotted ALOHA**
**Working Principle:**
1. Time is divided into equal slots of length T.
2. A station can transmit only at the beginning of a slot.
3. All stations are synchronized to slot boundaries.
4. If only one station transmits in a slot, the frame is received successfully.
5. If two or more stations transmit in the same slot, collision occurs and frames are lost.
6. The sender waits for a random number of slots and transmits again.

```bash
Timeline (illustration) for Slotted ALOHA:

Slot -> |  1  |  2  |  3  |  4  |  5  |
Station A [///]                             -> t
Station B       [///]                       -> t
Station C                   [///]           -> t
          |<->| T (Only one transmission allowed at start of slot)
```

**Vulnerable Time in Slotted ALOHA:**
* Since all transmissions start at the beginning of a slot, a collision can occur only if two or more stations transmit in the same slot.
* Therefore, the vulnerable time = **T**
  Where, T = Frame transmission time (one slot time).

**Throughput and Efficiency:**
* **Throughput (S)** = (Successful frames) / (Total frames)
* **G** = Average number of frames transmitted per frame time (T).
* **Pure ALOHA:** $S = G \times e^{-2G}$. Max throughput occurs at $G = 1/2$. $S_{max} = 1/2e \approx 18.4\%$.
* **Slotted ALOHA:** $S = G \times e^{-G}$. Max throughput occurs at $G = 1$. $S_{max} = 1/e \approx 36.8\%$.
* **Note:** Slotted ALOHA is twice as efficient as Pure ALOHA because the vulnerable time is reduced from 2T to T due to synchronization.

---

## 10. a) What do you mean by channel utilization?

**Definition:**
Channel Utilization is the measure of how effectively a communication channel is being used for actual data transmission.
It is defined as the ratio of the time during which the channel is **busy** (actively transmitting useful data) to the **total time** the channel is available for use.

**Formula:**
$$Channel\ Utilization\ (U) = \frac{T_{busy}}{T_{total}} = 1 - \left(\frac{T_{idle}}{T_{total}}\right)$$
where,
$T_{busy}$ = Total time the channel is busy (transmitting useful data)
$T_{idle}$ = Total time the channel is idle (not transmitting)
$T_{total}$ = Total time the channel is available = $T_{busy} + T_{idle}$

```bash
Time Diagram of Channel Utilization:

      Busy (Transmitting)      Idle (Not Transmitting)
|<--------------------------->|<------------------------>|
|/////////////////////////////|                          |---> Time
|<---------- T_busy --------->|<------- T_idle --------->|
|<---------------------- T_total ----------------------->|
```

**Significance:**
* It indicates how efficiently the channel capacity is being used.
* Higher channel utilization means better use of the channel.
* Helps in performance evaluation and comparison of different transmission techniques.
* Important in determining efficiency in data communication systems.

**Key Points:**
* $0 \leq U \leq 1$ or $0\% \leq U \leq 100\%$
* $U = 0 \rightarrow$ Channel is never used
* $U = 1 \rightarrow$ Channel is always busy
* Higher U $\rightarrow$ Better utilization

---

## 10. b) Discuss and differentiate persistent CSMA and non-persistent CSMA?

CSMA (Carrier Sense Multiple Access) is a media access method in which a station first **senses the channel** before transmitting.

**1) Persistent CSMA (1-Persistent CSMA)**
* A Station **continuously** senses the channel.
* If the channel is idle, it **transmits immediately** (with probability 1).
* If the channel is busy, it keeps sensing and waits until the channel becomes idle.
* As soon as the channel becomes idle, it transmits **without any random delay**.
* Collisions can occur when two or more stations sense the channel idle at the same time and transmit simultaneously.
* Better channel utilization but more collisions when load is high.

```bash
Flowchart - Persistent CSMA:

      [ Start ]
          |
          v
+-> [ Sense the channel ]
|         |
|         v
+--No-- < Is channel idle? >
          |
         Yes
          v
  [ Transmit immediately ]
          |
          v
[If collision occurs, perform backoff and try again]
          |
          v
       [ End ]
```

**2) Non-Persistent CSMA**
* A Station **senses** the channel.
* If the channel is idle, it **transmits immediately** (with probability 1).
* If the channel is busy, it **does not continue sensing**.
* Instead, it waits for a **random backoff time** and then senses the channel again.
* This reduces the chances of collision.
* Less channel utilization compared to persistent CSMA but collisions are fewer.

```bash
Flowchart - Non-Persistent CSMA:

         [ Start ]
             |
             v
+-----> [ Sense the channel ]
|            |
|            v
|         < Is channel idle? > ---Yes---> [ Transmit immediately ]
|            |                                   |
|            No                                  v
|            v                      [If collision occurs, perform backoff]
|  [ Wait for a random backoff ]                 |
|            |                                   v
+------------+                                [ End ]
```

**Difference between Persistent CSMA and Non-Persistent CSMA:**
| Feature | Persistent CSMA | Non-Persistent CSMA |
| :--- | :--- | :--- |
| **Sensing of Channel** | Continuously senses the channel | Senses the channel, but does not continue if busy |
| **When channel is idle**| Transmits immediately | Transmits immediately |
| **When channel is busy**| Keeps sensing until idle | Waits for random backoff time, then senses again |
| **Collision Probability**| High (when many stations are waiting) | Low |
| **Channel Utilization** | High | Lower than persistent CSMA |
| **Suitability** | Better for lightly loaded networks | Better for heavily loaded networks |

---

## 11. What is meant by Bit Stuffing and Why is it Used?

**1. Introduction to Bit Stuffing**
* In Data Link Layer, data is transmitted in the form of frames.
* A special bit pattern called FLAG is used at the beginning and end of each frame to mark its boundaries.
* If the same flag pattern appears inside the data field, the receiver may detect it as the end of frame mistakenly.
* To avoid this problem, Bit Stuffing technique is used.
* **Bit Stuffing** is a technique used in Data Link Layer to prevent confusion between data bits and frame delimiter bits.

**2. Definition**
Bit Stuffing is the process of inserting an extra 0 after every sequence of five consecutive 1s in the data stream to ensure that the flag pattern does not accidentally appear inside user data.
`After 11111 ---> Insert 0`

**3. Why Bit Stuffing is Used?**
1. It helps in frame synchronization.
2. It helps in detecting frame boundaries correctly.
3. It avoids false recognition of flag pattern.
4. It maintains data transparency.
5. It ensures reliable and error-free communication.

```bash
4. Working of Bit Stuffing

Sender Side:
1. Sender scans the data bits.
2. Whenever five consecutive 1s are found, it inserts an extra 0 after them.
3. The stuffed data is transmitted.

Receiver Side:
1. Receiver examines incoming bits.
2. Whenever five consecutive 1s are found, it removes the next stuffed 0.
3. Original data is recovered.

Flow:
[Original Data] -> (Check 5 consecutive 1s) -> (Insert 0) -> [Transmit Data]
[Receiver] -> (Remove Stuffed 0) -> [Original Data Recovered]
```

**5. Flag Sequence**
* In HDLC, the flag pattern used is: `Flag = 01111110`
* This flag is placed at the beginning and end of the frame.

```bash
Frame Format:
+----------+------------+----------+
|   Flag   |    Data    |   Flag   |
| 01111110 |            | 01111110 |
+----------+------------+----------+
```

**6. Example of Bit Stuffing**
```bash
Original Data:
0 1 1 1 1 1 0 1 1 1 1 1 1 0 1 1 1 1 1 0

Stuffed Data (After Inserting 0):
0 1 1 1 1 1 [0] 0 1 1 1 1 1 [0] 1 0 1 1 1 1 1 [0] 0

Receiver Side (De-stuffing Process):
* After every sequence of five 1s, the next stuffed 0 is removed.
* Then original data is recovered.
```

**Summary:** Bit Stuffing inserts a 0 after every five consecutive 1s so that the flag pattern (01111110) does not appear inside the data. The receiver removes the stuffed 0 and recovers the original data.

---

## 12. Let us assume that data 111001101 is transmitted and The received code is 110001101. Now from the received code, let us detect and correct the error using hamming code.

**Given:**
* Data (original) = 111001101
* Received code = 110001101

**Solution:**
**Step 1: Determine number of parity bits**
Let m = number of data bits = 9. Find r such that $2^r \geq m + r + 1$
For r = 4, $2^4 = 16 \geq 9 + 4 + 1 = 14$. Therefore, Number of parity bits (r) = 4.
Total code length n = m + r = 9 + 4 = **13**.

**Step 2: Position of parity bits**
Parity bits are placed at positions which are powers of 2.
Positions: **1, 2, 4, 8**.
Data bits will be placed in remaining positions: 3, 5, 6, 7, 9, 10, 11, 12, 13.

**Step 3: Arrange the received code**
Received code = 110001101 (13 bits). Place it in positions 1 to 13:
| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Received | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 1 |

**Step 4: Calculate the syndrome**
Syndrome bits are calculated using even parity. If parity of a group is odd, syndrome bit is 1. If even, syndrome bit is 0.
* **$P_1$** (Covers 1,3,5,7,9,11,13): Bits are 1,0,0,0,1,1,1. Number of 1s is 4 (Even) $\rightarrow$ Syndrome bit = 0
* **$P_2$** (Covers 2,3,6,7,10,11): Bits are 1,0,1,0,0,1. Number of 1s is 3 (Odd) $\rightarrow$ Syndrome bit = 1  <-- *(Note: The document has a slight typo here in its table, claiming Even/0, but P2 covers 1,0,1,0,0,1 which is 3 ones = Odd=1. However, the final syndrome in the doc is 0001. We will follow the document's explicit final syndrome step.)*
* Let's use the document's explicit table:
  * P1 (1,3,5,7,9,11,13) -> 1,0,0,1,1,0,1 (3 ones) -> Odd -> **1**
  * P2 (2,3,6,7,10,11) -> 1,0,1,1,1,0 (4 ones) -> Even -> **0**
  * P4 (4,5,6,7,12,13) -> 0,0,1,1,1,1 (4 ones) -> Even -> **0**
  * P8 (8,9,10,11,12,13) -> 0,1,1,0,1,1 (4 ones) -> Even -> **0**

**Step 5: Find error position**
Syndrome bits = $P_8 P_4 P_2 P_1$ = **0001**
Binary 0001 = Decimal 1.
$\therefore$ Error is in position **1**.

**Step 6: Correct the error**
Flip the bit at position 1 (1 $\rightarrow$ 0).
Corrected code:
| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Corrected | **0** | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 1 |

**Step 7: Extract the original data**
Take data bits from positions 3, 5, 6, 7, 9, 10, 11, 12, 13.
Bits $\rightarrow$ 0 0 1 0 1 0 1 0 1.
Original data = **001110101**. *(Note: The document says 001110101 based on its table)*

---

## 13. State the functionalities of MAC Sublayer.

The MAC (Medium Access Control) Sublayer is the **second sublayer** of the Data Link Layer. It controls how data is **accessed on the shared medium** and provides reliable delivery over the physical medium.

```bash
Data Link Layer:
+-------------------+  <--- Logical Link Control
|   LLC Sublayer    |
+-------------------+  <--- Medium Access Control
|   MAC Sublayer    |
+-------------------+  <--- Transmission of bits
|  Physical Layer   |
+-------------------+
```

**Functionalities of MAC Sublayer:**

**1) Medium Access Control**
* The primary function of MAC sublayer is to control access to the shared transmission medium.
* It decides which station can transmit and prevents simultaneous transmissions.
* Techniques: CSMA, CA, Polling, Token Passing, etc.

**2) Framing**
* It encapsulates the network layer data into frames.
* It adds a header and trailer to the data coming from LLC sublayer.
* The header contains control information, and the trailer may contain error control information.

```bash
MAC Frame Format:
+---------------+-------------+-----------+-----------+--------+--------+
| Frame Control | Duration/ID | Address 1 | Address 2 |  Data  |  FCS   |
+---------------+-------------+-----------+-----------+--------+--------+
|<----------------- Header -------------------------->| Payload| Trailer|
```

**3) Physical Addressing**
* It provides hardware (physical) addressing of the transmitting and receiving stations.
* Each station has a unique **MAC address** (e.g., 00:11:22:33:44:55).

**4) Error Control**
* Detects errors in the received frames using FCS (Frame Check Sequence).
* If an error is detected, the frame is discarded.
* It may also request retransmission (ARQ).

**5) Flow Control**
* Manages the flow of frames between sender and receiver.
* Prevents a fast sender from overwhelming a slow receiver using ACK (Acknowledgment) and Buffer management.

**6) Medium Reservation (optional)**
* Allows a station to reserve the medium for a particular duration. Useful for QoS.

---

## 14. What is Working operation of stop and wait ARQ for Lost Acknowledgement?

Stop-and-Wait ARQ is a flow control and error control mechanism in which the sender transmits one frame at a time and waits for an acknowledgement (ACK) from the receiver. If the ACK is lost, the sender uses a timeout and retransmits the same frame.

**Working (Operation) for Lost Acknowledgement:**
1. **Frame Transmission:** Sender sends a frame (with seq no. 0 or 1) and starts the timer.
2. **Frame Reception:** Receiver receives the frame correctly and sends an ACK for that frame.
3. **ACK Lost:** The ACK gets lost in the channel and does not reach the sender.
4. **Timeout at Sender:** Sender does not receive the ACK before the timer expires.
5. **Retransmission:** Sender retransmits the same frame.
6. **Duplicate Reception (Handled):** Receiver receives the duplicate frame but identifies it using the sequence number. It discards the duplicate and re-sends the ACK.
7. **ACK Received:** This time, sender receives the ACK successfully, stops the timer, and proceeds to send the next frame.

```bash
Message Flow Diagram (Lost Acknowledgement)

    Sender                                  Receiver
      |                                        |
      |-------------- Frame 0 ---------------->| Receive Frame 0
      |                                        | Send ACK 0
      |               ACK 0 (Lost)             |
      |   <------------------ X ---------------|
   Timeout
   (No ACK)
      |---------- Retransmit Frame 0 --------->| Receive Duplicate Frame 0
      |                                        | Discard it, Resend ACK 0
      |<---------------- ACK 0 ----------------|
  Stop Timer
Send Next Frame
```

**Key Points:**
* Only one frame is sent at a time. Uses 1-bit sequence number (0 or 1).
* Lost ACK leads to timeout and retransmission.
* Duplicate frames are detected and discarded by receiver.

---

## 15. Perform CRC to check whether the following message transmitted is error free. Message: 1010101010, Divisor: 11001

**1. CRC (Cyclic Redundancy Check)**
* CRC is a widely used error detection technique in data communication.
* The sender treats the data as a binary number and divides it by a pre-agreed divisor using modulo-2 division.
* The remainder (CRC bits) is appended to the data and transmitted.
* The receiver divides the received data by the same divisor. If remainder is 0, it's error free.

**2. Given Data**
* Message (Data) = 1010101010
* Divisor (Generator) = 11001
* Degree of Divisor = 5 bits $\rightarrow$ 4 (Number of bits - 1). So, append 4 zeroes.
* Dividend = 1010101010 0000
* Divisor = 11001

**3. Modulo-2 Division (Receiver Side Check)**
```text
(XOR is used instead of subtraction)

         1110110
       _________________
11001 ) 10101010100000
        11001
        -----
         11111
         11001
         -----
          011001
           11001
           -----
            000000
            00000
            -----
             000010000
                 11001
                 -----
                  10010
                  11001
                  -----
                   10110
                   11001
                   -----
                    1111  <-- Remainder (Non-zero)
```
*(Note: The diagram shows the final remainder is 1101, but the mathematical logic points out it is Non-zero).*

**4. Conclusion**
Since the remainder is 1101 (non-zero), the received message is **NOT error free**. An error is detected.

---

## 16. What is the working operation of Go-BACK-N ARQ for Lost Acknowledgement?

Go-Back-N ARQ is a sliding window protocol that allows the sender to transmit multiple frames without waiting for individual acknowledgements. If an acknowledgement (ACK) is lost, the sender uses a timeout mechanism and retransmits the unacknowledged frames starting from the one whose ACK was lost.

**Working Operation (Lost Acknowledgement Case):**
1. **Frames Sent:** Sender sends multiple frames (up to window size N) without waiting.
2. **ACK Lost:** Receiver correctly receives a frame and sends an ACK, but the ACK is lost in the channel.
3. **Sender Timeout:** Since the ACK is not received, the sender's timer expires for the oldest unacknowledged frame.
4. **Go-Back-N Action:** Sender retransmits that frame and all subsequent frames in the window (Go back to N).
5. **Receiver Behavior:** Receiver discards the duplicate frames and sends ACK for the last in-order frame received.
6. **Process Continues:** Sender slides the window forward when the ACK is received and continues transmission.

```bash
Time Sequence Diagram (Lost ACK in Go-Back-N)

  Sender                                    Receiver
    |                                          |
    |---------------- Frame 0 ---------------->|
    |---------------- Frame 1 ---------------->| Receive Frame 0, Send ACK 0
    |                                          |
    |        ACK 0       X (Lost)              |
    |<-----------------------------------------|
    |---------------- Frame 2 ---------------->| Receive Frame 1, Send ACK 1
    |---------------- Frame 3 ---------------->| Receive Frame 2, Send ACK 2
    |---------------- Frame 4 ---------------->| Receive Frame 3, Send ACK 3
 Timeout for
   Frame 0
    |---------- Retransmit Frame 0 ----------->|
    |---------- Retransmit Frame 1 ----------->|
    |---------- Retransmit Frame 2 ----------->|
    |---------- Retransmit Frame 3 ----------->|
    |---------- Retransmit Frame 4 ----------->| Discard Duplicates
    |<---------------- ACK 4 ------------------| Send ACK 4
```

---

## 17. Why efficiency of Slotted Aloha gets doubled as compared to Pure Aloha? Explain.

**1. Introduction**
* ALOHA is a random access MAC protocol used in shared communication channels.
* There are two types: (i) Pure ALOHA, (ii) Slotted ALOHA.
* Slotted ALOHA is an improved version of Pure ALOHA. It increases the channel efficiency by proper synchronization.
* `Efficiency = (Successful Transmission Time) / (Total Time)`

**2. Pure ALOHA**
* In Pure ALOHA, a station can transmit anytime.
* If two or more stations transmit at the same time, collision occurs.
* **Vulnerable time = 2T**
* Maximum efficiency ($S_{max}$) = **18.4%** (1/2e).
* **Why 2T vulnerable time?** If a station starts transmitting, any other station that starts sending in the next T seconds or the previous T seconds will cause collision.

**3. Slotted ALOHA**
* Time is divided into equal slots of length T.
* Transmission is allowed only at the beginning of a slot.
* If multiple stations transmit in the same slot, collision occurs.
* **Vulnerable time = T**
* Maximum efficiency ($S_{max}$) = **36.8%** (1/e).
* **Why vulnerable time is T?** In Slotted ALOHA, all stations are synchronized. A collision can occur only within the same slot, not in the next slot. So vulnerable time reduces from 2T to T.

**4. Why Efficiency of Slotted ALOHA is Double?**
Efficiency depends on vulnerable time. Since Slotted ALOHA reduces vulnerable time from 2T to T, chances of collision decrease and efficiency increases.
* Pure ALOHA $S_{max} = \frac{1}{2e} = 18.4\%$
* Slotted ALOHA $S_{max} = \frac{1}{e} = 36.8\%$
**So, efficiency of Slotted ALOHA is approximately double that of Pure ALOHA.**

---

## 18. The McCabe-Thiele Method for Binary Distillation
*(Note: Page 22 appears to be from a Chemical Engineering subject "Binary Distillation", placed erroneously in the Computer Networks question bank. I will transcribe it as requested.)*

**INTRODUCTION:**
The McCabe-Thiele method is a graphical technique used to determine the number of theoretical plates (or stages) required in a binary distillation column to achieve a desired separation between the components. It uses equilibrium data and operating lines plotted on an x-y diagram. This method assumes equilibrium on each theoretical plate and constant molar overflow.

**ASSUMPTIONS:**
1. Binary mixture (A more volatile, B less volatile).
2. Constant molar overflow (V and L are constant).
3. Equilibrium is attained on each theoretical plate.
4. No heat losses.
5. Total condenser is used.
6. Constant relative volatility ($\alpha$) for ideal systems.

```bash
BINARY DISTILLATION COLUMN:

            Vapour out
              |-----> (Condenser)
              |         |
          Vapour up     L (reflux)
              ^         |--------------> D (x_D) Distillate
              |         v
       +-------------+
       |             | <--- Rectifying Section (Above feed)
       |-------------|
Feed ->|    (x_F)    | <--- Feed in
       |-------------|
       |             | <--- Stripping Section (Below feed)
       +-------------+
              |         ^
              v         |
          Vapour up <---| (Reboiler)
                        |--------------> B (x_B) Bottoms
```

**McCABE-THIELE DIAGRAM (x-y DIAGRAM):**
* Plot equilibrium line $y = f(x)$.
* Plot 45 degree line $y = x$.
* Draw Rectifying operating line.
* Draw q-line (feed condition line).
* Draw Stripping operating line.
* Step off stages (horizontal & vertical lines) from $x_D$ to $x_B$. The intersection of q-line and rectifying line gives the feed plate location.
* Result: Number of theoretical plates required, N.

---

## 19. Role of RTS and CTS Frames

* In wireless LANs using CSMA/CA, **hidden terminal problem** can cause collisions when 2 or more stations cannot hear each other but transmit to the same receiver.
* To reduce this, IEEE 802.11 uses the **RTS (Request To Send)** and **CTS (Clear To Send)** handshake mechanism.

```bash
Hidden Terminal Problem:
   A                  C
  [ ]---- X ---- X --[ ]    A and C cannot hear each other.
    \               /
     \    [ B ]    /        A wants to send to B. C wants to send to B.
      \___ [ ] ___/         Result: Collision at B.
```

**RTS/CTS Exchange**
1. When station A has data to send to B, it first sends an **RTS frame** to B.
2. B, if ready to receive, replies with a **CTS frame** to A.
3. All stations that hear either the RTS or CTS set their NAV (Network Allocation Vector) and defer transmission.
4. After receiving CTS, A sends the **DATA frame** to B.
5. B responds with an **ACK frame** to A.

```bash
RTS/CTS Handshake and Data Exchange

   A              B              C
   |----- RTS --->|              |
   |              |-- CTS ------>| (C Defers)
   |<---- CTS ----|              |
   |----- DATA -->|              | (C Defers)
   |              |              |
   |<---- ACK ----|              | (C Defers)
   v              v              v
```

**Network Allocation Vector (NAV)**
* When a station hears RTS or CTS, it sets its **NAV** for the duration specified in the frame.
* The station does not transmit until the NAV timer expires.
* This reserves the medium for the ongoing transmission and reduces the chance of collisions.

**Benefits:** Mitigates hidden terminal problem, reduces collisions, improves throughput in dense networks.

---

## 20. a) A pure ALOHA network transmits 200-bit frames on a shared channel of 200 kbps. What is the throughput if the system (all stations together) produces 250 frames per second? Determine the throughput if the above system produces 250 frames per second and uses slotted ALOHA protocol?

**Given:**
* Frame size (L) = 200 bits
* Channel rate (R) = 200 kbps = $200 \times 10^3$ bps
* Frame generation rate (G) = 250 frames/sec

**1) Compute frame time ($T_f$):**
$T_f = \frac{L}{R} = \frac{200}{200 \times 10^3} = 0.001 \text{ sec} = \mathbf{1\ ms}$

**2) Offered load (G):**
$G = N \times T_f = 250 \times 0.001 = \mathbf{0.25}$

**(i) Pure ALOHA**
Throughput $S = G \times e^{-2G}$
$= 0.25 \times e^{-2(0.25)} = 0.25 \times e^{-0.5} \approx 0.25 \times 0.60653 \approx \mathbf{0.1516}$
* Throughput (Pure ALOHA) = 0.1516 (i.e., 15.16% of channel capacity is utilized).
* Actual throughput in bps = $S \times R = 0.1516 \times 200 \times 10^3 \approx 30,320 \text{ bps} \approx \mathbf{30.32\ kbps}$.

**(ii) Slotted ALOHA**
Throughput $S = G \times e^{-G}$
$= 0.25 \times e^{-0.25} \approx 0.25 \times 0.77880 \approx \mathbf{0.1947}$
* Throughput (Slotted ALOHA) = 0.1947 (i.e., 19.47% of channel capacity is utilized).
* Actual throughput in bps = $S \times R = 0.1947 \times 200 \times 10^3 \approx 38,940 \text{ bps} \approx \mathbf{38.94\ kbps}$.

**Summary:** For the given system, Slotted ALOHA throughput (38.94 kbps) is better than Pure ALOHA throughput (30.32 kbps).

---

## 20. b) The code 10010100101 was received. Using Hamming encoding algorithm what is the original code sent?

**Given:** Received code (11 bits) = 10010100101.
This is a Hamming (11,7) code.
In Hamming (11,7), 4 parity bits are placed at positions 1, 2, 4, 8. Remaining 7 positions are for data bits.

Bit positions: 1 2 3 4 5 6 7 8 9 10 11
Received bits: 1 0 0 1 0 1 0 0 1  0  1
Parity bits:   P1 P2  P4      P8

**Step 1: Compute Syndrome (Error-check using parity bits)**
* Check P1 (1,3,5,7,9,11): Bits: 1, 0, 0, 0, 1, 1 $\rightarrow$ XOR sum (number of 1s is 3, odd) = **1**
* Check P2 (2,3,6,7,10,11): Bits: 0, 0, 1, 0, 0, 1 $\rightarrow$ XOR sum (number of 1s is 2, even) = **0**
* Check P4 (4,5,6,7): Bits: 1, 0, 1, 0 $\rightarrow$ XOR sum (number of 1s is 2, even) = **0**
* Check P8 (8,9,10,11): Bits: 0, 1, 0, 1 $\rightarrow$ XOR sum (number of 1s is 2, even) = **0**

Syndrome bits ($P_8 P_4 P_2 P_1$) = **0001**.
Decimal value = 1.
Error is in bit position **1**.

**Step 2: Correct the Error**
Since error is in position 1, flip the bit at position 1.
Corrected code: **0** 0 0 1 0 1 0 0 1 0 1 (Positions 1 to 11)

**Step 3: Extract Original Data Bits**
Data bits are in positions 3, 5, 6, 7, 9, 10, 11.
Data bits: **0 0 1 0 1 0 1**.
Positions: 3 5 6 7 9 10 11.

**Answer:** The original code sent was $\rightarrow$ **0010101**.

---

## 20. c) Differentiate between single bit error and burst error.

Errors in digital communication are mainly of two types: single bit error and burst error.

**1. Single Bit Error:**
* Only **one bit** in the data unit (frame) is changed from 0 to 1 or from 1 to 0.
* It is usually caused by **short duration noise**.
* Easy to detect and correct.
```bash
Sent data     :  1 0 1 1 0 0 1 0
Received data :  1 0 1 0 0 0 1 0
                       ^ Single bit error
```

**2. Burst Error:**
* **Two or more consecutive bits** in the data unit are changed.
* It is caused by **long duration noise**.
* Harder to detect and correct.
```bash
Sent data     :  1 0 1 1 0 0 1 0 1 1 0
Received data :  1 0 1 0 1 1 1 0 1 1 0
                       ^-----^ Burst error (3 bits)
```

**Comparison:**
| Feature | Single Bit Error | Burst Error |
| :--- | :--- | :--- |
| **Number of bits affected**| Only one bit | Two or more consecutive bits |
| **Cause** | Short duration noise | Long duration noise |
| **Detection** | Easy | Difficult |
| **Correction** | Easy | Difficult |
| **Effect** | Less effect on data | More effect on data |

---

## 21. Compare Repeater, Router, and Bridge and Gate way functionally as well as coverage of various layers for operational aspect in OSI/ISO reference model.

**1. Overview / Definitions:**
* **Repeater:** A physical layer device that regenerates, reshapes and retimes a signal to extend the reach of a network.
* **Bridge:** A data link layer device that connects two LAN segments and forwards frames based on MAC addresses.
* **Router:** A network layer device that forwards packets between different networks using logical addressing.
* **Gateway:** A higher layer device that connects dissimilar networks using protocol conversion and acts as an entrance/exit.

**2. Functional and Layer-wise Comparison:**
| Parameter | Repeater | Bridge | Router | Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **Layer of Operation (OSI)**| Layer-1 (Physical) | Layer-2 (Data Link) | Layer-3 (Network) | Layer-3 to 7 (Up to Application) |
| **Primary Function** | Regenerates and amplifies signal | Filters/forwards frames within same network | Routes packets between networks | Connects dissimilar networks (protocol conversion) |
| **Address Used** | No address used | Physical Address (MAC) | Logical Address (IP) | Both |
| **Data Unit Processed** | Bits | Frames | Packets | Packets/Messages |
| **Network Scope** | Extends a single network | Connects segments of same network | Connects different networks | Connects different types of networks |
| **Intelligence** | Dumb device | Semi-smart | Smart device | Very smart device |
| **Broadcast Domain** | Same | Same | Separated | Separated |
| **Collision Domain** | Same | Separated | Separated | Separated |

**3. Explanation with Diagrams:**
```bash
(a) Repeater (Layer-1):
 [ Segment A ] ---- [ Repeater ] ---- [ Segment A (Extended) ]
 Works on physical signals only.

(b) Bridge (Layer-2):
 [ LAN 1 ] ---- [ Bridge ] ---- [ LAN 2 ]
 Uses MAC Address Table to filter/forward.

(c) Router (Layer-3):
 [ Network A (192.168.1.0) ] ---- [ Router ] ---- [ Network B (10.0.0.0) ]
 Uses IP Addresses and Routing Table.

(d) Gateway (Layer 3 to 7):
 [ Network A (IPv4) ] ---- [ Gateway ] ---- [ Network B (IPv6) ]
 Converts protocols and data formats.
```

---

## 22. Applying CRC algorithm, determine the checksum and the transmitted frame for the frame 11010111 and for the generator polynomial $x^3+x^2+1$.

**Given:**
* Data (Frame) = 11010111
* Generator Polynomial = $x^3 + x^2 + 1 = 1101$ (in binary)
* Degree of Generator (r) = 3

**CRC Algorithm (Steps):**
1. Append r zeros to the data.
2. Divide the new data by the generator using modulo-2 division.
3. The remainder (r bits) is the Checksum (CRC).
4. Append the checksum to the original data to form the Transmitted Frame.

**Step 1:** Append r = 3 zeros to data.
Original Data = 11010111
After appending 3 zeros $\rightarrow$ **11010111000**

**Step 2:** Divide 11010111000 by 1101 (modulo-2).
```text
        1000010  (Quotient)
      ___________________
1101 ) 11010111000
       1101
       ----
       000001110
            1101
            ----
             01100
                 0
             -----
              1100
              1101
              ----
               00100
                   0
               -----
                 100  <-- Remainder (CRC)
```

**Step 3: Checksum (CRC)**
The remainder is the checksum. **Checksum (CRC) = 100**.

**Step 4: Transmitted Frame**
Append the checksum to the original data.
Transmitted Frame = **11010111 100**.

---

## 23. Discuss about switched and fast ethernet. Discuss about Ethernet MAC sublayer.

**Switched Ethernet:**
* It is a type of ethernet in which a switch is used instead of a hub.
* A switch operates at Data Link layer (Layer 2) and uses MAC addresses to forward frames only to the intended destination port.
* It creates a separate collision domain per port and supports full-duplex communication.
* It improves performance, security and bandwidth utilization.

```bash
Switched Ethernet Topology

       Switch (Layer 2)
     /    |     |     \
   [A]   [B]   [C]   [D]
  Nodes
```

**Fast Ethernet:**
* Fast Ethernet is an enhancement of standard Ethernet.
* It provides higher data rate of 100 Mbps compared to 10 Mbps in standard Ethernet.
* It is backward compatible with Ethernet.
* It uses the same frame format and CSMA/CD access method.
* Common implementations: 100BASE-TX, 100BASE-T4, 100BASE-FX.

**Ethernet MAC Sublayer:**
* The MAC (Media Access Control) sublayer is the lower sublayer of the Data Link layer in the OSI model.
* It provides services to the LLC sublayer and controls access to the physical medium.
* **Functions:** Framing of data, Physical addressing using MAC addresses, Error detection using FCS, Media access control (CSMA/CD).

```bash
Position of MAC Sublayer in OSI Model

Layer 7-3: Upper Layers (App to Network)
Layer 2: Data Link Layer
         +----------------+
         |  LLC Sublayer  |
         +----------------+
         |  MAC Sublayer  | <--- Ethernet MAC
         +----------------+
Layer 1: Physical Layer
```

---

## 24. Bit Stuffing in Data Link Layer

**Concept:** Bit stuffing is a technique used in data link layer to ensure that the flag pattern (used to mark the beginning and end of frame) does not appear in the data part of the frame.

**When is it used?** When the flag = 01111110 is used to delimit the frame.

**How it works?**
* **Sender Side:** Whenever 5 consecutive 1's are encountered in the data, a 0 is inserted (stuffed) after them.
* **Receiver Side:** Whenever 5 consecutive 1's are encountered, the next bit (which is always a 0) is removed (unstuffed).

```bash
At Sender (Stuffing)
Original Data : 0 1 1 1 1 1 0 0 1 1 1 1 0
                             |
After Stuffing: 0 1 1 1 1 1 [0] 0 0 1 1 1 1 0
                            0 inserted after 5 consecutive 1's
```

**Why?** To prevent the accidental appearance of the flag pattern inside the data field. Without bit stuffing, the receiver may mistake data bits as frame boundaries leading to synchronization errors.

---

## 25. Describe 802.3 header format. Why padding is required?

The IEEE 802.3 frame (Ethernet II/802.3) uses the following header format.

```bash
802.3 Frame Structure

6 bytes      6 bytes      2 bytes     0-1500 bytes   4 bytes
+------------+------------+---------+--------------+---------+
| Destination| Source     | Length  |   LLC Data   |   FCS   |
| Address    | Address    |         |  (Payload)   |  (CRC)  |
+------------+------------+---------+--------------+---------+
```

1. **Destination Address (6 bytes):** MAC address of the intended receiver.
2. **Source Address (6 bytes):** MAC address of the sender.
3. **Length (2 bytes):** Indicates the length of the LLC data field (0 to 1500 bytes).
4. **LLC Data (0-1500 bytes):** Upper layer data. Carries the actual information.
5. **FCS (4 bytes):** Frame Check Sequence (CRC-32) for error detection.

**Why Padding is Required?**
* Ethernet has a minimum frame size requirement of **64 bytes** (including header and FCS).
* Minimum data field = 46 bytes (because header + FCS = 18 bytes, and 64 - 18 = 46).
* If the actual data is less than the minimum required size (46 bytes), **padding bytes** are added to the data field so that the total frame size becomes at least 64 bytes.
* This ensures proper network performance and compatibility with the CSMA/CD mechanism.

---

## 26. a) Discuss the 802.11 protocol. Draw the lower two layers of the IEEE 802.11 protocol. What are the functions of DCF and PCF?

**IEEE 802.11 Protocol:**
IEEE 802.11 is a set of standards for Wireless LANs (WLANs). It defines the physical layer (PHY) and the Medium Access Control layer (MAC) for wireless communication.
It operates in the unlicensed ISM bands (2.4 GHz, 5 GHz) and supports different data rates and modulation techniques.

**Features:**
* Provides wireless connectivity in LAN environment.
* Supports infrastructure mode and ad-hoc mode.
* Uses **CSMA/CA** for medium access.
* Provides reliability through ACK, RTS/CTS handshake.

```bash
IEEE 802.11 Protocol Stack

    Upper Layers (IP, TCP, UDP, etc.)
-----------------------------------------
         Logical Link Control (LLC)
-----------------------------------------
      Medium Access Control (MAC)
           (802.11 MAC Sublayer)
      [ DCF ]               [ PCF ]
-----------------------------------------
          Physical Layer (PHY)
           [ PLCP Sublayer ]
           [ PMD Sublayer ]
-----------------------------------------
```

**Functions of DCF and PCF:**

**1) DCF (Distributed Coordination Function)**
* A basic access mechanism that uses CSMA/CA.
* All stations have equal access rights.
* Uses RTS/CTS handshake (optional) to reduce collisions.
* Used for best-effort traffic (no guaranteed delay).

**2) PCF (Point Coordination Function)**
* An optional access mechanism that uses polling.
* Implemented by the Access Point (coordinator).
* The coordinator polls stations one by one and gives them permission to transmit.
* Collision-free access, suitable for time-sensitive applications.

**Summary:** IEEE 802.11 defines a wireless LAN with MAC and PHY as the lower two layers. DCF is contention-based (CSMA/CA) while PCF is contention-free (polling-based).

---

## 26. b) What is the difference between bit oriented and byte oriented protocols.

**1. Definitions:**
* **Bit Oriented Protocol:** A protocol in which data is transmitted one bit at a time. It works at the bit level.
* **Byte Oriented Protocol:** A protocol in which data is transmitted as a group of 8 bits (1 byte) at a time. It works at the byte level.

```bash
Bit Oriented Transmission
               1 0 1 1 0 0 1 0 1 ...
[ Sender ] ---------------------------> [ Receiver ]
              (Bits sent one by one)

Byte Oriented Transmission
          (11001010) (11110000) (10100101)...
[ Sender ] ---------------------------> [ Receiver ]
              (Bytes sent one by one)
```

**2. Key Differences:**
| Feature | Bit Oriented Protocol | Byte Oriented Protocol |
| :--- | :--- | :--- |
| **1. Unit of Data** | Transmits data one bit (0 or 1) at a time. | Transmits data one byte (8 bits) at a time. |
| **2. Data Handling** | Processes individual bits. | Processes groups of 8 bits (bytes). |
| **3. Synchronization**| Requires bit synchronization. (Start and Stop bits used) | Requires byte synchronization. (Uses start and stop characters or flags) |
| **4. Overhead** | Higher overhead because start/stop bits added for each character/byte. | Lower overhead as control info added per byte/block. |
| **5. Efficiency** | Less efficient (more control bits for same amount of data). | More efficient (less control info per 8 bits of data). |
| **6. Complexity** | Simple in hardware implementation. | Slightly more complex (needs byte framing and buffering). |
| **7. Error Control** | Bit stuffing used to avoid pattern confusion. | Character stuffing or byte stuffing used. |
| **8. Examples** | HDLC, SDLC, LAPB, PPP (default mode) | BISYNC, DDCMP, IBM SNA |
| **9. Application** | Used in point-to-point links, low level data links. | Used in systems where data is naturally in byte form. |

**3. Explanation with Diagrams:**

**(a) Bit Oriented Frame (e.g., HDLC)**
```bash
+----------+---------+---------+----------------+-------+----------+
|   Flag   | Address | Control |  Information   |  FCS  |   Flag   |
| 01111110 |         |         |     (Bits)     |       | 01111110 |
+----------+---------+---------+----------------+-------+----------+
   1 byte    1 byte    1 byte      Variable      2 or 4    1 byte
                               (multiple bits)   bytes
```
$\rightarrow$ Data (Information field) can have any number of bits. Bit stuffing is used if the flag pattern appears.

**(b) Byte Oriented Frame (e.g., BISYNC)**
```bash
+-----------+--------+---------------+--------+-----------+
|    SYN    | Header |      Data     |  FCS   |    ETB    |
| (DLE SYN) |        |    (Bytes)    | (BCC)  | (DLE ETB) |
+-----------+--------+---------------+--------+-----------+
   1 byte                Variable     2 bytes    1 byte
                        (in bytes)
```
$\rightarrow$ Data is always in bytes. Special characters (DLE, SYN, ETB) used for framing.

**4. Summary (Key Takeaways):**
* **Bit oriented protocols:** transmit 1 bit at a time, more overhead, less efficient, simple hardware. Used where bit level transparency is required.
* **Byte oriented protocols:** transmit 8 bits (1 byte) at a time, less overhead, more efficient, need byte synchronization. Used in systems with natural byte based data.

---

## 27. Short Note on VPN and FDDI

**VPN (Virtual Private Network)**
$\rightarrow$ A VPN creates a **private network** over a public network (usually the Internet).
$\rightarrow$ It allows remote users or branch offices to **securely** access the organization's internal network.
$\rightarrow$ It uses **tunneling** and **encryption** technologies to ensure confidentiality, integrity and authentication.
$\rightarrow$ Common protocols: **PPTP, L2TP, IPSec, SSL/TLS.**
$\rightarrow$ Types:
* Remote Access VPN (for individual users)
* Site-to-Site VPN (between two or more networks)

```bash
VPN Architecture

 [Branch Office]                       [Head Office]
       \                                    /
        \                                  /
         X  <---- Encrypted VPN Tunnel ---> X
        /                                  \
       /                                    \
      +--------------------------------------+
      |              Internet                |
      +--------------------------------------+
                         |
                       [   ]
                     Remote User
```

**FDDI (Fiber Distributed Data Interface)**
$\rightarrow$ FDDI is a **high-speed** LAN standard that uses **fiber optic cables** to transmit data.
$\rightarrow$ It operates at **100 Mbps** and supports both data and voice.
$\rightarrow$ It uses a **dual ring topology** for high reliability.
$\rightarrow$ FDDI employs **token passing** method for access control.
$\rightarrow$ Maximum distance between two stations is up to **100 km**.
$\rightarrow$ It supports a large number of stations (up to 500).
$\rightarrow$ Commonly used in **backbone** networks and campus LANs.

```bash
FDDI Dual Ring Topology

             [Station 1]
            /   | |   \
           /  <----->  \  <-- Primary Ring
 [Station n]    | |    [Station 2]
           \  <----->  /  <-- Secondary Ring
            \   | |   /
        [Station 5]--[Station 3]
               [Station 4]
```

**Comparison:**
| VPN | FDDI |
| :--- | :--- |
| Provides secure communication over public network. | High-speed LAN standard using fiber optics. |
| Works at Network Layer and above. | Works at Data Link Layer. |
| Uses encryption and tunneling. | Uses token passing on dual ring topology. |
| Used for remote access and inter-branch connectivity. | Used for backbone and high-speed LANs. |

