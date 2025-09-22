# 💻 Practical: Complete Packet Flow Simulation in LAN (Ping using ARP + ICMP)

This practical explains **how devices in a LAN communicate step by step** using **ARP (Address Resolution Protocol)** and **ICMP (Internet Control Message Protocol)**.

We will use **Cisco Packet Tracer** to simulate this.

> **Goal:** Demonstrate how `ping` works at the network level, including how devices resolve MAC addresses using ARP and send ICMP packets.

---

## 🛠️ Network Setup

We create a small LAN network:

| Device | IP Address | MAC Address    |
| ------ | ---------- | -------------- |
| PC1    | 10.0.0.1   | 0000.0000.1111 |
| PC2    | 10.0.0.2   | 0000.0000.2222 |
| PC3    | 10.0.0.3   | 0000.0000.3333 |
| Switch | —          | —              |

![](../Packet_Flow/images/img1.png)

**Initial Condition:**

* ARP tables on **all PCs are empty**.
* No MAC address information is known yet.


This is important because **inside a LAN, devices need the MAC address** to deliver frames, and only IP addresses are known to humans.

---

## 🔎 Step 1: Check the ARP Table Before Ping

On **PC1**, open the **Command Prompt** and type:

```bash
arp -a
```

📌 **Expected Output:**

![](../Packet_Flow/images/img2.png)

**Explanation:**

* ARP table stores **IP → MAC mappings**.
* Empty ARP table means PC1 does not yet know the MAC of any other device on the network.

---

## 📌 Step 2: Initiate a Ping from PC1 to PC2

On **PC1**, type:

```bash
ping 10.0.0.2
```

### **What happens inside PC1 (Step-by-step)**

1. **ICMP Echo Request is created** at the **Network Layer (Layer 3)**:

   * **ICMP Type:** 8 (Echo Request)
   * **ICMP Code:** 0

2. **IP Header is added** to the ICMP packet (encapsulation inside an IP packet):

   * **Source IP:** 10.0.0.1
   * **Destination IP:** 10.0.0.2
   * **Protocol Number:** 1 (indicates ICMP)

3. To send this **IP packet** over the physical network, it needs a **Data Link Layer frame (Ethernet frame)**:

   * **Source MAC:** 0000.0000.1111
   * **Destination MAC:** ❓ (unknown yet)

4. PC1 **checks its ARP table** for 10.0.0.2 → Not found.

5. The **IP packet (with ICMP inside)** **cannot be sent yet** → It is **put on hold**.

6. **Now ARP protocol takes over** to resolve the destination MAC address, so the packet can be sent.

---

## 📡 Step 3: PC1 Sends ARP Request (Broadcast)

Since PC1 does not know PC2's MAC:

* **ARP builds a Request packet:**

  * **Sender IP:** 10.0.0.1
  * **Sender MAC:** 0000.0000.1111
  * **Target IP:** 10.0.0.2
  * **Target MAC:** 0000.0000.0000 (unknown)
  * **ARP OpCode:** 1 (Request)

* **Ethernet Header for Broadcast:**

  * **Source MAC:** 0000.0000.1111
  * **Destination MAC:** FFFF.FFFF.FFFF (**Broadcast**)

📌 **Broadcast meaning:**

* Every device in the LAN receives this frame.

* PC1 is asking:

  > “Who has IP 10.0.0.2? Please tell me your MAC address.”

* **Switch forwards** this broadcast to all connected devices (PC2 and PC3).

![](../Packet_Flow/images/img3.png)

---

## 📬 Step 4: PC2 Sends ARP Reply (Unicast)

* **PC3 receives** the ARP Request → Target IP ≠ 10.0.0.3 → **ignores it**.
* **PC2 receives** the ARP Request → Target IP = 10.0.0.2 → **processes it**.

### **Actions by PC2:**

1. PC2 updates its own ARP table with PC1 info:

   ```
   10.0.0.1 → 0000.0000.1111
   ```
   ![](../Packet_Flow/images/img4.png)

2. PC2 creates **ARP Reply packet**:

   * **Sender IP:** 10.0.0.2
   * **Sender MAC:** 0000.0000.2222
   * **Target IP:** 10.0.0.1
   * **Target MAC:** 0000.0000.1111
   * **ARP OpCode:** 2 (Reply)

3. **Ethernet Header** for Unicast:

   * Source MAC: 0000.0000.2222
   * Destination MAC: 0000.0000.1111

4. PC2 sends ARP Reply **directly to PC1** (Unicast).

---

## 🗂️ Step 5: PC1 Updates ARP Table

PC1 receives ARP Reply → Updates its ARP table:

```bash
arp -a
```

📌 **Expected Output:**

```
Interface: 10.0.0.1 --- 0x1
  Internet Address      Physical Address      Type
  10.0.0.2             0000.0000.2222       dynamic
```

![](../Packet_Flow/images/img5.png)

* Now PC1 knows **MAC of PC2**.
* The ICMP packet that was on hold can now be **sent successfully**.

---

## 📤 Step 6: ICMP Echo Request Sent

PC1 attaches the **correct Ethernet header**:

* Source MAC: 0000.0000.1111
* Destination MAC: 0000.0000.2222

The frame is sent over the **physical medium** to the Switch → Switch forwards to PC2.

---

## 📥 Step 7: PC2 Receives Echo Request

At PC2:

1. Checks **Destination MAC** → Matches 0000.0000.2222 → Accepts frame.
2. Strips **Ethernet header**.
3. Passes packet to **IP Layer** → Destination IP = 10.0.0.2 → Accepts packet.
4. Passes packet to **ICMP protocol** → Recognizes **Echo Request**.

   ![](../Packet_Flow/images/img6.png)

PC2 now prepares an **ICMP Echo Reply**.

---

## 📤 Step 8: ICMP Echo Reply Sent

PC2 builds **Echo Reply packet**:

* **ICMP Type:** 0 (Echo Reply)
* **ICMP Code:** 0

Swaps headers:

* **IP Header:**

  * Source IP: 10.0.0.2
  * Destination IP: 10.0.0.1

* **Ethernet Header:**

  * Source MAC: 0000.0000.2222
  * Destination MAC: 0000.0000.1111

* Sent **Unicast** back to PC1.

---

## 📥 Step 9: PC1 Receives Echo Reply

PC1:

1. Checks **Destination MAC** → Matches 0000.0000.1111 → Accepts frame.
2. Strips Ethernet + IP headers.
3. ICMP recognizes **Echo Reply**.

📌 **Output on Command Prompt:**

```
Reply from 10.0.0.2: bytes=32 time<1ms TTL=128
```

   ![](../Packet_Flow/images/img7.png)

✅ Ping successful → Connectivity confirmed.

---

## 🔄 Step 10: Verify ARP Table After Ping

```bash
arp -a
```

📌 **Output:**

```
Internet Address      Physical Address      Type
10.0.0.2             0000.0000.2222       dynamic
```

* Confirms **ARP cache stores MAC info** → Next ping will **not trigger ARP**.

---

## 📝 Key Learnings

1. **Ping = ICMP**, but ICMP cannot work without MAC addresses.
2. **ARP runs first** to resolve MAC from IP.
3. **First ping may be slower** → ARP resolution happens.
4. **Switch forwards frames**, but ARP + ICMP happens at PC layers.
5. ARP uses **broadcast**, ICMP uses **unicast** after MAC is known.

---

## ⚡ Commands Used in Lab

| Purpose                       | Command         |
| ----------------------------- | --------------- |
| Check ARP table (before ping) | `arp -a`        |
| Test connectivity             | `ping 10.0.0.2` |
| Check ARP table (after ping)  | `arp -a`        |

---

## 📊 Flow Diagram (Text Summary)

```text
PC1 (10.0.0.1 | 0000.0000.1111) 
     │
     │  ARP Request (Broadcast: Who has 10.0.0.2?)
     ▼
 Switch ─────────► PC2 + PC3
                    │
                    │ ARP Reply (Unicast: 10.0.0.2 → 0000.0000.2222)
                    ▼
                  PC1 updates ARP table

Once ARP is resolved:
PC1 ── ICMP Echo Request ──► PC2
PC2 ── ICMP Echo Reply ────► PC1
```

---

✅ **Conclusion:**

* A simple `ping` triggers **ARP + ICMP protocols** working together.
* This shows **how a computer finds MAC addresses and communicates in a LAN**.
* After first ping, the ARP table stores MAC → Subsequent pings are faster.

---

