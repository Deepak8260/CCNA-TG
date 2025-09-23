# 📘 Networking Practical Notes: Router Configuration & Packet Flow

These notes explain the lab setup, step-by-step router configuration, PC setup, and the concept of routing with detailed descriptions.

---

## 📝 Lab Setup & Router Access

**1. Lab Topology:**

* The lab consists of **two separate networks (Network A and Network B)** connected by a router. Each network has PCs connected through a switch.
* **Network A:** IP range `10.1.1.0/24`

  * Example PC IP: `10.1.1.10`
* **Network B:** IP range `10.2.2.0/24`

  * Example PC IP: `10.2.2.10`
* Router Interfaces:

  * `GigabitEthernet 0/0` → connects to Network A, IP `10.1.1.1`
  * `GigabitEthernet 0/1` → connects to Network B, IP `10.2.2.1`

  ![image](../Normal_Routing/images/1.png)

> **Why this setup?**
> This setup demonstrates how a router connects two different networks and allows communication between devices in separate subnets.

**2. Accessing the Router:**

* Click on the router in Packet Tracer.
* Go to the **CLI (Command Line Interface)** tab.
* When prompted:

  ```
  Would you like to enter the initial configuration dialog? [yes/no]:
  ```

  type **`no`**.
* This allows us to configure the router manually, giving complete control over the interface and IP settings.

---

## 💻 Router CLI Modes

Routers have different command-line modes, each with specific purposes:

1. **User EXEC Mode (`Router>`):**

   * This is the first mode you see.
     ![image](../Normal_Routing/images/2.png)

   * Provides **limited commands** like viewing basic information.
     ![image](../Normal_Routing/images/8.png)

   * Navigate here by typing `disable` or `exit` from higher modes.
     

2. **Privileged EXEC Mode (`Router#`):**

   * Gives access to **more powerful commands**, including viewing detailed configurations and saving changes.
   * Enter this mode by typing `enable`.
   * Exit by typing `disable` or `exit`.

   ![image](../Normal_Routing/images/3.png)
   ![image](../Normal_Routing/images/4.png)

3. **Global Configuration Mode (`Router(config)#`):**

   * Used for **major configuration tasks**, such as setting IP addresses, enabling routing, or modifying protocols.
   * Access by typing: `configure terminal`.

   ![image](../Normal_Routing/images/5.png)

4. **Interface Configuration Mode (`Router(config-if)#`):**

   * Used to configure **individual interfaces or ports** on the router.
   * Access by typing: `interface [interface-name]` (e.g., `interface g0/0`).

   ![image](../Normal_Routing/images/6.png)

> **Why these modes matter:** Each mode restricts or allows certain commands, ensuring you don’t accidentally change important settings without intention.

---

## ⚙️ Router Configuration Steps

### 1. Configure Router Interfaces

**Step 1: Enter Global Configuration Mode**

```bash
Router# configure terminal
```

**Explanation:**

* This command switches the router from **Privileged EXEC Mode** to **Global Configuration Mode**.
* **Why:** Global Configuration Mode allows you to make major changes to the router, such as setting IP addresses or enabling routing features.

---

**Step 2: Configure the first interface (Network A)**

```bash
Router(config)# interface g0/0
Router(config-if)# ip address 10.1.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
```
**Explanation of each command:**

* `interface g0/0` → Selects the specific interface to configure.
* `ip address 10.1.1.1 255.255.255.0` → Assigns an IP address and subnet mask.
* `no shutdown` → Activates the interface.

  * **Visual cue in Packet Tracer:** Before using `no shutdown`, the interface has a **red mark** (indicating it’s administratively down).
  * After `no shutdown`, the mark turns **green**, showing the interface is active and ready to send/receive data.
* `exit` → Leaves interface configuration mode and returns to Global Configuration Mode.

**Why this is done:**

* Configuring IP addresses allows the router to communicate with devices in that network.
* Activating the interface ensures it can send and receive packets.

---

**Step 3: Configure the second interface (Network B)**

```bash
Router(config)# interface g0/1
Router(config-if)# ip address 10.2.2.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
```

**Explanation:**

* Same steps as the first interface, but for Network B.
* This allows the router to communicate with devices in the second network.
* **Packet Tracer visual:** The red mark for the second interface will also turn green after `no shutdown`.

---

### 2. Save Configuration

**Step 1: Return to Privileged EXEC Mode**

```bash
Router(config-if)# exit
```

**Explanation:**

* `exit` switches you back to **Privileged EXEC Mode**.
* **Why:** Commands like saving the configuration require this mode.

**Step 2: Save the running configuration**

```bash
Router# write
```

**Explanation:**

* Saves all current changes (running configuration) to **startup configuration** in memory.
* **Why:** Ensures configuration persists even after the router restarts.

---

### 3. Verify Configuration

**Step: Check interface IPs and status**

```bash
Router# show ip interface brief
```

![image](../Normal_Routing/images/7.png)

**Explanation:**

* Displays all router interfaces with their IP addresses, interface status, and line protocol status.

**How to interpret results:**

* **Unassigned:** No IP address configured.
* **Administrative Down:** Interface is shut down.
* **Up/Up:** Interface is active and ready to forward packets.

**Why verification matters:**

* Confirms that router interfaces are correctly configured and physically ready to communicate.
* Helps troubleshoot issues before testing network connectivity.

---

## 🌐 PC Configuration & Packet Flow

**1. Configure PC IPs:**

* On PC1:

  * IP: `10.1.1.10`
  * Subnet Mask: `255.255.255.0`
  * Default Gateway: leave empty for now
* On PC2:

  * IP: `10.2.2.10`
  * Subnet Mask: `255.255.255.0`
  * Default Gateway: leave empty

**2. Test Communication Without Gateway:**

* Ping from PC1 to PC2 (`ping 10.2.2.10`).
* Result: **Fails ("Request timed out")**.
* **Explanation:**

  * The PC checks whether the destination IP is in the same network.
  * Since PC2 is on a different subnet, PC1 needs a **default gateway** to forward the packet.
  * No gateway is set → packet is dropped locally.

**3. Set Default Gateway:**

* PC1 → Default Gateway: `10.1.1.1`
* PC2 → Default Gateway: `10.2.2.1`
* This ensures that packets destined for other networks are sent to the router.

**4. Test Communication With Gateway (Routing in Action):**

* Ping from PC1 to PC2.
* **Packet Flow Explained:**

  1. PC1 sees destination is on a different network → sends packet to default gateway (`10.1.1.1`).
  2. Router receives the packet, checks destination IP (`10.2.2.10`).
  3. Router looks up the routing table → finds network `10.2.2.0/24` is directly connected to `g0/1`.
  4. Router forwards the packet through the correct interface → reaches PC2.
  5. PC2 responds → reply travels back through the router → reaches PC1.
* **Result:** Ping **succeeds**.
* **Concept:** This demonstrates how routing allows devices in separate networks to communicate.

---

## ⚠️ Demonstrating the Routing Feature

**1. Disable Routing:**

```bash
Router(config)# no ip routing
```

* Effect: 

  * Disables the router’s routing capability.

  * Clears all entries from the **routing table**, except directly connected networks.
  
  * The router will not forward packets between networks.

**2. Test Ping:**

* Ping from PC1 to PC2 → **Fails**, even though the router is physically connected.
* **Explanation:** Physical connection alone does not allow communication; routing must be enabled.

**3. Re-enable Routing:**

```bash
Router(config)# ip routing
```

**4. Test Ping Again:**

* Ping now **succeeds**.
* **Conclusion:** Routing is a **deliberate process** on a router, enabling communication between different networks.
* **Key Point:** A router is more than a switch; it **intelligently forwards packets based on IP addresses**.

---

✅ **Takeaway:**

* A router requires proper interface configuration and enabled routing to forward packets between networks.
* Default gateways on PCs are essential for sending packets outside the local subnet.
* Routing is a **software feature** that can be turned on or off to control packet forwarding.

---

