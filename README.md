# Network-Fundamentals-and-building-network-8
# Q1.<p>Build 'hospital_vlans_routes.pkt' for a fictional hospital, Lifeline Multispeciality Hospital. Main building: 2960 SW-MAIN with OPD-PC1, OPD-PC2 on Fa0/1-2, BILL-PC1, BILL-PC2 on Fa0/3-4, and 2911 R-MAIN from Gi0/0 to Fa0/24. Lab building: 2960 SW-LAB with LAB-PC1, LAB-PC2 on Fa0/1-2 and 2911 R-LAB from Gi0/0 to Fa0/24. Cross-over cable between the routers' Gi0/1. Set OPD PCs 192.168.10.11-.12, BILL PCs 192.168.20.11-.12, LAB PCs 192.168.30.11-.12, /24; gateway .1 for OPD and LAB.</p>
Ans.> # Lifeline Multispeciality Hospital – VLANs and Inter-Router Routing

## Project File
`hospital_vlans_routes.pkt`

## 1. Objective

To design and configure a network for a fictional hospital named **Lifeline Multispeciality Hospital** using Cisco Packet Tracer.

The network consists of two buildings:
- Main Building: OPD and Billing departments.
- Lab Building: Laboratory department.

The objective is to configure VLANs, router interfaces, trunking, IP addressing and static routing so that all departments can communicate with each other.

## 2. Network Devices

| Device | Model | Quantity |
|---|---|---:|
| Main Building Switch | Cisco 2960 | 1 |
| Lab Building Switch | Cisco 2960 | 1 |
| Main Router | Cisco 2911 | 1 |
| Lab Router | Cisco 2911 | 1 |
| OPD PCs | PC | 2 |
| Billing PCs | PC | 2 |
| Lab PCs | PC | 2 |

## 3. Network Topology and Connections

### Main Building

**SW-MAIN – Cisco 2960**

| Device | Switch Port |
|---|---|
| OPD-PC1 | Fa0/1 |
| OPD-PC2 | Fa0/2 |
| BILL-PC1 | Fa0/3 |
| BILL-PC2 | Fa0/4 |
| R-MAIN Gi0/0 | Fa0/24 |

### Lab Building

**SW-LAB – Cisco 2960**

| Device | Switch Port |
|---|---|
| LAB-PC1 | Fa0/1 |
| LAB-PC2 | Fa0/2 |
| R-LAB Gi0/0 | Fa0/24 |

### Router Connection

Connect R-MAIN Gi0/1 to R-LAB Gi0/1 using a copper crossover cable.

## 4. IP Addressing Scheme

Subnet mask for all PCs: `255.255.255.0`

| PC Name | IP Address | Default Gateway |
|---|---|---|
| OPD-PC1 | 192.168.10.11 | 192.168.10.1 |
| OPD-PC2 | 192.168.10.12 | 192.168.10.1 |
| BILL-PC1 | 192.168.20.11 | 192.168.20.1 |
| BILL-PC2 | 192.168.20.12 | 192.168.20.1 |
| LAB-PC1 | 192.168.30.11 | 192.168.30.1 |
| LAB-PC2 | 192.168.30.12 | 192.168.30.1 |

## 5. VLAN Configuration

Two VLANs are configured on the main building switch.

| VLAN ID | VLAN Name | Department |
|---|---|---|
| 10 | OPD | Outpatient Department |
| 20 | BILLING | Billing Department |

The laboratory network uses its own IP subnet connected directly to the lab router.

### SW-MAIN Configuration

```cisco
enable
configure terminal
hostname SW-MAIN

vlan 10
name OPD
exit

vlan 20
name BILLING
exit

interface range fa0/1-2
switchport mode access
switchport access vlan 10
exit

interface range fa0/3-4
switchport mode access
switchport access vlan 20
exit

interface fa0/24
switchport mode trunk
exit

end
write memory
```

## 6. Main Router Configuration

Router R-MAIN is configured using router-on-a-stick technology to provide gateways for the OPD and Billing VLANs.

```cisco
enable
configure terminal
hostname R-MAIN

interface gigabitEthernet 0/0
no shutdown
exit

interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit

interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit

interface gigabitEthernet 0/1
ip address 10.0.0.1 255.255.255.252
no shutdown
exit

ip route 192.168.30.0 255.255.255.0 10.0.0.2

end
write memory
```

## 7. Lab Router Configuration

Router R-LAB provides connectivity to the laboratory network and communicates with the main router through the inter-router link.

```cisco
enable
configure terminal
hostname R-LAB

interface gigabitEthernet 0/0
ip address 192.168.30.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 10.0.0.2 255.255.255.252
no shutdown
exit

ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 192.168.20.0 255.255.255.0 10.0.0.1

end
write memory
```

## 8. Lab Switch Configuration

```cisco
enable
configure terminal
hostname SW-LAB

interface range fa0/1-2
switchport mode access
exit

end
write memory
```

## 9. PC Configuration

Each PC is configured through Desktop → IP Configuration in Cisco Packet Tracer.

The following settings are applied:
- IP address: As specified in the IP addressing table.
- Subnet mask: 255.255.255.0.
- Default gateway: As specified in the IP addressing table.

## 10. Network Verification Commands

The following commands are used to verify the network configuration.

### On SW-MAIN

```cisco
show vlan brief
show interfaces trunk
```

### On R-MAIN and R-LAB

```cisco
show ip interface brief
show ip route
```

### Ping Testing

The following connectivity tests are performed from the PC command prompt.

| Test | Source | Destination | Expected Result |
|---|---|---|---|
| 1 | OPD-PC1 | 192.168.10.12 | Successful |
| 2 | OPD-PC1 | 192.168.20.11 | Successful |
| 3 | OPD-PC1 | 192.168.30.11 | Successful |
| 4 | BILL-PC1 | 192.168.30.12 | Successful |
| 5 | LAB-PC1 | 192.168.10.11 | Successful |
| 6 | LAB-PC1 | 192.168.20.11 | Successful |

**Note:** These are expected results based on the proposed configuration. Actual ping outputs must be captured after running the tests in Packet Tracer.

## 11. Expected Outcome

After successful configuration:

1. OPD computers communicate with each other through VLAN 10.
2. Billing computers communicate with each other through VLAN 20.
3. OPD and Billing departments communicate through router inter-VLAN routing.
4. The Main Building and Lab Building communicate through the two routers.
5. Static routes provide connectivity between the Main Building networks and the Laboratory network.

## 12. Conclusion

The Lifeline Multispeciality Hospital network demonstrates the implementation of VLANs, router-on-a-stick, trunk links and static routing using Cisco Packet Tracer.

The network separates the OPD and Billing departments into different VLANs while providing communication between the Main Building and Laboratory network through two routers.

This design provides organized departmental networking and connectivity between the hospital buildings.

## 13. Submission

**Project filename:** `hospital_vlans_routes.pkt`

**Software:** Cisco Packet Tracer

**Status:** Configuration and verification steps documented. The Packet Tracer project and actual connectivity test evidence must be saved after practical implementation.
# Q2.<p>Create VLAN 10 named OPD and VLAN 20 named BILLING on SW-MAIN, then assign Fa0/1, Fa0/2 and Fa0/24 to VLAN 10 and Fa0/3 and Fa0/4 to VLAN 20 as access ports. Hint: Check the result with `show vlan brief`; unassigned ports stay in VLAN 1. Constraint: Configure no trunk and no inter-VLAN routing; each VLAN stays a separate island.</p>
Ans.> # SW-MAIN VLAN Configuration – Lifeline Multispeciality Hospital

## 1. Objective

To create VLAN 10 named OPD and VLAN 20 named BILLING on the Cisco 2960 switch SW-MAIN and assign the specified switch ports as access ports.

No trunking or inter-VLAN routing is configured. Both VLANs remain separate network islands.

## 2. VLAN Details

| VLAN ID | VLAN Name | Assigned Ports |
|---|---|---|
| 10 | OPD | Fa0/1, Fa0/2, Fa0/24 |
| 20 | BILLING | Fa0/3, Fa0/4 |
| 1 | default | All remaining unassigned ports |

## 3. SW-MAIN Configuration

Enter the following commands in the SW-MAIN CLI:

```cisco
enable
configure terminal

vlan 10
name OPD
exit

vlan 20
name BILLING
exit

interface range fa0/1-2
switchport mode access
switchport access vlan 10
exit

interface fa0/24
switchport mode access
switchport access vlan 10
exit

interface range fa0/3-4
switchport mode access
switchport access vlan 20
exit

end
write memory
```

## 4. VLAN Verification

Run the following command to verify VLAN membership:

```cisco
show vlan brief
```

### Expected Output

| VLAN | Name | Status | Ports |
|---|---|---|---|
| 1 | default | active | All unassigned ports |
| 10 | OPD | active | Fa0/1, Fa0/2, Fa0/24 |
| 20 | BILLING | active | Fa0/3, Fa0/4 |

The remaining unassigned ports stay in the default VLAN 1.

## 5. Configuration Constraints

- VLAN 10 is assigned to the OPD department.
- VLAN 20 is assigned to the Billing department.
- All specified ports are configured as access ports.
- No trunk ports are configured.
- No router-on-a-stick configuration is used.
- No inter-VLAN routing is configured.
- VLAN 10 and VLAN 20 remain separate network islands.

## 6. Expected Result

The switch successfully separates OPD and Billing devices into two different VLANs. Devices in the same VLAN can communicate at Layer 2, provided their IP addressing is configured correctly.

Devices belonging to different VLANs cannot communicate with each other because inter-VLAN routing is not configured.

## 7. Conclusion

VLAN 10 (OPD) and VLAN 20 (BILLING) were created on SW-MAIN. The required ports were assigned as access ports, while all unassigned ports remained in VLAN 1.

No trunking or inter-VLAN routing was configured, maintaining complete separation between the two VLANs.
# Q3.<p>Configure R-MAIN with Gi0/0 192.168.10.1/24 and Gi0/1 10.0.0.1/30, R-LAB with Gi0/0 192.168.30.1/24 and Gi0/1 10.0.0.2/30, enable all four interfaces, and add one static route on each router so OPD-PC1 can ping LAB-PC1. Hint: Each router needs a route to the other side's LAN, or the reply is lost and the ping times out. Constraint: Use `ip route` static routes only; enable no routing protocol.</p>
Ans.> # Static Routing Configuration – Lifeline Multispeciality Hospital

## 1. Objective

To configure R-MAIN and R-LAB routers with the required IP addresses, enable all four interfaces, and establish communication between the OPD network and Laboratory network using static routes.

Only static routing using the `ip route` command is configured. No dynamic routing protocol is enabled.

## 2. IP Addressing Table

| Router | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R-MAIN | Gi0/0 | 192.168.10.1 | 255.255.255.0 |
| R-MAIN | Gi0/1 | 10.0.0.1 | 255.255.255.252 |
| R-LAB | Gi0/0 | 192.168.30.1 | 255.255.255.0 |
| R-LAB | Gi0/1 | 10.0.0.2 | 255.255.255.252 |

### PC Addressing

| PC | IP Address | Default Gateway |
|---|---|---|
| OPD-PC1 | 192.168.10.11 | 192.168.10.1 |
| LAB-PC1 | 192.168.30.11 | 192.168.30.1 |

## 3. R-MAIN Configuration

Enter the following commands in the R-MAIN CLI:

```cisco
enable
configure terminal

hostname R-MAIN

interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 10.0.0.1 255.255.255.252
no shutdown
exit

ip route 192.168.30.0 255.255.255.0 10.0.0.2

end
write memory
```

The static route directs traffic for the Laboratory network through R-LAB at 10.0.0.2.

## 4. R-LAB Configuration

Enter the following commands in the R-LAB CLI:

```cisco
enable
configure terminal

hostname R-LAB

interface gigabitEthernet 0/0
ip address 192.168.30.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 10.0.0.2 255.255.255.252
no shutdown
exit

ip route 192.168.10.0 255.255.255.0 10.0.0.1

end
write memory
```

The static route directs traffic for the OPD network through R-MAIN at 10.0.0.1.

## 5. Routing Explanation

The two routers are connected through the 10.0.0.0/30 network.

- R-MAIN uses 10.0.0.1.
- R-LAB uses 10.0.0.2.
- R-MAIN has a static route to 192.168.30.0/24.
- R-LAB has a static route to 192.168.10.0/24.

Both routers require static routes so that the request and reply packets can travel between the two LANs.

No RIP, OSPF, EIGRP or other dynamic routing protocol is configured.

## 6. Verification Commands

Run the following commands on both routers:

```cisco
show ip interface brief
show ip route
```

Expected verification:
- All four configured interfaces should show status `up` and protocol `up` when the cables and connected devices are working.
- R-MAIN should have a static route to 192.168.30.0/24.
- R-LAB should have a static route to 192.168.10.0/24.

## 7. Ping Connectivity Test

On OPD-PC1, open Desktop → Command Prompt and run:

```text
ping 192.168.30.11
```

Expected result: Successful replies from LAB-PC1 (192.168.30.11).

This confirms communication between the OPD and Laboratory networks through both routers.

**Note:** The successful ping is an expected result, not a recorded test output. The actual ping must be performed in Packet Tracer.

## 8. Conclusion

R-MAIN and R-LAB were configured with the required IP addresses and all four interfaces were enabled. Static routes were added on both routers to establish communication between the OPD and Laboratory networks.

The configuration uses static routing only, without enabling any dynamic routing protocol.
# Q4.<p>Finish by saving all four network devices with `copy running-config startup-config` and proving the lab: OPD-PC1 must ping LAB-PC1 and LAB-PC2, and BILL-PC1 must fail to ping OPD-PC1 and LAB-PC1. Paste the ping results, `show vlan brief` from SW-MAIN and `show ip route` from both routers into 'hospital_proof.txt', and submit it with the .pkt file.</p>
Ans.> # Lifeline Multispeciality Hospital – Network Proof Report

**Project File:** `hospital_vlans_routes.pkt`  
**Proof File:** `hospital_proof.txt`  
**Software:** Cisco Packet Tracer

## 1. Saving Network Device Configurations

The running configurations of all four network devices must be saved to startup configuration to preserve the settings.

### SW-MAIN

```cisco
enable
copy running-config startup-config
```

### SW-LAB

```cisco
enable
copy running-config startup-config
```

### R-MAIN

```cisco
enable
copy running-config startup-config
```

### R-LAB

```cisco
enable
copy running-config startup-config
```

## 2. OPD-PC1 Connectivity Tests

**Source:** OPD-PC1  
**IP Address:** 192.168.10.11  
**Default Gateway:** 192.168.10.1

### Test 1: Ping LAB-PC1

Command:

```text
ping 192.168.30.11
```

Expected Result: SUCCESS

**Actual Output:**

[Paste the actual ping output from OPD-PC1 here.]

### Test 2: Ping LAB-PC2

Command:

```text
ping 192.168.30.12
```

Expected Result: SUCCESS

**Actual Output:**

[Paste the actual ping output from OPD-PC1 here.]

## 3. BILL-PC1 Connectivity Tests

**Source:** BILL-PC1  
**IP Address:** 192.168.20.11

### Test 3: Ping OPD-PC1

Command:

```text
ping 192.168.10.11
```

Expected Result: FAILURE

Reason: BILL-PC1 belongs to VLAN 20, while OPD-PC1 belongs to VLAN 10. No inter-VLAN routing is configured.

**Actual Output:**

[Paste the actual failed ping output from BILL-PC1 here.]

### Test 4: Ping LAB-PC1

Command:

```text
ping 192.168.30.11
```

Expected Result: FAILURE

Reason: BILL-PC1 belongs to VLAN 20, and no routing is configured to provide connectivity from the Billing VLAN to the Laboratory network.

**Actual Output:**

[Paste the actual failed ping output from BILL-PC1 here.]

## 4. SW-MAIN VLAN Verification

Run the following command on SW-MAIN:

```cisco
show vlan brief
```

Expected VLAN membership:

| VLAN ID | VLAN Name | Assigned Ports |
|---|---|---|
| 1 | default | All unassigned ports |
| 10 | OPD | Fa0/1, Fa0/2, Fa0/24 |
| 20 | BILLING | Fa0/3, Fa0/4 |

**Actual Command Output:**

[Paste the actual show vlan brief output here.]

## 5. R-MAIN Routing Table Verification

Run the following command on R-MAIN:

```cisco
show ip route
```

Expected routing information:
- Connected OPD network: 192.168.10.0/24
- Connected inter-router network: 10.0.0.0/30
- Static route to Laboratory network: 192.168.30.0/24 via 10.0.0.2

**Actual Command Output:**

[Paste the actual show ip route output from R-MAIN here.]

## 6. R-LAB Routing Table Verification

Run the following command on R-LAB:

```cisco
show ip route
```

Expected routing information:
- Connected Laboratory network: 192.168.30.0/24
- Connected inter-router network: 10.0.0.0/30
- Static route to OPD network: 192.168.10.0/24 via 10.0.0.1

**Actual Command Output:**

[Paste the actual show ip route output from R-LAB here.]

## 7. Final Test Summary

| Test | Source | Destination | Expected Result |
|---|---|---|---|
| 1 | OPD-PC1 | LAB-PC1 | SUCCESS |
| 2 | OPD-PC1 | LAB-PC2 | SUCCESS |
| 3 | BILL-PC1 | OPD-PC1 | FAILURE |
| 4 | BILL-PC1 | LAB-PC1 | FAILURE |

## 8. Conclusion

The Lifeline Multispeciality Hospital network was configured with separate OPD and Billing VLANs and static routing between the Main Building and Laboratory networks.

The expected connectivity tests demonstrate that OPD devices can communicate with Laboratory devices, while Billing devices remain isolated from the OPD and Laboratory networks.

The configurations of all four network devices are saved to startup configuration.

## 9. Submission Files

1. `hospital_vlans_routes.pkt` – Cisco Packet Tracer network project.
2. `hospital_proof.txt` – Device configurations, actual ping results, VLAN verification and routing table outputs.
