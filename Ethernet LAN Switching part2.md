

# 📡 CCNA 200-301 – Ethernet LAN Switching (Layer 2 Deep Dive)

This section covers:

* Ethernet Frame Deep Details
* Minimum Frame Size & Padding
* ARP (Address Resolution Protocol)
* ARP Table
* Ping & ICMP
* MAC Address Table (CAM Table)
* Switch Behavior

---

# 🧱 1️⃣ Ethernet Frame – Detailed Breakdown

Ethernet is standardized by the Institute of Electrical and Electronics Engineers under 802.3.

## 🔹 Frame Format

| Field           | Size          |
| --------------- | ------------- |
| Preamble        | 7 bytes       |
| SFD             | 1 byte        |
| Destination MAC | 6 bytes       |
| Source MAC      | 6 bytes       |
| Type            | 2 bytes       |
| Data (Payload)  | 46–1500 bytes |
| FCS             | 4 bytes       |

---

## 🔹 Important Clarification

For CCNA:

* **Preamble + SFD are NOT considered part of the Ethernet header**
* Header starts at **Destination MAC**

---

## 🔹 Minimum Ethernet Frame Size

Minimum total frame size:

```
64 bytes
```

Breakdown:

* 6 bytes (Dest MAC)
* 6 bytes (Source MAC)
* 2 bytes (Type)
* 46 bytes (Minimum payload)
* 4 bytes (FCS)

Total = 64 bytes

---

## 🔹 Why 64 Bytes Minimum?

This exists because of **CSMA/CD** (collision detection in half-duplex Ethernet).

If frame is too small:

* Collision might not be detected properly.

Even though modern networks use full-duplex, the rule still exists.

---

## 🔹 Padding Bytes

If payload is smaller than 46 bytes:

Switch/NIC adds:

```
Padding bytes
```

These are meaningless filler bytes to reach 46 bytes minimum payload.

Example:

* ARP messages are small.
* So Ethernet frame will include padding.

This is something you can literally see in Wireshark.

---

# 🌍 2️⃣ ARP – Address Resolution Protocol

ARP operates between:

* Layer 3 (IP)
* Layer 2 (MAC)

It answers this question:

> “I know the IP address. What is the MAC address?”

---

## 🔹 Why ARP Is Needed

Devices communicate on LAN using:

* IP for logical addressing
* MAC for actual frame delivery

Switches only understand MAC addresses.

So before sending traffic:

* Device must discover destination MAC.

---

## 🔹 ARP Process (Step-by-Step)

### Step 1 – ARP Request (Broadcast)

Sender sends:

* Destination MAC = FF:FF:FF:FF:FF:FF
* Destination IP = Target IP

This is:

```
Broadcast frame
```

Meaning:

* All devices in VLAN receive it.

---

### Step 2 – ARP Reply (Unicast)

Device with matching IP replies:

* Destination MAC = Sender's MAC
* Sent as unicast

Only original sender receives it.

---

# 🧠 3️⃣ ARP Table

After learning MAC address:

Device stores mapping in ARP table.

Format:

```
IP Address → MAC Address
```

---

## 🔹 Viewing ARP Table

### Windows

```
arp -a
```

### Linux / macOS

```
arp -a
```

### Cisco IOS

```
show ip arp
```

On Cisco device, you’ll see:

* Protocol
* IP address
* Age
* MAC address
* Interface

---

## 🔹 ARP Timeout

Entries are not permanent.

They age out after a timer (varies by OS).

---

# 📶 4️⃣ Ping & ICMP

Ping is used to:

* Test reachability
* Measure round-trip time

Ping uses ICMP.

ICMP is part of IP (Layer 3).

Defined by the Internet Engineering Task Force.

---

## 🔹 Ping Uses Two Messages

1. ICMP Echo Request
2. ICMP Echo Reply

Both are:

```
Unicast packets
```

---

## 🔹 Important CCNA Detail

Before ICMP works on LAN:

ARP must happen first.

Sequence:

1. ARP Request
2. ARP Reply
3. ICMP Echo Request
4. ICMP Echo Reply

If ARP fails → Ping fails.

---

# 🔍 5️⃣ Wireshark Observations (Exam-Relevant Understanding)

Using Wireshark, you can see:

### ARP Request:

* Broadcast MAC
* Padding present
* No IP header inside (ARP is its own protocol)

### ARP Reply:

* Unicast MAC

### ICMP:

* Encapsulated inside IP
* Inside Ethernet frame

Understanding packet flow visually helps with troubleshooting questions.

---

# 🔁 6️⃣ MAC Address Table (CAM Table)

Switches maintain:

```
MAC Address Table
```

Also called:

* CAM table (Content Addressable Memory)

---

## 🔹 What It Stores

| VLAN | MAC Address | Type | Port |
| ---- | ----------- | ---- | ---- |

---

## 🔹 Dynamic vs Static

Dynamic:

* Learned automatically
* Ages out

Static:

* Manually configured
* Does not age out

---

## 🔹 How Switch Learns MAC

When frame enters:

Switch reads:

* Source MAC
* Incoming port

Then adds entry:

```
MAC → Port
```

Switch NEVER learns from destination MAC.

---

## 🔹 Unknown Unicast

If destination MAC not in table:

Switch:

```
Floods frame
```

Out all ports except incoming port.

---

## 🔹 Clearing MAC Table

On Cisco switch:

Clear entire table:

```
clear mac address-table dynamic
```

Clear specific address:

```
clear mac address-table dynamic address xxxx.xxxx.xxxx
```

View table:

```
show mac address-table
```

---

# 🔥 Exam-Trap Concepts (Very Important)

✅ ARP Request = Broadcast
✅ ARP Reply = Unicast
✅ ICMP = Unicast
✅ Minimum Ethernet frame = 64 bytes
✅ Minimum payload = 46 bytes
✅ Padding added if payload < 46
✅ Switch learns from source MAC only
✅ MAC table entries age out

---

# 🧩 Full LAN Communication Example

PC1 pings PC2 (same VLAN):

1. PC1 checks ARP table
2. No entry → Sends ARP Request (broadcast)
3. PC2 replies (unicast)
4. PC1 updates ARP table
5. ICMP Echo Request sent
6. ICMP Echo Reply returned

Switch behavior:

* Learns both MAC addresses
* Forwards unicast frames properly

---

