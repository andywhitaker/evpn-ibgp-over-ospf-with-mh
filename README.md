# SR Linux EVPN iBGP over OSPF with 4-Way Multihoming

## Topology
![topology](topology.png)

## Lab Description
This lab demonstrates an EVPN configuration of iBGP over OSPF. There is one mac-vrf containing all client devices. The `client10` device is demonstrating a 4-way EVPN Active-Active Multihoming configuration.

| Client   | IP Address   | Connected Switch           |
| -------- | ------------ | -------------------------- |
| client1  | 192.168.1.1  | leaf1                      |
| client2  | 192.168.1.2  | leaf2                      |
| client3  | 192.168.1.3  | leaf3                      |
| client4  | 192.168.1.4  | leaf4                      |
| client5  | 192.168.1.5  | leaf5                      |
| client10 | 192.168.1.10 | leaf1, leaf2, leaf3, leaf4 |


## Containerlab Deployment

```
╭──────────┬───────────────────────────────────────────┬─────────┬───────────────────╮
│   Name   │                 Kind/Image                │  State  │   IPv4/6 Address  │
├──────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ client1  │ linux                                     │ running │ 172.20.20.14      │
│          │ ghcr.io/srl-labs/network-multitool:latest │         │ 3fff:172:20:20::e │
├──────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ client10 │ linux                                     │ running │ 172.20.20.13      │
│          │ ghcr.io/srl-labs/network-multitool:latest │         │ 3fff:172:20:20::d │
├──────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ client2  │ linux                                     │ running │ 172.20.20.10      │
│          │ ghcr.io/srl-labs/network-multitool:latest │         │ 3fff:172:20:20::a │
├──────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ client3  │ linux                                     │ running │ 172.20.20.7       │
│          │ ghcr.io/srl-labs/network-multitool:latest │         │ 3fff:172:20:20::7 │
├──────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ client4  │ linux                                     │ running │ 172.20.20.11      │
│          │ ghcr.io/srl-labs/network-multitool:latest │         │ 3fff:172:20:20::b │
├──────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ client5  │ linux                                     │ running │ 172.20.20.9       │
│          │ ghcr.io/srl-labs/network-multitool:latest │         │ 3fff:172:20:20::9 │
├──────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ leaf1    │ nokia_srlinux                             │ running │ 172.20.20.3       │
│          │ ghcr.io/nokia/srlinux:26.3.2              │         │ 3fff:172:20:20::3 │
├──────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ leaf2    │ nokia_srlinux                             │ running │ 172.20.20.5       │
│          │ ghcr.io/nokia/srlinux:26.3.2              │         │ 3fff:172:20:20::5 │
├──────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ leaf3    │ nokia_srlinux                             │ running │ 172.20.20.6       │
│          │ ghcr.io/nokia/srlinux:26.3.2              │         │ 3fff:172:20:20::6 │
├──────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ leaf4    │ nokia_srlinux                             │ running │ 172.20.20.8       │
│          │ ghcr.io/nokia/srlinux:26.3.2              │         │ 3fff:172:20:20::8 │
├──────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ leaf5    │ nokia_srlinux                             │ running │ 172.20.20.12      │
│          │ ghcr.io/nokia/srlinux:26.3.2              │         │ 3fff:172:20:20::c │
├──────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ spine1   │ nokia_srlinux                             │ running │ 172.20.20.4       │
│          │ ghcr.io/nokia/srlinux:26.3.2              │         │ 3fff:172:20:20::4 │
├──────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ spine2   │ nokia_srlinux                             │ running │ 172.20.20.2       │
│          │ ghcr.io/nokia/srlinux:26.3.2              │         │ 3fff:172:20:20::2 │
╰──────────┴───────────────────────────────────────────┴─────────┴───────────────────╯
```

## Validation
### NMAP Scan
The fastest way to generate traffic to all hosts and validate routes is to log into one of the clients and do an NMAP scan:

Log into client:
``` bash
docker exec -it client1 bash
```

NMAP scan:
``` bash
nmap 192.168.1.0/28
```


### Client Pings
To ping between hosts you may log into the shell of one of the clients:

``` bash
docker exec -it client1 bash
```

... And attempt to ping another client:

``` bash
[*]─[client1]─[/]
└──> ping -c 5 192.168.1.2
PING 192.168.1.2 (192.168.1.2) 56(84) bytes of data.
64 bytes from 192.168.1.2: icmp_seq=1 ttl=64 time=0.832 ms
64 bytes from 192.168.1.2: icmp_seq=2 ttl=64 time=0.686 ms
64 bytes from 192.168.1.2: icmp_seq=3 ttl=64 time=0.477 ms
64 bytes from 192.168.1.2: icmp_seq=4 ttl=64 time=0.672 ms
64 bytes from 192.168.1.2: icmp_seq=5 ttl=64 time=0.669 ms

--- 192.168.1.2 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4075ms
rtt min/avg/max/mdev = 0.477/0.667/0.832/0.112 ms
```

Or ping all clients with the following for loop:

``` bash
for x in {1..5} 10; do ping -c 3 -W 1 192.168.1.$x; done
```

### MAC Table
After generating traffic you can view the mac address table with the following command:

```
--{ running }--[  ]--
A:root@leaf1# show network-instance bridge-table mac-table all
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Mac-table of network instance macvrf1
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+-----------------+---------------------------------------------+----------+--------------+--------+-------+--------------+--------------+---------------------------------------------+
|     Address     |                 Destination                 |   Dest   |     Type     | Active | Aging |     Not-     |   GBP Tags   |                 Last Update                 |
|                 |                                             |  Index   |              |        |       |  Programmed  |              |                                             |
|                 |                                             |          |              |        |       |    Reason    |              |                                             |
+=================+=============================================+==========+==============+========+=======+==============+==============+=============================================+
| AA:C1:AB:06:65: | vxlan-interface:vxlan0.1 vtep:3.3.3.3       | 12505507 | evpn         | true   | N/A   | none         | 0            | 2026-06-03T06:12:05.000Z                    |
| C5              | vni:10001                                   | 7563     |              |        |       |              |              |                                             |
| AA:C1:AB:3E:95: | vxlan-interface:vxlan0.1 vtep:5.5.5.5       | 12505507 | evpn         | true   | N/A   | none         | 0            | 2026-06-03T06:11:58.000Z                    |
| B8              | vni:10001                                   | 7558     |              |        |       |              |              |                                             |
| AA:C1:AB:5A:44: | lag1.0                                      | 5        | learnt       | true   | 84    | none         | 0            | 2026-06-03T06:15:24.000Z                    |
| 7D              |                                             |          |              |        |       |              |              |                                             |
| AA:C1:AB:B8:C0: | ethernet-1/3.0                              | 4        | learnt       | true   | 84    | none         | 0            | 2026-06-03T06:11:45.000Z                    |
| A5              |                                             |          |              |        |       |              |              |                                             |
| AA:C1:AB:C6:44: | vxlan-interface:vxlan0.1 vtep:4.4.4.4       | 12505507 | evpn         | true   | N/A   | none         | 0            | 2026-06-03T06:11:59.000Z                    |
| 90              | vni:10001                                   | 7560     |              |        |       |              |              |                                             |
| AA:C1:AB:E7:24: | vxlan-interface:vxlan0.1 vtep:2.2.2.2       | 12505507 | evpn         | true   | N/A   | none         | 0            | 2026-06-03T06:12:05.000Z                    |
| D4              | vni:10001                                   | 7565     |              |        |       |              |              |                                             |
+-----------------+---------------------------------------------+----------+--------------+--------+-------+--------------+--------------+---------------------------------------------+
Total Irb Macs                 :    0 Total    0 Active
Total Static Macs              :    0 Total    0 Active
Total Duplicate Macs           :    0 Total    0 Active
Total Learnt Macs              :    2 Total    2 Active
Total Evpn Macs                :    4 Total    4 Active
Total Evpn static Macs         :    0 Total    0 Active
Total Irb anycast Macs         :    0 Total    0 Active
Total Proxy Antispoof Macs     :    0 Total    0 Active
Total Reserved Macs            :    0 Total    0 Active
Total Eth-cfm Macs             :    0 Total    0 Active
Total Irb Vrrps                :    0 Total    0 Active

--{ running }--[  ]--
```

### OSPF Peers

```
A:root@leaf1# show network-instance protocols ospf neighbor
=========================================================================================================================================================================================
Net-Inst default OSPFv2 Instance underlay Neighbors
=========================================================================================================================================================================================
+---------------------------------------------------------------------------------------+
| Interface-Name         Rtr Id            State        Pri   RetxQ    Time Before Dead |
+=======================================================================================+
| ethernet-1/1.0         101.101.101.101   full         1     0        34               |
| ethernet-1/2.0         102.102.102.102   full         1     0        35               |
+---------------------------------------------------------------------------------------+
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
No. of Neighbors: 2
=========================================================================================================================================================================================

--{ running }--[  ]--
```
### BGP Peers

```
A:root@leaf1# show network-instance protocols bgp neighbor
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
BGP neighbor summary for network-instance "default"
Peer flags: see legend after the summary when applicable.
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+--------------------+-----------------------------+--------------------+-------+-----------+----------------+----------------+------------------------------------------+
|      Net-Inst      |            Peer             |       Group        | Flags |  Peer-AS  |     State      |     Uptime     |         AFI/SAFI [Rx/Active/Tx]          |
+====================+=============================+====================+=======+===========+================+================+==========================================+
| default            | 101.101.101.101             | evpn-peers         | S     | 65001     | established    | 0d:0h:10m:39s  | evpn [18/18/6]                           |
| default            | 102.102.102.102             | evpn-peers         | S     | 65001     | established    | 0d:0h:10m:33s  | evpn [18/0/6]                            |
+--------------------+-----------------------------+--------------------+-------+-----------+----------------+----------------+------------------------------------------+
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Summary:
2 configured neighbors, 2 configured sessions are established, 0 disabled peers
0 dynamic peers
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Peer flag legend:
  S   Static neighbor

--{ running }--[  ]--
```

### EVPN Routes
You may view the EVPN routes using the following command:

```
--{ running }--[  ]--
A:root@leaf5# show network-instance protocols bgp routes evpn route-type summary
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Show report for the BGP route table of network-instance "*"
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Status codes: u=used, *=valid, >=best, x=stale, b=backup, w=unused-weight-only
Origin codes: i=IGP, e=EGP, ?=incomplete
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
BGP Router ID: 5.5.5.5      AS: 65001      Local AS: 65001
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Type 1 Ethernet Auto-Discovery Routes
+--------+-----------------------------+--------------------------------+------------+-----------------------------+--------+-----------------------------+-----------------------------+
| Status |     Route-distinguisher     |              ESI               |   Tag-ID   |          neighbor           | Path-  |          Next-hop           |            Label            |
|        |                             |                                |            |                             |   id   |                             |                             |
+========+=============================+================================+============+=============================+========+=============================+=============================+
| u*>    | 1.1.1.1:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 0          | 101.101.101.101             | 0      | 1.1.1.1                     | 10001                       |
| *      | 1.1.1.1:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 0          | 102.102.102.102             | 0      | 1.1.1.1                     | 10001                       |
| u*>    | 1.1.1.1:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 4294967295 | 101.101.101.101             | 0      | 1.1.1.1                     | -                           |
| *      | 1.1.1.1:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 4294967295 | 102.102.102.102             | 0      | 1.1.1.1                     | -                           |
| u*>    | 2.2.2.2:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 0          | 101.101.101.101             | 0      | 2.2.2.2                     | 10001                       |
| *      | 2.2.2.2:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 0          | 102.102.102.102             | 0      | 2.2.2.2                     | 10001                       |
| u*>    | 2.2.2.2:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 4294967295 | 101.101.101.101             | 0      | 2.2.2.2                     | -                           |
| *      | 2.2.2.2:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 4294967295 | 102.102.102.102             | 0      | 2.2.2.2                     | -                           |
| u*>    | 3.3.3.3:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 0          | 101.101.101.101             | 0      | 3.3.3.3                     | 10001                       |
| *      | 3.3.3.3:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 0          | 102.102.102.102             | 0      | 3.3.3.3                     | 10001                       |
| u*>    | 3.3.3.3:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 4294967295 | 101.101.101.101             | 0      | 3.3.3.3                     | -                           |
| *      | 3.3.3.3:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 4294967295 | 102.102.102.102             | 0      | 3.3.3.3                     | -                           |
| u*>    | 4.4.4.4:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 0          | 101.101.101.101             | 0      | 4.4.4.4                     | 10001                       |
| *      | 4.4.4.4:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 0          | 102.102.102.102             | 0      | 4.4.4.4                     | 10001                       |
| u*>    | 4.4.4.4:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 4294967295 | 101.101.101.101             | 0      | 4.4.4.4                     | -                           |
| *      | 4.4.4.4:1                   | 00:aa:aa:aa:aa:aa:aa:aa:aa:aa  | 4294967295 | 102.102.102.102             | 0      | 4.4.4.4                     | -                           |
+--------+-----------------------------+--------------------------------+------------+-----------------------------+--------+-----------------------------+-----------------------------+
Type 2 MAC-IP Advertisement Routes
+-------+----------------+-----------+-----------------+----------------+----------------+-------+----------------+----------------+-----------------------------+----------------+
| Statu |     Route-     |  Tag-ID   |   MAC-address   |   IP-address   |    neighbor    | Path- |    Next-Hop    |     Label      |             ESI             |  MAC Mobility  |
|   s   | distinguisher  |           |                 |                |                |  id   |                |                |                             |                |
+=======+================+===========+=================+================+================+=======+================+================+=============================+================+
| u*>   | 1.1.1.1:1      | 0         | AA:C1:AB:5A:44: | 0.0.0.0        | 101.101.101.10 | 0     | 1.1.1.1        | 10001          | 00:aa:aa:aa:aa:aa:aa:aa:aa: | -              |
|       |                |           | 7D              |                | 1              |       |                |                | aa                          |                |
| *     | 1.1.1.1:1      | 0         | AA:C1:AB:5A:44: | 0.0.0.0        | 102.102.102.10 | 0     | 1.1.1.1        | 10001          | 00:aa:aa:aa:aa:aa:aa:aa:aa: | -              |
|       |                |           | 7D              |                | 2              |       |                |                | aa                          |                |
| u*>   | 1.1.1.1:1      | 0         | AA:C1:AB:B8:C0: | 0.0.0.0        | 101.101.101.10 | 0     | 1.1.1.1        | 10001          | 00:00:00:00:00:00:00:00:00: | -              |
|       |                |           | A5              |                | 1              |       |                |                | 00                          |                |
| *     | 1.1.1.1:1      | 0         | AA:C1:AB:B8:C0: | 0.0.0.0        | 102.102.102.10 | 0     | 1.1.1.1        | 10001          | 00:00:00:00:00:00:00:00:00: | -              |
|       |                |           | A5              |                | 2              |       |                |                | 00                          |                |
| u*>   | 2.2.2.2:1      | 0         | AA:C1:AB:E7:24: | 0.0.0.0        | 101.101.101.10 | 0     | 2.2.2.2        | 10001          | 00:00:00:00:00:00:00:00:00: | -              |
|       |                |           | D4              |                | 1              |       |                |                | 00                          |                |
| *     | 2.2.2.2:1      | 0         | AA:C1:AB:E7:24: | 0.0.0.0        | 102.102.102.10 | 0     | 2.2.2.2        | 10001          | 00:00:00:00:00:00:00:00:00: | -              |
|       |                |           | D4              |                | 2              |       |                |                | 00                          |                |
| u*>   | 3.3.3.3:1      | 0         | AA:C1:AB:06:65: | 0.0.0.0        | 101.101.101.10 | 0     | 3.3.3.3        | 10001          | 00:00:00:00:00:00:00:00:00: | -              |
|       |                |           | C5              |                | 1              |       |                |                | 00                          |                |
| *     | 3.3.3.3:1      | 0         | AA:C1:AB:06:65: | 0.0.0.0        | 102.102.102.10 | 0     | 3.3.3.3        | 10001          | 00:00:00:00:00:00:00:00:00: | -              |
|       |                |           | C5              |                | 2              |       |                |                | 00                          |                |
| u*>   | 3.3.3.3:1      | 0         | AA:C1:AB:5A:44: | 0.0.0.0        | 101.101.101.10 | 0     | 3.3.3.3        | 10001          | 00:aa:aa:aa:aa:aa:aa:aa:aa: | -              |
|       |                |           | 7D              |                | 1              |       |                |                | aa                          |                |
| *     | 3.3.3.3:1      | 0         | AA:C1:AB:5A:44: | 0.0.0.0        | 102.102.102.10 | 0     | 3.3.3.3        | 10001          | 00:aa:aa:aa:aa:aa:aa:aa:aa: | -              |
|       |                |           | 7D              |                | 2              |       |                |                | aa                          |                |
| u*>   | 4.4.4.4:1      | 0         | AA:C1:AB:C6:44: | 0.0.0.0        | 101.101.101.10 | 0     | 4.4.4.4        | 10001          | 00:00:00:00:00:00:00:00:00: | -              |
|       |                |           | 90              |                | 1              |       |                |                | 00                          |                |
| *     | 4.4.4.4:1      | 0         | AA:C1:AB:C6:44: | 0.0.0.0        | 102.102.102.10 | 0     | 4.4.4.4        | 10001          | 00:00:00:00:00:00:00:00:00: | -              |
|       |                |           | 90              |                | 2              |       |                |                | 00                          |                |
+-------+----------------+-----------+-----------------+----------------+----------------+-------+----------------+----------------+-----------------------------+----------------+
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Type 3 Inclusive Multicast Ethernet Tag Routes
+--------+------------------------------------------+------------+---------------------+------------------------------------------+--------+------------------------------------------+
| Status |           Route-distinguisher            |   Tag-ID   |    Originator-IP    |                 neighbor                 | Path-  |                 Next-Hop                 |
|        |                                          |            |                     |                                          |   id   |                                          |
+========+==========================================+============+=====================+==========================================+========+==========================================+
| u*>    | 1.1.1.1:1                                | 0          | 1.1.1.1             | 101.101.101.101                          | 0      | 1.1.1.1                                  |
| *      | 1.1.1.1:1                                | 0          | 1.1.1.1             | 102.102.102.102                          | 0      | 1.1.1.1                                  |
| u*>    | 2.2.2.2:1                                | 0          | 2.2.2.2             | 101.101.101.101                          | 0      | 2.2.2.2                                  |
| *      | 2.2.2.2:1                                | 0          | 2.2.2.2             | 102.102.102.102                          | 0      | 2.2.2.2                                  |
| u*>    | 3.3.3.3:1                                | 0          | 3.3.3.3             | 101.101.101.101                          | 0      | 3.3.3.3                                  |
| *      | 3.3.3.3:1                                | 0          | 3.3.3.3             | 102.102.102.102                          | 0      | 3.3.3.3                                  |
| u*>    | 4.4.4.4:1                                | 0          | 4.4.4.4             | 101.101.101.101                          | 0      | 4.4.4.4                                  |
| *      | 4.4.4.4:1                                | 0          | 4.4.4.4             | 102.102.102.102                          | 0      | 4.4.4.4                                  |
+--------+------------------------------------------+------------+---------------------+------------------------------------------+--------+------------------------------------------+
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
16 Ethernet Auto-Discovery routes 8 used, 16 valid, 0 stale
12 MAC-IP Advertisement routes 6 used, 12 valid, 0 stale
8 Inclusive Multicast Ethernet Tag routes 4 used, 8 valid, 0 stale
0 Ethernet Segment routes 0 used, 0 valid, 0 stale
0 IP Prefix routes 0 used, 0 valid, 0 stale
0 Selective Multicast Ethernet Tag routes 0 used, 0 valid, 0 stale
0 Selective Multicast Membership Report Sync routes 0 used, 0 valid, 0 stale
0 Selective Multicast Leave Sync routes 0 used, 0 valid, 0 stale
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

--{ running }--[  ]--
```

In this lab you should see the following EVPN route types:

- Type-1 - Advertises the EVPN multihoming LAG details across the network
- Type-2 - Shares the mac-addresses of clients with the network
- Type-3 - Announces membership within a bridge domain to the network to signal other devices to flood BUM traffic as needed
- Type-4 - Negotiation between devices which are members of the same EVPN Multihoming segments together to signal membership and elect a designated forwarder

### Validate LAG

#### Validate LAG on SR Linux Nodes

View LAG status
```
--{ running }--[  ]--
A:root@leaf1# show lag brief
+--------+-------------+------------+-----------+--------------+-------------------------+
| Lag Id | Admin State | Oper State | Min links | Active links | Aggregate Speed in Mbps |
+========+=============+============+===========+==============+=========================+
| lag1   | enable      | up         | 1         | 1            | 25000                   |
+--------+-------------+------------+-----------+--------------+-------------------------+

--{ running }--[  ]--
```

View VXLAN Tunnel Membership to see the aliased ESI value as an ethernet segment destination:

```
--{ running }--[  ]--
A:root@leaf5# show tunnel-interface vxlan-interface bridge-table unicast-destinations destination
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Show report for vxlan-interface *.* unicast destinations
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Destinations
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+--------------+------------+-------------------+-----------------------------+--------------------+
| VTEP Address | Egress VNI | Destination-index | Number MACs (Active/Failed) | NextHop Oper-State |
+==============+============+===================+=============================+====================+
| 1.1.1.1      | 10001      | 125055001810      | 1(1/0)                      | up                 |
| 2.2.2.2      | 10001      | 125055001808      | 1(1/0)                      | up                 |
| 3.3.3.3      | 10001      | 125055001806      | 1(1/0)                      | up                 |
| 4.4.4.4      | 10001      | 125055001812      | 1(1/0)                      | up                 |
+--------------+------------+-------------------+-----------------------------+--------------------+
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Ethernet Segment Destinations
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+-------------------------------+-------------------+--------------+--------------+------------+--------------------+-----------------------------+
|              ESI              | Destination-index |   Next-Hop   | VTEP Address | Egress VNI | NextHop Oper-State | Number MACs (Active/Failed) |
+===============================+===================+==============+==============+============+====================+=============================+
| 00:AA:AA:AA:AA:AA:AA:AA:AA:AA | 125055001813      | 125055001808 | 1.1.1.1      | 10001      | up                 | 1(1/0)                      |
|                               |                   | 125055001806 | 2.2.2.2      | 10001      | up                 |                             |
|                               |                   | 125055001804 | 3.3.3.3      | 10001      | up                 |                             |
|                               |                   | 125055001810 | 4.4.4.4      | 10001      | up                 |                             |
+-------------------------------+-------------------+--------------+--------------+------------+--------------------+-----------------------------+
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Summary
  5 unicast-destinations, 4 non-es, 1 es
  5 MAC addresses, 5 active, 0 non-active
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

--{ running }--[  ]--
```

VXLAN Tunnel Mac-Table bindings also will show multiple destinations for the Multihoming segment:

```
--{ running }--[  ]--
A:root@leaf5# show tunnel-interface vxlan-interface bridge-table mac-table
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
MAC table for vxlan-interface *.*
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+-------------------+-------------+-------+--------------+------+--------------------------+
|      Address      | Destination |  VNI  |    Index     | Type |       Last update        |
+===================+=============+=======+==============+======+==========================+
| AA:C1:AB:B8:C0:A5 | 1.1.1.1     | 10001 | 125055001810 | evpn | 2026-06-03T06:29:17.000Z |
| AA:C1:AB:E7:24:D4 | 2.2.2.2     | 10001 | 125055001808 | evpn | 2026-06-03T06:30:06.000Z |
| AA:C1:AB:06:65:C5 | 3.3.3.3     | 10001 | 125055001806 | evpn | 2026-06-03T06:11:58.000Z |
| AA:C1:AB:C6:44:90 | 4.4.4.4     | 10001 | 125055001812 | evpn | 2026-06-03T06:11:59.000Z |
| AA:C1:AB:5A:44:7D | 1.1.1.1,    | 10001 | 125055001813 | evpn | 2026-06-03T06:30:29.000Z |
|                   | 2.2.2.2,    | 10001 |              |      |                          |
|                   | 3.3.3.3,    | 10001 |              |      |                          |
|                   | 4.4.4.4     | 10001 |              |      |                          |
+-------------------+-------------+-------+--------------+------+--------------------------+
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Summary
  Total evpn macs          : 5 Total, 5 Active
  Total evpn-static  macs  : 0 Total, 0 Active
  Total macs               : 5 Total, 5 Active
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

--{ running }--[  ]--
```

#### Validate LAG on Client10

``` bash
[*]─[client10]─[/]
└──> cat /proc/net/bonding/bond0 
Ethernet Channel Bonding Driver: v7.0.3-arch1-2

Bonding Mode: IEEE 802.3ad Dynamic link aggregation
Transmit Hash Policy: layer2 (0)
MII Status: up
MII Polling Interval (ms): 100
Up Delay (ms): 0
Down Delay (ms): 0
Peer Notification Delay (ms): 0

802.3ad info
LACP active: on
LACP rate: slow
Min links: 0
Aggregator selection policy (ad_select): stable
System priority: 65535
System MAC address: aa:c1:ab:5a:44:7d
Active Aggregator Info:
        Aggregator ID: 1
        Number of ports: 4
        Actor Key: 15
        Partner Key: 32768
        Partner Mac Address: 00:aa:aa:aa:aa:aa

Slave Interface: eth1
MII Status: up
Speed: 10000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: aa:c1:ab:5a:44:7d
Slave queue ID: 0
Aggregator ID: 1
Actor Churn State: none
Partner Churn State: none
Actor Churned Count: 0
Partner Churned Count: 0
details actor lacp pdu:
    system priority: 65535
    system mac address: aa:c1:ab:5a:44:7d
    port key: 15
    port priority: 255
    port number: 1
    port state: 61
details partner lacp pdu:
    system priority: 32768
    system mac address: 00:aa:aa:aa:aa:aa
    oper key: 32768
    port priority: 32768
    port number: 1
    port state: 61

Slave Interface: eth2
MII Status: up
Speed: 10000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: aa:c1:ab:8e:c1:78
Slave queue ID: 0
Aggregator ID: 1
Actor Churn State: none
Partner Churn State: none
Actor Churned Count: 0
Partner Churned Count: 0
details actor lacp pdu:
    system priority: 65535
    system mac address: aa:c1:ab:5a:44:7d
    port key: 15
    port priority: 255
    port number: 2
    port state: 61
details partner lacp pdu:
    system priority: 32768
    system mac address: 00:aa:aa:aa:aa:aa
    oper key: 32768
    port priority: 32768
    port number: 1
    port state: 61

Slave Interface: eth3
MII Status: up
Speed: 10000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: aa:c1:ab:e4:a6:99
Slave queue ID: 0
Aggregator ID: 1
Actor Churn State: none
Partner Churn State: none
Actor Churned Count: 0
Partner Churned Count: 0
details actor lacp pdu:
    system priority: 65535
    system mac address: aa:c1:ab:5a:44:7d
    port key: 15
    port priority: 255
    port number: 3
    port state: 61
details partner lacp pdu:
    system priority: 32768
    system mac address: 00:aa:aa:aa:aa:aa
    oper key: 32768
    port priority: 32768
    port number: 1
    port state: 61

Slave Interface: eth4
MII Status: up
Speed: 10000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: aa:c1:ab:af:8a:06
Slave queue ID: 0
Aggregator ID: 1
Actor Churn State: none
Partner Churn State: none
Actor Churned Count: 0
Partner Churned Count: 0
details actor lacp pdu:
    system priority: 65535
    system mac address: aa:c1:ab:5a:44:7d
    port key: 15
    port priority: 255
    port number: 4
    port state: 61
details partner lacp pdu:
    system priority: 32768
    system mac address: 00:aa:aa:aa:aa:aa
    oper key: 32768
    port priority: 32768
    port number: 1
    port state: 61
```