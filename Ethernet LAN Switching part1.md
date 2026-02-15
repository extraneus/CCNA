##Ethernet LAN Switching (Part 1)

This document provides a detailed explanation of:

* OSI Model (Layer 1 & Layer 2)
* LAN definition
* Encapsulation & PDUs
* Ethernet Frame Structure
* MAC Address Structure
* Switch Operation
* Important CCNA exam concepts

---

# 🏗️ 1. OSI Model Review (Layer 1 & Layer 2)

## 🔹 Layer 1 – Physical Layer

The Physical Layer deals with the transmission of raw bits over a physical medium.

### Responsibilities:

* Electrical signals
* Voltage levels
* Bit timing
* Cables (UTP, Fiber)
* Connectors (RJ-45)
* Physical NIC transmission

### Key Facts:

* Data unit: **Bits**
* No understanding of MAC or IP
* No error correction
* No decision-making

If a cable is unplugged, that's Layer 1.

---

## 🔹 Layer 2 – Data Link Layer

Layer 2 is responsible for reliable communication over a local network.

### Responsibilities:

* Framing
* MAC addressing
* Error detection
* Switch operations

### Data Unit:

* **Frame**

### Sublayers:

1. LLC (Logical Link Control)
2. MAC (Media Access Control)

Switches operate at this layer.

---

# 🏠 2. What is a LAN?

A **LAN (Local Area Network)** is a group of devices connected within a limited geographic area that share the same broadcast domain.

### Examples:

* Home network
* Office floor
* University lab

---

## 🔹 Switch vs Router

| Device | Layer   | Function                        |
| ------ | ------- | ------------------------------- |
| Switch | Layer 2 | Connect devices within same LAN |
| Router | Layer 3 | Connect different networks      |

### Important:

* Router → Breaks broadcast domains
* Switch → Does NOT break broadcast domains (unless VLAN configured)

---

# 📦 3. Encapsulation & PDUs

Encapsulation is the process of wrapping data with protocol information as it moves down the OSI layers.

### PDU Names by Layer

| Layer       | PDU Name |
| ----------- | -------- |
| Application | Data     |
| Transport   | Segment  |
| Network     | Packet   |
| Data Link   | Frame    |
| Physical    | Bits     |

At Layer 2, the IP packet is encapsulated into an Ethernet frame.

---

# 📋 4. Ethernet Frame Structure

Ethernet frame format:

| Field                       | Size          |
| --------------------------- | ------------- |
| Preamble                    | 7 bytes       |
| SFD (Start Frame Delimiter) | 1 byte        |
| Destination MAC             | 6 bytes       |
| Source MAC                  | 6 bytes       |
| Type/Length                 | 2 bytes       |
| Data (Payload)              | 46–1500 bytes |
| FCS                         | 4 bytes       |

---

## 🔹 Field Breakdown

### 1️⃣ Preamble (7 bytes)

* Pattern: 10101010
* Synchronizes clocks

### 2️⃣ SFD (1 byte)

* Pattern: 10101011
* Marks beginning of frame

### 3️⃣ Destination MAC (6 bytes)

* Address of receiving device
* Switch checks this first

### 4️⃣ Source MAC (6 bytes)

* Address of sender
* Used for MAC learning

### 5️⃣ Type/Length (2 bytes)

* ≥ 0x0600 → EtherType
* < 0x0600 → Length

Examples:

* 0x0800 → IPv4
* 0x86DD → IPv6
* 0x0806 → ARP

### 6️⃣ Data

* Contains Layer 3 packet
* Minimum total frame size: 64 bytes
* Maximum: 1518 bytes (without VLAN)

### 7️⃣ FCS (Frame Check Sequence)

* 4 bytes
* Uses CRC for error detection
* If error detected → frame dropped

---

# 🔢 5. MAC Addresses

## Structure

* 48 bits
* 6 bytes
* Written in hexadecimal

Example:

```
00:1A:2B:3C:4D:5E
```

Each:

* Hex digit = 4 bits
* 2 hex digits = 1 byte

---

## 🔹 MAC Address Breakdown

```
00:1A:2B | 3C:4D:5E
```

* First 3 bytes → OUI (Manufacturer)
* Last 3 bytes → Device-specific

---

## 🔹 Types of MAC Addresses

1. Unicast → One device
2. Broadcast → FF:FF:FF:FF:FF:FF
3. Multicast → Starts with 01

---

# 🕹️ 6. How a Switch Works

Switches use a MAC address table (CAM table).

---

## 🔹 Step 1: MAC Learning

When a frame enters:

Switch reads:

* Source MAC
* Incoming port

Stores mapping:

```
MAC Address → Port
```

Example:

```
00:AA:BB:CC:DD:01 → Fa0/1
```

Switch learns from **source MAC only**.

---

## 🔹 Step 2: Forwarding

If destination MAC is in table:

* Send frame to correct port only.

Efficient communication.

---

## 🔹 Step 3: Flooding

If destination MAC is NOT in table:

* Send frame out all ports except incoming port.

This is called:
**Unknown Unicast Flooding**

---

## 🔹 Step 4: Filtering

If destination MAC is on same port as source:

* Frame is dropped.

---

# 🔥 Important CCNA Exam Concepts

## Collision Domain

* Each switch port = separate collision domain

## Broadcast Domain

* All devices in same VLAN share broadcast domain
* Routers break broadcast domains
* Switches do not (without VLAN)

---

