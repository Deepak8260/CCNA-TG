# 📘 Packet Flow Interview Questions: ICMP & ARP

These are some of the most frequently asked networking interview questions, mainly focused on **ICMP (Ping)** and **ARP**.

---

## 🔹 ICMP (Ping)

**Q1. What is the protocol number for ICMP in the IP Header?**

**Ans.** The protocol number for ICMP is **1**. This number is placed in the IP header to identify that the payload contains ICMP data.

**Q2. What are the Type and Code values for an ICMP Echo Request packet?**

**Ans.** For an Echo Request (used in ping), the values are:

* **Type = 8**
* **Code = 0**

**Q3. What are the Type and Code values for an ICMP Echo Reply packet?**

**Ans.** For an Echo Reply (the response to a ping), the values are:

* **Type = 0**
* **Code = 0**

---

## 🔹 ARP (Address Resolution Protocol)

**Q4. What is the destination MAC address in an ARP Request packet (inside ARP payload)?**

**Ans.** The destination MAC address field in an ARP Request contains all zeros: **00:00:00:00:00:00**. This is because the sender does not yet know the MAC address of the target device.

**Q5. How does a system identify whether an ARP packet is a Request or a Reply?**

**Ans.** By checking the **OpCode field** in the ARP packet:

* **1 = Request**
* **2 = Reply**

**Q6. What is the Layer 2 (Ethernet) broadcast address used in ARP Requests?**

**Ans.** The Layer 2 broadcast address is **FF\:FF\:FF\:FF\:FF\:FF**. This ensures the ARP Request is received by all devices in the local network.

---

## 🔹 General Networking Concepts

**Q7. How long does an ARP entry stay in the ARP table on a Windows system?**

**Ans.** On Windows, an ARP entry typically remains in the ARP cache for around **4 hours**. However, the exact time may vary depending on the operating system and settings.

**Q8. By default, how many packets are sent when you run the `ping` command?**

**Ans.** By default, the `ping` command sends **4 ICMP Echo Request packets** and waits for the replies.

---


