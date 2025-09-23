# 📘 Routing Interview Qs: Routing & Router Configuration

These are important interview questions related to routers and routing.

---

## 🔹 Default Gateway

**Q1. What is a default gateway?**

**Ans.** A default gateway is a device (usually a router) that allows devices in a local network to send packets to devices in other networks, including the internet. It acts as the exit point for any traffic destined outside the local subnet.

**Q2. Why is a default gateway needed?**

**Ans.** A default gateway is needed because devices can only directly communicate with others in the same network. To reach devices in other networks, packets must go through the default gateway, which knows how to forward them correctly.

---

## 🔹 Router Features

**Q3. Why does a router forward packets from one network to another?**

**Ans.** A router forwards packets between networks because the **routing feature is enabled by default**. This feature allows the router to read the destination IP address and decide the best path for the packet.

---

## 🔹 Troubleshooting

**Q4. What command do you use to check the routing table?**

**Ans.** To check the routing table, use:

* On Cisco routers: `show ip route`

**Q5. If a router interface's status shows as "up" but its line protocol is "down," what is the problem?**

**Ans.** This indicates a **Layer 2 problem**. The interface is physically working (status "up"), but the data link layer is not operational. Possible reasons include:

* Incorrect encapsulation (e.g., mismatch between PPP and HDLC).
* Missing clock rate on a DCE serial interface.
* Cable issues or disconnected link.

---


