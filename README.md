# 🌐 OSPF DR/BDR Election, DROTHER Relationships & Failover Behavior

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![OSPF](https://img.shields.io/badge/Protocol-OSPF-teal?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA-blue?style=for-the-badge)
![Topic](https://img.shields.io/badge/Focus-DR%2FBDR%20Election-purple?style=for-the-badge)

> A deep-dive Cisco Packet Tracer lab covering OSPF's **DR/BDR election** on a multi-access broadcast segment — including live election order, DROTHER adjacency behavior, BDR failover, and a full topology reload that proves election is timing-based, not Router-ID-based.

---

## 📖 Overview

On broadcast networks (like Ethernet segments with multiple routers), OSPF elects a **Designated Router (DR)** and **Backup Designated Router (BDR)** to reduce the number of adjacencies and the amount of link-state flooding required. This lab connects four routers to a single switch on one subnet and walks through the entire election lifecycle in real time — who becomes DR, who becomes BDR, why the rest become DROTHER, how DROTHER relationships differ from DR/BDR relationships, what happens when the BDR fails, and what happens when the whole topology is reloaded from scratch.

**Goals of this lab:**
- Observe live DR/BDR election as routers join a multi-access segment one at a time
- Prove that **Router ID does not determine the winner** once DR/BDR positions are filled (no preemption)
- Verify the difference between **DROTHER-to-DROTHER (2-WAY)** and **DROTHER-to-DR/BDR (FULL)** adjacency states
- Simulate a BDR failure and observe **BDR failover** behavior
- Fully reload the topology and observe a **completely different** election outcome

---

## 🗺️ Network Topology

![Network topology](images/topology.png)

```
   L0 10.1.1.1        L0 20.1.1.1        L0 30.1.1.1        L0 40.1.1.1
        │                   │                   │                   │
     [  R1  ]            [  R2  ]            [  R3  ]            [  R4  ]
      2911                2911                2911                2911
   Gi0/0: .1               Gi0/0: .2           Gi0/0: .3           Gi0/0: .4
        └───────────────────┴────────[ Switch0 ]───┴───────────────────┘

All four routers share a single broadcast segment: 192.168.1.0/24
Routing Protocol: OSPF Area 0 — single multi-access network
```

| Device | Loopback (Router ID) | Gi0/0 IP     | Election Result (initial) |
|--------|--------------------------|----------------|------------------------------|
| R1     | 10.1.1.1                 | 192.168.1.1    | **DR** (first online)        |
| R2     | 20.1.1.1                 | 192.168.1.2    | DROTHER                      |
| R3     | 30.1.1.1                 | 192.168.1.3    | **BDR** (second online)      |
| R4     | 40.1.1.1                 | 192.168.1.4    | DROTHER                      |

---

## 🔍 Verification & Test Sequence

### 1️⃣ R1 comes online alone — becomes DR with no competition
```
R1#show ip ospf interface
GigabitEthernet0/0 is up, line protocol is up
  State DR, Priority 1
  Designated Router (ID) 10.1.1.1, Interface address 192.168.1.1
  No backup designated router on this network
```
> With no other routers on the segment yet, R1 becomes DR by default. There's no BDR because the 40-second wait timer for a backup hasn't found a second router yet.

### 2️⃣ R3 joins next — becomes BDR (not because of Router ID, but timing)
```
R3#show ip ospf interface
  State BDR, Priority 1
  Designated Router (ID) 10.1.1.1, Interface address 192.168.1.1
  Backup Designated Router (ID) 30.1.1.1, Interface address 192.168.1.3
```
> **Key finding:** R3's Router ID (`30.1.1.1`) is actually the **highest** of all four routers in this topology — yet it only became BDR, not DR, because R1 was already established as DR. **DR/BDR election is driven by arrival order during the election window, not by comparing Router IDs after the fact.**

### 3️⃣ R2 and R4 join last — both become DROTHER (no preemption)
```
R2#show ip ospf interface
  State DROTHER
  Designated Router (ID) 10.1.1.1
  Backup Designated Router (ID) 30.1.1.1

R4#show ip ospf interface
  State DROTHER
  Designated Router (ID) 10.1.1.1
  Backup Designated Router (ID) 30.1.1.1
```
> Both R2 and R4 arrived after DR and BDR were already elected. **OSPF does not preempt** — even though these routers might have higher priority or Router ID, they cannot displace an already-elected DR or BDR. They settle as DROTHER (any router that is neither DR nor BDR).

### 4️⃣ The critical distinction — 2-WAY vs FULL adjacency
```
R2#show ip ospf neighbor
Neighbor ID     Pri   State           Address        Interface
10.1.1.1        1     FULL/DR         192.168.1.1    GigabitEthernet0/0
30.1.1.1        1     FULL/BDR        192.168.1.3    GigabitEthernet0/0
40.1.1.1        1     2WAY/DROTHER    192.168.1.4    GigabitEthernet0/0
```
```
R4#show ip ospf neighbor
Neighbor ID     Pri   State           Address        Interface
30.1.1.1        1     FULL/BDR        192.168.1.3    GigabitEthernet0/0
20.1.1.1        1     2WAY/DROTHER    192.168.1.2    GigabitEthernet0/0
10.1.1.1        1     FULL/DR         192.168.1.1    GigabitEthernet0/0
```
> **This is the core mechanism of the DR/BDR optimization:**
> - **DROTHER ↔ DROTHER** (R2 ↔ R4): stays at **2-WAY** — they acknowledge each other as neighbors but never exchange full link-state databases with each other.
> - **DROTHER ↔ DR** and **DROTHER ↔ BDR**: reach **FULL** — every DROTHER fully synchronizes its database with both the DR and BDR only.
>
> This cuts the number of full adjacencies on an *n*-router broadcast segment from `n(n-1)/2` (full mesh) down to roughly `2(n-1)` (everyone syncs only with DR and BDR) — a major reduction in flooding overhead as the segment grows.

### 5️⃣ Simulating a BDR failure — BDR failover in action
```
01:58:51: %OSPF-5-ADJCHG: Process 1, Nbr 30.1.1.1 on GigabitEthernet0/0 from FULL to DOWN, Neighbor Down: Dead timer expired
01:58:51: %OSPF-5-ADJCHG: Process 1, Nbr 30.1.1.1 on GigabitEthernet0/0 from FULL to DOWN, Neighbor Down: Interface down or detached
01:58:51: %OSPF-5-ADJCHG: Process 1, Nbr 40.1.1.1 on GigabitEthernet0/0 from LOADING to FULL, Loading Done
```
```
R2#show ip ospf neighbor
Neighbor ID     Pri   State       Address        Interface
10.1.1.1        1     FULL/DR     192.168.1.1    GigabitEthernet0/0
40.1.1.1        1     FULL/BDR    192.168.1.4    GigabitEthernet0/0
```
> **Confirmed:** When R3 (the BDR) went down, R4 — previously a DROTHER — was automatically promoted to fill the vacant **BDR** role, and immediately formed a FULL adjacency with the remaining routers. **Critically, the DR (R1) was completely unaffected** — DR and BDR failover independently, and a DR failure (not tested here, but standard OSPF behavior) would instead promote the *current BDR* to DR, followed by a new BDR election among the remaining DROTHERs.

### 6️⃣ The final proof — a full topology reload changes everything
```
R1(config)#interface gigabitEthernet 0/0
R1(config-if)#no ip ospf priority
```
```
[Full topology reload performed]
```
```
R1#show ip ospf interface
GigabitEthernet0/0 is up, line protocol is up
  State DROTHER
  Designated Router (ID) 40.1.1.1, Interface address 192.168.1.4
  Backup Designated Router (ID) 30.1.1.1, Interface address 192.168.1.3
```
> **This is the definitive proof of the lab.** After reloading the *entire* topology, the election ran again from scratch — and the outcome completely changed:
> - **R4** — previously a DROTHER — is now the **DR**.
> - **R3** is BDR again (consistent — it tends to come online early).
> - **R1** — the *original* DR — is now just a **DROTHER**.
>
> Since all interface priorities were equal (default `1`), the only variable that changed the outcome was **which router's interface became active and sent its first Hello packet first** during the new boot sequence. This conclusively demonstrates that OSPF DR/BDR election is an **arrival-order race**, not a fixed, Router-ID-based hierarchy.

---

## 📊 Election Summary — Round 1 vs Round 2 (After Reload)

| Role      | Round 1 (original boot order) | Round 2 (after full reload) |
|-----------|----------------------------------|----------------------------------|
| DR        | R1 (10.1.1.1)                    | **R4 (40.1.1.1)**                |
| BDR       | R3 (30.1.1.1)                    | R3 (30.1.1.1)                    |
| DROTHER   | R2, R4                           | R1, R2                           |

---

## 🎯 Key Learnings

- On a multi-access (broadcast) OSPF segment, exactly one **DR** and one **BDR** are elected to minimize the number of full adjacencies and reduce LSA flooding overhead.
- **Election order is determined by arrival timing** (who sends the first Hello and completes the election window first) — **not** by Router ID, and not by priority when all priorities are equal.
- **OSPF never preempts** an already-elected DR or BDR — a router with a technically "better" Router ID joining later will still become a DROTHER if the DR/BDR slots are already filled.
- **DROTHER-to-DROTHER** adjacencies stay at **2-WAY** — they never fully synchronize link-state databases with each other, only acknowledge each other as neighbors.
- **DROTHER-to-DR** and **DROTHER-to-BDR** adjacencies reach **FULL** — every router on the segment fully synchronizes only through the DR and BDR, which is exactly how OSPF keeps flooding overhead manageable as a broadcast segment grows.
- **BDR failover is automatic**: if the BDR fails, a DROTHER is promoted to the vacant BDR role through a new mini-election, while the DR itself is unaffected.
- A **full topology reload resets the entire election** — since the outcome depends on real-time arrival order, rebooting all routers together can (and did, in this lab) produce a completely different DR/BDR pair than before.

---

## ✅ Outcomes

- Built and fully documented a live, 4-router OSPF DR/BDR election on a single broadcast segment
- Proved that election outcome depends on arrival timing, not Router ID, through direct observation
- Verified the 2-WAY vs FULL adjacency distinction that defines DROTHER relationships
- Simulated and confirmed BDR failover behavior in a live topology
- Conclusively demonstrated election non-determinism across reloads with real before/after evidence
- Built the most comprehensive OSPF fundamentals lab yet in this series — an excellent reference for anyone learning multi-access OSPF behavior

---

## 🛠️ Tools Used

- Cisco Packet Tracer
- Cisco IOS (OSPF, Loopback Interfaces)
- `show ip ospf interface`, `show ip ospf neighbor`, `ip ospf priority`

---

## 📸 Screenshots

**R1 OSPF interface**

![R1 OSPF interface](images/01-r1-ospf-interface.png)

**R3 OSPF interface**

![R3 OSPF interface](images/02-r3-ospf-interface.png)

**R2 OSPF interface**

![R2 OSPF interface](images/03-r2-ospf-interface.png)

**R4 OSPF interface**

![R4 OSPF interface](images/04-r4-ospf-interface.png)

**R1 OSPF neighbor**

![R1 OSPF neighbor](images/05-r1-ospf-neighbor.png)

**R2 OSPF neighbor**

![R2 OSPF neighbor](images/06-r2-ospf-neighbor.png)

**R3 OSPF neighbor**

![R3 OSPF neighbor](images/07-r3-ospf-neighbor.png)

**R4 OSPF neighbor**

![R4 OSPF neighbor](images/08-r4-ospf-neighbor.png)

**R2 OSPF neighbor**

![R2 OSPF neighbor](images/09-r2-ospf-neighbor.png)

**R1 OSPF interface**

![R1 OSPF interface](images/10-r1-ospf-interface.png)

**R1 OSPF interface**

![R1 OSPF interface](images/11-r1-ospf-interface.png)

---

## 👤 Author

**Maaz Khan**
CCNA Certified | Network & NOC Engineer
📍 Lower Dir, KPK, Pakistan
🔗 [LinkedIn](https://www.linkedin.com/in/maazkhanms) · [GitHub](https://github.com/maazkhanms)

---

⭐ If you found this lab useful, consider starring the repo — more RIP, OSPF, EIGRP, IPv6, and routing-fundamentals labs coming in this series!
