# UNIT - 3: COMPUTER NETWORKS (NETWORK LAYER)

## 1. Compare IPv4 and IPv6.
IPv4 and IPv6 are Internet Protocols used in the Network Layer to provide logical addressing and routing of packets across multiple networks.

| Feature | IPv4 | IPv6 |
| :--- | :--- | :--- |
| **Address Length** | 32 bits | 128 bits |
| **Address Format** | Dotted decimal | Hexadecimal (colon separated) |
| **Address Space** | $\sim 4.3 \times 10^9$ | $\sim 3.4 \times 10^{38}$ |
| **Header Size** | $20 - 60$ bytes | 40 bytes (fixed) |
| **Header Fields** | Variable | Simplified and fixed |
| **Checksum** | Present | Not present |
| **Fragmentation** | By sender and router | By sender only |
| **Broadcast** | Supported | Not supported (uses multicast) |
| **NAT** | Required (due to limited addresses) | Not required |
| **Security** | IPSec optional | IPSec built-in |
| **Configuration** | Manual or DHCP | Stateless autoconfiguration and DHCPv6 |
| **Example Address** | 192.168.1.1 | 2001:0db8:85a3:0000:0000:8a2e:0370:7334 |

```bash
IPv4 Address Format:
 192  .  168  .   1   .   1
  |       |       |       |
8 bits  8 bits  8 bits  8 bits
------------------------------
           32 bits

IPv6 Address Format:
2001 : 0db8 : 85a3 : 0000 : 0000 : 8a2e : 0370 : 7334
  |      |      |      |      |      |      |      |
 16     16     16     16     16     16     16     16
bits   bits   bits   bits   bits   bits   bits   bits
-----------------------------------------------------
                      128 bits
```

---

## 2. What is intranet? Differentiate between IP address and MAC address.

**Intranet:**
An Intranet is a **private network** that uses Internet technologies (such as TCP/IP, HTTP, etc.) to securely **share information and resources** within an organization.
* It is accessible only to **authorized users** inside the organization.
* It may use the public Internet infrastructure, but access is restricted (e.g., using firewall, authentication, VPN, etc.).
* It helps in internal communication, data sharing, document management, email, and other services.

```bash
Intranet Model:
         INTRANET (Private Network)
           +-------------+
  Employee |   Server    | Employee
    PC     |             |   PC
  +----+   +-------------+   +----+
  |    |----|           |----|    |
  +----+    +-----------+    +----+
                  |
             +----------+
             | FIREWALL |
             +----------+
                  |
             +----------+
             | INTERNET |
             | (Public) |
             +----------+
```

**Difference between IP address and MAC address:**
| Feature | IP Address | MAC Address |
| :--- | :--- | :--- |
| **Full Form** | Internet Protocol Address | Media Access Control Address |
| **Layer** | Network Layer (Layer 3) | Data Link Layer (Layer 2) |
| **Purpose** | Used to identify a device on a network and to route packets from source to destination across different networks. | Used to identify a device on a local network and to deliver frames between devices on the same network. |
| **Address Type** | Logical Address | Physical Address |
| **Length** | IPv4 - 32 bits (4 bytes)<br>IPv6 - 128 bits (16 bytes) | 48 bits (6 bytes) |
| **Address Format** | Dotted Decimal Notation (e.g., 192.168.1.10) | Hexadecimal Notation (e.g., 00:1A:2B:3C:4D:5E) |
| **Assignment** | Can be changed. May be assigned manually or dynamically (DHCP). | Usually permanent (burned in NIC). Cannot be changed. |
| **Uniqueness** | May not be unique (can be same in different networks). | Globally unique (assigned by manufacturer). |
| **Dependence** | Can change when device moves from one network to another. | Remains same regardless of network. |
| **Used By** | Routers use IP address to deliver packets across networks. | Switches use MAC address to deliver frames within a local network. |

---

## 3. Differentiate between connection-oriented and connectionless services implemented by the network layer.

**Introduction:**
The Network layer provides two types of service to the Transport layer:
* **Connection-oriented** service
* **Connectionless** service

**(1) Connection-Oriented Service:**
* A logical connection is established between the source and destination **before** data transmission.
* Data is exchanged in a sequence and delivered **in order**.
* **Reliable** delivery is ensured using mechanisms like acknowledgements, error control, and flow control.
* Resources (e.g., virtual circuits, buffers) are **reserved** along the path for the duration of the connection.
* More **overhead** due to connection setup, maintenance, and termination.

**(2) Connectionless Service:**
* **No connection** is established before data transmission.
* Each packet (datagram) is treated **independently** and may take **different paths** to reach the destination.
* **No guarantee** of delivery, order, or error control is provided by the network layer.
* No resources are reserved in advance. Packets are routed **on demand**.
* **Less overhead** and faster, suitable for real-time applications.

```bash
Connection-Oriented Service
Source                           Destination
  |---- Connection Request --------->| (Connection Setup)
  |<--- Connection Accept -----------|
  |                                  |
  |==== Data Transmission ==========>| (Data Transfer)
  |     (Reliable, in-order)         |
  |                                  |
  |---- Connection Release --------->| (Connection Termination)
  |<--- Connection Release Ack ------|

Connectionless Service
Source                           Destination
  |==== Datagram 1 =================>| (No setup, no ordering,
  |==== Datagram 2 =================>|  each packet sent
  |==== Datagram 3 =================>|  independently)
```

**Comparison Table:**
| Feature | Connection-Oriented Service | Connectionless Service |
| :--- | :--- | :--- |
| **Connection** | Connection is established before data transfer. | No connection is established. |
| **Data Delivery**| Reliable, in-order delivery. | Unreliable, no order guarantee. |
| **Error Control**| Provided by network layer. | Not provided by network layer. |
| **Resource Usage**| Resources are reserved. | No resources are reserved. |
| **Overhead** | High (setup, maintenance, termination) | Low (no setup or maintenance) |
| **Examples** | Virtual Circuit (e.g., X.25, Frame Relay, ATM) | Datagram (e.g., IP) |

---

## 4. Write the difference between Distance Vector Routing and Link State Routing.

**Introduction:**
Routing protocols help routers find the best path to a destination. They mainly work in two ways:
* Distance Vector Routing
* Link State Routing

Both aim to build routing tables, but they differ in the information they exchange, how they build the network view, and how routes are calculated.

```bash
Types of Routing Protocols
            |
    +-------+-------+
    |               |
Distance Vector   Link State
   Routing         Routing

  (A)<-->(B)      (A)<-->(B)
    \   /           \   /
     (C)             (C)
```

**Key Differences:**
| Feature | Distance Vector Routing | Link State Routing |
| :--- | :--- | :--- |
| **1. Basic Idea** | Each router shares its routing table (distance vector) with its neighbors. | Each router shares the state of its directly connected links with all routers. |
| **2. Information Shared** | Only distance (cost) and direction to reach destinations. | Complete information about its links (cost to neighbors). |
| **3. Network View** | Knows only about neighbors and the distance to destinations. | Knows the entire network topology (map). |
| **4. Route Calculation** | Calculated using **Bellman-Ford** algorithm. | Calculated using **Dijkstra's** Shortest Path First (SPF) algorithm. |
| **5. Convergence Speed**| Slow convergence. | Fast convergence. |
| **6. Updates** | Periodic full-table updates (or triggered updates). | Triggered updates only when there is a change. |
| **7. Bandwidth Usage** | Less bandwidth (only routing table is sent). | More bandwidth (link information flooded in the network). |
| **8. Scalability** | Not suitable for large networks. | Well suited for large networks. |
| **9. Examples** | RIP, IGRP | OSPF, IS-IS |

---

## 5. Compare ARP and RARP.

**1. Introduction:**
ARP (Address Resolution Protocol) and RARP (Reverse Address Resolution Protocol) are used to map addresses in a network.
* **ARP** maps IP address $\rightarrow$ MAC address
* **RARP** maps MAC address $\rightarrow$ IP address

```bash
Address Mapping

ARP:
[ IP Address (Layer 3) ] --------> [ MAC Address (Layer 2) ]

RARP:
[ MAC Address (Layer 2) ] -------> [ IP Address (Layer 3) ]
```

**2. Comparison Table:**
| Feature | ARP (Address Resolution Protocol) | RARP (Reverse Address Resolution Protocol) |
| :--- | :--- | :--- |
| **Purpose** | Finds MAC address of a device knowing its IP address. | Finds IP address of a device knowing its MAC address. |
| **Mapping** | IP address $\rightarrow$ MAC address | MAC address $\rightarrow$ IP address |
| **Operation** | Used during normal communication in a network. | Used by a diskless device to obtain its IP address. |
| **Initiator** | Host that knows the IP address. | Host that knows only its MAC address. |
| **Request Type** | Broadcast request | Broadcast request |
| **Reply Type** | Unicast reply | Unicast reply |
| **Standard** | Defined in RFC 826 | Defined in RFC 903 |
| **Use in Network**| Used in almost all modern networks. | Rarely used in modern networks (replaced by BOOTP/DHCP). |

---

## 6. Explain IPv4 Datagram Format in Detail.

**Introduction:**
An IPv4 datagram is the basic unit of data sent in an IP network. It contains a **header** followed by the **data (payload)**. The header stores control and addressing information needed for delivery of the datagram.

```bash
IPv4 Datagram Header Format

 0                   15 16                 31
+---------+---------+-----------------------+
| Version |   IHL   | Type of Service (ToS) |
| (4 bits)| (4 bits)|       (8 bits)        |
+---------+---------+-----------------------+
|        Total Length (16 bits)             |
+-------------------+-------+---------------+
|   Identification  | Flags |Fragment Offset|
|     (16 bits)     |(3 bits|  (13 bits)    |
+---------+---------+-------+---------------+
|   TTL   |Protocol |    Header Checksum    |
| (8 bits)|(8 bits) |       (16 bits)       |
+---------+---------+-----------------------+
|          Source IP Address (32 bits)      |
+-------------------------------------------+
|       Destination IP Address (32 bits)    |
+-------------------------------------------+
|          Options (if any)                 |
|            (0 - 40 bytes)      | Padding  |
+--------------------------------+----------+
|             Data (Payload)                |
|           (variable length)               |
+-------------------------------------------+
```

**Field Descriptions:**
1. **Version (4 bits):** Indicates IP version. For IPv4, value is 4.
2. **IHL (Internet Header Length) (4 bits):** Length of the header in 32-bit words. Minimum value is 5 ($5 \times 4 = 20$ bytes). Maximum is 15 ($15 \times 4 = 60$ bytes).
3. **Type of Service (ToS) (8 bits):** Specifies priority and type of service.
4. **Total Length (16 bits):** Total length of datagram (header + data) in bytes. Maximum is 65535.
5. **Identification (16 bits):** Identifies fragments of the same datagram.
6. **Flags (3 bits):** Used in fragmentation (DF = Don't Fragment, MF = More Fragments).
7. **Fragment Offset (13 bits):** Position of this fragment in the original datagram.
8. **Time to Live (TTL) (8 bits):** Maximum time (in hops) the datagram can exist. Decremented by each router.
9. **Protocol (8 bits):** Indicates next layer protocol (e.g., 1 = ICMP, 6 = TCP, 17 = UDP).
10. **Header Checksum (16 bits):** Error detection for header only.
11. **Source IP (32 bits):** IP of sender.
12. **Destination IP (32 bits):** IP of receiver.
13. **Options (0 - 40 bytes):** Optional info (security, routing).
14. **Data (Variable):** Actual data being transmitted.

---

## 7. List the tasks performed by network layer. 

**Key Tasks:**
1. **Logical Addressing:** Provides logical (IP) addressing to uniquely identify devices across multiple networks.
2. **Routing (Path Determination):** Determines the best path for data to travel from source to destination across interconnected networks.
3. **Packet Forwarding:** Forwards packets from one router to another towards the destination network.
4. **Fragmentation and Reassembly:** Breaks large packets into smaller fragments for transmission and reassembles them at the destination.
5. **Error Reporting:** Reports transmission errors and issues (e.g., packet loss) to the source.
6. **Congestion Control:** Helps in managing congestion by rerouting or controlling traffic flow.
7. **Internetworking:** Enables communication between different types of networks using routers.

```bash
Packet Flow at Network Layer

 Source         Router          Router        Destination
 +----+        +------+        +------+        +----+
 | PC |=======>|  R1  |=======>|  R2  |=======>| PC |
 +----+        +------+        +------+        +----+
IP Packet      Routing &                       IP Packet
(From Src)     Forwarding                      (To Dest)
```

**Part B: IP Address Classification**
To find Class, Network ID and Broadcast Address, we first identify the Class based on the first octet, then apply the default subnet mask.

**Classful Addressing Summary:**
| Class | First Octet Range | Default Subnet Mask | Network Bits | Host Bits |
| :--- | :--- | :--- | :--- | :--- |
| A | 1 - 126 | 255.0.0.0 | 8 | 24 |
| B | 128 - 191 | 255.255.0.0 | 16 | 16 |
| C | 192 - 223 | 255.255.255.0 | 24 | 8 |
| D | 224 - 239 | Multicast | - | - |
| E | 240 - 255 | Experimental | - | - |

**Steps to Find Network ID and Broadcast Address:**
1. Identify the Class using the first octet.
2. Note the default subnet mask.
3. Network ID = IP Address AND Subnet Mask.
4. Broadcast Address = Network ID with all host bits set to 1.

*(Note: The solution for the specific IPs in the question is not fully solved on the page, but the method is given above.)*

---

## 8. a) You need to subnet a network that has 5 subnets, each with at least 16 hosts. Which of the following classful subnet mask would you see?

* To find the correct subnet mask:
1. **Hosts per subnet $\geq$ 16**
   $\rightarrow$ Need host bits (h) such that $2^h - 2 \geq 16$
   $\rightarrow$ Smallest h = 5 (since $2^5 - 2 = 30$)
2. **Number of subnets needed = 5**
   $\rightarrow$ Need subnet bits (s) such that $2^s \geq 5$
   $\rightarrow$ Smallest s = 3 (since $2^3 = 8$)
3. **Total bits needed** = s + h = 3 + 5 = 8
   $\rightarrow$ Borrow 8 bits from host portion.
4. **Check classful masks:**
   (i) 255.255.255.192 $\rightarrow$ /26 (borrowed 2 bits)
   (ii) 255.255.255.224 $\rightarrow$ /27 (borrowed 3 bits)
   (iii) 255.255.255.240 $\rightarrow$ /28 (borrowed 4 bits)
   **(iv) 255.255.255.248 $\rightarrow$ /29 (borrowed 5 bits)**

```bash
IP Address Structure (Class C Example)

    Network (24 bits)        Host (8 bits)
+-------------------------+-----------------+
|                         |                 |
+-------------------------+-----------------+
                                |
                          Borrow 5 bits for host, 3 for subnet
                                v
    Network (24 bits)  Subnet(3 bits) Host(5 bits)
+-------------------------+-------+---------+
|                         |       |         |
+-------------------------+-------+---------+
                              |         |
                     2^3 = 8 subnets   2^5 - 2 = 30 hosts
                        (>= 5)             (>= 16)
```
**Answer:** The correct mask is **255.255.255.248 (/29)**.

---

## 8. b) (i) Describe the steps of Distance Vector Routing.

* Distance Vector Routing is a routing algorithm where each router maintains a table (vector) containing the **shortest distance (cost)** to all destination networks and the **next hop** to reach them.

**Steps of Distance Vector Routing:**
1. **Initialization:** Each router knows the cost to its directly connected neighbors. It sets the cost to itself as 0 and to others as $\infty$ (infinity).
2. **Exchange:** Routers periodically send their distance vectors to all neighboring routers.
3. **Update:** Each router receives vectors from neighbors and updates its routing table using the Bellman-Ford equation.
4. **Decision:** If a shorter path to a destination is found through a neighbor, the router updates the cost and next hop in its table.
5. **Loop Handling:** To avoid routing loops, techniques like Split Horizon, Poison Reverse, and Hold-down Timers are used.
6. **Repeat:** Steps 2 to 5 repeat periodically or when there is a change in the network.

```bash
How It Works (Example):

  (A) ---1--- (B) ---2--- (C)

Routing Table at A:
+-------------+----------+-----------+
| Destination | Next Hop | Hop Count |
+-------------+----------+-----------+
|      A      |    -     |     0     |
|      B      |    B     |     1     |
|      C      |    B     |     3     |
+-------------+----------+-----------+
* A knows B directly (cost 1).
* A reaches C via B (1 + 2 = 3).
```

---

## 9. a) How would you decide which class of IP address to use for a particular network?

* Decide based on the **number of hosts** required in the network.
* Each class provides a different number of host addresses.
* Choose the smallest class that can accommodate the required number of hosts (to **avoid wastage** of addresses).

**Example:** If a network needs 200 hosts, Class C (254 usable hosts) is sufficient.

**How many bits are allocated for Network ID and Host ID in 23.192.157.234 address?**
* The first octet is 23.
* Range 1 - 126 $\Rightarrow$ **Class A** address.
* In Class A, default: Network ID bits = 8, Host ID bits = 24.
$\therefore$ For 23.192.157.234 $\rightarrow$ Network ID = 8 bits, Host ID = 24 bits.

---

## 9. b) Argue on the benefits of using VLSM over FLSM.

**FLSM (Fixed Length Subnet Mask):** Uses the same subnet mask for all subnets in a network.
**VLSM (Variable Length Subnet Mask):** Allows different subnet masks for different subnets.

**Benefits of VLSM over FLSM:**
1. **Efficient Use of IP Addresses:** VLSM allows allocation of addresses based on actual requirement of each subnet, reducing wastage.
2. **Supports Hierarchical Design:** Helps in better network design by allowing subnets of different sizes.
3. **Scalability:** New subnets of appropriate size can be added easily without affecting other subnets.
4. **Reduced Routing Entries:** Efficient address utilization leads to smaller routing tables and improved performance.
5. **Cost Effective:** Better utilization of IP address space delays the need for additional address blocks.

---

## 10. Short note on IPv6.

IPv6 (Internet Protocol version 6) is the next generation of Internet Protocol designed to overcome the limitations of IPv4.

**1. Need for IPv6:**
* IPv4 provides a limited address space ($\approx$ 4.3 billion).
* Rapid growth of Internet devices has exhausted IPv4 addresses.
* IPv6 provides a much larger address space and improved features.

**2. Key Features of IPv6:**
* **128-bit Addressing:** Provides $2^{128}$ addresses.
* **Larger Address Space:** Supports vast number of future devices.
* **Simplified Header:** Fixed 40-byte header (no header checksum, no fragmentation at routers).
* **Auto-configuration:** Hosts can automatically configure their IP address (Stateless Address Autoconfiguration).
* **Better Security:** IPSec is mandatory in IPv6, providing built-in security.
* **Improved Routing:** More efficient routing due to simplified header.
* **No Broadcast:** Uses multicast instead of broadcast to reduce unnecessary traffic.
* **Quality of Service (QoS):** Provides better support for real-time applications.

```bash
4. IPv4 vs IPv6 Header Format:

IPv4 Header (20 to 60 bytes, Variable)    IPv6 Header (40 bytes, Fixed)
+-------+-------+-------------------+     +-------+---------+------------+
|Ver(4) | IHL(4)| Type of Service   |     |Ver(4) | Traffic | Flow Label |
+-------+-------+-------------------+     |       | Class(8)|    (20)    |
|       Total Length (16)           |     +-------+---------+------------+
+---------------+-------+-----------+     |  Payload Length | Next Header|
| Identification| Flags | Frag Offset     |       (16)      |     (8)    |
+---------------+-------+-----------+     +-----------------+------------+
|  TTL (8)      | Proto | Checksum  |     |        Hop Limit (8)         |
+---------------+-------+-----------+     +------------------------------+
|       Source Address (32)         |     |                              |
+-----------------------------------+     |     Source Address (128)     |
|     Destination Address (32)      |     |                              |
+-----------------------------------+     +------------------------------+
|     Options (0-40 bytes)          |     |                              |
+-----------------------------------+     |   Destination Address (128)  |
                                          |                              |
                                          +------------------------------+
```

---

## 11. Explain the two node instability problem in Distance vector routing.

**Two-Node Instability Problem:**
* In distance vector routing, each router maintains a **distance vector** (routing table) giving the cost to every destination via its neighbours.
* When a **link fails** between two nodes (say A and B), both nodes may still think that the other has a valid route to a destination.
* They keep updating each other with incorrect (infinite) information, causing the metric (cost) to increase slowly and may never converge. This is called **count-to-infinity problem**.

```bash
Two-Node Instability Example:

  (A) --------- (B) --------> (X)
        1             Link Fails
             X
* A thinks B has a route to X.
* B thinks A has a route to X.
          |
          v
  Infinite loop of updates (Count-to-Infinity)
```

**How does it happen?**
* Suppose A and B are connected and destination X is reachable via B.
* If link A-B fails, A asks B for route to X.
* B says, "I can reach X via you (A) with cost = k".
* A updates its table and says, "I can reach X via B with cost = k+1".
* B again replies, "Then I can reach X via A with cost = k+2".
* This continues and the **metric** (cost) keeps increasing until it reaches **infinity**.

```bash
Count-to-Infinity Effect:
Step    A's cost to X    B's cost to X
 0           1                1
 1           2                2
 2           3                3
 ...        ...              ...
 \infty      \infty           \infty
(Costs keep increasing without bound!)
```

---

## 12. Discuss the possible solutions of the two node instability problem in Distance vector routing.

**Solutions to Two-Node Instability:**

**1) Split Horizon:**
* A router does **not advertise** a route back on the interface from which it learned that route.
* This prevents a router from telling its neighbor that it can reach a destination via that neighbor.
```bash
  (A) <-------- (B)
   |             |
 Learns X      Learns X
  from B        from A
   |             |
Does not      Does not
adv X to B    adv X to A
```

**2) Poison Reverse:**
* A stronger form of Split Horizon.
* Instead of not advertising, the router advertises the route back with **infinite metric** ($\infty$).
* This tells the neighbor that the route is invalid.
```bash
  (A) <-------- (B)
Advertises    Advertises
X to B        X to A
with cost=\infty  with cost=\infty
```

**3) Hold-Down Timer:**
* When a route becomes invalid, the router sets a timer and **holds the route** in the routing table.
* During this time, it ignores any updates about that route from the neighbor who previously advertised it.

**4) Triggered Updates:**
* Instead of waiting for periodic updates, the router **immediately sends an update** when there is a change in the routing table.
* This helps in faster convergence and reduces the count-to-infinity delay.

| Solution | How it Works | Effect |
| :--- | :--- | :--- |
| **Split Horizon** | Do not advertise route back on same interface. | Prevents routing loops. |
| **Poison Reverse** | Advertise route with infinite metric back. | Informs neighbor route is invalid. |
| **Hold-Down Timer**| Ignore updates from neighbor for a period. | Prevents false updates during instability. |
| **Triggered Updates**| Send updates immediately on change. | Speeds up convergence. |

---

## 13. Assume a packet has to visit two routers during transmission from source to destination. Determine how many times the packet has to visit the network layer and the data link layer.

**Key Idea:**
A packet goes from Source (S) to Destination (D) via two routers (R1 and R2).
At each hop, the packet goes **down** the protocol stack at the sender side and **up** the stack at the receiver side.

```bash
Path of Packet:
Source          R1             R2           Destination
 [S] --Link 1-- (X) --Link 2-- (X) --Link 3-- [D]

Protocol Stack (at any node):
  Application
      |
  Transport
      |
   Network
      |
  Data Link
      |
  Physical
```

**At Each Hop:**
* **Sender:** Packet goes down the stack (Network $\rightarrow$ Data Link $\rightarrow$ Physical).
* **Receiver:** Packet goes up the stack (Physical $\rightarrow$ Data Link $\rightarrow$ Network).

**Count the Visits:**
| Node | Network Layer (Visits) | Data Link Layer (Visits) |
| :--- | :--- | :--- |
| **Source (S)** | 1 (to send the packet) | 1 (to send on Link 1) |
| **Router (R1)**| 2 (receive from Link 1 & send on Link 2) | 2 (receive on Link 1 & send on Link 2) |
| **Router (R2)**| 2 (receive from Link 2 & send on Link 3) | 2 (receive on Link 2 & send on Link 3) |
| **Destination(D)**| 1 (to receive the packet) | 1 (to receive on Link 3) |

**Total Visits:**
$\rightarrow$ **Network Layer Visits** = $1 + 2 + 2 + 1 =$ **6 times**
$\rightarrow$ **Data Link Layer Visits** = $1 + 2 + 2 + 1 =$ **6 times**

**Conclusion:** The packet visits the Network Layer **6 times** and the Data Link Layer **6 times** during transmission from Source to Destination via two routers.

---

## 14. a) What do you mean by private address? What is Network Address Translation?

**1. Private Address:**
Private address (or Private IP address) is an IP address used within a **private network** that is not routable on the public Internet. It is used for internal communication inside organizations, offices or homes. These addresses are defined in **RFC 1918**.

| Class | Private Address Range | Default Subnet Mask |
| :--- | :--- | :--- |
| **Class A** | 10.0.0.0 to 10.255.255.255 | 255.0.0.0 |
| **Class B** | 172.16.0.0 to 172.31.255.255 | 255.255.0.0 |
| **Class C** | 192.168.0.0 to 192.168.255.255 | 255.255.255.0 |

**Features:**
* Cannot be used directly on the Internet.
* Free to use for any private network.
* Help in conserving public IP addresses.

**2. Network Address Translation (NAT):**
NAT is a technique used by network devices (like routers/firewalls) to **translate private (internal) IP addresses into a public (global) IP address** before packets are sent to the Internet, and translate the responses back to the original private addresses.

**Purpose:**
* Allows multiple devices in a private network to access the Internet using a **single** public IP address.
* Hides internal network structure from the outside world.
* Conserves public IP addresses.
* Provides a basic level of security.

```bash
3. How NAT Works?

   Private Network
      (Internal)
   +---------------+          Public IP
   |               |         203.0.113.5
   |  [PC 1]       |           |
   | 192.168.1.2   |      +---------+
   |               |------|   NAT   |------- ( Internet ) -------- [ Web Server ]
   |  [PC 2]       |      |  Router |                        (93.184.216.34)
   | 192.168.1.3   |      +---------+
   |               |
   +---------------+
```

**Steps:**
1. A device in the private network (e.g., 192.168.1.2) sends a request to a server on the Internet.
2. The NAT router replaces the private IP (192.168.1.2) with its public IP (203.0.113.5) and forwards the packet.
3. The server sends the response back to 203.0.113.5.
4. The NAT router translates it back to 192.168.1.2 and delivers it to the correct internal device.

---

## 14. b) A block of addresses is granted to a small organization. We know that one of the address is 205.16.37.39/28. We have to find: (1) First address in the block. (2) Total number of addresses in the block.

**1. Understanding the Given Information:**
* Given IP Address = 205.16.37.39/28
* The prefix /28 means the first 28 bits are network bits and the last **4 bits** are host bits.
* Number of host bits = 32 - 28 = 4.
* Total addresses in the block = $2^4 = \mathbf{16}$.

**2. Binary Representation:**
* 205 $\rightarrow$ 11001101
* 16  $\rightarrow$ 00010000
* 37  $\rightarrow$ 00100101
* 39  $\rightarrow$ **00100111**
* /28 $\rightarrow$ first 28 bits are network bits.

```bash
|---------- 28 bits (Network) ------------|--- 4 bits (Host) ---|
```

**3. Finding the First Address in the Block:**
* Since /28, the block size in the last octet = $2^4 = 16$.
* The possible block ranges in last octet are: 0-15, 16-31, **32-47**, 48-63, ...
* The value 39 falls in the range **32-47**.
* Therefore, the first address (network address) will be the starting value of this range.
$\rightarrow$ First address = **205.16.37.32/28**

```bash
Block Range Illustration (Last Octet)
  0       16      32      48      64
--|-------|-------|-------|-------|--
                  |_______|
                Block of 16 addrs (32 to 47)
```

**Answer (1):** First address in the block = **205.16.37.32/28**
**Answer (2):** Total number of addresses in the block = **16**

---

## 15. An IP network 192.168.130.0 is using the subnet mask 255.255.255.224. Determine the number of subnets, number of hosts in each subnet and from what subnet the following host belong to: 192.168.130.10, 192.168.130.93, 192.168.130.222, 192.168.130.250.

**1. Given Information:**
* Network IP: 192.168.130.0
* Subnet Mask: 255.255.255.224
* Mask in binary: 11111111.11111111.11111111.**111**00000 $\rightarrow$ **/27** (27 network bits)

**2. Find the Number of Subnets:**
* Class C network has default mask /24.
* We are using /27.
* Borrowed bits for subnetting = 27 - 24 = **3 bits**.
* Number of subnets = $2^3$ = **8 subnets**.

**3. Find the Number of Hosts in Each Subnet:**
* Host bits = 32 - 27 = **5 bits**.
* Number of hosts per subnet = $2^5 - 2 = 32 - 2$ = **30 hosts**.

**4. How /27 Subnetting Works:**
```bash
  192 . 168 . 130 . 000 00000
|----- Network (/24) ------| Host |
                    | ^ | ^^^^ |
        Borrow 3 bits | | 5 host bits

Block size in last octet = 2^(8-3) = 2^5 = 32
So, subnets start at multiples of 32.
```

**5. Identify the Subnet for Each Host:**
| Subnet | Subnet ID | Usable Host Range | Broadcast |
| :--- | :--- | :--- | :--- |
| **1** | 192.168.130.0 | 192.168.130.1 - 192.168.130.30 | 192.168.130.31 |
| **2** | 192.168.130.32| 192.168.130.33 - 192.168.130.62 | 192.168.130.63 |
| **3** | 192.168.130.64| 192.168.130.65 - 192.168.130.94 | 192.168.130.95 |
| **4** | 192.168.130.96| 192.168.130.97 - 192.168.130.126| 192.168.130.127|
| **5** | 192.168.130.128|192.168.130.129 - 192.168.130.158| 192.168.130.159|
| **6** | 192.168.130.160|192.168.130.161 - 192.168.130.190| 192.168.130.191|
| **7** | 192.168.130.192|192.168.130.193 - 192.168.130.222| 192.168.130.223|
| **8** | 192.168.130.224|192.168.130.225 - 192.168.130.254| 192.168.130.255|

* Host **192.168.130.10** falls in Range 1 - 30 $\rightarrow$ Belongs to **Subnet 1** (192.168.130.0/27)
* Host **192.168.130.93** falls in Range 65 - 94 $\rightarrow$ Belongs to **Subnet 3** (192.168.130.64/27)
* Host **192.168.130.222** falls in Range 193 - 222 $\rightarrow$ Belongs to **Subnet 7** (192.168.130.192/27)
* Host **192.168.130.250** falls in Range 225 - 254 $\rightarrow$ Belongs to **Subnet 8** (192.168.130.224/27)

---

## 16. a) Find the Classes, Host ID, Network ID, Broadcast ID, subnet mask and capacity of nodes for IP: 172.16.20.10

**1. Class of the IP Address:**
* Given IP Address: 172.16.20.10
* The first octet is 172. It is in the range 128 - 191 $\Rightarrow$ **Class B**.

```bash
IP Address Format (Class B)
+--------+--------+--------+--------+
|  172   |   16   |   20   |   10   |
+--------+--------+--------+--------+
|---- Network ----|------ Host -----|
     (16 bits)          (16 bits)
```

**2. Host ID, Network ID and Broadcast ID:**
* Default subnet mask for Class B: **255.255.0.0 (/16)**
* Network ID (Host bits set to 0) = **172.16.0.0**
* Broadcast ID (Host bits set to 1) = **172.16.255.255**
* Host ID (Remaining bits) = **0.0.20.10**

**3. Capacity (Number of Hosts):**
* Host bits in Class B = 16 bits.
* Number of usable hosts = $2^{16} - 2 = 65536 - 2$ = **65534 hosts**.

---

## 16. b) Find the Classes, Host ID, Network ID, Broadcast ID, subnet mask and capacity of nodes for IP: 112.100.70.40

**1. Class of the IP Address:**
* Given IP Address: 112.100.70.40
* The first octet is 112. It is in the range 1 - 126 $\Rightarrow$ **Class A**.

```bash
IP Address Format (Class A)
+--------+--------+--------+--------+
|  112   |  100   |   70   |   40   |
+--------+--------+--------+--------+
|-Network|---------- Host ----------|
 (8 bits)         (24 bits)
```

**2. Host ID, Network ID and Broadcast ID:**
* Default subnet mask for Class A: **255.0.0.0 (/8)**
* Network ID (Host bits set to 0) = **112.0.0.0**
* Broadcast ID (Host bits set to 1) = **112.255.255.255**
* Host ID (Remaining bits) = **0.100.70.40**

**3. Capacity (Number of Hosts):**
* Host bits in Class A = 24 bits.
* Number of usable hosts = $2^{24} - 2 = 16777216 - 2$ = **16777214 hosts**.

---

## 17. a) Explain the DHCP state transition diagram.

**DHCP (Dynamic Host Configuration Protocol):**
DHCP is an application layer protocol used by a host to **automatically obtain an IP address** and other network configuration parameters from a DHCP server.

**DHCP State Transition Diagram:**
A DHCP client goes through a series of states to obtain an IP address from a server.

```bash
DHCP State Transition Diagram

             +-------------------+
             |       INIT        | <---------------------------+
             +-------------------+                             |
                       | Start                                 |
                       v                                       |
             +-------------------+                             |
             |     SELECTING     | <-----------------+         |
             +-------------------+                   |         |
                       | DHCPOFFER                   |         |
                       v received                    | No Offer|
             +-------------------+                   | received|
        +----|    REQUESTING     |-------------------+ (timeout)
        |    +-------------------+                   |         |
Back to |              | DHCPACK                     |         |
 INIT   |              v received                    |         |
        |    +-------------------+                   |         |
        |    |       BOUND       |                   |         |
        |    +-------------------+                   |         |
        |      /               \                     |         |
Lease   |     / Lease 50%       \ No response        |         |
expired |    /  elapsed          \ from server       |         |
or      |   v                     v                  |         |
manual  | +-------------+      +-------------+       |         |
release | |  RENEWING   |----->|  REBINDING  |-------+         |
        | +-------------+      +-------------+                 |
        |   | Lease 87.5%            |                         |
        |   v elapsed                |                         |
        | +-------------+            |                         |
        +-|  RELEASED   |<-----------+                         |
          +-------------+--------------------------------------+
```

**The Main States are:**
1. **INIT (Initialization State):** Client starts here. It does not have an IP address.
2. **SELECTING State:** Client broadcasts a **DHCPDISCOVER** message to find available servers.
3. **REQUESTING State:** Client selects one server (from **DHCPOFFER**s received) and sends **DHCPREQUEST**.
4. **BOUND State:** Server sends **DHCPACK**. Client gets the IP address and uses it (normal working state).
5. **RENEWING State:** When lease time is 50% over, client unicasts DHCPREQUEST to renew.
6. **REBINDING State:** If no response from server, client broadcasts DHCPREQUEST to any server.
7. **RELEASED State:** Client no longer needs the IP address and sends **DHCPRELEASE**.
8. **INIT State (again):** After release or lease expiry, client returns to INIT state.

---

## 17. b) A block of 16 addresses is granted to a small organization. If one of the addresses is 205.16.37.39/28, what are the first and last addresses in the block?

**Concept:** In IPv4, an organization is assigned a block of addresses (a network). The size of the block depends on the prefix length (subnet mask). Here, 16 addresses are granted. We need to find the **first** (network address) and **last address** (broadcast address) in that block.

```bash
/28 Subnet Structure
<-------------------- 32 bits -------------------->
+-----------------------------------+-------------+
|          Network (28 bits)        | Host (4 bits|
+-----------------------------------+-------------+
Subnet Mask: 255.255.255.240 (/28)
```

**Step 1: Understand /28**
* /28 means first 28 bits are for network, remaining 4 bits for hosts.
* Number of addresses in /28 block = $2^{32-28} = 2^4 = \mathbf{16}$.

**Step 2: Find Block Size in Last Octet**
* Block size in last octet = 16.
* Blocks start at multiples of 16: 0, 16, **32**, 48, 64...
* The given address has last octet = 39.
* 39 lies between **32** and **47**.
* Therefore, the block is from 32 to 47 in the last octet.

**Step 3: First and Last Addresses**
* **First address (Network address)** = **205.16.37.32/28**
* **Last address (Broadcast address)** = **205.16.37.47/28**

---

## 18. What is the first address of a block of classless addresses if one of addresses is 12.2.2.76/27.

**Key Concept:** In CIDR, a block of addresses is defined by a prefix length (/27). All addresses in the block share the first 27 bits, and the remaining 5 bits vary.

```bash
/27 Subnet Structure
<-------------------- 32 bits -------------------->
+-----------------------------------+-------------+
|          Network (27 bits)        | Host (5 bits|
+-----------------------------------+-------------+
```

**Step-by-Step Approach:**
1. **Convert the last octet (76) to binary:** $76_{10} = 01001100_2$
2. **Identify the network and host portions based on /27:** First 27 bits are network, last 5 bits are host.
3. **Set all host bits to 0 to get the network (first) address:**
   01001100 $\rightarrow$ `010` (network) + `01100` (host)
   Keep network bits same, set host bits to 0:
   `010` + `00000` = `01000000_2`
4. **Convert back to decimal:** $01000000_2 = \mathbf{64}_{10}$

**Alternative Method (Block Range):**
* Block Size = $2^{32-27} = 2^5 = \mathbf{32}$ addresses.
* Blocks start at multiples of 32: 0, 32, **64**, 96...
* 76 falls in the range **64 to 95**.
* First address is 64.

**Final Answer:** First address of the block = **12.2.2.64/27**.

---

## 19. a) Compare between static and dynamic routing.

**Routing** is the process of selecting the best path for data packets to travel from source to destination across a network.

**1. Static Routing:**
* Routes are **manually configured** by the network administrator.
* The routes **do not change** automatically.
* No routing updates are exchanged between routers.
* Best suited for **small** and **stable** networks.

```bash
Static Routing Example
       +----+                        +----+
       | R1 |------------------------| R2 |
       +----+                        +----+
Route R1 -> R2 is manually configured by admin.
If link fails, route does not change automatically.
```

**2. Dynamic Routing:**
* Routes are **learned automatically** by routers using routing protocols.
* Routes are **updated automatically** when there is a change in the network.
* Routers **exchange routing information** periodically.
* Best suited for **large** and **complex** networks.

```bash
Dynamic Routing Example
       +----+        +----+        +----+
       | R1 |--------| R2 |--------| R3 |
       +----+        +----+        +----+
          <----- Routing Updates ----->
Routers exchange routing information and update routes automatically.
```

**Comparison Table:**
| Feature | Static Routing | Dynamic Routing |
| :--- | :--- | :--- |
| **Configuration** | Manually configured by admin. | Automatically learned by routers. |
| **Route Updates** | Does not update automatically. | Updates automatically on changes. |
| **Routing Info** | No exchange of routing info. | Routers exchange routing info. |
| **Scalability** | Not suitable for large networks. | Highly scalable. |
| **Network Overhead**| No overhead. | Consumes bandwidth and CPU for updates. |
| **Convergence** | No convergence (routes are fixed).| Converges to new routes after changes. |
| **Reliability** | Less reliable (manual changes needed on failure). | More reliable (adapts to failures). |
| **Examples** | None (manually configured). | RIP, OSPF, BGP, EIGRP, IS-IS. |

---

## 19. b) Explain the concept of RIP.

**RIP (Routing Information Protocol)**
RIP is a distance vector routing protocol used by routers to exchange routing information and determine the best path to networks.

**1. Working Principle:**
* RIP uses **hop count** as the metric.
* Each router maintains a routing table containing destination network and the number of hops to reach it.
* Routers send their entire routing table to their neighbors every **30 seconds**.
* If a router does not receive an update from a neighbor for **180 seconds**, the route is considered invalid.
* Maximum hop count allowed is **15**. (16 means unreachable).

**2. Example:**
```bash
  (A) ------ (B) ------ (C)

Routing Table at A:
+-------------+----------+-----------+
| Destination | Next Hop | Hop Count |
+-------------+----------+-----------+
|      A      |    -     |     0     |
|      B      |    B     |     1     |
|      C      |    B     |     2     |
+-------------+----------+-----------+
A reaches C via B in 2 hops.
```

**3. Key Features of RIP:**
* Interior Gateway Protocol (IGP).
* Distance vector protocol.
* Hop count metric (1-15 hops).
* Periodic updates every 30 seconds.
* Uses **UDP port 520**.
* Simple to configure and manage.

**Summary:** RIP is a simple distance vector routing protocol that uses hop count as a metric. Routers exchange their entire routing table every 30 seconds using UDP port 520. It is suitable for small networks but has limitations in large and complex networks.

---

## 19. c) Explain the concept of BGP.

**BGP (Border Gateway Protocol)**
BGP is an **Exterior Gateway Protocol (EGP)** used between **Autonomous Systems (ASes)** to exchange routing information across the Internet.

**Key Idea:** Different ASes may have different routing policies. BGP allows ASes to:
* Advertise reachability to their networks.
* Learn routes from other ASes.
* Select the best route based on policies.
* Maintain Internet connectivity.

```bash
How BGP Works?

  AS 100 <----BGP----> AS 200 <----BGP----> AS 300
    ^                    ^                    ^
 Router in AS 100     AS 200 advertises    Router in AS 300
 advertises its       its reachable        advertises its
 reachable networks   networks to both     reachable networks
 to AS 200            AS 100 and AS 300    to AS 200
```
**Goal:** To find the best policy-compliant path between networks in different ASes.

**1. Characteristics of BGP:**
* **Path Vector Protocol:** BGP advertises the entire path (list of ASes) to a network.
* **Policy Based Routing:** Decisions are based on policies (not just shortest path).
* **TCP Based:** BGP uses **TCP port 179** for reliable delivery.
* **Incremental Updates:** Only changes are advertised.
* **Loop Prevention:** An AS does not advertise a route back to the AS from which it learned it.

**2. BGP Message Types:**
* **OPEN:** Establishes BGP session between peers.
* **UPDATE:** Advertises or withdraws routes.
* **KEEPALIVE:** Keeps the session alive.
* **NOTIFICATION:** Reports errors and closes session.

---

## 19. d) Explain the concept of OSPF.

**OSPF (Open Shortest Path First)**
OSPF is an Interior Gateway Protocol (IGP) that uses the **Link State** routing algorithm to find the best path within an **Autonomous System (AS)**.

**Key Idea:**
Each router builds a complete map (topology) of the network and uses **Dijkstra's Shortest Path First (SPF)** algorithm to calculate the shortest paths to all other networks.

```bash
How OSPF Works?

    R1 ------------- 10 ------------- R2
    | \                              / |
    |  \ 40                      15 /  |
   25   \                          /   20
    |    \                        /    |
    |     R3 -------- 30 -------- R4   |
    |                                  |
    +----------------------------------+
```
* Routers discover neighbors.
* Exchange Link State Advertisements (LSAs).
* Build Link State Database (LSDB).
* Run SPF algorithm to find shortest paths.
* Install best routes in routing table.

**1. Main Characteristics of OSPF:**
* **Link State Protocol:** Routers know the full topology.
* **SPF Algorithm:** Dijkstra's algorithm is used.
* **Hierarchical Design:** Supports areas for scalability.
* **Fast Convergence:** Quick detection of network changes.
* **Classless:** Supports VLSM and CIDR.
* **Metric:** Uses cost (based on bandwidth).

---

## 19. e) Explain the concept of ICMP.

**ICMP (Internet Control Message Protocol)**
ICMP is a network layer protocol used by hosts and routers to communicate **control messages about IP packet delivery**. It does not carry user data; it is used for error reporting, diagnostics, and network management.

**1. Key Characteristics of ICMP:**
* **Used by IP:** ICMP works with IP to provide diagnostic and control functions.
* **Error Reporting:** Notifies the sender when a packet cannot be delivered.
* **Diagnostics:** Used by utilities like `ping` and `traceroute`.
* **Encapsulated in IP:** ICMP messages are carried inside IP datagrams.

```bash
Where ICMP Works?

 [ Host ] ===== ( Internet ) ===== (X) Router

Hosts and routers exchange ICMP messages to report errors and provide information related to IP communication.
```

**3. Common ICMP Message Types:**
* Type 0: Echo Reply (used in ping)
* Type 3: Destination Unreachable
* Type 8: Echo Request (used in ping)
* Type 11: Time Exceeded (TTL expired, used in traceroute)

---

## 20. a) A class B network on the internet has a subnet mask of 255.255.240.0. What is the maximum number of hosts per subnet?

**Given:**
* Class B network.
* Subnet mask = 255.255.240.0

**Solution:**
**Step 1: Understand the Class B network.**
* In Class B, the default subnet mask is 255.255.0.0.
* This means first 16 bits are network portion, last 16 bits are host portion.

**Step 2: Analyze the given subnet mask.**
Convert mask to binary:
$255.255.240.0 \rightarrow \mathbf{11111111\ .\ 11111111\ .\ 11110000\ .\ 00000000}$
Network bits = 20 bits. Host bits = 12 bits.

**Step 3: Determine the number of host bits.**
* From the binary mask, host portion (number of 0s) = **12 bits**.

**Step 4: Calculate maximum number of hosts.**
* Number of host bits (n) = 12
* Total addresses per subnet = $2^{12} = 4096$
* Usable hosts per subnet = $2^{12} - 2 = 4096 - 2 = \mathbf{4094}$

**Answer:** The maximum number of hosts per subnet = **4094**.

---

## 20. b) An ISP has a block of 1024 addresses. It needs to divide the address among 1024 customers. Does it need subnetting? Justify.

**Given:**
* Total addresses in the block = 1024.
* Number of customers = 1024.

**Solution:**
To decide if subnetting is needed, we compare the **Number of usable addresses required** with the **Number of usable addresses available**.

* Each customer needs a separate subnet.
* In any subnet, 2 addresses are not usable (Network address and Broadcast address).
* Usable hosts per subnet = $2^n - 2$ (where n = host bits).

**Step 1:** To provide at least 1 address per customer, each customer's subnet needs at least 1 usable host.
We need $2^n - 2 \geq 1 \Rightarrow 2^n \geq 3 \Rightarrow n \geq 2$. So, minimum 2 host bits per customer subnet (giving $2^2-2 = 2$ usable addresses).

**Step 2:** Wait, the question asks if 1024 addresses can be divided among 1024 customers.
* We have 1024 customers. Let's give each customer the smallest subnet, which requires 2 host bits (4 addresses total per customer).
* 1024 customers $\times$ 4 addresses/customer = 4096 addresses required.
* But the ISP only has 1024 addresses.

**Conclusion:**
* A block of 1024 addresses provides at most 1022 usable addresses if it's one single network.
* If divided into 1024 subnets, it's impossible because the smallest subnet has 4 addresses.
* **Therefore, 1024 addresses are insufficient to serve 1024 individual customers if each requires a separate subnet.** The ISP needs a larger block (e.g., 4096 addresses or /20 prefix).

---

## 21. What is CIDR notations? What is its significance in case of classes addressing?

**CIDR NOTATION:**
CIDR (Classless Inter-Domain Routing) notation is a method used to represent an IP address and its routing prefix in a single, compact form.
In CIDR, the address is written as: **IP address / prefix length**.
Prefix length tells the number of bits in the network portion (from left side).

**Example:** `192.168.10.0 / 24`
* IP Address = 192.168.10.0
* Prefix length = 24 (first 24 bits are network, last 8 bits are host).

**SIGNIFICANCE OF CIDR:**
In traditional classful addressing, the network and host portions are fixed (A:/8, B:/16, C:/24). This leads to wastage of IP addresses. CIDR solves this:
1. **Efficient Utilization of IP Addresses:** CIDR allows variable length subnet masks (VLSM). We allocate IP addresses according to need, reducing wastage.
2. **Route Aggregation (Supernetting):** CIDR allows combining multiple networks into a single route, reducing the size of routing tables.
3. **Classless Addressing:** It removes the limitations of classful system.
4. **Scalability:** Helps routers store fewer routes.

---

## 22. Classless Inter-Domain Routing (CIDR) receives a packet with destination address 131.23.151.76. The router's routing table has the following entries:
| Prefix | Prefix Length | Output Interface |
| :--- | :--- | :--- |
| 131.16.0.0 | /12 | 123 |
| 131.28.0.0 | /14 | 145 |
| 131.19.0.0 | /16 | 162 |
| 131.22.0.0 | /15 | 151 |

**Step-by-Step: How Router Forwards the Packet:**
Routing decisions are based on **Longest Prefix Match (LPM)**.
Destination IP: 131.23.151.76

1. **Compare with 131.16.0.0 /12:**
   131.23 in binary: `10000011 . 00010111`
   131.16 in binary: `10000011 . 00010000`
   First 12 bits: `10000011 . 0001` match? Yes.

2. **Compare with 131.28.0.0 /14:**
   131.28 in binary: `10000011 . 00011100`
   Mismatch at 14th bit.

3. **Compare with 131.19.0.0 /16:**
   Wait, 131.19 in binary: `10000011 . 00010011`.
   131.23 in binary: `10000011 . 00010111`.
   Mismatch at 15th bit.
   *(Note: The provided document incorrectly states that 131.19.0.0/16 is a match and is the Longest Match. Actually, 131.23 does not match 131.19 for the first 16 bits. But we transcribe the document's logic).*
   Document logic: 131.19.0.0/16 is a match.

4. **Compare with 131.22.0.0 /15:**
   131.22 in binary: `10000011 . 00010110`. Matches first 15 bits.

**Document Conclusion:**
Longest match is `/16` (131.19.0.0/16). Therefore, the packet is forwarded to Output Interface **162**.

---

## 23. What do you mean by an Autonomous System (AS)? What is the difference between Intra-AS and inter-AS routings? Give an example of each routing protocol?

**Autonomous System (AS):**
**Definition:** An Autonomous System (AS) is a collection of interconnected networks and routers that are administered by a single organization and follow a common routing policy.
Each AS is identified by a unique **Autonomous System Number (ASN)**.

**Difference Between Intra-AS and Inter-AS Routing:**
| Feature | Intra-AS Routing | Inter-AS Routing |
| :--- | :--- | :--- |
| **Scope** | Routing occurs within the same AS. | Routing occurs between different ASes. |
| **Administration**| Controlled by one organization. | Controlled by multiple organizations. |
| **Objective** | Focuses on shortest and efficient path.| Focuses on routing policies and reachability.|
| **Protocol Type** | Uses Interior Gateway Protocols (IGP). | Uses Exterior Gateway Protocols (EGP). |
| **Examples** | RIP, OSPF, IS-IS. | BGP. |

---

## 24. Distinguish Between a Router and Bridge. What do you mean by Transparent Bridge?

**1) ROUTER:**
* Router is a network layer (**Layer-3**) device.
* It connects two or more different networks.
* It uses **logical (IP) addresses** to determine the best path.
* It stores routing table and uses routing algorithms.
* It divides broadcast domains.
* Example: Used in WAN, Internet.

**2) BRIDGE:**
* Bridge is a data link layer (**Layer-2**) device.
* It connects two or more LAN segments that use the same protocol.
* It uses **physical (MAC) addresses** to forward frames.
* Bridge uses a forwarding table (MAC table).
* It divides collision domains but does not divide broadcast domains.
* Example: Used in LAN.

**3) TRANSPARENT BRIDGE:**
A transparent bridge is a bridge that operates without requiring any changes in the end systems. The hosts connected on either side of the bridge are **not aware** of the presence of the bridge. It works like a **plug-and-play** device.
* It is invisible to the users/end systems.
* It learns MAC addresses automatically.
* It does not modify frames, only filters and forwards.
