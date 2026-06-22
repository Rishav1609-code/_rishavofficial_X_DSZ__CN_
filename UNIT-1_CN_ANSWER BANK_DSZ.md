# UNIT - 1: COMPUTER NETWORKS

## 1. Discuss in details about the layers in OSI model.
The OSI (Open Systems Interconnection) model is a conceptual framework proposed by ISO (International Standards Organization) in 1984. It divides the process of network communication into 7 layers.

**Key Points:**
* Each layer performs a specific function.
* Each layer communicates with its adjacent layers using well-defined protocols.
* Data flows from upper layer to lower layer at sender side and from lower to upper layer at receiver side.
* It ensures interoperability between different systems from different vendors.

```bash
OSI Model - 7 Layers
Layer No.
(7)   +-------------------+  User interface to network services
      | Application Layer |
      +-------------------+
               ^
               |
(6)   +-------------------+  Data representation, encryption, compression
      | Presentation Layer|
      +-------------------+
               ^
               |
(5)   +-------------------+  Session establishment, management, termination
      |   Session Layer   |
      +-------------------+
               ^
               |
(4)   +-------------------+  End-to-end delivery, reliability, flow control
      |  Transport Layer  |
      +-------------------+
               ^
               |
(3)   +-------------------+  Routing, logical addressing
      |   Network Layer   |
      +-------------------+
               ^
               |
(2)   +-------------------+  Framing, MAC addressing, error detection
      | Data Link Layer   |
      +-------------------+
               ^
               |
(1)   +-------------------+  Transmission of raw bits over medium
      |  Physical Layer   |
      +-------------------+
```

**Detailed Explanation of Each Layer:**
1. **Application Layer (Layer 7):**
   * Provides network services directly to the user.
   * It is the interface between user applications and the network.
   Example: HTTP, FTP, SMTP, DNS, Telnet
2. **Presentation Layer (Layer 6):**
   * Handles data representation and translation.
   * Performs encryption, decryption, compression and decompression.
   Example: JPEG, ASCII, SSL/TLS, Encryption
3. **Session Layer (Layer 5):**
   * Establishes, manages and terminates sessions between applications.
   * Controls dialog (who talks when), synchronization and checkpointing.
   Example: NetBIOS, RPC, SQL sessions
4. **Transport Layer (Layer 4):**
   * Provides end-to-end delivery of data.
   * Ensures reliability, flow control, error recovery, segmentation and reassembly.
   Example: TCP, UDP
5. **Network Layer (Layer 3):**
   * Deals with logical addressing and routing.
   * Selects the best path for data delivery.
   Example: IP (IPv4, IPv6), ICMP, Routing Protocols
6. **Data Link Layer (Layer 2):**
   * Provides node-to-node delivery.
   * Handles framing, MAC addressing, error detection and flow control.
   Example: Ethernet, PPP, MAC, LLC
7. **Physical Layer (Layer 1):**
   * Transmits raw bit stream over the physical medium.
   * Defines electrical, mechanical, procedural and functional specifications.
   Example: Hubs, Repeater, Cables, Connectors

---

## 2. What are the Layers of the ISO/OSI protocol stack? Briefly list out their functions.
The ISO/OSI model is a conceptual framework developed by ISO to standardize how different systems communicate over a network. It has 7 layers.

```bash
OSI Model (7 Layers)
+-----------------------+ \
| 7. Application Layer  | | Upper Layers
| 6. Presentation Layer | | (User Oriented)
| 5. Session Layer      | |
+-----------------------+ /
+-----------------------+ - Middle Layer (End-to-End)
| 4. Transport Layer    |
+-----------------------+
+-----------------------+ \
| 3. Network Layer      | | Lower Layers
| 2. Data Link Layer    | | (Network Access)
| 1. Physical Layer     | |
+-----------------------+ /
```

**Functions:**
1. **Physical Layer:** Bit transmission, data rate, voltage levels, connectors, cables.
2. **Data Link Layer:** Framing, MAC addressing, error detection (CRC).
3. **Network Layer:** Path selection, IP addressing, packet forwarding.
4. **Transport Layer:** Reliable delivery, Port addressing, segmentation.
5. **Session Layer:** Session establishment, maintenance, and termination.
6. **Presentation Layer:** Data format conversion, encryption, compression.
7. **Application Layer:** Access to network services, interface for user applications.

---

## 3. Compare Bus and Star topology.
Topology refers to the physical or logical layout of a network. 

**(1) BUS TOPOLOGY**
* **Structure/Layout:** All devices are connected to a single backbone cable (bus).
* **Working:** When a device wants to send data, it transmits on the bus. All other devices receive the data, but only the intended receiver accepts it.
* **Termination:** Both ends of the bus cable are terminated to absorb the signal and prevent reflection.
* **Example:** Early Ethernet.

```bash
Bus Topology Diagram:

Terminator                                     Terminator
   |                                                |
   +------------------------------------------------+
        |         |         |         |         |
     Device 1  Device 2  Device 3  Device 4  Device 5
```

**(2) STAR TOPOLOGY**
* **Structure/Layout:** All devices are connected to a central device called hub/switch. Each device has a dedicated point-to-point link with the central device.
* **Working:** When a device sends data, the hub/switch receives it and forwards to the intended device. Communication passes through the central device.
* **Central Device:** Hub (older) or Switch (modern).
* **Example:** Modern Ethernet.

```bash
Star Topology Diagram:

  Device 1       Device 2
       \           /
        \         /
         +-------+
Device 6 |  Hub/ | Device 3
---------| Switch|---------
         +-------+
        /         \
       /           \
  Device 5       Device 4
```

**Comparison:**
| Feature | Bus Topology | Star Topology |
| :--- | :--- | :--- |
| **Structure** | All devices connected to a single backbone cable. | All devices connected to a central hub/switch. |
| **Data Transmission** | Broadcast - data travels along the bus. | Point-to-point - data passes through central device. |
| **Reliability** | Low - a break in the backbone cable stops the entire network. | High - failure of one link affects only that device. |
| **Performance** | Low - more collisions as number of devices increases. | High - dedicated link to each device reduces collisions. |
| **Installation** | Easy and low cost. | Costlier - requires more cable and central device. |
| **Scalability** | Difficult to add more devices. | Easy to add or remove devices. |
| **Fault Isolation** | Difficult - hard to find fault in the network. | Easy - fault in one link/device is easily identified. |
| **Cable Requirement** | Less cable required. | More cable required. |

---

## 4. Explain about the Guided transmission Medias in Computer Networks? Briefly explain about the public switched telephone networks.

**(A) GUIDED TRANSMISSION MEDIA**
Guided (bounded) media provide a physical path from transmitter to receiver and guide the signals in a specific direction. These media use metal conductors or glass fibers to carry data in the form of electrical or light signals.

**Types of Guided Transmission Media:**
1. **Twisted Pair Cable**
   * Consists of two insulated copper wires twisted together.
   * Twisting reduces electromagnetic interference (EMI).
   * Types: Unshielded Twisted Pair (UTP) and Shielded Twisted Pair (STP).
2. **Coaxial Cable**
   * Consists of a central copper conductor surrounded by an insulating layer, a metallic shield and an outer jacket.
   * Better noise immunity and higher bandwidth than twisted pair.
3. **Optical Fiber Cable**
   * Made of thin strands of glass or plastic that transmit data as light signals.
   * Very high bandwidth, low attenuation and immune to EMI.

```bash
Guided Media - Diagrams

(a) Twisted Pair Cable
   ~~~~~~~~~~~~ (Twisted Copper Wires)

(b) Coaxial Cable
   [== Central Conductor ==]
   (Insulating Layer)
   [|| Metallic Shield ||]
   (Outer Jacket)

(c) Optical Fiber Cable
   [== Core (Glass) ==]
   (Cladding (Glass))
   (Protective Coating)
   (Outer Jacket)
```

**(B) PUBLIC SWITCHED TELEPHONE NETWORK (PSTN)**
The Public Switched Telephone Network (PSTN) is the worldwide collection of interconnected telephone networks that uses **circuit switching** to provide voice communication between users.

**How PSTN Works?**
1. When a user dials a number, the call request is sent to the local exchange (LE).
2. The LE sets up a dedicated circuit (path) through one or more exchanges to the destination.
3. After the connection is established, voice is transmitted in both directions.
4. When the call ends, the circuit is released and resources become free for other calls.

```bash
PSTN - Architecture

Calling                             Called
Telephone                           Telephone
  |                                     |
  v                                     v
+-------+      +--------------+      +-------+
| Local |<---->| Intermediate |<---->| Local |
|Exch(LE|      | Exchange (IX)|      |Exch(LE|
+-------+      +--------------+      +-------+
    \                  |                  /
     \                 |                 /
      \                v                /
       \          +---------+          /
        +-------->|  PSTN   |<--------+
                  | (Core)  |
                  +---------+
```

---

## 5. What is Switching? Explain Circuit Switching Networks.

**1. SWITCHING:**
Switching is the process of connecting a source to a destination through an intermediate network of nodes (switches) so that they can exchange information.
The switching network determines the path for the signals and allocates the resources required for communication.

```bash
General Switching System
Source A ----> (Switching Network) ----> Destination B
```

**2. TYPES OF SWITCHING:**
There are three main types of switching used in communication networks:
1. Circuit Switching
2. Message Switching
3. Packet Switching

**3. CIRCUIT SWITCHING:**
Circuit switching is a technique in which a **dedicated communication path (circuit)** is established between the source and the destination before any data is transmitted.
Once the circuit is established, the entire bandwidth of the path is reserved for the duration of the communication. After communication is completed, the circuit is released.

```bash
Circuit Switching Example
    +---+           +---+           +---+
 A--| 1 |===========| 2 |===========| 3 |--B
    +---+           +---+           +---+
      |               |               |
    +---+           +---+           +---+
    | 4 |-----------| 5 |-----------| 6 |
    +---+           +---+           +---+
(A circuit is established between A and B through nodes 1-2-3)
```

**4. FEATURES OF CIRCUIT SWITCHING:**
1. A dedicated path is established before data transmission.
2. The entire bandwidth of the path is reserved for the duration of the connection.
3. Data flows in a continuous stream.
4. It provides fixed delay and reliable communication.
5. Resources may be underutilized if there are silences in data.

---

## 6. Short Note on TCP/IP reference model?
TCP/IP (Transmission Control Protocol / Internet Protocol) reference model is a practical protocol suite used in the Internet and most modern networks. It is a 4-layer model, simpler than OSI, and was developed before OSI.

```bash
TCP/IP Model (4 Layers)
+------------------------+  Application (Combines OSI
|  4. Application Layer  |  Application, Presentation, Session)
+------------------------+
+------------------------+  Transport (End-to-End
|   3. Transport Layer   |  Communication)
+------------------------+
+------------------------+  Internet
|    2. Internet Layer   |  (Internetworking)
+------------------------+
+------------------------+  Network Access (Combines OSI
| 1. Network Access Layer|  Data Link & Physical)
+------------------------+
```

**Layers:**
1. **Application Layer:** Provides network services directly to user applications. Protocols: HTTP, FTP, SMTP, DNS.
2. **Transport Layer:** Provides end-to-end communication between processes running on hosts. Protocols: TCP (reliable), UDP (unreliable).
3. **Internet Layer:** Handles logical addressing and routing of packets across multiple networks. Protocols: IP, ICMP.
4. **Network Access (Link) Layer:** Handles framing, MAC addressing, error detection, and actual transmission of bits over physical medium. Technologies: Ethernet, Wi-Fi.

---

## 7. Briefly discuss about packet switching networks.
Packet switching is a data transmission technique in which the message is divided into small units called **packets**. Each packet is sent **independently** across the network and may take **different paths** to reach the destination. At the receiving end, packets are reassembled in the correct order.

```bash
WORKING DIAGRAM
Source A                     Destination B
 +---+    +----+    +----+    +----+    +---+
 |   |--->| R1 |--->| R2 |--->| R3 |--->|   |
 +---+    +----+    +----+    +----+    +---+
```

**WORKING PRINCIPLE:**
1. Data is divided into small packets.
2. Each packet contains header (with source, destination, sequence no.) + data.
3. Packets are transmitted through intermediate nodes (routers/switches).
4. Each node stores the packet temporarily and forwards it to the next node using **store-and-forward** technique.
5. At the destination, packets are received, checked, reordered (if needed) and reassembled.

**TYPES OF PACKET SWITCHING:**
1. **Datagram Packet Switching:** Each packet sent independently. No dedicated path. Packets may arrive out of order.
2. **Virtual Circuit Packet Switching:** A virtual path is established before data transfer. All packets follow the same path. Packets arrive in order.

---

## 8. Compare circuit switching with packet switching.

```bash
CIRCUIT SWITCHING (Dedicated Path)
Source                                 Destination
 +---+   +---+   +---+   +---+   +---+   +---+
 |   |---| S1|---| S2|---| S3|---| S4|---|   |
 +---+   +---+   +---+   +---+   +---+   +---+
(A dedicated circuit is established and reserved)

PACKET SWITCHING (Multiple Paths)
Source                                 Destination
 +---+        +---+       +---+          +---+
 |   |..P1..> | R1|..P1..>| R2|..P1....> |   |
 +---+        +---+       +---+          +---+
    :           :           :              ^
    :...P2..> +---+ ..P2..> +---+ ..P2.....:
              | R3|         | R4|
              +---+         +---+
(Packets are transmitted independently and may take different paths)
```

**Comparison:**
| Feature | Circuit Switching | Packet Switching |
| :--- | :--- | :--- |
| **Path** | Dedicated end-to-end path is established. | No dedicated path. Packets may take different paths. |
| **Connection Setup** | Requires call setup before data transmission. | No call setup required. |
| **Resource Allocation** | Resources are reserved for the entire duration. | Resources are shared among multiple users. |
| **Data Transmission** | Data is sent as a continuous stream. | Data is divided into packets. |
| **Delay** | Less delay after connection is established. | More delay due to packet queuing and routing. |
| **Reliability** | High reliability (in-order delivery). | Relatively less reliability (packets may get lost). |
| **Efficiency** | Less efficient (bandwidth may be wasted if idle). | More efficient (better bandwidth utilization). |
| **Examples** | PSTN, ISDN. | Internet (IP), LAN, Ethernet. |

---


## 9. What are the Types of Wireless Transmission Media?

Wireless transmission media use electromagnetic waves to transmit data through free space without any physical conductor.

**Key Points:**
* Data is transmitted using electromagnetic waves.
* No physical medium is required between sender and receiver.
* The performance depends on frequency, bandwidth, range, and interference.
* Used in mobile communication, Wi-Fi, satellite, radio, etc.

```bash
Wireless Transmission

   /|\                        / \
  / | \     Electromagnetic  |   |
 /__|__\         Waves        \ /
|       |    )))       (((     |
|_______|                     / \
Transmitter                 Receiver

Classification of Wireless Media
          |
  +-------+-------+-------+
  |       |       |       |
Radio   Micro-  Infrared Satellite
Waves   waves    Waves   Communication
```

**Types of Wireless Transmission Media:**
1. **Radio Waves**
   * Longest wavelength (from mm to km).
   * Can penetrate buildings and walls.
   * Used in radio broadcasting, TV, mobile communication.
   * Example: FM Radio, AM Radio, TV Broadcasting
2. **Microwaves**
   * Frequency range: 300 MHz to 300 GHz.
   * Used for point-to-point communication.
   * Require line-of-sight (LOS).
   * Used in satellite communication, Wi-Fi, Bluetooth, cellular networks.
   * Example: Wi-Fi, 4G/5G, Satellite Links
3. **Infrared Waves**
   * Frequency range: 300 GHz to 400 THz.
   * Short range communication.
   * Cannot penetrate walls.
   * Used in remote controls, short range data transfer.
   * Example: TV Remote, IR Data Transmission
4. **Satellite Communication**
   * Uses microwaves for long distance communication via satellites.
   * Requires large dish antennas.
   * Used for TV broadcast, GPS, weather forecasting.
   * Example: DTH TV, GPS Navigation

**Comparison Table:**
| Type | Frequency | Range | Penetration | Usage |
| :--- | :--- | :--- | :--- | :--- |
| Radio Waves | 3 kHz - 300 GHz | Long | High | Radio, TV, Mobile |
| Microwaves | 300 MHz - 300 GHz | Medium | Medium | Wi-Fi, Satellite |
| Infrared Waves | 300 GHz - 400 THz | Short | Low | Remote Control |
| Satellite Comm. | 1 - 40 GHz | Very Long | High | DTH, GPS, Weather |

**Applications:**
* Mobile communication (2G, 3G, 4G, 5G)
* Wireless LAN (Wi-Fi)
* Television and radio broadcasting
* Satellite communication
* GPS and navigation systems
* Remote control systems

**Note:** Wireless media provide mobility and flexibility but are more susceptible to interference and security threats.

---

## 10. What are the differences between TCP/IP Model and OSI Model.

Both TCP/IP Model and OSI Model are reference models used to understand network communication. But they differ in the number of layers, layer grouping, and functions.

**Key Differences:**
| Aspect | OSI Model | TCP/IP Model |
| :--- | :--- | :--- |
| **1. Origin** | Developed by ISO (International Organization for Standardization) | Developed by DoD (U.S. Department of Defense) |
| **2. Number of Layers** | 7 Layers | 4 Layers |
| **3. Layer Grouping** | Separates Session and Presentation layers | Combines Session + Presentation into Application Layer |
| **4. Application Layer**| Application, Presentation, Session (3 separate layers) | Single Application layer (combines all three) |
| **5. Transport Layer** | Transport Layer | Transport Layer (Same function) |
| **6. Network Layer** | Network Layer | Internet Layer |
| **7. Data Link Layer** | Data Link Layer | Network Access Layer (combines Data Link + Physical) |
| **8. Physical Layer** | Physical Layer | Included in Network Access Layer |
| **9. Protocols Used** | Used mainly for conceptual reference | Used in real protocols (TCP, IP, HTTP, DNS, ...) |
| **10. Complexity** | More detailed and complex | Simpler and easier to implement |
| **11. Adoption** | Mostly for teaching and reference | Widely implemented in the Internet |

```bash
OSI Model (7 Layers)                      TCP/IP Model (4 Layers)
+------------------------+ ^              +--------------------------+ ^
| 7. Application         | | Data Flow    | 4. Application           | | Data Flow
| 6. Presentation        | | (Top to      | (Combines App+Pres+Sess) | | (Top to
| 5. Session             | |  Bottom)     +--------------------------+ |  Bottom)
+------------------------+ |              | 3. Transport             | |
| 4. Transport           | |              | (End-to-End)             | |
+------------------------+ v              +--------------------------+ v
| 3. Network             | ^              | 2. Internet              | ^
+------------------------+ | (Bottom to   | (Routing, IP)            | | (Bottom to
| 2. Data Link           | |  Top)        +--------------------------+ |  Top)
| 1. Physical            | |              | 1. Network Access        | |
+------------------------+ v              | (Data Link + Physical)   | v
                                          +--------------------------+
```

**1. Application Layer** (OSI: 3 layers, TCP/IP: 1 layer)
* OSI separates Application, Presentation and Session layers.
* TCP/IP combines them into a single Application layer.
* This layer provides services directly to user applications.
* Examples: HTTP, FTP, SMTP, DNS, Telnet.

**2. Transport Layer** (Same in both models)
* Responsible for end-to-end communication.
* Provides reliable data transfer, error control, flow control.
* Protocols: TCP (reliable), UDP (faster, connectionless).

**3. Network / Internet Layer**
* OSI: Network layer handles logical addressing and routing.
* TCP/IP: Internet layer provides IP addressing and routing.
* Protocols: IP, ICMP, ARP, OSPF.

**4. Data Link / Network Access Layer**
* OSI: Data link layer handles framing, error detection, MAC addressing.
* TCP/IP: Combines Data Link + Physical into Network Access layer.
* Technologies: Ethernet, Wi-Fi, PPP.

**Summary:** OSI Model is a 7-layer reference model used for understanding and teaching. TCP/IP Model is a 4-layer practical model used in real networking and the Internet.

---

## 11. Explain optical fiber communication?

Optical fiber communication is a method of transmitting information (data, voice, video) by sending light signals through thin strands of glass or plastic fibers. It uses light instead of electrical signals to achieve high speed, long distance and immunity to interference.

**1. Construction of Optical Fiber**
* **Core:** The central part through which light travels. (Made of glass/plastic with higher refractive index).
* **Cladding:** Surrounds the core and has a lower refractive index. It keeps the light confined in the core by total internal reflection.
* **Buffer Coating:** Protects the fiber from moisture, abrasion and physical damage.
* **Outer Jacket:** Provides mechanical strength and additional protection.

```bash
Structure of Optical Fiber

Outer     Buffer      Cladding       Core
Jacket    Coating    (Lower n)    (Higher n)
  |          |           |            |
  v          v           v            v
+---+      +---+       +---+        +---+
|   |======|   |=======|   |========|   |========> Light (Ray)
+---+      +---+       +---+        +---+
```

**2. Working Principle**
* Light enters the core at one end.
* It reflects internally at the core-cladding boundary because the core has higher refractive index.
* This is called **Total Internal Reflection (TIR)**.
* Due to repeated TIR, light travels through the fiber to the other end with very little loss.

```bash
Total Internal Reflection in Optical Fiber

          Cladding (Lower n)
 ------------------------------------
  \       /\       /\       /\      /
Light\   /  \     /  \     /  \    / Light
enters\ /    \   /    \   /    \  /  exits
 ------V------V--------V--------V----
          Cladding (Lower n)
```

**3. Types of Optical Fibers**
* **Single Mode Fiber (SMF):** Very thin core (8-10 $\mu m$). Allows only one mode of light to travel. Used for long distance, high speed communication.
* **Multimode Fiber (MMF):** Larger core (50 or 62.5 $\mu m$). Allows multiple modes of light to travel. Used for short distance, lower cost applications.

**4. Components of Optical Fiber Communication System**
```bash
[Information]    [Transmitter ]    [Optical Fiber]    [  Receiver  ]    [ Amplifier]    [Destination]
[  Source   ] -> [ (LED/Laser ] -> [(Transmission] -> [(Photo Diode] -> [(optional)] -> [   (User)  ]
[(Data/Voice)]   [   Diode)   ]    [   Medium)   ]    [            ]    [          ]    [           ]
```

**5. Advantages:**
* Very high bandwidth and data rate.
* Low attenuation (low signal loss).
* Immunity to electromagnetic interference (EMI).
* Lightweight and small size.
* High security (difficult to tap).
* Long distance transmission.

**6. Limitations:**
* Installation and maintenance cost is high.
* Fragile - requires careful handling.
* Splicing and connectorization require skilled personnel.
* Cannot carry electrical power.

---

## 12. Discuss the working of Twisted pair cable.

Twisted pair cable is the most widely used transmission media in computer networks. It consists of two insulated copper wires twisted together in a specific manner. It is cheap, flexible and easy to install.

**1. Construction:**
* **Conductor:** Made of copper.
* **Insulation:** Each wire is covered with an insulating material like plastic.
* **Twisting:** The two wires are twisted together to form a pair.
* **Outer Jacket:** A protective plastic cover is provided to protect the pairs from physical damage.

```bash
Twisted Pair Cable

 Outer Jacket              Insulation
     |                         |
     v                         v
   .---.                   .-------
  /     \==================|~~~~~~~ ----> Copper Conductor
 |       |=================|~~~~~~~
  \     /==================|~~~~~~~
   `---`                   `-------
```

**2. Working:**
* Data is transmitted in the form of electrical signals.
* When a positive signal is sent on one wire, a negative (equal and opposite) signal is induced on the other wire.
* The twisting of the wires helps in canceling out the electromagnetic interference (EMI) from external sources.
* At the receiver end, the difference between the two signals is detected to retrieve the original data.
* Thus, twisted pair cable reduces noise and interference and provides reliable communication.

```bash
Working Principle

Transmitter                           Receiver
  +             +---+             +---+  +
 _|-|_   -----> | \ |  Twisted    | / | _|-|_
                |  X|   pair      |X  |
 -|_|-   -----> | / |  cable      | \ | -|_|-
  -             +---+             +---+  -
Equal and                            Difference
opposite                              is detected
signals
```

**3. Types of Twisted Pair Cable:**
* **UTP (Unshielded Twisted Pair):** No shielding around the twisted pairs.
* **STP (Shielded Twisted Pair):** Has a metallic shield to reduce external interference.

**4. Advantages:**
* Low cost.
* Easy to install.
* Flexible and easy to handle.
* Widely available.
* Supports high data rates (in modern cables).

**5. Limitations:**
* Susceptible to EMI (in UTP).
* Limited bandwidth compared to optical fiber.
* Shorter distance (100m max for Ethernet).
* Less secure (signals can be tapped).

---

## 13. What is optical fiber? State the advantages of using optical fiber in computer network.

**Definition:**
Optical fiber is a thin, flexible strand of glass or plastic that transmits data in the form of light signals. It uses the principle of Total Internal Reflection (TIR) to guide light through the core of the fiber.

```bash
Structure of Optical Fiber

   Jacket         Cladding            Core
(Protective     (Lower refractive   (Higher refractive
   cover)             index)             index)
```

**Advantages:**
1. **High bandwidth and data rate:**
   * Optical fiber can carry large amount of data at very high speeds.
2. **Low attenuation (less signal loss):**
   * Optical fiber has very low signal loss, so data can travel long distances without weakening.
3. **Immune to EMI and crosstalk:**
   * Optical fiber is not affected by electromagnetic interference and does not cause crosstalk, ensuring clear communication.
4. **More secure (difficult to tap):**
   * It is very difficult to tap optical fiber without being detected, making it more secure for data transmission.
5. **Lightweight and small size:**
   * Optical fiber cables are lighter and thinner than copper cables, making installation easy and cost-effective.
6. **Long distance communication:**
   * Optical fiber can transmit data over very long distances (several kilometers) without requiring repeaters.

**Key Point:** Optical fiber uses light instead of electricity to transmit data, which makes it faster, more reliable, more secure and suitable for future high-speed networks.

---

## 14. With neat sketch explain Coaxial cable, standards of Coaxial cable and connectors of coaxial cables.

**(A) COAXIAL CABLE**
Coaxial cable (Coax) is a type of copper cable in which the central conducting wire is surrounded by an insulating layer, a metallic shield and an outer insulating jacket.
The name "coaxial" comes from the fact that the central conductor and the outer conductor (shield) share the same axis.

**Advantages:**
* Better shielding from electromagnetic interference (EMI).
* Higher bandwidth and supports higher data rates.
* More reliable and has lower signal attenuation.
* Provides better security (less radiation/leakage).

**Disadvantages:**
* Thicker and less flexible than twisted pair.
* Costlier than twisted pair.
* More difficult to install and terminate.

```bash
Structure of Coaxial Cable

   Central                                                Outer
  Conductor                                               Jacket
      |                                                     |
      v        Insulating      Metallic Shield              v
    .---.      Dielectric      (Outer Conductor)          .---.
   /     \         |                 |                   /     \
  |       |==============================================|       |
   \     /         |                 |                   \     /
    `---`          v                 v                    `---`
```

**(B) STANDARDS OF COAXIAL CABLE**
Coaxial cables are standardized by organizations like IEEE and IEC. Some commonly used coaxial cable standards are:

| Standard | Impedance | Description / Use | Typical Application |
| :--- | :--- | :--- | :--- |
| RG-58 | 50 $\Omega$ | Thin coaxial cable. | Ethernet (10Base2), CCTV, short runs |
| RG-59 | 75 $\Omega$ | Thicker than RG-58, better shielding. | Cable TV, CCTV |
| RG-6 | 75 $\Omega$ | Better quality, lower attenuation. | Cable TV, Satellite TV, Broadband |
| RG-11 | 75 $\Omega$ | Thick, low loss coaxial cable. | Long distance cable TV and trunk lines |

**Note:** The impedance (50 $\Omega$ or 75 $\Omega$) is important for matching the cable with devices to avoid signal reflection.

**(C) CONNECTORS OF COAXIAL CABLES**
Connectors are used to join coaxial cable with devices. They must maintain the shielding and impedance. Common connectors are:
1. **BNC Connector:** Bayonet Neill-Concelman connector. Used in Ethernet (10Base2), CCTV.
2. **F Connector:** Screw-on connector. Used in Cable TV, Satellite TV, RG-6 and RG-59 cables.
3. **N Connector:** Threaded connector, provides better performance at higher frequencies. Used in Wireless systems, Antennas.
4. **TNC Connector:** Threaded version of BNC. Used in High frequency applications.
5. **SMA Connector:** Small threaded connector. Used in RF equipment.

---

## 15. Differentiate Between Packet Switching and Message Switching.

**Definition:**
* **Packet Switching** is a communication technique in which a message is divided into small units called **packets** before transmission. Each packet may travel through different routes and is reassembled at the destination.
* **Message Switching** is a communication technique in which the entire message is transmitted as a single unit from one node to another using the **Store-and-Forward** method.

```bash
Packet Switching Flow                   Message Switching Flow

    [ MESSAGE ]                            [ FULL MESSAGE ]
         |                                        |
  +------+------+                            [ Node A ] (Store)
  v      v      v                                 |
[P1]   [P2]   [P3]                           [ Node B ] (Store)
  \      |      /                                 |
   \    (B)    /                             [ Node C ] (Store)
    \  /   \  /                                   |
    (A)-(C)-(E)                            [Destination ]
    /  \   /  \
   /    (D)    \
  /             \
[Destination (Reassembled)]
```

**Difference Between Packet Switching and Message Switching:**
| Sl. No. | Packet Switching | Message Switching |
| :--- | :--- | :--- |
| 1. | Message is divided into small **packets**. | Entire message is sent as **one unit**. |
| 2. | Packets may take **different routes**. | Whole message follows **one route** at a time. |
| 3. | **Less storage space** required. | **Large storage space** required. |
| 4. | **Faster** transmission. | Comparatively **slower** transmission. |
| 5. | Suitable for **modern computer networks**. | Suitable for **non-real-time** communication. |
| 6. | Error affects **only a packet**. | Error may affect the **whole message**. |
| 7. | Network congestion is **reduced**. | Network congestion **may increase**. |
| 8. | Delay is comparatively **low**. | Delay is **high** because whole message must be stored before forwarding. |
| 9. | Used in the **Internet** and data networks. | Used in **older communication** systems. |

**Advantages of Packet Switching:**
1. Efficient utilization of bandwidth.
2. Faster delivery of data.
3. Supports multiple users simultaneously.
4. Better reliability and fault tolerance.
5. Reduced transmission delay.

**Conclusion:** Packet Switching is faster, more efficient, and widely used in modern computer networks because data is transmitted in **small packets**. Message Switching sends the entire message as one unit and introduces **higher delay** due to the store-and-forward mechanism.

---

## 16. What is bit rate? What is Baud rate? Difference between bit interval and bit rate.

**1. Bit rate:**
* Bit rate is the number of bits transmitted per second through a communication channel.
* It is measured in bits per second (bps).
* It indicates how fast data is being transmitted.
* **Formula:** $Bit\ rate\ (bps) = \frac{Number\ of\ bits}{Time\ (seconds)}$
* **Example:** A bit rate of 1 Mbps means 1,000,000 bits are transmitted per second.

**2. Baud rate:**
* Baud rate is the number of signal elements (symbols) transmitted per second.
* It is measured in bauds or symbols per second.
* It depends on the signaling scheme used.
* **Formula:** $Baud\ rate = \frac{Bit\ rate}{Number\ of\ bits\ per\ symbol}$
* **Example:** A baud rate of 2400 means 2400 signal elements are sent per second.

**3. Difference between Bit interval and Bit rate:**
| Parameter | Bit Interval | Bit Rate |
| :--- | :--- | :--- |
| **Definition** | Bit interval is the time duration of one bit. | Bit rate is the number of bits transmitted per second. |
| **Unit** | Seconds (s) | Bits per second (bps) |
| **Meaning** | It indicates how long one bit takes to transmit. | It indicates how many bits are transmitted in one second. |
| **Formula** | $Bit\ interval\ (T_b) = \frac{1}{Bit\ rate}$ | $Bit\ rate\ (R_b) = \frac{1}{Bit\ interval\ (T_b)}$ |
| **Example** | If bit rate = 1 Mbps, then bit interval = 1 $\mu s$ | If bit interval = 1 $\mu s$, then bit rate = 1 Mbps |

**Summary:**
* Bit rate tells "how many **bits** per second".
* Baud rate tells "how many **signal elements** per second".
* Bit interval tells "the **time** for one bit".

---

## 17. Explain Various Network Topologies with diagram.

**Definition:** Network topology is the physical or logical arrangement of devices (nodes) and communication links in a computer network.

**1. Bus Topology**
```bash
Terminator                                 Terminator
   |                                            |
   +--------------------------------------------+
        |         |         |         |         |
     Device 1  Device 2  Device 3  Device 4  Device 5
```
* **Description:** All devices are connected to a single backbone cable. Data is transmitted in both directions.
* **Advantages:** Easy to install, Requires less cable, Cost effective.
* **Disadvantages:** A fault in backbone cable can stop the entire network, Difficult to troubleshoot.

**2. Star Topology**
```bash
    Device 1      Device 2
         \          /
          \        /
           [ Hub/ ]
Device 5---[Switch]---Device 3
           [      ]
          /        \
         /          \
    Device 4      Device 4
```
* **Description:** All devices are connected to a central device (hub or switch). All data passes through it.
* **Advantages:** Easy to install and manage, Failure of one link does not affect others, Easy to add or remove devices.
* **Disadvantages:** If central device fails, whole network fails, Requires more cable.

**3. Ring Topology**
```bash
       [ ]--------[ ]
      /              \
    [ ]              [ ]
      \              /
       [ ]--------[ ]
```
* **Description:** Each device is connected to two others, forming a closed loop (ring). Data flows in one or both directions.
* **Advantages:** No collision (in token passing), Equal access for all devices.
* **Disadvantages:** Failure of one device can break the ring, Adding/removing is difficult, Troubleshooting is harder.

**4. Mesh Topology**
```bash
         [ ]
        / | \
       /  |  \
     [ ]--+--[ ]
      \   |  /
       \  | /
         [ ]
```
* **Description:** Every device is connected to every other device through dedicated links.
* **Advantages:** Very reliable, Fault tolerance is high, Provides high security.
* **Disadvantages:** Installation is expensive, Requires more cables, Complex to manage.

**5. Tree Topology**
```bash
           [ ]
          /   \
        [ ]   [ ]
       /  |   |  \
     [ ] [ ] [ ] [ ]
```
* **Description:** It is a hierarchical structure with a root node and multiple levels of branches.
* **Advantages:** Easy to expand, Fault isolation is easy, Suitable for large networks.
* **Disadvantages:** Failure of backbone affects many nodes, Requires more cable.

**6. Hybrid Topology**
```bash
   [ ]-----[ ]       [ ]       [ ]-----[ ]
    |       |         |         |       |
   [ ]-----[ ]-------[ ]-------[ ]-----[ ]
```
* **Description:** Combination of two or more different topologies.
* **Advantages:** Flexible, Scalable, Reliable (depend on combination).
* **Disadvantages:** Costly, Complex design and management.

---

## 18. What is Multiplexing? Explain TDM, FDM.

**Multiplexing:** Multiplexing is a technique used in communication system to combine multiple independent signals (data streams) from different sources and transmit them simultaneously over a **single communication channel**. At the receiver end, the signals are separated (demultiplexed) and delivered to their respective destinations.

```bash
Concept of Multiplexing

         S1 --->+       +-------------------+       +---> S1
Multiple S2 --->|       |     Composite     |       |---> S2  Multiple
 Input   S3 --->|  MUX  |       Signal      | DEMUX |---> S3   Output
Signals  ...    |(Muxer)|===================|(Demux)|...      Signals
         Sn --->+       +-------------------+       +---> Sn
```

**Need / Advantages of Multiplexing:**
* Increases bandwidth efficiency.
* Reduces number of physical links and cables.
* Cost effective.
* Allows simultaneous transmission of many signals.
* Better utilization of available channel capacity.

**1. TDM (TIME DIVISION MULTIPLEXING)**
* In TDM, total time is divided into small fixed **time slots**.
* Each input signal is assigned a time slot in a repeating (cyclic) sequence.
* Only **one signal is transmitted at a time**, but all signals share the same channel.
* The signals are sent one after another in regular intervals.

```bash
TDM - Working

S1 --->+                                                       +---> S1
S2 --->|                                                       |---> S2
S3 --->| MUX === [ S1 | S2 | S3 | ... | Sn | S1 | S2 | S3 ] ===| DEMUX
...    |                   Time ---->                          |...
Sn --->+                                                       +---> Sn
```
**Key Points:**
* Requires **synchronization** between sender and receiver.
* Uses the **full bandwidth** of the channel.
* Example: Digital telephone system, GSM, ISDN.

**2. FDM (FREQUENCY DIVISION MULTIPLEXING)**
* In FDM, the available bandwidth is divided into several non-overlapping **frequency bands**.
* Each input signal modulates a **different carrier frequency**.
* All signals are transmitted **simultaneously** over the same channel at different frequencies.
* **Guard bands** are used between channels to avoid overlap and interference.

```bash
FDM - Working

S1 --->+                                                       +---> S1
S2 --->|             f1      f2      f3              fn        |---> S2
S3 --->| MUX ===    /--\    /--\    /--\            /--\    ===| DEMUX
...    |            |  |    |  |    |  |    ...     |  |       |...
Sn --->+            +--+----+--+----+--+------------+--+       +---> Sn
                      Guard   Guard   Guard    Frequency ->
                      Band    Band    Band
```
**Key Points:**
* No time sharing, all signals are sent together.
* Requires bandpass filters at receiver.
* Example: Radio broadcasting, Cable TV, Analog TV.

---

## 19. Compare DSSS and FHSS.

**Introduction:** Spread spectrum techniques are used in wireless communication to transmit data over a wide bandwidth to improve security, reduce interference, and avoid jamming. The two main types are DSSS and FHSS.

**1. DSSS (Direct Sequence Spread Spectrum)**
* The data signal is multiplied by a high rate pseudo-random (PN) code.
* This spreads the signal over a wide bandwidth.
* At the receiver, the same PN code is used to despread and recover the data.
* Resistant to narrowband interference and jamming.
* Example: Wi-Fi (802.11b), Bluetooth.

**2. FHSS (Frequency Hopping Spread Spectrum)**
* The signal rapidly hops from one frequency to another in a pseudorandom sequence.
* Each hop stays on a frequency for a very short time called dwell time.
* If one frequency is jammed, the signal moves to another frequency.
* More complex and harder to intercept.
* Example: Bluetooth, Military, Cordless Phones.

```bash
How Spread Spectrum Works

Input                               Spread                             Output
Data   +---------+      +---+       Signal   +----------+      +---+   Data
------>|Modulator|----->|(X)|--------------->| Channel  |----->|(X)|------->
       +---------+      +---+                |(Wireless)|      +---+
                          ^                  +----------+        ^
                          |                                      |
                     +---------+                            +---------+
                     | PN Code |                            |  Same   |
                     |Generator|                            | PN Code |
                     +---------+                            +---------+
                     Transmitter                            Receiver

DSSS (Wideband)                            FHSS (Narrowband Hops)
Power                                      Power
  |                                          |
  |     /------------\                       |  /\  /\  /\  /\
  |    /              \                      | /  \/  \/  \/  \
  |   /                \                     |/                \
  +-------------------------> Frequency      +-------------------------> Frequency
```

**Comparison Table:**
| Feature | DSSS | FHSS |
| :--- | :--- | :--- |
| **Full Form** | Direct Sequence Spread Spectrum | Frequency Hopping Spread Spectrum |
| **Technique** | Uses a high-rate PN code to spread signal. | Hops across many frequencies. |
| **Bandwidth** | Wide bandwidth. | Many narrow bandwidths. |
| **Data Rate** | Lower data rate (due to spreading) | Higher data rate |
| **Interference Resistance** | Good against narrowband interference. | Excellent against narrowband and wideband interference. |
| **Security** | Good | Very Good |
| **Complexity** | Less complex | More complex |

---

## 20. State the Advantages and Applications of Spread Spectrum Communication.

**Spread Spectrum Communication (SSC)** is a technique in which the signal bandwidth is intentionally broadened by spreading the signal over a **wide frequency band** that is much wider than the minimum bandwidth required to transmit the information.

**Principle:** The data signal is multiplied by a high rate pseudo-noise (PN) code called the "spreading code". As a result, the signal energy is spread over a wide band. At the receiver, the same PN code is used to despread the signal and recover original data.

**Advantages of Spread Spectrum Communication:**
1. **High Resistance to Interference:** Since the signal is spread over a wide band, narrowband interference affects only a small portion of the signal.
2. **Security and Privacy:** The wideband noise-like signal is difficult to detect and intercept. It provides low probability of intercept (LPI).
3. **Anti-jamming Capability:** The signal can tolerate strong jamming. An attacker must jam the entire wide band, which requires high power.
4. **Multipath Fading Reduction:** Spread spectrum reduces the effect of multipath fading as different frequency components take different paths.
5. **Multiple Access Capability (CDMA):** Many users can share the same frequency band simultaneously using different PN codes (Code Division Multiple Access).
6. **Low Power Spectral Density:** The power of the signal is distributed over a wide band, making it less detectable.

```bash
Effect on Spectrum

Power       Narrowband
Spectral      Signal                        Spread Spectrum
Density         /\                              Signal
(PSD)          /  \                      /------------------\
              /    \                    /                    \
  +----------+------+----------+-------+----------------------+----+
            |< Bn >|                  |<----- Bs >> Bn ------>|   Frequency (f)
```

**Applications of Spread Spectrum Communication:**
1. **Global Positioning System (GPS):** Uses spread spectrum signals to provide accurate positioning and timing.
2. **Military Communications:** Provides secure, jam-resistant communication.
3. **Satellite Communication:** Used to reduce interference and jamming.
4. **Cellular Networks (CDMA):** Used in 2G and 3G CDMA systems.
5. **Wireless LAN and Bluetooth:** Technologies like Wi-Fi (DSSS) use spread spectrum for reliable communication.

---

## 21. Explain VLAN and its advantages. Discuss Wired LAN and Wireless LAN.

**VLAN (VIRTUAL LOCAL AREA NETWORK)**
A VLAN is a **logical (virtual)** network that groups devices on a LAN into **separate broadcast domains**, regardless of their physical location.
* VLANs are created on switches (Layer 2 devices).
* Devices in the same VLAN can communicate directly.
* Devices in different VLANs cannot communicate directly; they need a Layer 3 device (router or Layer 3 switch).

```bash
VLAN EXAMPLE

                           Switch
                     +----------------+
                     | [][][][] [][][]|
                     +----------------+
                       /    |      \
         +-------------+ +--+---+   +-------+
         | VLAN 10     | | VLAN 20| | VLAN 30|
         | (SALES)     | |  (HR)  | |(FINANCE|
         +-------------+ +--------+ +--------+
           /       \      /     \    /     \
         [PC1]   [PC2]  [PC3] [PC4] [PC5] [PC6]
```

**Advantages of VLAN:**
* Improves **network performance** by reducing broadcast traffic.
* Enhances **security** by isolating departments.
* Simplifies **network management**.
* Supports **scalability** - easy to add, move or change users.
* **Cost-effective** - uses existing hardware more efficiently.

**WIRED LAN**
* Uses physical cables (twisted pair, coaxial, or fiber optic) to connect devices.
* Provides high speed, reliability and better security.
* Less affected by interference.
* Example: Ethernet LAN in offices.
```bash
        Switch
  +----------------+
  | [][][][] [][][]|
  +----------------+
   |    |    |    |
 [PC1][PC2][PC3][PC4]
Wired LAN (Using Ethernet Cables)
```

**WIRELESS LAN (WLAN)**
* Uses radio waves to connect devices without physical cables.
* Provides mobility and flexibility.
* Easy to install and expand.
* More vulnerable to interference and security threats.
* Example: Wi-Fi in homes, offices, hotspots.
```bash
           Wireless Access Point (AP)
                +--------+
                |  ====  |
                +--------+
                 /   |   \
               v     v     v
          [Laptop] [Phone] [PC]
         Wireless LAN (Using Wi-Fi)
```

**COMPARISON:**
| Wired LAN | Wireless LAN |
| :--- | :--- |
| Uses physical cables. | Uses radio waves. |
| Higher speed and reliability. | Lower speed. |
| More secure. | Less secure. |
| Limited mobility. | High mobility. |
| Higher installation cost. | Lower installation cost. |

---

## 22. Consider all links in the network use TDM with 24 slots and have a data rate of 1.536 Mbps. Assume that host A takes 500 msec to establish an end-to-end circuit with host B before begin to transmit the file. If the file is 512 kilobytes, then how much time will it take to send the file from host A to host B?

**Given:**
* TDM with number of slots (N) = 24
* Data rate of each link (R) = 1.536 Mbps
* Circuit establishment time = 500 msec
* File size = 512 KBytes

**Solution:**
**1. Effective data rate available to one user (per slot):**
In TDM, the total link data rate is shared equally among the N slots.
$R_{user} = \frac{R}{N} = \frac{1.536 \text{ Mbps}}{24} = 0.064 \text{ Mbps} = 64 \text{ kbps}$

**2. Time required to transmit the file:**
File size = $512 \text{ KBytes}$
$= 512 \times 1024 \text{ Bytes}$
$= 524,288 \text{ Bytes}$
$= 524,288 \times 8 \text{ bits}$
$= 4,194,304 \text{ bits}$

Transmission time ($T_{tx}$) = $\frac{File\ size\ (in\ bits)}{R_{user}}$
$T_{tx} = \frac{4,194,304 \text{ bits}}{64,000 \text{ bps}} = \mathbf{65.536 \text{ seconds}}$

```bash
End-to-End Circuit from Host A to Host B

[Host A] =======(Network)======= [Host B]

|<--- 0.5 sec --->|<------ 65.536 sec ------>|
 Circuit Est.         File Transmission
|<------------- Total Time ----------------->|
               (66.036 seconds)
```

**3. Total time to send the file:**
Total time = Circuit establishment time + Transmission time
$= 0.500 \text{ seconds} + 65.536 \text{ seconds} = \mathbf{66.036 \text{ seconds}}$

**Answer:** It will take **66.036 seconds** to send the 512 KBytes file from host A to host B.

---

## 23. An analog signal carries 4 bit in each signal unit. If 1000 signal units are sent per second, find the Baud rate and Bit rate.

**1. Key Concepts**
* **Signal Unit:** The basic unit of time for which a signal element is constant.
* **Baud Rate:** Number of signal units (symbols) transmitted per second.
* **Bit Rate:** Number of bits transmitted per second.
* **Relationship:** $Bit\ Rate = Baud\ Rate \times (Bits\ per\ Signal\ Unit)$

```bash
Diagram: Transmission Concept

Digital Data (Bits):  1  0  1  1  0  0  1  1
                         |
                         v Mapper (Groups 4 bits per symbol)
                     [1 0 1 1]   [0 0 1 1]
                     Symbol 1    Symbol 2
                         |
                         v Transmitted Signal (Signal Units)
    Amplitude
     |
     |   +---+               +---+
     |   |   |               |   |
     +---+   +---------------+   +------------> t
         Symbol 1         Symbol 2
```

**2. Given Data**
* Bits carried per signal unit = 4 bits
* Number of signal units per second = 1000

**3. Solution**
**(a) Baud Rate**
Baud Rate = Number of signal units per second = 1000 signal units/second
**Baud Rate = 1000 baud**

**(b) Bit Rate**
Bit Rate = Baud Rate $\times$ (Bits per Signal Unit)
$= 1000 \text{ baud} \times 4 \text{ bits}$
**Bit Rate = 4000 bps**

---

## 24. What sampling rate is required for a signal with bandwidth of 10,000 Hz (2,000 to 12,000 Hz)?

**Given:**
The signal has frequency components from 2,000 Hz to 12,000 Hz.
Lower frequency ($f_L$) = 2,000 Hz
Upper frequency ($f_H$) = 12,000 Hz
Bandwidth (B) = $f_H - f_L = 12,000 - 2,000 = \mathbf{10,000\ Hz}$

```bash
Given Signal (Frequency Range)

        No frequency
         component
           \ /
  /////////   /////////////
--|-------|---|-------|---> f (Hz)
-12k    -2k   0      2k     12k
           Bandwidth = 10,000 Hz
```

**Nyquist Sampling Theorem:**
According to Nyquist theorem, the sampling rate ($f_s$) must be at least twice the highest frequency component (or bandwidth) of the signal.
**$f_s \geq 2B$** (Minimum sampling rate)

```bash
Sampling Concept

x(t)
 ^    Analog signal
 |    .---.      .---.
 |   /  |  \    /  |  \
 |  /   |   \  /   |   \
 +--|---|----|-|---|----|--> t
 Samples taken at intervals Ts = 1/fs
```

**Calculation:**
Bandwidth, B = 10,000 Hz
Therefore, $f_s \geq 2 \times 10,000$
**$f_s \geq 20,000\ Hz$** (Minimum)

**Answer:** The minimum sampling rate required for the given signal is **20,000** samples per second (20 kHz).

---

## 25. A digital signalling system is required to operate at 9600 bps. If a signal element encodes 16 bit word, what is the minimum bandwidth required for this channel?

**Given:**
* Data Rate (Bit Rate), $N = 9600 \text{ bps}$
* Each Signal Element Encodes, $r = 16 \text{ bits}$

**1) Baud Rate (Signal Rate):**
For digital transmission,
$S = \frac{N}{r}$
where, S = Baud Rate (symbols/sec)

Substituting values,
$S = \frac{9600}{16} = \mathbf{600\ baud}$

```bash
Flow of Calculation:

[ Digital Data 9600 bps ]
           |
           v
[ Bits per Signal Element = 16 ]
           |
           v
[ Baud Rate S = 9600/16 = 600 baud ]
           |
           v
[ Minimum Bandwidth Bmin = S/2 = 300 Hz ]
```

**2) Minimum Bandwidth:**
According to Nyquist criterion,
$B_{min} = \frac{S}{2}$

Substituting value of S,
$B_{min} = \frac{600}{2} = \mathbf{300\ Hz}$

**Answer:** Minimum Required Bandwidth = **300 Hz**.

---

## 26. How does Go-Back-N ARQ differ from Selective Repeat ARQ?

**1. ARQ (Automatic Repeat reQuest)**
ARQ is an error control technique used in data communication to provide reliable transmission. It uses error detection, ACK (acknowledgement) and retransmission to recover lost or corrupted frames.

**2. Go-Back-N ARQ**
* **Definition:** In Go-Back-N ARQ, the sender can send multiple frames continuously (within window size). If a frame is lost or damaged, the sender retransmits that frame and **all subsequent frames**.
* **Sliding Window:** Sender window size = N (can be > 1). Receiver window size = 1 (accepts only next expected frame).
* **Advantages:** Simple to implement, Less buffer requirement at receiver.
* **Disadvantages:** Multiple frames may be retransmitted even if only one frame is lost. Inefficient in noisy channels.

```bash
Go-Back-N ARQ - Example

Sender                              Receiver
  | Send 0                              |
  |------------------------------------>| Recv 0, Send ACK 0
  | Send 1                              |
  |------------------------------------>| Recv 1, Send ACK 1
  | Send 2                              |
  |-------- X (Lost)                    |
  | Send 3                              |
  |------------------------------------>| Frame 3 out of order -> Discarded
  | Send 4                              |
  |------------------------------------>| Frame 4 out of order -> Discarded
  |   NACK 2 / ACK 1 (repeated)         |
  |<------------------------------------|
 Timeout
  | Retransmit 2                        |
  |------------------------------------>| Recv 2 -> ACK 2
  | Retransmit 3                        |
  |------------------------------------>| Recv 3 -> ACK 3
  | Retransmit 4                        |
  |------------------------------------>| Recv 4 -> ACK 4
```

**3. Selective Repeat ARQ**
* **Definition:** In Selective Repeat ARQ, the sender retransmits **only the specific frame** that is lost or damaged. Other correctly received frames are accepted and stored by the receiver.
* **Sliding Window:** Sender window size = N, Receiver window size = N (can accept multiple frames).
* **Advantages:** Only lost frame is retransmitted, More efficient use of bandwidth.
* **Disadvantages:** More complex, Requires more buffer memory at receiver.

```bash
Selective Repeat ARQ - Example

Sender                              Receiver
  | Send 0                              |
  |------------------------------------>| Recv 0, Send ACK 0
  | Send 1                              |
  |------------------------------------>| Recv 1, Send ACK 1
  | Send 2                              |
  |-------- X (Lost)                    |
  | Send 3                              |
  |------------------------------------>| Frame 3 out of order -> Stored
  | Send 4                              |
  |------------------------------------>| Frame 4 out of order -> Stored
  |   NACK 2                            |
  |<------------------------------------|
  | Retransmit 2                        |
  |------------------------------------>| Recv 2 -> ACK 2 (Now deliver 0..4)
```

**Comparison:**
| Aspect | Go-Back-N ARQ | Selective Repeat ARQ |
| :--- | :--- | :--- |
| **Retransmission**| Retransmits lost frame and all subsequent. | Retransmits only specific lost frame. |
| **Receiver** | Accepts only in-order. | Accepts out-of-order. |
| **Buffer Reqd** | Less (only for 1 frame) | More (for multiple frames) |
| **Complexity** | Simple. | More complex. |

---

## 27. Consider the network having bandwidth of 1Mbps and message of size 1000 bytes has to be sent. Each packet contains a header of 100 bytes if packet switching technique is used. Out of the following, in how many packets the message must be divided so that total time taken is minimum.

**1. Given Data:**
* Bandwidth (R) = 1 Mbps = $10^6$ bps
* Message size (M) = 1000 bytes
* Header size (H) = 100 bytes per packet
* Packet switching technique used

**2. Objective:** Find the number of packets (n) to divide the message so that the total transmission time is minimum.

```bash
Packet Switching Explained

[ Sender ] ======( Network )====== [ Receiver ]

Packet Structure:
+----------------+---------------------+
| Header (100 B) |    Data (M/n B)     |
+----------------+---------------------+
Total = (M/n + 100) bytes
```

**4. Analysis:**
Let the message be divided into $n$ packets.
* Data per packet = $\frac{M}{n}$ bytes
* Total size per packet (including header) = $(\frac{M}{n} + H)$ bytes
* Number of packets = n

**Total bits to be transmitted ($T_{bits}$):**
$T_{bits} = n \times (\frac{M}{n} + H) \times 8 = (M + nH) \times 8 \text{ bits}$

**Total transmission time ($T_{total}$):**
$T_{total} = \frac{T_{bits}}{R} = \frac{(M + nH) \times 8}{R}$

To minimize $T_{total}$, minimize $(M + nH)$.
Since M is constant, we need to minimize $nH \rightarrow$ **minimize n**.

```bash
Effect of Number of Packets (n)

 Total
 Time
(Ttotal) |  Minimum Time
         |    |
         |    v
         |    \                 ^ More packets -> more headers -> more time
         |     \               /
         |      \             /
         |       \___________/
         +----|---|---|---|---|---------> Number of Packets (n)
              1   2   3   4   5
```

**Example:**
* If n = 1 $\rightarrow$ One big packet (no header overhead except one).
* If n increases $\rightarrow$ More headers $\rightarrow$ More overhead $\rightarrow$ More time.
* Hence, minimum time occurs when n is minimum.

**5. Conclusion:**
To minimize total transmission time, the message should be divided into **minimum number of packets**, i.e., **n = 1** (one packet).

